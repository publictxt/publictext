---
created: 2026-12-23
tags:
  - publictxt
  - obsidian
  - plugin
  - dev/planned
  - sticky
---
Should [Obsidian PublicTxt Facets](publictxt-facets/Obsidian%20PublicTxt%20Facets%20Plugin.md) be able to browse pages in followed repos that haven't been mirrored or forked into the vault?

**Status:** proposed, not built.

## Proposal

Yes, when [Obsidian Markdown Remotes](markdown-remotes/Obsidian%20Markdown%20Remotes%20Plugin.md) is also installed. The two stay separate plugins, joined by a small API.

- **Remotes** fetches and indexes, and exposes a versioned API: list the indexed pages, tell listeners when they change, and preview, mirror or fork a page.
- **Facets** looks for that API. If it's there, it offers **Include remote pages**, off by default. Remote cards show their source, and selecting one opens Remotes' preview.
- Without Remotes, Facets works as it does now.

## Options considered

| Option | For | Against |
|---|---|---|
| **Facets uses Remotes when installed** (proposed) | Each plugin keeps its scope; nothing changes for people who use only one | An API to keep stable between two plugins |
| Combine them into one plugin | One install, one view | Facets works on mobile, stays offline and never writes to the vault; Remotes is desktop only, needs git and does both. Facets' users would have to migrate |
| A third, combined plugin | Leaves both as they are | Duplicates Facets' UI and Remotes' data, or needs the same API anyway; three releases to manage |

The [Complete Plugin](Obsidian%20PublicTxt%20Complete%20Plugin.md) idea stays open. It could later bundle the two.

**Why an API and not the index files?** Remotes saves a tag index for each clone, which Facets could read directly. But those files are a cache and can be partial, and they can't offer actions such as preview or mirror.

## What needs work

1. **A richer index.** Remotes indexes only tags. Facets also needs title, dates, rating, collections and categories. Remotes could store each page's front matter, inline tags and a fallback title, leaving Facets to apply its own rules and settings.
2. **Downloads.** Clones don't hold page contents up front, so indexing a source downloads its pages. That should be an explicit action in Remotes. Facets should show how much is covered ("3 of 5 sources indexed"), so counts don't mislead.
3. **Duplicates.** A mirrored page should appear once, as the local copy. For a fork, show the fork and hide the original by default.
4. **Text search is separate.** Facets filters by facets and title only, so this adds facets and titles across remotes, not full-text search.

## Suggested order

1. Add source and copy (mirror or fork) filters to Facets, already on the [Roadmap](../../Roadmap.md). They are useful alone, and remote pages need the source filter.
2. Extend the Remotes index and add the API.
3. Add **Include remote pages** to Facets.

Step 1 also shows whether browsing mirrored pages is enough, before committing to an API.

## Open questions

- Is browsing mirrored pages enough in practice?
- Which API calls are needed for a first version?
- Should indexing every source be one action, or chosen per source?

## Related

- [ADR-0005](../../docs/adr/0005-follow-repos-filter-at-query-time.md): follow whole repos and filter at query time
- [ADR-0011](../../docs/adr/0011-obsidian-plugin-follows-with-git-cli.md): why pulling is a separate plugin from Facets
