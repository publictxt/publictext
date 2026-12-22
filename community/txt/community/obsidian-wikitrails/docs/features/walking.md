---
mirror_remote: txt
mirror_repo: https://github.com/jaysen/txt
mirror_source: obsidian://open?vault=txt&file=community%2Fobsidian-wikitrails%2Fdocs%2Ffeatures%2Fwalking.md
mirror_path: community/obsidian-wikitrails/docs/features/walking.md
mirror_branch: master
mirror_commit: 9f48d9e6910e980b52ea90167cea50c5fdc78ef0
mirror_blob: cd1c30fa033ba27993b0f1b0cbddd4139af43e86
mirror_date: 2026-12-22T16:53:44+02:00
---
# Walking a trail

How the sidebar knows where you are. The rules are pure and unit-tested: steps and positions in `src/core/walk.ts`, and where the walk is after a note opens or a trail changes in `src/core/walk-position.ts` (`resolveWalk`). The sidebar view (`src/ui/trail-sidebar.ts`) loads the trails, keeps the state and draws.

## Walk state

| Field | Meaning |
|---|---|
| `trailPath` | The active trail: the one the dropdown shows and the buttons follow |
| `step` | The current step, as a block index, or none before the walk starts |
| `outline` | Show nodes only; the walk then steps through nodes only |

The walk state is saved with Obsidian's layout, so it survives a restart. Expanded blocks and collapsed sections are not saved; they reset when the active trail changes.

Display settings (text sizes, style, Focus) aren't walk state. They're plugin settings, saved in the plugin's `data.json` (`src/settings.ts`), and the same for every trail.

## Steps

A step is a node or a context-note, in body order (`stepAfter`, `stepBefore`). Headings aren't steps. With **Show nodes only** on, only nodes are, so the buttons go node to node.

- **Onto a node:** its note opens.
- **Onto a context-note:** the open note stays, as long as it's one end of the context-note's jump: the node before or the node after (`neighbours`). Otherwise the node before opens, which brings the walk back on the trail. In the intro there's no node before, so the first node opens; the same goes when the node before is a broken link (`nodeForContext`).
- **The current step** is highlighted in the timeline and shown in full. With Focus on, it's the largest step. If it's hidden in a collapsed section, the steps on either side of it are the largest.

## Position is a step, not a note

A note can appear on a trail more than once, so the position is a block index. When a file opens (a note, or a PDF, image or other file a node links to), the walk stays put if the note is either end of the current step (on a node, that's the node itself). Otherwise it tries the node after, then the node before, then the note's first appearance (`positionForNote`).

After an edit, or toggling **Show nodes only**, a stored step that no longer points at a step moves to the nearest step before it, or the first after (`clampStep`). Editing above the current step can shift it by a block.

## Choosing the active trail

- **With an active trail, it stays active.** Opening a note that isn't on it shows **Off trail · back to N**; the link returns to the step you left. In the intro there's no node to have left, so it never shows there.
- **Opening the trail note itself** keeps the position, so you can edit the trail and step back onto it.
- **With no active trail**, the open note decides: if it's a trail note, that trail with no current node; otherwise the first trail through it, alphabetically.
- **Switching trails** happens only through the dropdown, the other-trails list or a node click on another trail.
- **A renamed or moved trail** is followed, including when a folder it's in is renamed; **a deleted trail** clears the walk.
- **A note that stops being a trail** leaves the dropdown and the other-trails list straight away.

Which notes are trails comes from the trail index (`src/vault/trail-index.ts`), the one place that watches the vault for trails. It keeps paths only; trails are read when needed, so a node's link resolving or breaking never leaves a stale copy.

"Trails through this note" means trail notes with a resolved link to the note that is also one of their nodes. A link elsewhere in a trail, a reference, doesn't count.

## Moving

- **Walk buttons and commands** move one step. Before the walk starts, next goes to the first step: the intro, if there is one.
- **Clicking a node** (its label or its badge) jumps there.
- **Clicking a context-note's text** walks to it. Its dot still opens it for editing.
- **Opening a node** opens its resolved note, plus any heading or block, in the current tab. A broken link opens the way Obsidian does: it creates the note.
- **Arriving in a collapsed section** opens it, so the current step is never hidden.
