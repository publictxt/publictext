---
mirror_remote: publictxt-facets
mirror_repo: https://github.com/publictxt/obsidian-publictxt-facets
mirror_path: docs/naming.md
mirror_branch: master
mirror_commit: ae70feb77a10d052a5e0e5779a1ff9d807e00884
mirror_blob: 20b628537abff7c08ee7c548709643bd261dd90e
mirror_date: 2026-12-23T23:58:04+02:00
---
# PublicTxt Facets — Naming

The names this repo uses, once, so code, docs and UI agree. The archived repo
(`obsidian-search-facets-archived`, shipped as `publictxt-search` 0.1.0) used other names; the
mapping is at the end so ported code can be renamed mechanically.

## Plugin identity

Renamed from "Txt Facets" on 2026-10-28, before any release. In Obsidian's community list
"txt" always means the file format (TXT Viewer, TodoTxt, Todo.txt Mode), so "Txt Facets"
read as "facets for .txt files"; "PublicTxt" makes it a brand instead. A "Facet …" + noun
name was avoided because **Facet Folders** (`grouped-property-explorer`) already exists. The
repo was renamed to match, from `obsidian-txt-facets`; GitHub redirects the old URL.

| Thing | Name | Notes |
|---|---|---|
| Repo | `publictxt/obsidian-publictxt-facets` | Obsidian's `obsidian-<id>` pattern. Local folders keep their old names. |
| Plugin `id` (`manifest.json`) | `publictxt-facets` | Fixed since 1.0.0. Must match the vault folder `.obsidian/plugins/publictxt-facets/`. Obsidian rejects ids containing `obsidian`. |
| Display `name` | PublicTxt Facets | Shown in **Settings → Community plugins** and as the prefix of every command. |
| `package.json` `name` | `publictxt-facets` | Same as the id; the package is private. |
| View type | `publictxt-facets` | `VIEW_TYPE` in code. Also the hover-link source id. |
| View display text | PublicTxt Facets | Tab title. |
| CSS root class | `.publictxt-facets` | Every rule in `styles.css` is scoped under it. |

## Commands

Obsidian shows commands as `<plugin name>: <command name>`, so command names don't repeat the
plugin name. (The archive's "Open PublicTxt search" showed up as
"PublicTxt Search: Open PublicTxt search".)

| id | Name in palette |
|---|---|
| `open` | PublicTxt Facets: Open |
| `filter-tag-under-cursor` | PublicTxt Facets: Filter by this tag |
| `like-this` | PublicTxt Facets: Show pages like this one |
| `clear` | PublicTxt Facets: Clear |

Command ids are stable API, like the plugin id: released in 1.0.0, so don't rename them. Names are
only palette text and can change; hotkeys bind to ids. `filter-tag-under-cursor` keeps the id
it had as "Filter by tag under cursor", renamed before release to need no lint exception.

## Code layout

Layers import only downward: `main.ts` → `commands/` → `ui/` → `vault/` → `core/` + `settings.ts`.
`core/` and `settings.ts` are pure (`obsidian` as `import type` only); `eslint.config.mts` enforces it.

