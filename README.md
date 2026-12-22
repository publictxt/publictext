# PublicTxt

**A federated knowledge commons built on plain text and Git.**

Everyone keeps their own wiki, as Markdown files in their own Git repository. You can publish it as a website, follow other people's, and copy or fork the pages you want, with a record of where they came from. There's no central platform, and free Git hosting is enough to run it.

At its core is a **format specification**: plaintext conventions that any tool can read and write. Tools built on it sync your repository, follow and aggregate other people's repositories, and publish everything to the web as a static site.

## How it works

- **Plain text.** Markdown with YAML front matter and inline `#tags`, compatible with Obsidian Properties.
- **Zero-cost storage and hosting** - free Git hosting for storage, distribution and static sites.
- **Static website generation** - [PublicTxt Pages](wiki/publictxt/projects/publictxt-pages/PublicTxt%20Pages.md): push and you're live, with full-text search and facets. See [Publishing](wiki/publictxt/projects/publictxt-pages/Publishing.md).
- **Selective aggregation** - pull chosen content from other repositories into a local aggregate. 
	- **Follow, then filter.** You follow whole repositories and filter when reading.
	- **Mirror** the pages you want at hand into `community/`
	- **Fork with provenance.** A page copied from another repo records where it came from in its own front matter, so you can see when the source changes.
- **Obsidian compatible** - a PublicTxt repository is an Obsidian vault. [Obsidian PublicTxt Facets](wiki/publictxt/projects/obsidian-plugins/publictxt-facets/Obsidian%20PublicTxt%20Facets%20Plugin.md) brings the site's browsing into the editor, and [Obsidian Markdown Remotes Plugin](wiki/publictxt/projects/obsidian-plugins/markdown-remotes/Obsidian%20Markdown%20Remotes%20Plugin.md)  handles aggregation from other wikis

## Where things stand

Works today:

- Publishing a Markdown wiki as a searchable site
- Following, mirroring and forking other repos. For now this is through Obsidian on desktop, in an early-release plugin

Next:

- Polished releases of the two Obsidian plugins, working well together.
- A custom schema configured per repo, to follow wikis that organise folders and bookmarks differently.

Later:

- PublicTxt Web: follow and browse wikis in your browser, without Obsidian
- Discovery: find wikis beyond the ones you follow, through [aggregators](wiki/publictxt/projects/publictxt-web/PublicTxt%20Aggregator.md) (discovery nodes) that anyone can run. Each follows many repos and publishes an index of them as a Git repo. Early prototype in progress

The [Roadmap](wiki/publictxt/Roadmap.md) has the detail.

## Status

