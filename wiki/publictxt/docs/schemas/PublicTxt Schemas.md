---
title: PublicTxt Schemas
created: 2026-12-22
tags:
  - publictxt
  - docs
  - schemas
  - sticky
---
# PublicTxt Schemas

Three schemas let tools follow, read and index Git repos that are organised differently, without changing those repos.

**Status:** design only, nothing built. Format rules stay in the [spec](../spec/publictxt-spec.md); these pages hold the schema design until it moves there.

**Markers:** [D] decided · [P] proposed, needs sign-off · [O] open. Examples are illustrations, not settled formats.

## The schemas

| Schema | Describes | Written by | State |
|---|---|---|---|
| [Follow](Follow%20Schema.md) | What I follow | A person | In use: spec §3.2. Tag filters open |
| [Repo Layout](Repo%20Layout%20Schema.md) | How a repo is organised | Repo owner or reader | Needed for the plugin release |
| [Index](Index%20Schema.md) | What the aggregator found | The aggregator | Later |

## How they fit together

1. A **follow** note says which repo to fetch, which documents to show and, if needed, which layout to read it with.
2. The **layout** turns that repo's files into the spec's Document model (§10).
3. The follow's filters run on those documents.
4. The **index** records the result.

- [D] Layout feeds index: an entry's collections come from applying the layout.
- [D] A foreign repo's layout is named in its follow note.
- [P] Tag filters run after the layout, because a repo may call its tags something else. Path filters can run before it, on raw paths.

## Shared rules

- [D] One set of schemas and test fixtures, used by the TypeScript plugins and .NET.
- [D] The schema says what is valid. The fixtures say what it means.
- [D] Where globs are used, they support `*` and `**` only.
- [P] Config and state stay apart. Anything that changes on every fetch is state, and stays out of shared config.
- [P] Every schema carries its own version.
- [P] JSON Schema is the validation language. The files themselves are YAML, or JSON where a tool writes them.

## Order of work

- [D] Schema reading ships with the polished Obsidian plugin releases ([Roadmap](../../Roadmap.md#next)), scoped to the test gardens.
- [P] Layout first: follows already work, and the index depends on it. This replaces the 16 December order (subscription, layout, index).

## Open questions across schemas

1. **What is the canonical form of a repo URL beyond v0?** Follows and index IDs use it as a key (spec §3.1; §13, item 2).
2. **Do nested tags match their parent?** Whether `a` matches `a/b` affects both filters and indexes. PublicTxt-Pages already tags a page with a nested tag's parents (spec §13, item 15).

## Changes from the first notes

The first notes predated some spec changes. Brought into line on 2026-12-22:

| Was | Now | Source |
|---|---|---|
| Subscription, a `follows:` list in YAML | Follow, one note per repo in `follows/` | [ADR-0014](../adr/0014-follows-are-notes.md) |
| Content types | Collections | [ADR-0013](../adr/0013-spec-follows-pages-layout.md) |
| `metaweb/` | `bookmarks/sites/` | [ADR-0013](../adr/0013-spec-follows-pages-layout.md) |
| `date` | `created`, `updated` | Spec §5.1 |
