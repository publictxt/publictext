---
mirror_remote: txt
mirror_repo: https://github.com/jaysen/txt
mirror_source: obsidian://open?vault=txt&file=community%2Fobsidian-wikitrails%2Fdocs%2Ffeatures%2FREADME.md
mirror_path: community/obsidian-wikitrails/docs/features/README.md
mirror_branch: master
mirror_commit: 9f48d9e6910e980b52ea90167cea50c5fdc78ef0
mirror_blob: de0204bce7cd4df83f58f79e72bc7c6b1db209e8
mirror_date: 2026-12-22T16:53:44+02:00
---
# Wiki trails: features

Dec 8, 2026 · What's built, and how it behaves. Decisions are in [design.md](../design.md), the sidebar's design in [sidebar-design-2.md](../sidebar-design-2.md), and what's next in [plan.md](../plan.md). Update a note when its feature changes.

| Feature | What it does | Code |
|---|---|---|
| [Trail model](trail-model.md) | Reads a trail note into nodes, context-notes and headings, in body order | `src/core/` |
| [Walking a trail](walking.md) | Steps through nodes and context-notes, tracks where you are, and when you're off it | `src/core/walk.ts`, `src/ui/trail-sidebar.ts`, `src/vault/trail-index.ts` |
| [Timeline sidebar](timeline-sidebar.md) | The sidebar: toolbar, walk buttons, timeline, sections, other trails through the note | `src/ui/`, `src/vault/` |
| [Development](development.md) | Tests, fixtures and the test vault | `src/core/testing/`, `wikitrails-test-vault/` |

## Commands

Registered in `src/commands/index.ts`; `main.ts` only registers the view and calls it.

| Command | ID | Notes |
|---|---|---|
| **Open trail sidebar** | `open-trail-sidebar` | Also on the ribbon (route icon) |
| **Open trail** | `open-trail` | Fuzzy search over every trail; the one chosen becomes the active trail |
| **Create new trail** | `new-trail` | A trail note with front matter and a fresh ID, made active and opened for editing |
| **Go to next step** | `next-step` | Next node or context-note. Available while the sidebar is open and there's a step to go to; bind a hotkey |
| **Go to previous step** | `previous-step` | Same |
