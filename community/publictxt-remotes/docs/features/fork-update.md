---
mirror_remote: publictxt-remotes
mirror_repo: https://github.com/publictxt/obsidian-publictxt-remotes
mirror_path: docs/features/fork-update.md
mirror_branch: feat/select-changed-upstream
mirror_commit: 4005fcce9bef39170c8c4a9efd2bf363ed91d03d
mirror_blob: 059f0e1e4314e9b334869042c1024263995f0e20
mirror_date: 2026-12-22T17:05:23+02:00
---
# Fork update

Look at upstream's new version beside the note, then take it, keep it alongside, or wave it
off. No merge.

## Compare

**Compare** shows upstream's version beside the fork: [compare.md](compare.md). Its actions are
below.

## Actions

| Action | The fork |
|---|---|
| **Overwrite** | Text replaced; `fork_branch`, `fork_commit`, `fork_blob`, `fork_date` rewritten; `fork_seen` removed |
| **Write alongside** | `fork_replaced` = a link to the new fork ([fork.md](fork.md#one-fork-per-file)) |
| **Keep mine** | `fork_seen` = blob, unless already settled |

Each leaves the file's fork settled, so the file leaves the check view and the pane closes.

- **Overwrite** asks first if the copy is edited or can't tell. Same name and path. Invalid
  upstream YAML is refused; a note that changes meanwhile is left; if keys can't be written the
  note is restored (`overwriteWithProvenance()`).
- **Write alongside**: a new fork (`writeFork()`) in the copy's folder named
  `<name> (up-01)`, `(up-02)`, … (an existing ` (up-nn)` dropped first). Opens where the copy
  was; now the file's fork, and the copy an ordinary note that links to it.

After either, the note's links are converted ([links.md](links.md)).

**Gone upstream**: **Detach** removes `fork_*` from the fork after asking; **Keep** sets
`fork_seen: gone` (not listed until the file is back and differs).

**Restart**: the view's state is source key, upstream path, blob, branch, commit and note path;
the blob is read from the clone. If the note is gone or no longer that fork, or the source isn't
followed, it says so and offers nothing.

## Update selected forks

**Update selected forks (n)** in the check view's header: the ticked files with forks changed
upstream and still at head (`selectedForks()`), whichever list they were ticked in; n counts
those. Gone ones keep **Detach** and **Keep**. A folder's tick never ticks a forked file, so each
is one the user picked: on its row, or with the tick box on **Forks changed upstream**, which
ticks them all.

The fork of each file (found now, else the check's), unless settled, is judged against its own
`fork_blob`: not edited, it is overwritten as **Overwrite** does; edited, or can't tell, it is
left. Nothing gets `fork_seen`. A file leaves the list, and its tick clears, once its fork is
settled; left, **Compare** is the way on. The versions are read in one go
(`blobs()`): those in the clone already, the rest fetched. Head's versions are checked, and
asked about once, before any is written ([copy-safety.md](copy-safety.md)). One notice: the count, then what was
left and what failed (sticky if any). The updated notes' links are converted.

## Code

Pure: `src/core/fork/update.ts`; `isSettled()`, `theFork()` in `src/core/check/check.ts`; `selectedForks()` in `src/core/check/selection.ts`. Vault:
`src/vault/fork/update.ts` (the actions), `src/vault/fork/compare.ts` (the command); **Compare** from the check view is `compareChange()` in `src/vault/compare/compare.ts`.