| Part                                                                                                                                   | State                                                                                      |
| -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| [Format specification](wiki/publictxt/docs/spec/publictxt-spec.md) v0.1 and [conformance fixtures](wiki/publictxt/docs/spec/fixtures/) | Draft                                                                                      |
| [Architecture decisions](wiki/publictxt/docs/adr/)                                                                                     | Recorded; several still proposed                                                           |
| [PublicTxt-Pages](#publictxt-pages): static site                                                                                       | Working: live at [publictxt.github.io/publictext](https://publictxt.github.io/publictext/) |
| [Obsidian-PublicTxt-Facets](#Obsidian-PublicTxt-Facets): browse a vault by facets                                                      | v1.0 released                                                                              |
| [Obsidian Markdown Remotes](#obsidian-markdown-remotes): follow repos, fork pages                                                    | v0.5 released                                                                              |
| [WikiTool](#wikitool)                                                                                                                  | In progress                                                                                |
| [PublicTxt.net](#publictxtnet): .NET implementation                                                                                    | In progress                                                                                |
| [CuratedCommons](#curatedcommons)                                                                                                      | Specification stage                                                                        |
| `ptx` CLI: validate, publish, follow, aggregate                                                                                        | Planned                                                                                    |
| [PublicTxt Web](wiki/publictxt/projects/publictxt-web/PublicTxt%20Web.md), including desktop apps                                      | Deferred ([ADR-0008](wiki/publictxt/docs/adr/0008-obsidian-is-the-editor.md))              |

## Components

### PublicTxt-Pages

[PublicTxt Pages](wiki/publictxt/projects/publictxt-pages/PublicTxt%20Pages.md): zero-backend static site for a PublicTxt repository, or any Obsidian or Markdown wiki.

- Builds with Hugo; deploys to GitHub Pages or any static host.
- Works on plain Obsidian vaults that use relative Markdown links, with no conversion step.
- Full-text search and facets (tags, tag combinations, type) via [Pagefind](https://pagefind.app/).
- Single repo in v1.

see [publictxt/publictxt-pages GitHub repo](https://github.com/publictxt/publictxt-pages)

### Obsidian-PublicTxt-Facets

[Obsidian PublicTxt Facets](wiki/publictxt/projects/obsidian-plugins/publictxt-facets/Obsidian%20PublicTxt%20Facets%20Plugin.md): the same faceted browsing inside Obsidian. Offline by design.

- Filter notes by combinations of tags; the tag list narrows to tags that co-occur with the selection.

see [publictxt/obsidian-publictxt-facets GitHub repo](https://github.com/publictxt/obsidian-publictxt-facets)

### Obsidian-Markdown-Remotes

[Obsidian Markdown Remotes](wiki/publictxt/projects/obsidian-plugins/markdown-remotes/Obsidian%20Markdown%20Remotes%20Plugin.md): the pulling half of v1. Built for PublicTxt, and works with any git repo of Markdown.

- Follow whole repos, one note per repo in `follows/`; narrow what's shown by folder (`include`).
- See what changed since you last looked, by git blob SHA.
- Mirror the pages you want at hand into `community/`, as their authors wrote them, with `mirror_*` provenance.
- Fork a page into your own notes, with `fork_*` provenance in its front matter.
- Named remotes: each follow note is named for its remote, and forks record the name (`fork_remote`).
- Local sources: a git repo on your computer, such as another vault, can be followed too, with no path in its note. Snapshot commits what changed in it; a plain folder can be made a repo.
- Local copies: a repo followed by URL that is also cloned on your computer stays one source, fetched from the folder.
- Desktop only, over the git CLI: any host, your own SSH keys.
- Decisions: [ADR-0011](wiki/publictxt/docs/adr/0011-obsidian-plugin-follows-with-git-cli.md), [ADR-0012](wiki/publictxt/docs/adr/0012-fork-provenance-in-front-matter.md), [ADR-0014](wiki/publictxt/docs/adr/0014-follows-are-notes.md), [ADR-0015](wiki/publictxt/docs/adr/0015-obsidian-remotes-local-sources-desktop-only.md).

see [publictxt/obsidian-markdown-remotes GitHub repo](https://github.com/publictxt/obsidian-markdown-remotes)


### PublicTxt.net

[PublicTxt.net](wiki/publictxt/projects/PublicTxt.net.md): .NET implementation. Core libraries, feature services, Git and database infrastructure.

see [publictxt/publictxt.net GitHub repo](https://github.com/publictxt/publictxt.net)

### CuratedCommons

[CuratedCommons](wiki/publictxt/projects/CuratedCommons.md): social bookmarking and curation on PublicTxt repos. Commentary lives in plain-text repos that are public, forkable and followable.

see [publictxt/curated-commons GitHub repo](https://github.com/publictxt/curated-commons)

## Repository layout

The spec follows the PublicTxt-Pages layout ([ADR-0013](wiki/publictxt/docs/adr/0013-spec-follows-pages-layout.md)); details in [Repository structure](wiki/publictxt/Repository-Structure.md) and spec §4.

```txt
publictxt.yaml          manifest: spec version, author, ignore
_index.md               home page; any folder's _index.md is its own page
wiki/  posts/  notes/   one collection per top-level folder
blog/                   2023/12/17/post.md, 2024/09/20240922-title.md or 20260509-title.md
bookmarks/sites/<domain>/…   one file per web resource, with a bookmark: URL
media/                  shared attachments
follows/                one note per repo you follow (ADR-0014)
```

Any folder layout works: an existing vault's top-level folders become its collections, with no remapping.

A minimal manifest (spec §3):

```yaml
publictxt: "0.1"
author:
  name: Your Name
```

A follow, `follows/example-notes.md` (spec §3.2):

```yaml
---
url: https://github.com/example/notes
include: [blog/]
rating: 4        # how far I trust this repo, 1–5: the source rating of its pages
---
Why I follow it, and what to read there.
```

Front matter on a wiki page that is also a bookmark:

```yaml
---
title: Pro Git
created: 2026-10-13T00:36:00+02:00
tags: [git, books]
bookmark: https://git-scm.com/book/en/v2
---
```

## Use cases

- **Personal knowledge management:** your own Markdown knowledge base with version control and free hosting.
- **Distributed blogging:** posts that others can follow and aggregate.
- **Research and learning:** pull selected pages from peers' repos into a local view for study and synthesis.
- **Social bookmarking (CuratedCommons):** share and annotate web resources; aggregate other people's bookmarks and tags.
- **Community wikis (lightweight):** small groups using Git's own collaboration: pull requests, branches, forks.

## Later

Deferred until the v1 aggregation-and-publish story works and is used. Each has a trigger in [IDEAS.md](wiki/publictxt/docs/IDEAS.md); the [Roadmap](wiki/publictxt/Roadmap.md) has the order.

- **Visibility:** public, semi-public and private content. Private content needs private repos; how they fit into following is undecided.
- **Community:** profiles, groups, discussion and moderation. (`community/` now holds mirrors of followed repos' pages; where these live is open.)
- **PublicTxt Web:** follow and browse wikis in your browser, without Obsidian. Web and desktop apps that hide Git, with a local cache for fast search.
- **CuratedCommons browser extension:** shows Git-stored notes on web pages; W3C Web Annotation export.
- **ActivityPub federation:** Git commits as public records.
- **Richer data:** RDF semantic edges, weighted links, a [TerminusDB](https://terminusdb.com/) graph backend, consensus and reputation.

## This repository

A working PublicTxt repository, published as [publictxt.github.io/publictext/](https://publictxt.github.io/publictext/) (see [Publishing](wiki/publictxt/projects/publictxt-pages/Publishing.md)). It also holds the project's own docs:

- `wiki/publictxt/`: project documentation
- `wiki/publictxt/docs/spec/`: format specification and conformance fixtures
- `wiki/publictxt/docs/IDEAS.md`: parked ideas, each with a trigger for revisiting it
- `wiki/publictxt/docs/adr/`: architecture decision records
- `wiki/publictxt/docs/history/`: earlier versions of this README

Suggest changes through issues, pull requests or by forking.

## License

GPLv3: https://www.gnu.org/licenses/gpl-3.0.en.html. See [LICENSE](LICENSE).

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).


## Related Projects
- [Related projects and tools](wiki/publictxt/related/Related-Projects.md) Agora, Solid, FedWiki, and what PublicTxt builds on