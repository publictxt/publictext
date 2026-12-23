---
mirror_remote: publictxt-facets
mirror_repo: https://github.com/publictxt/obsidian-publictxt-facets
mirror_path: docs/spec.md
mirror_branch: master
mirror_commit: ae70feb77a10d052a5e0e5779a1ff9d807e00884
mirror_blob: 1adf7a7abd0832caa371a5bfe6f282329bb275bc
mirror_date: 2026-12-23T23:58:04+02:00
---
# PublicTxt Facets — Spec

What the plugin does. Why in `intent.md`, names in `naming.md`. The plugin never writes to the
vault.

## Pages

A **page** is any `.md` file except:

- files under an excluded folder (setting)
- housekeeping files, by exact name at any depth: `README.md`, `LICENSE.md`, `CONTRIBUTING.md`
- files with `publish: off` / `false`, which the site hides

`_index.md` files are pages.

## Page record

| Field | Rule |
|---|---|
| `title` | front matter `title`, else the H1 on the first content line (the first non-blank line after the front matter), else the file name with `-` and `_` as spaces. An `_index.md` takes its folder's name instead, with `-` as spaces (the root's stays `index`), as the site's sync step does |
| `collections` | top-level folder (setting; `page` at root) ∪ front matter `collections` (value or list) ∪ `bookmarks` if there's a bookmark URL. Lower-case, deduped |
| `categories` | front matter `categories` / `category` (value or list), case-insensitive. With a settings list: only listed values, in the list's spelling. With an empty list: any value, lower-case |
| `tags` | front matter `tags` and/or inline `#tags` (setting), via Obsidian's metadata cache. Lower-case, no `#`, deduped |
| `rating` | front matter `rating`, integer 1–5; else unrated. A follow's page is unrated: its `rating` is its repo's |
| `created` | front matter `created` (or `date`), else `YYYYMMDD` / `YYYY-MM-DD` in the file name or a `/YYYY/MM/DD/` path, else file ctime |
| `updated` | front matter `updated` (or `lastmod`), else file mtime; never before `created` |
| `summary` | first 30 words of the body, without front matter or the title H1 (the first-line H1) |
| `bookmarks` | front matter `bookmark` / `bookmarks`, `http(s)` URLs only |
| `source` | for a fork or a mirror: the repo it came from, its rating and which of the two it is (*Sources*); none for the vault's own pages |

## Sources

As on the site (`scripts/sources.py`). The keys are written by PublicTxt Remotes; the plugin only
reads them.

- A **follow** is a note in `follows/`, at any depth, with a repo `url`, or `local: true` for a repo
  with no public URL. Its name is its file name; its `rating` is this author's rating of the repo.
  Names compare without case; the first by path wins a name or a URL. A follow in an excluded
  folder, or `publish: off`, still names and rates its copies.
- A **fork** has a `fork_path`, a `fork_blob`, and a `fork_remote` or a `fork_repo` URL. A
  **mirror** has the same under `mirror_*`; valid fork keys win.
- A copy's **source** is the follow its remote names or, with no remote, the one with its repo's
  URL. With no follow, it is that remote or URL, unrated.

## Filtering

`BrowseState` is the whole view's state: `{ name, facets, sort }`, where `facets`
holds a `FilterState` (`{ inc, exc, match }`) per chip facet. The chip facets are one table,
`FACETS` in `src/core/browse-state.ts`.

- **Name filter**: every word of the text is part of the title or the file name (not its folders,
  nor `.md`), in any order and case. Esc clears it.
- **Chip facets** (collection, category, tag): a chip is off, included or excluded. Click the chip
  to include or clear it; click its ✕ to exclude or clear it. A page passes a facet if:
  - it has none of the excluded values, and
  - it has all of the included values (`match: all`) or any of them (`match: any`).
- **Default match**: collection `any`, category `any`, tag `all`. The all/any toggle shows once
  two or more values are included.
- **Rating**: a chip facet too, first of the groups: include only, in any combination, each chip
  exactly that rating (★5 and ★4 for "4 or more"). In the sort's order: 5, 4, 3, unrated, 2, 1.
  Only the ratings some page has are offered, and the group is hidden when every page has the same.
- **Community**: a block of its own after the other filters, for chip
  facets on where pages came from. Each matches any of the included; there is no all/any toggle.
  - **Source**: a chip per source; the vault's own pages are "this repo".
  - **Copy**: "forked" and "mirrored". Own pages are neither, so an include leaves them out.
  - **Source rating**: as Rating.
    Own pages have none, so any pick leaves them out.
  - A value every page has isn't offered. Source and Source rating need two values to show, Copy
    one. With nothing to offer, the block is hidden.
- All filters combine with AND.

### Counts

- **Chip order** follows totals across all pages (count descending, then name), so chips don't
  move. The two ratings keep their own order.
- **Chip number** is the count within the results of every *other* filter, plus:
  - for an `all` facet, its own includes
  - for an `any` facet, *not* its own includes, since picking another value adds pages
- Excluded chips show no number. Zero-count chips are dimmed, not hidden.
- A facet shows its first 20 chips, plus any that are set; "+N more" shows the rest.
- A facet with more than 20 has a **find box** over its chips (on the site, only tags fold). It shows
  the chips whose name contains the text (any case, a leading `#` ignored), out of all of them, plus
  any that are set. It filters no pages and isn't saved. Esc, **Clear** and the commands that
  replace the filters empty it.
