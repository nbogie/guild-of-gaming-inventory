# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Read-only board game inventory for a local gaming group ("Guild of Gaming (Unofficial)"). Vite + React 18 + TypeScript, no router, no backend. Live at https://guild-games.netlify.app.

## Commands

```
npm run dev          # dev server
npm run build        # tsc -b && vite build, output in dist/
npm run typecheck
npm test             # Vitest unit tests (src/**/*.test.ts)
npm run test:e2e     # Playwright; builds and serves dist/ on port 4173 itself
```

Single tests:

```
npx vitest run src/filters.test.ts -t "sorts by playtime midpoint"
npx playwright test -g "sort options" --project=desktop
```

Playwright uses the installed Google Chrome (`channel: 'chrome'`) for both the `desktop` and `mobile` (iPhone 13, chromium) projects, so no browser download is needed.

Deploy (the folder is linked to the Netlify site `guild-games`):

```
npm run build && npx -y netlify deploy --prod --dir dist
```

Only deploy when asked, and run the deploy as its own command.

## Data is the product

`data/games.json` is the single source of truth: `meta`, `categories[]`, `games[]`. It is imported at build time via `resolveJsonModule`, so any data change needs a rebuild. The maintainer edits it by hand and on GitHub, so keep it formatted as `JSON.stringify(data, null, 2)` plus a trailing newline.

- `categories` is an array, and order matters: the first entry is the game's primary category. The Discord inventory export lists each game only under its first category. When adding a category to a game, append it and never reorder.
- Every id in a game's `categories` must exist in the top-level `categories` list.
- `players.max` is `null` for open-ended counts like "2+". Player and playtime filters read only base-game numbers. Counts enabled by an expansion go in that expansion's `note` instead.
- `complexity` is the BoardGameGeek weight (1 to 5) or null. The complexity filter only shows when at least one game has a value.
- `bggId` links to `https://boardgamegeek.com/boardgame/<id>`. BoardGameGeek's own pages and API block automated fetches. Mirrors such as `boardmatch.app/en/game/<id>` and boardgameoracle.com expose the same id, player count, age, playtime and weight.
- Use plain hyphens only, never en or em dashes, in data and UI text.
- The other files in `data/` are raw source lists the inventory was built from, plus `example-output.md`, a sample of the full-inventory Discord export.

## Architecture

- `src/data.ts` wraps the JSON (`inventory`, `categoryById`, label helpers). Components never import the JSON directly.
- `src/filters.ts` holds pure filtering and sorting. Title search matches game and expansion titles only, never descriptions. Playtime sort uses the midpoint of min and max. Title sort ignores a leading "The" or "A".
- `src/urlState.ts` converts between search state and query params (`q`, `players`, `time`, `cat`, `cx`, `sort`). Defaults are omitted and unknown values ignored. The URL is read once on load and is never synced live; the "Copy link to this search" button writes it to the clipboard after a confirm. README.md documents the params.
- `src/lists.ts` stores personal lists (want-to-play, want-to-try, can-teach, played, favourite, not-for-me) in localStorage under `guild-of-gaming-lists-v1`, with JSON export and merge/replace import. The "hide not for me" toggle has its own key in `Shelf.tsx`.
- `src/exports.ts` builds the two Discord markdown exports. Anything that overwrites the user's clipboard goes through a confirm dialog first.
- `src/links.ts` holds the footer form and GitHub links.
- `src/components/Shelf.tsx` owns the filter and sort state. `MyLists.tsx` is the second page, toggled from `App.tsx` without a router.

## Tests and data changes

Unit tests use small fixtures, so data edits rarely break them. The e2e spec in `e2e/shelf.spec.ts` runs against the real `games.json`, and some assertions depend on it: the first title under each sort order, and category button names. After adding, renaming or retitling games, run the e2e suite and update those expectations. Count assertions use regexes so the total can grow.
