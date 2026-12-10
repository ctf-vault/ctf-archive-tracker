# Public CTF Tracker

A browsable, client-side dashboard of public CTF competitions and their archived challenges, built by [HunterGround](https://hunterground.io).

The tracker turns the raw archive feed into an interactive page: an **edition matrix** of competitions by year, a **challenges-by-category** donut, a **monthly cadence** view, and per-edition detail modals with rounds, writeups, and winners. It's a single static `index.html` — no build step, no server, no backend.

The page is a reader over this archive's machine-readable feed (`index/feed.json`). It is **display-only**: authoritative facts live in the archive's YAML metadata, and the tracker never edits them.

## Usage

Serve this directory from any static server:

```sh
python3 -m http.server
```

Then open the page. Click any cell in the edition matrix to open that edition's detail modal. A filled cell has archived challenge files. An outlined cell is recorded only.

## Feed

The tracker reads one JSON feed from `sources/`. The filename and the feed `id` are the lowercase source code. `country` inside the feed is the uppercase ISO code (`ID`, `MY`), or `GLOBAL` for events that are not organized in one country. The page draws a flag only for a two-letter uppercase code.

- With no `source` query parameter, it loads `sources/id.json` (Indonesia).
- `?source=my` loads `sources/my.json` when that id is listed in `archive-sources.json`.
- An unknown id falls back to `sources/id.json`.

The source menu groups archives by region: Global, Africa, Americas, Asia, Europe, and Oceania. Indonesia is the only feed with competitions. The other listed sources are empty placeholders.

An edition link opens `https://github.com/ctf-vault/<repo>/tree/master/...`. `<repo>` is `{code}-{kebab-case name}` (`id-indonesia`, `ae-united-arab-emirates`), or the code alone when those are the same (`global`).

To update an archive's feed, replace the matching file in `sources/`. When you add a new feed, add its id, name, and region to `archive-sources.json`.

Writeups and winners are shown only when the selected feed includes them.

The page keeps the open edition and the active filters in the query string, and updates them with `history.replaceState` (no reload):

- `event` is the competition id and `year` is the edition year. Both are set while an edition modal is open.
- `category` filters the matrix to editions whose `category_counts` include that category.
- `month` is `1`–`12` and filters the matrix to editions whose start date falls in that month.
- `source` still selects the feed. Switching source keeps the other parameters and drops any that the new feed does not contain.

Share copies the current URL, so a link can reopen the same edition and filters.

## Technical details

### Aggregates

Each feed edition may carry a tree-derived `challenge_count` (the number of archived `challenge.yaml` files) and a `category_counts` spread (`{ "web": 5, "pwn": 3 }`).

- The header sums `challenge_count` across all editions into an aggregate **Challenges** card.
- The header counts editions with `archived: true` on an **Archived** card, with a second line for editions recorded only (`archived: false`).
- The page rolls up `category_counts` across every edition into a country-wide **category donut**, computed client-side (so the feed needs no pre-aggregation), with a legend of category names and counts. Hovering a segment shows its name and count. Clicking a segment or a legend row filters the matrix to editions that include that category, and clicking it again clears the filter.
- The edition modal shows its per-category breakdown as chips when `category_counts` is present.
- When any round records `delivery`, a line under the chart counts rounds as online, onsite, and hybrid.

### Rounds

An edition may also carry `rounds`, a list of the stages the event ran (qualification, final, and so on). Each entry has `id` and `name`, and may include `type`, `delivery` (`online`, `onsite`, or `hybrid`), `challenge_count`, and `division_id`. The edition modal shows these as chips (`qualification · online · 12`); when entries carry a `division_id`, they are grouped under a label per division.

### Matrix filters

Search matches the competition name, id, and organizer. A category or month filter keeps a competition row when at least one edition matches, and draws a year cell only for a matching edition. Active filters appear as chips above the matrix, with a clear control. A month chip also has **List**, which opens the dated editions for that month. The month cards themselves filter the matrix. A line under the month grid counts editions that have no start date. The writeups section states how many links and editions it covers, and how many archived editions have none.

### Output links

From an edition modal, **GitHub** opens that edition's directory in the archive tree, and the HunterGround mark links to `hunterground.io` to play its challenges. Editions marked `archived: false` show placeholders instead of outbound links, with a note that no challenge files are archived yet.

## Development

- `index.html` — the entire application (markup, styles, and logic)
- `archive-sources.json` — official source ids, names, and regions
- `sources/<id>.json` — one feed per archive, copied from that archive's `index/feed.json`
- `.github/workflows/deploy.yml` — deploys this directory to a static host
- `wrangler.jsonc` — Cloudflare Workers deployment config