- A facet with no values at all (categories, in a vault that doesn't use them) is hidden.

## Sort

`created` (Newest, default), `created asc` (Oldest), `title` (A→Z), `title desc`, `updated`
(Recently updated), `updated asc`, `rating` (Top rated), `rating asc`, `source-rating` (Top rated
source), `source-rating asc`. Unrated pages, and unrated sources, sort as 2.5. By source rating, the
vault's own pages count as above any source. The source sorts are offered only where there are
forks or mirrors.
Ties go to title A→Z (to path, when sorting by title; to newest first, when by source rating). The menu is in the bar; Clear returns it
to Newest.

## View

- One `ItemView` (`publictxt-facets`), reused. It opens as a tab from the ribbon or the **Open**
  command.
- **Top line** of the results: the status line, `N pages — <filters>`, then the sort menu, **Compact**
  toggle and **Clear**.
- **Filters column**: the name filter, then one group per facet, right of the
  results. It goes above them when the view is narrower than 640px.
  - **Folding**: each group, and the Community block, folds by its heading. A folded group's
    filters still apply. Not saved: a reopened view has them all open.
  - **Width**: drag the handle between the results and the column, or focus it and use ← and →.
    From 180px to 60% of the view; double-click for the default, 240px. No handle when the column
    is above the results.
- **Cards**: title, collections, dates, rating, summary, tag chips, bookmark ↗; for a
  fork or a mirror, "From *source*", which opens the follow's note, with the repo, its rating and the
  follow's `description:` as its tooltip. Compact cards are
  one line: title, date, stars. When the name filter matched the file name and not the title alone,
  the card shows the file name, compact too.
- **Opening**: a card's title opens the note. Ctrl/Cmd-click opens it in a new tab, and hovering
  shows Page Preview.
- **Card tag chips** include or clear that tag.
- **Batches**: 20 cards, then **Show more**.
- **Saved state**: `BrowseState`, the compact toggle and the filter column's width are saved with
  the workspace layout, as `{ browse, compact, filtersWidth }`. The layout is saved when the user changes them, never on index
  updates. A malformed saved state falls back part by part. The name filter is also read from
  `title`, as 1.0.0 saved it, and its `rating`, a minimum, as the ratings it let through (`4`: 5
  and 4). A set value no page carries still
  shows its chip (count 0), so it can be cleared.
- **Live updates**: note create, change, rename and delete update the results. Each path waits
  300 ms after its last event, then is re-read, or dropped when it's no longer a page (deleted,
  moved into an excluded folder, `publish: off`). Folders go by prefix. A change in `follows/`
  looks every copy's source up again. The view re-runs once per
  burst and keeps as many cards shown as before, and its scroll position.
- **Rebuilds** read every page and swap the new index in whole; the old one stays on screen
  meanwhile. A newer rebuild stops an older one.

## Commands

| id | Name |
|---|---|
| `open` | Open |
| `filter-tag-under-cursor` | Filter by this tag (the tag under the cursor) |
| `like-this` | Show pages like this one (its collections and tags, included) |
| `clear` | Clear |

- **Filter by this tag**: the tag under the cursor, an inline `#tag` or an entry of front matter
  `tags:`. Offered only when the cursor is on one.
- **Show pages like this one**: offered only when the active note is a page. Its tags match
  `all`, as the tag facet does by default.
- Both open or focus the view and **replace** its browse state, keeping the sort.
- **Clear** is offered while the view is open.

## Settings

| Setting | Default |
|---|---|
| Excluded folders | none (Obsidian never indexes dot-folders) |
| Top-level folder as a collection | on |
| Use first top level heading as title | on |
| Tags from | front matter and inline |
| Use categories | on |
| Categories list (shown while categories are used) | empty (any value) |
| Use ratings | on |
| Open notes in | current tab |
| Cards per batch | 20 |

The tab is declared (`getSettingDefinitions`, Obsidian 1.13+), so its settings appear in
Obsidian's settings search. Every change goes through `normalizeSettings`, as `data.json` does.
**Use categories** off: pages carry no categories, so the category facet is gone. **Use ratings**
off: every page and source is unrated, so the rating and source rating groups, card stars and the
four rating sorts are gone. The view drops a saved filter or sort for either, so nothing hidden narrows the results.

**Use first top level heading as title** off: a page with no `title:` takes its file name, and its
first-line H1 stays in the summary.

Excluded folders, folder as a collection, heading as title, tags from, both toggles and the categories list rebuild
the index (the text areas once typing pauses). Excluded folders are one per line; categories one
per line or comma-separated.

## Build order

Each slice is usable in the test vault (`test-vaults/txt-cpy`) before the next starts.

1. ✓ Scaffold: names applied, an empty view opens, a deploy script.
2. ✓ Page records (`src/core/page/`, with tests), plus a plain list sorted by Newest.
3. ✓ Cards and compact mode.
4. ✓ Chip facets: include/exclude, all/any, counts. Title filter.
5. ✓ Rating and the sort menu.
6. ✓ Live updates, saved state, settings tab, commands.
7. Release 1.0.0: user README, release workflow tests and lints, submission to the community
   directory.
