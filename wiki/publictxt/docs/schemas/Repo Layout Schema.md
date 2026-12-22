---
title: Repo Layout Schema
created: 2026-12-22
tags: [publictxt, docs, schemas, layout]
aliases: [Custom schema]
---
# Repo Layout Schema

Describes how a repo organises its folders, dates, bookmarks and attribute names, so a Reader can process it unchanged. This is the "custom schema per repo" in the [Roadmap](../../Roadmap.md#next). Part of [PublicTxt Schemas](PublicTxt%20Schemas.md).

**Status:** design only. **Needed for** the polished Obsidian plugin releases.

**Markers:** [D] decided · [P] proposed · [O] open.

## Why

- External wiki gardens use different folders, attribute names and bookmark syntax.
- The [spec](../spec/publictxt-spec.md) accepts any folder layout (§4.1), and a top-level folder becomes a collection. But it can't say that one repo's `journal` is another's `blog`.
- It has no way to declare other attribute names or bookmark syntax. `bookmark` and `tags` are fixed key names.

[ADR-0013](../adr/0013-spec-follows-pages-layout.md) dropped the manifest's folder-to-type mapping, because a vault's folders are its collections. That still holds for reading one repo. A layout is for lining up several.

## Decided shape

- [D] A foreign repo's layout is named in its follow note ([Follow Schema](Follow%20Schema.md)).
- [D] Any page with a bookmark attribute is a bookmark, wherever it sits (ADR-0010).
- [D] The spec's own layout becomes the default file, read by the same code as any other layout.

## Translate at the edge

[P] The Reader converts every repo into the spec's Document model (§10). Plugins, Hugo and the aggregator never see the differences.

## Example: the default layout

```yaml
version: "0.1"
folders: {}                # each top-level folder is its own collection (§4.2)
fields:                    # ours: [their keys, first match wins]
  created: [created, date]
  updated: [updated, lastmod]
  tags: [tags]
  bookmark: [bookmark, bookmarks]
bookmarks: frontmatter
```

## Example: a foreign repo

`schemas/garden.yaml`, named by `schema:` in the follow note:

```yaml
version: "0.1"
extends: publictxt
folders:                   # their folder: our collection
  journal/: blog
  links/: bookmarks
fields:
  bookmark: [link, source]
  tags: [tags, categories]
bookmarks: dataview        # frontmatter | dataview | link-list
```

## Where a layout comes from

Highest priority first:

1. [D] **The follow note's `schema`.** Foreign repos won't contain our manifest.
2. [P] **The repo's own**, named in its `publictxt.yaml`.
3. [P] **The default.**

[P] A layout can start from a **preset** with `extends`: `publictxt`, `obsidian`, `jekyll` or `hugo`. Build only those a test garden needs.

## Mapping rules

- [P] **Folders:** a folder prefix ending in `/`, like `include` and `ignore`. The longest matching prefix wins.
- [P] **Fields:** renames plus fixed conversions (date format, string to list and back). No expressions or scripting.
- [P] **Renames apply to one repo.** A repo may map `url` to `bookmark`, but `url` stays unreserved globally because Hugo uses it (spec §5).
- [P] **Bookmark syntax:** a few named formats that the Reader implements, not user-defined regex.
- [P] **Dates:** the spec already finds `YYYY-MM-DD`, `YYYYMMDD` and `YYYY/MM/DD/` in any path (§5.1), so most repos need no pattern. For front matter, parse with the declared format, output ISO and never convert time zones.
- [P] **Missing required field:** a `missing-required` diagnostic, not a failure.

## Core or default profile

[P] Split the spec in two:

- **Core:** Document model, diagnostics, `resource_id`, link rules, front matter parsing, the mapping mechanism.
- **Default profile:** folder conventions, key names, writer preferences.

**Test:** if changing a rule makes two tools disagree about the same repo, it's core. If someone would just want it different, it's profile.

## Code shape

- [P] `Resolve(presets, manifest, follow) → RepoSchema`, once per repo.
- [P] `Classify(path, frontMatter, body, schema) → Document + Diagnostics`. Pure, so fixtures can test it. It needs the body for `dataview` and `link-list` bookmarks.
- [P] Layout is data passed in. No `if (path.StartsWith("blog/"))` anywhere.

## Fixtures needed

- The default file, with output unchanged from today's fixtures
- A foreign repo with a layout named in the follow note
- Paths that must not match, and dot-folders
- One real bookmark from each test garden, or a lookalike if its licence doesn't allow copying

## Open questions

1. **Does a mapped collection replace the folder's own, or join it?** The spec says a folder's collection always stays (§4.2), so `journal/` would be in both `journal` and `blog`. Suggest replacing it: otherwise the foreign name still shows up as a facet.
2. **Where do schema files live?** Suggest `schemas/` at the repo root, so they can be shared like follows.
3. **Are filename patterns needed?** The first notes decided each type has a pattern such as `{yyyy}-{mm}-{dd}-{slug}.md`. The spec's path dates now cover the common ones. Suggest leaving patterns out until a test garden needs one.
4. **Are required fields needed?** Also decided in the first notes, per type. They validate a repo rather than map it. If kept: does a date from the path satisfy a required `created`, and does `missing-required` replace `bookmark-missing-url`?
5. **Which bookmark formats do the test gardens use?** This may settle Dataview inline fields (spec §13, item 10) and bare URLs (item 7).

## Next steps

1. Name the test gardens. For each, note its folders, attribute names and one real bookmark.
2. Hand-write a layout for each before designing the engine. Drop anything no garden needs.
3. Turn those into fixtures with an `expected.json` each.
4. Write the spec's layout as the default file.
5. Build only enough mapping to pass, in the plugin first.
6. Record the result in an ADR that updates ADR-0013, then change the spec.
