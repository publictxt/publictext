---
title: Follow Schema
created: 2026-12-22
tags: [publictxt, docs, schemas, follows]
---
# Follow Schema

Describes which repos a reader follows, which of their documents to show and how to read them. Part of [PublicTxt Schemas](PublicTxt%20Schemas.md). Formerly Subscription Schema.

**Status:** the note format is in the [spec](../spec/publictxt-spec.md) (§3.2) and in use by [Obsidian Markdown Remotes](../../projects/obsidian-plugins/markdown-remotes/Obsidian%20Markdown%20Remotes%20Plugin.md). `schema`, tag filters and `highlight` are not built.

**Markers:** [D] decided · [P] proposed · [O] open.

## Fields

A follow is a note in `follows/`, one per repo ([ADR-0014](../adr/0014-follows-are-notes.md)). These are its front matter keys.

| Field | Required | Meaning | Where it stands |
|---|---|---|---|
| `url` | yes | Repo to follow | Spec §3.2 |
| `branch` | no | Default: the remote's default branch | Spec §3.2 |
| `include` | no | Folder prefixes ending in `/`. Narrows what is shown, not what is fetched | Spec §3.2 |
| `rating` | no | This author's rating of the repo, 1–5 | Spec §3.2 |
| `schema` | no | The [layout](Repo%20Layout%20Schema.md) to read this repo with: a preset name or a schema file | [D] in the follow note · [P] key name and values |
| Tag filter | no | Shows only documents with matching tags | [O] key and form |
| `highlight` | no | Soft filter: everything is kept, matches rank or alert first | [P] |

## Example

`follows/example-garden.md`:

```yaml
---
url: https://github.com/example/garden
include: [journal/, links/]
schema: schemas/garden.yaml
---
Why I follow it, and what to read there.
```

- [P] `schema` is one line of text. Obsidian's Properties panel doesn't edit nested YAML well, so the mapping itself stays in the schema file.
- [P] `include` holds the followed repo's own folder names, before the layout is applied.

## Filter rules

`include` stays as the spec has it. These rules are for the filters still to come.

- [D] **Tags:** AND within a row, OR across rows: `[dotnet, testing]` or `[erlang]`.
- [D] **Empty filter list:** same as no filter, so everything matches.
- [D] **No title filter.** Leave room to add front matter fields later.
- [P] **Tags compare by `match` form** (spec §7.3), so case doesn't matter.
- [P] **Authors are a filter, not a target.** Following a person means any trusted repo, filtered to that author. It never bypasses repo trust.
- [P] **No keyword search in v1.**

## State is separate

- [D] Last-seen commit is state. Keep it locally per reader, never in the follow note.

## Fixtures needed

- Several tag rows, including a document that matches only part of a row
- An empty filter list
- `include: [notes/]` against a file directly in `notes/`, a deeper file, and a different top-level folder
- A follow with a `schema` that names a preset, a file, and a file that doesn't exist

## Open questions

1. **How are tag rows written in a note?** Rows are a list of lists, which Obsidian Properties can't edit. One string per row (`"dotnet testing"`) would work.
2. **Do tags and `include` combine with AND or OR?** Suggest AND: "dotnet notes, but only under `notes/`".
3. **How is a tag or folder excluded?** The 1 December facet query used `-tag`; the rows above have no exclusion. Use one grammar for both.
4. **Should `include` accept globs?** The first notes decided on path globs with `*` and `**`; the spec and the plugin use folder prefixes. Suggest prefixes until a real follow needs more.
5. **How is an author-only follow written?** `url` is required, but following a person has no single repo.

Questions 1–4 are spec §13, item 1.
