---
title: Index Schema
created: 2026-12-22
tags: [publictxt, docs, schemas, index]
---
# Index Schema

Describes what the [PublicTxt Aggregator](../../projects/publictxt-web/PublicTxt%20Aggregator.md) writes to an [index repo](../../projects/publictxt-web/PublicTxt%20Index%20Repository.md), so anyone can consume an index or build their own. Part of [PublicTxt Schemas](PublicTxt%20Schemas.md).

**Status:** later. Depends on [Repo Layout Schema](Repo%20Layout%20Schema.md), which supplies each document's collections. Overlaps the [Discovery Index](../../projects/publictxt-web/discovery-index.md) draft, which has files and records in more detail; see open question 1.

**Markers:** [D] decided · [P] proposed · [O] open.

## The indexes

| Index | Holds | Kind |
|---|---|---|
| Page (master) | One entry per document | Derived |
| Tag, bookmark, trail | Pointers to page entries by ID | Derived |
| Repo | Every known source repo, last fetch, status | Mixed, see open question 2 |
| Author | Authors found in the page index | Derived, possibly later |

- [D] Page entries have a stable ID: a hash of repo + path.
- [D] Tag, bookmark and trail indexes point to those IDs.
- [D] An index carries a schema version and a staleness stamp.
- [D] Multiple index repos are allowed.
- [P] The staleness stamp is the source commit each repo was indexed at. A reader compares it with the repo's current commit.
- [P] Derived files are always rebuildable. The aggregator never overwrites hand-written files.

## Example: page index

```json
{
  "version": "0.1",
  "sources": [
    { "repo": "https://github.com/example/garden", "commit": "abc123" }
  ],
  "pages": [
    {
      "id": "sha256:…",
      "repo": "https://github.com/example/garden",
      "path": "notes/quick-link.md",
      "title": "Quick link",
      "collections": ["notes", "bookmarks"],
      "bookmarks": [{ "url": "https://example.com/a", "resource_id": "sha256:…" }],
      "tags": ["reading"],
      "author": { "platform": "github", "account_id": "12345", "username": "example", "verified": false }
    }
  ]
}
```

- `id` identifies the document. `resource_id` identifies the web page it bookmarks, and is shared across repos.
- The document stays in `notes` and joins `bookmarks` (spec §4.2).

## Trust

- [D] Repo status is `trusted`, `untrusted` or `blocked`. Only trusted repos are indexed.
- [D] Trust, rating and reputation are separate. Trust comes first.
  - **Trust:** include or exclude a repo.
  - **Rating:** a score on one item. On a follow, it rates the repo ([ADR-0016](../adr/0016-source-rating-on-the-follow.md)).
  - **Reputation:** derived from the other two over time. Needs real multi-author data.
- [P] Untrusted repos are still remembered, so they aren't evaluated again.

## Authorship

- [D] Resolve the author from front matter, then the manifest, then the Git commit author.
- [D] Identity is platform + username, with a verified flag from signed commits.
- [P] Key on the platform's numeric account ID, because usernames can change.
- [P] Keep claimed and verified author as separate fields.
- [D] Never store author emails.

## Fixtures needed

- A document that is both a wiki page and a bookmark
- Two repos bookmarking the same resource
- An untrusted repo, which must produce no page entries
- A rebuild from the same commits, which must give identical output

## Open questions

1. **How does this merge with the Discovery Index draft?** That draft has repo and resource records and leaves a per-document list open (§4). The page index here is that list. Suggest merging into one format there.
2. **Where does trust status live?** Last fetch is written by the aggregator; trust is a person's decision. In one file, a rebuild could overwrite the decision. The Discovery Index draft already has a separate, hand-written `trust.yaml`; suggest using it.
3. **Does an index repo break ADR-0003?** The spec bans committed derived data in any repository. An exception for index repos is [proposed](../../projects/publictxt-web/PublicTxt%20Index%20Repository.md) but not yet recorded in the ADR.
4. **What happens to an ID when a file moves?** Repo + path gives it a new ID, which breaks saved pointers. Acceptable if indexes are always rebuilt, but not if people link to IDs.
5. **Should entries carry a fetched-at time?** The 16 December design had one per entry. That changes every entry on every fetch and makes Git diffs noisy. Suggest keeping it per repo, as the Discovery Index draft does.
6. **One large file or many?** A single page index gets a large diff for any change. Splitting by source repo is the obvious alternative.
