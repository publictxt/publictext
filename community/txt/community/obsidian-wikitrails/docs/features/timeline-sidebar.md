---
mirror_remote: txt
mirror_repo: https://github.com/jaysen/txt
mirror_path: community/obsidian-wikitrails/docs/features/timeline-sidebar.md
mirror_branch: master
mirror_commit: 0717f7300d315465c9cf838d4b86692012ff070b
mirror_blob: fcec46f9f0544de4ad519ce7203f8d692f4b6afd
mirror_date: 2026-12-18T10:20:57+02:00
---
# Timeline sidebar

The sidebar from [sidebar-design-2.md](../sidebar-design-2.md). View in `src/ui/trail-sidebar.ts`, timeline in `src/ui/timeline.ts`, styles in `styles.css`.

## Layout

A fixed header, and a scrolling area below it with the timeline and the other trails through the note. Only the area below the header scrolls.

## Header

Top row:

| Control | What it does |
|---|---|
| Trail dropdown | Picks the active trail from the active trail, the open note (if it's a trail) and the trails through the open note |
| `3/7` | Current node and node count. On a context-note it shows the jump: `3→4/7`, `→1/7` in the intro, `7→/7` in the outro. `–/7` before the walk starts |
| Aa | **Display**: the timeline style (Rail or Cards), Focus on or off (on by default; steps grow the closer they are to the current one), then Small, Medium or Large for nodes, node-context and context-notes. Each size is the same in every group (13, 15 or 18px). Saved as plugin settings (`src/settings.ts`), so they outlast the sidebar tab |

Nav toolbar, below it:

| Control | What it does |
|---|---|
| ← Previous / Next → | Previous and next step, sharing the width the icons leave. Disabled at either end |
| Pencil | **Open trail note**: opens the trail in edit mode, reusing its tab if it's open. Cmd/Ctrl-click opens a new tab |
| House | **Go to the start**: walks to the first step (the intro, or the first node with **Show nodes only** on). Dimmed when already there |
| Chevrons out | **Expand all**: opens every section and shows every block in full |
| Chevrons in | **Collapse all**: folds every section to its heading and cuts blocks to one line |
| List | **Show nodes only**: hides context-notes, and the walk then steps node to node |

Below the toolbar:

| Control | What it does |
|---|---|
| Off trail · back to N | Shown when the open note isn't on the active trail |

## Timeline

The trail body in order, on a vertical rail.

- **Nodes** are numbered badges on the rail with a bold label. Clicking the badge or the label walks there. An unresolved node has a dashed badge and a faded label.
- **The current node** has a filled accent badge and an accent label.
- **Context-notes** are small dots on the rail with muted text, cut to one line. Clicking the text walks there. Clicking a dot opens the trail note in edit mode with that context-note selected, ready to edit. Typing replaces the selection.
- **The current step** is highlighted in place: an accent rail, a tint and full-contrast text, and it's shown in full.
- **`>`** on a block shows its nested bullets, or the rest of a long line. Context-notes get it when they have nested bullets or are longer than 60 characters.
- **Headings** are shown at their heading size, with the rail running through. The collapse chevron sits on the rail. A collapsed heading shows how many nodes it hides.
- **Links inside context** open like links in a note, and show a page preview on hover. Nodes show a preview too.
- **Scrolling** follows the walk: each move scrolls the current step into view, with room around it (`scroll-margin-block` on `.wt-row.is-current` in `styles.css`) so its neighbours show. It places the step again once the rows' Markdown has rendered, since that grows them. Re-renders after edits keep the scroll position.

## Other trails through this note

One line per other trail that has the open note as a node: `name ◀ previous · next ▶`. The name makes that trail active; the arrows walk it from the open note, node to node.

## Refreshing

The sidebar redraws when a note opens, when a trail note's metadata changes (debounced), and when a trail is renamed or deleted.

## Known limits

- Finding the trails through a note scans the vault's Markdown files on every note open. Fine for small vaults; cache it if it shows.
- A context-note's length check (60 characters) is a guess, not a measurement of the overflow.
- Selecting the context-note is the highlight; there is no temporary highlight that fades.
