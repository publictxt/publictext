---
mirror_remote: publictxt-remotes
mirror_repo: https://github.com/publictxt/obsidian-publictxt-remotes
mirror_path: docs/features/compare.md
mirror_branch: master
mirror_commit: f16738d34418facac5560ea8bc1425b7e9d66d91
mirror_blob: e2e82d8c571fbaa1d864bde9023beffdb13211a6
mirror_date: 2026-12-04T20:12:56+02:00
---
# Compare

A copy, fork or mirror, beside its upstream file as it is at a head, in the Upstream view: what
changed, whether the copy is edited, and what to do about it.

## Open

**Compare** (check view: the latest copy, or the mirror under **Mirrors changed upstream**, at the check's head; Preview view: the latest copy, or
the mirror with **Compare mirror**, at the preview's head) or **Compare this fork with
upstream** (active note; reads head itself; "Nothing new upstream." only when `fork_blob` is
head's blob, so a version merely seen is still compared). One layout, whichever way in: the note
where it is open, or in the current pane, and the **Upstream** view (`publictxt-upstream`),
read-only, in a group to its right; one Upstream pane is reused. Side by side, never two tabs of
one group: an Upstream pane among the note's tabs moves to its right.

The view's header: source, branch, the note, then

- **What changed**: "12 lines added, 3 removed since you forked." (`diffStat` from `fork_blob`
  to head), or that the forked version is gone upstream.
- **Edited?** kept current as the note saves: edited / as forked / can't tell (forked blob
  unreadable).

**Edited** (`isEdited()`, mirrors too): the body differs, ignoring leading blank lines, line
endings, and links showing the same words to the same subpath (`matchesExceptLinks()`: converting
a link, or Obsidian updating one whose target moved, is no edit); or the parsed front matter
differs, `fork_*` and `mirror_*` aside (parsed, because Obsidian rewrites the YAML).

Below the header: upstream rendered, front matter hidden; **Show source** toggles raw text.
Rendered safely, with alerts, and cut when too long, as a preview is ([preview.md](preview.md#safety)).

## Actions

- **A fork**: **Overwrite**, **Write alongside**, **Keep mine** ([fork-update.md](fork-update.md#actions)).
- **A mirror**: the same header, said of the mirror ("since you mirrored", "Your mirror is as
  you mirrored it"), and one action, **Update**: as **Update** in the check view
  ([mirror.md](mirror.md#update)), to this version, not asked about content that runs (the alert
  was on screen), asked when edited. A mirror is upstream's: nothing to write alongside or keep.

## Code

Pure: `src/compare/compare.ts` (what a compare is of, the header's sentences), `src/copy/edited.ts`.
Vault: `src/compare/run.ts` (opening it, reading what it shows). Its entry points: `compareChange()`
there (check view), `src/fork/compare-run.ts` (command), `src/ui/preview-view.ts`. Its actions: `src/fork/update-run.ts`,
`src/mirror/update-run.ts`. UI: `src/ui/upstream-view.ts` on `src/ui/file-view.ts` (shared with
the Preview view). `compare/` imports neither `fork/` nor `mirror/`: the view joins them.
