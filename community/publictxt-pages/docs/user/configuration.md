---
mirror_remote: publictxt-pages
mirror_repo: https://github.com/publictxt/publictxt-pages
mirror_path: docs/user/configuration.md
mirror_branch: main
mirror_commit: f4e385c68dcaf94d833aeb0117632dd9a192ce9d
mirror_blob: 761296ac2f2b93f53e33fda880834f64a76659d9
mirror_date: 2026-12-04T16:37:02+02:00
---
# Configuration

Everything is optional — the defaults give a working site. Change what you need.

- [Where settings live](#where-settings-live)
- [Site identity](#site-identity)
- [Sidebar and home](#sidebar-and-home)
- [Browse lists](#browse-lists)
- [Timeline and folder tree](#timeline-and-folder-tree)
- [Categories](#categories)
- [Filter chips](#filter-chips)
- [Posted on links](#posted-on-links)
- [Leave folders out](#leave-folders-out)
- [A full example](#a-full-example)

## Where settings live

Three layers; later wins:

| Layer | Where | Use for |
|---|---|---|
| 1. Defaults | `hugo.toml` in publictxt-pages | Read it for every option and its default — don't edit it |
| 2. Your settings | `settings/site.toml` in your **content repo** | Most settings: lists, tables, anything you'd keep with your notes |
| 3. Workflow env vars | `HUGO_*` in `.github/workflows/publish.yml` | Per-deployment values: `HUGO_BASEURL`, `HUGO_TITLE`, edit URL |

Rules for `settings/site.toml`:

- **Tables merge key by key** — set one key under `[params]`, keep the other defaults.
- **Lists replace whole** — a `sectionOrder` or `[[params.chipFacets]]` you write is the
  entire list, not an addition.
- Keep to `title`, `baseURL` and `[params]`. Overriding mounts or `contentDir` breaks
  the build.
- Env vars map by name: `params.description` → `HUGO_PARAMS_DESCRIPTION`. Use env vars
  for plain values only; lists and tables go in `site.toml`.

`settings/` is published like any folder, except `site.toml`. Starter:
[`example/txt/settings/site.toml`](../../example/txt/settings/site.toml).

## Site identity

```toml
title = "My notes"

[params]
  description = "Plain-text notes, published."   # meta description, home
  shortTitle = "Notes"                            # header title on phones
  favicon = "media/icon.png"                      # a PNG in your content repo
  mastodon = "https://mastodon.social/@you"       # hidden rel="me", for profile verification
  # editURL: set by the workflow (HUGO_PARAMS_EDITURL); "" hides the edit link

  [params.footer]
    text = "© Me. Built with [publictxt-pages](https://github.com/publictxt/publictxt-pages)"
    edit = "Suggest an edit"    # label for the edit link; "" hides it
    license = "Content:"        # label before the licence link; "" drops the label

  [params.license]
    name = "CC BY-SA 4.0"
    url = "https://creativecommons.org/licenses/by-sa/4.0/"
```

`footer.text` is inline Markdown. `""` hides a footer line.

`[params.license]` is your content's licence, not the site generator's. It adds a footer
link and a `<link rel="license">` in every page's head, which search engines and Creative
Commons tools read. `name` is the link text; without `url` it is plain text. Leave the
table out and no licence is shown. A mirrored page shows its source's licence instead
([Follows and forks](writing.md#follows-and-forks)). Pick yours at
[creativecommons.org/choose](https://creativecommons.org/choose/), and keep a `LICENSE`
file in the repo that says the same.

## Sidebar and home

```toml
[params]
  sectionOrder = ["blog", "wiki", "notes"]   # top-level folders; unlisted ones follow A→Z
  tagCloudLimit = 30                         # tags in the sidebar cloud
```

Sections are fixed-order on purpose: ordering by date would reshuffle your navigation
on every edit.

## Browse lists

Site-wide defaults for home, every section and every tag list:

```toml
[params]
  listOrder = "created"   # created | updated | title | rating, optionally + " asc"/" desc"
  pagerSize = 20          # cards per page; search results per *Show more*
```

`created` and `updated` default newest first, `title` A→Z, `rating` top first.

`stickyTag` (default `"sticky"`) — the tag that makes a page
[sticky](writing.md#sticky-pages); `""` turns it off.

**Per section**: in a folder's `_index.md` front matter. Applies to that folder and
every folder below it, unless one sets its own.

```yaml
---
order: title
pagerSize: 50
filter: tag-not=journal
---
```

`hiddenCollections` (site-wide, default `["community"]`: the pages in `communityFolder`, below) keeps whole collections out of
every list and of search until a reader asks: each starts excluded in the Collection
filter, on top of any `filter`. The collection's own section still lists it. `[]` hides
none; it needs the collection filter's `exclude` state ([Filter chips](#filter-chips)).

`communityFolder` (default `"community"`) is the folder obsidian-publictxt-remotes
mirrors pages into — set it to the plugin's **Community folder**, by hand. Every page
under it, at any depth, is in the `community` collection, wherever the folder sits
(`"people/community"` works). `""`, the repo root as in the plugin: each follow's mirror
folder (its `folder:`, else its name) instead. A link into a mirror folder that reaches
no page — one not mirrored — goes to the original ([Follows and forks](writing.md#follows-and-forks)).

`filter` starts the list filtered — chip filters spelled as in the list's URL
(`tag=a&tag-not=b&collection=blog`). Set it to `""` to stop a parent folder's from
applying. *Reset* returns to it; a link carrying any chip filter replaces it.

Readers can still change the sort, the page size and the filters; these are where they start. A
reader's page size is remembered in their browser and then applies to every list.

`pagerSize` is one setting for home, section and tag lists, and search. In the root
`_index.md`, `order` / `pagerSize` / `filter` set every section's, not home's: home reads
only the site settings. (It
is not Hugo's own `[pagination] pagerSize` — lists page in the browser, so that one does
nothing here.)

## Timeline and folder tree

The right column of a page shows its place in the site — a dated **timeline** for
logs, or a **folder tree** for reference material. See [The published site](site.md#on-a-page).

```toml
[params]
  # Collections sharing one timeline, with a chip per collection to narrow it.
  # Other pages get their own section's timeline. [] = every page its section's.
  timelineCollections = ["blog", "posts"]

  # Tags given a chip on that shared timeline (include/exclude) — e.g. journal
  # entries among blog posts. [] = none.
  timelineTags = ["journal"]

  # Sections whose pages show a folder tree instead of the timeline.
  treeSections = ["wiki", "community"]
```

`treeSections` names top-level folders. The default's `community` is the
[community folder](#browse-lists): mirrors, browsed by the repo they came from. With
`communityFolder` nested or `""`, list the top-level folder(s) holding mirrors instead.

## Categories

A small, fixed vocabulary — unlike tags, which are free-form.

```toml
[params.categories]
  enabled = true
  list = ["Project", "Personal", "Tech"]
```

Pages pick with `category: Tech` or `categories: [Tech, Personal]` (case doesn't
matter). A value not on the list is ignored, with a build warning. `enabled = false`
removes categories from the whole site.

## Filter chips

The chips in browse lists and search. Writing any `[[params.chipFacets]]` replaces the
whole default — list every facet you want, in display order.

```toml
[[params.chipFacets]]
  key = "collection"            # collection | category | tag
  label = "Collection"
  states = ["include", "exclude"]
  match = ["any"]

[[params.chipFacets]]
  key = "tag"
  label = "Tags"
  # defaults: states = ["include", "exclude"], match = ["all", "any"]
```

The **Source** and **Copy** filters (the [Community](site.md#community) block) aren't in
this list: Source shows whenever a list has pages from more than one source, Copy where
some of its pages are forks or mirrors. `ownSource` names your own
pages there:

```toml
[params]
  ownSource = "this repo"   # also the URL value: ?source=this+repo
```

| Field | Meaning |
|---|---|
| `key` | Which facet. Leave a key out to drop its chips |
| `states` | `["include"]` or `["exclude"]`: a click toggles it. Both: click includes, ✕ excludes |
| `match` | How several included chips combine: `"all"` (every one) or `"any"`. One value fixes it; two show a toggle, the first the default |

Changing a facet's default `match` changes what existing shared links mean (links omit
the default).

## Posted on links

Front matter keys holding a URL where a page was also posted, shown as "Posted on"
links. Key → label:

```toml
[params.sources]
  mastodon = "Mastodon"
  substack = "Substack"
  bluesky = "Bluesky"
```

Writing this table merges with the defaults (`facebook`, `twitter`, `substack`,
`mastodon`, `github`). Usage: [Writing → Posted elsewhere](writing.md#posted-elsewhere).

## Leave folders out

Whole folders — notes and attachments — kept off the site. Paths from the repo root,
case-insensitive:

```toml
[params]
  excludeFolders = ["settings/Templates", "private-drafts"]
```

Typical use: Obsidian's Templates folder, whose `{{date}}` placeholders would otherwise
publish. Excluded is **hidden, not private** — it's still in your public repo. Links
into an excluded folder break.

## Leave files out

By default `CNAME` and `.gitignore` are kept off the site. `skipFiles` sets the list of
file names to leave out — in any folder, case-insensitive. It **replaces** the default,
so repeat those two:

```toml
[params]
  skipFiles = ["CNAME", ".gitignore", "README.md", "NOTES.txt"]
```

`README.md`, `LICENSE`, `LICENSE.md` and `CONTRIBUTING.md` **are** published as ordinary pages. A
repo's `README.md` usually describes the repo, not the site — list it here to keep it off.
Hidden, not private, like `excludeFolders`.

## Titles from headings

A note without `title:` takes a `# Heading` on its first line as its title, removed from
the body ([Writing → Titles](writing.md#titles)). To title every such note by its file
name instead, and keep the heading in the body:

```toml
[params]
  titleFromHeading = false
```

`title:` in front matter still wins. Read at sync, like `excludeFolders`.

## A full example

```toml
# settings/site.toml
title = "Jo's notes"

[params]
  description = "Notes, links and a dev log."
  shortTitle = "Jo"
  favicon = "media/icon.png"
  sectionOrder = ["blog", "wiki", "bookmarks", "notes"]
  timelineCollections = ["blog"]
  timelineTags = []
  treeSections = ["wiki", "community"]
  excludeFolders = ["settings/Templates"]
  skipFiles = ["CNAME", ".gitignore", "README.md"]
  pagerSize = 30

  [params.footer]
    text = "Jo"

  [params.license]
    name = "CC BY 4.0"
    url = "https://creativecommons.org/licenses/by/4.0/"

  [params.categories]
    enabled = true
    list = ["Tech", "Books", "Personal"]

[[params.chipFacets]]
  key = "category"
  label = "Category"
  states = ["include"]
  match = ["any"]
[[params.chipFacets]]
  key = "tag"
  label = "Tags"
```

Check it locally with `python scripts/build.py --source ../my-notes --serve`
([Setup](setup.md#optional-preview-locally)) before pushing — a TOML typo fails the build.