| Folder or file | What it holds |
|---|---|
| `src/main.ts` | Plugin lifecycle: settings, view, ribbon, `registerCommands`; `findView`/`openView` |
| `src/settings.ts` | Settings types, defaults, `normalizeSettings()`. Pure |
| `src/commands/index.ts` | `registerCommands()`: each command starts from a note and calls the view |
| `src/ui/view.ts` | The view: holds the `BrowseState`, saved state, layout, one delegated click handler that maps chips' `data-*` to `browse-state.ts` changes. Takes a `FacetsHost` (settings, index), not the plugin |
| `src/ui/note-links.ts` | Card titles open their notes (click, Ctrl/Cmd, middle-click), hover preview |
| `src/ui/bar.ts` | Sort menu, Compact, Clear: draws and reports, holds no state |
| `src/ui/filters.ts` | The filter column: the name filter, and a group per facet, with a find box over long facets; which are folded |
| `src/ui/resizer.ts` | The handle that sets the filter column's width: drag, arrow keys, double-click |
| `src/ui/results.ts` | Status line, cards in batches, Show more |
| `src/ui/cards.ts` | The page card |
| `src/ui/settings-tab.ts` | The settings tab; what rebuilds the index |
| `src/vault/indexer.ts` | Reads the vault into page records (the Obsidian side of `core/page/`) |
| `src/vault/vault-index.ts` | `VaultIndex`: the `PageIndex` kept in step with the vault (build, live updates, `onChange`). A child component of the plugin |
| `src/core/page/` | How a note becomes a page record: `derive.ts` (which files are pages, each field's rule, `derivePage()`), `dates.ts` (the created/updated ladder), `front-matter.ts` (reading YAML values), `plain-text.ts` (Markdown → plain text, summary), `source.ts` (follows, and a fork's or a mirror's source) |
| `src/core/page-index.ts` | Page records by path, their sources looked up in the follows, `sorted()` with cached date keys |
| `src/core/sort.ts` | The sort vocabulary (`SORTS`), `normaliseSort`/`parseSort`, `sortsFor()` (the sorts the menu offers) |
| `src/core/browse-state.ts` | `BrowseState` (and its JSON), facet table (`FACETS`), and every change to it: chip presses, all/any, clear, `startFrom`, `dropUnused` |
| `src/core/filter.ts` | Filtering and counting pages by a `BrowseState`; the status line |
| `src/core/column-width.ts` | The filter column's width: default, limits, reading a saved one |
| `src/core/cursor-tag.ts` | The tag under the editor cursor |
| `tests/` | `node:test`, one file per module; `helpers/fake-cache.ts` stands in for `MetadataCache` |
| `tests/view.test.ts` | Smoke test: the real view in happy-dom, Obsidian stubbed (`helpers/obsidian-stub.ts`), opened through `open()` as Obsidian does. Extend it when the view gains behaviour |
| `scripts/deploy.mjs` | Build output into the test vault |

## Code identifiers

| Archive | Here | Why |
|---|---|---|
| `PublicTxtSearchPlugin` | `PublicTxtFacetsPlugin` | plugin name |
| `PublicTxtSearchSettings` | `PublicTxtFacetsSettings` | plugin name |
| `PublicTxtSearchSettingTab` | `PublicTxtFacetsSettingTab` | plugin name |
| `SearchView` | `FacetsView` | facets are the point; "search" alone undersells filter-only browsing |
| `VIEW_TYPE = "publictxt-search"` | `VIEW_TYPE = "publictxt-facets"` | |
| `.publictxt-search` | `.publictxt-facets` | CSS scope |
| `SearchState` | `BrowseState` | the whole view's state; there's no search to start with |
| (per-facet `{ inc, exc, match }`) | `FilterState` | one chip facet's state |

Unchanged: `PageItem`, `PageIndex`, `derive*`, `card`, `excerpt`. They name
concepts, not the product.

## Vocabulary

Words that mean one thing in this repo. They follow the [PublicTxt-Pages](https://github.com/publictxt/publictxt-pages) site's vocabulary,
because that is the model the plugin reproduces.

| Term | Meaning |
|---|---|
| **page** | A Markdown note that the plugin indexes. Not every `.md` file is one: notes in excluded folders and repo housekeeping files (`README.md`, `LICENSE.md`, `CONTRIBUTING.md`), and `publish: off` notes aren't pages. |
| **page record** | The derived data for one page: `PageItem` (title, collections, categories, tags, rating, dates, summary, bookmarks). |
| **derive / derivation** | Working out a page record from the file, its front matter and Obsidian's metadata cache, following fixed rules. The rules live in `derive.ts`. |
| **collection** | What kind of page it is. Several per page: its top-level folder (an option; `page` at root), each `collections:` value, and `bookmarks` if it has a bookmark URL. Lower-case. Replaces the archive's **type**. |
| **top folder** | A page's top-level folder (`""` at root), the source of its folder collection. `topFolder()` in code; the site calls it the section. |
| **category** | A broad subject (`category:` / `categories:`). Limited to the settings list, or any value when the list is empty. |
| **tag** | Lowercased, no `#`. Front matter tags, inline `#hashtags`, or both (setting), as one set. |
| **rating** | Front matter `rating:` 1–5, or unrated. Filtered by any combination of exact ratings; sorted with unrated as 2.5. |
| **facet** | A dimension you filter by: collection, category, tag, rating, and the **Community** ones: source, copy, source rating. All are **chip facets**. |
| **follow** | A note in `follows/` naming a repo this author follows, and rating it. |
| **copy** | A **fork** (this author's version of a followed repo's page) or a **mirror** (that page as its author wrote it). |
| **source** | The repo a copy's text came from: its follow's name, else the remote or URL in its keys. The vault's own pages show as "this repo". |
| **source rating** | The follow's `rating`. Not the page's own. |
| **chip** | A clickable facet value with its count. Zero-count chips are dimmed, not hidden. |
| **chip state** | `include`, `exclude` or off (`""`). The site's words; "selected" means included. |
| **match** | How a facet combines its included values: `all` (AND) or `any` (OR). Excludes always remove pages. |
| **totals** | Counts across the whole index. They set chip *order*, so chips don't jump around. |
| **counts** | Counts within the current result set. They set the number shown on each chip. |
| **sort order** | How results are ordered: `created`, `updated`, `title`, `rating` or `source-rating`, each ascending or descending. Spelled as on the site (`"created"`, `"title desc"`); a field's natural direction is left out. Default `created` (Newest). |
| **browse state** | `BrowseState`: the name filter, each facet's includes, excludes and match mode, and the sort order: everything needed to reproduce a view. Saved with the workspace. |
| **card** | One result: title, collections, dates, summary, rating, tag chips, bookmark chips. |
| **compact** | A card shown as one line: title, date, stars. A view-wide toggle. |
| **summary** | The first 30 words of a page's body. |
| **batch** | The number of cards shown before **Show more** (default 20). |
| **name filter** | The text box at the top of the filter column: keeps pages whose title or file name contains each of its words, case-insensitive. Part of the browse state. Was the *title filter* in 1.0.0. |
| **find box** | The text box over a long facet's chips: finds chips, not pages. Not part of the browse state. |
| **query / excerpt** | Reserved for text search, which isn't built (`intent.md` → *Open questions*). |
| **the site** | PublicTxt-Pages' browse lists and `/search/` page, whose concepts this plugin shares. |
| **the archive** | `obsidian-search-facets-archived`, the first implementation. |
