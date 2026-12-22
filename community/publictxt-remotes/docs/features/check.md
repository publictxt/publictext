---
mirror_remote: publictxt-remotes
mirror_repo: https://github.com/publictxt/obsidian-publictxt-remotes
mirror_path: docs/features/check.md
mirror_branch: feat/select-changed-upstream
mirror_commit: 4005fcce9bef39170c8c4a9efd2bf363ed91d03d
mirror_blob: 37f537e33c56a93890b4fc2d3b00585d7482fc6b
mirror_date: 2026-12-22T17:05:23+02:00
---
# Check

## What a check finds

Per source, against the tracked branch's head:

1. Fetch; read the head commit and the recursive tree (`path → blob`).
2. **What's new**: files changed between `seenCommit` and head, within `include`. When
   `seenCommit` is null or history was rewritten (`changes` is `null`), every file in `include`
   is listed, with the reason.
3. **Mirrors**: each upstream file with a mirror whose `mirror_blob` isn't head's, or that is
   gone. A file mirrored twice (copied by hand) lists the stale ones.
4. **Forks**: each upstream file whose **fork** (the note with that `fork_path`) isn't
   settled. A fork is **settled** when its `fork_blob` or `fork_seen` is head's blob; for a
   gone file, when `fork_seen` is `gone`.

**Mark as seen** moves `seenCommit` to head. Mirrors and forks are dealt with per file, since
their state is their front matter. A check writes nothing into notes.

A change is **up to date** (`isUpToDate()`) when the file is still upstream, you have a copy of
it, and none is behind head: no stale mirror, no unsettled fork. It stays in **What's new**,
faded and marked "up to date", until **Mark as seen**: updating a mirror, perhaps with **Update
mirrors**, is not reading the change. Nothing is stored for it; mirroring, updating, forking or
**Keep mine** from the view marks it at once.

Details: a rename is in `include` if either path is. A mirror is listed whatever `include` says,
until updated, forked or removed. Forks compare with the tracked branch whatever their
`fork_branch`. One fork per file ([fork.md](fork.md#one-fork-per-file)): of copies made by hand,
the latest counts (`theFork()`: newest `fork_date`, undated last, ties by path).
A file back after `fork_seen: gone` is listed again if its blob differs from `fork_blob`.

## Check view

**Check sources** (command, ribbon) opens the view in the right sidebar and checks every source
in turn; **Open check view** opens it without checking. The last run is in memory only;
`checkedAt` is saved per source. State is saved from what it is when the run ends, so a source
acknowledged mid-run stays acknowledged. A check at startup waits for the workspace to be ready,
so a half-loaded metadata cache can't make sources look unfollowed.

Per source, a header: remote name (opens the follow note), branch, summary (`New 4 · Mirrors 1 ·
Forks 2`, with `Other 3` for a source with followed tags; "Nothing new" or "Error"). It starts open when there's an error or anything new;
once the user opens or closes it, it stays that way until the view closes. In the header too:

- **Local** / **Remote**: hosted sources with a local copy; the one in use marked. Selecting
  one saves `checkFrom` and rechecks that source alone (`checkOne()`). Disabled during a check.
- **Snapshot**: local sources, and local copies while **Local** is chosen ([local.md](local.md)).

Under an open header, the error or "nothing new", then actions:

- **Mark as seen**, when there is something to acknowledge.
- **Browse all files** / **Hide all files**, always.
- **Filter** / **Hide filter**, when there are files ([Filter](#filter)).
- **Update mirrors (n)**, when mirrors changed; **Update selected mirrors (n)** in its place
  while any are ticked (`selectedMirrors()`). Each clears the ticks of the files it settles.
- **Mirror selected (n)** / **Fork selected (n)**, when files are ticked.
- **Update selected forks (n)**, when ticked files have forks changed upstream
  ([fork-update.md](fork-update.md#update-selected-forks)).

Select a list heading to collapse or expand it. Counts stay visible. Each list starts open
except **Other changes**. The view remembers each choice per source across checks until you
close the view.

- **What's new**: a folder tree, folders first with file counts, then files with status. A
  folder holding only one folder is joined (`wiki/cs/se`). Folders start open, or closed when
  every file is listed; then stay as the user left them. Closed folders aren't drawn.
  With followed tags ([tags.md](tags.md#followed-tags)), only the changes that match; the rest
  are under **Other changes (n)**, closed until opened, with folders of their own. Folded, not
  hidden: **Mark as seen** covers them too.
- **Mirrors changed upstream**: a row per `mirror_path`, then each stale mirror. Changed: a tick
  box, the name previews the file at head, **Compare** (the mirror, [compare.md](compare.md)),
  **Update**. Gone: **Remove**, **Fork**.
- **Forks changed upstream**: a row per `fork_path`, then its fork. Changed: a tick box, the name
  previews the file at head, **Compare**. Gone: **Detach**, **Keep**.
- Both headings have a tick box for every changed row in the list (`updatablePaths()`): ticked,
  half or clear, as a folder's is.
- **All files (n)**, while browsing: every file at head within `include`, seen or not: the way
  back after **Mark as seen**. Folders start closed. Browsing changes no state and stays on
  across checks.

**File rows** in What's new, Other changes and All files. Markdown files not removed have a tick box, a name
that previews the file ([preview.md](preview.md)), and:

| File | Row has |
|---|---|
| Not mirrored | **Mirror**, **Fork** |
| Mirrored | "mirrored" (opens it), **Stop**, **Fork** (moves the mirror) |
| Mirror behind | Also **Compare** and **Update**, as in **Mirrors changed upstream** |
| Forked | Also "forked" (opens the fork) |
| Forked, unsettled | Also **Compare** |
| Up to date | Faded, "up to date" after the name; the rest as above. The list's heading counts them: "What's new (5, 2 up to date)". A closed source's **New** and **Other** leave them out. |

When both comparisons are available on a row, the links read **Compare mirror** and **Compare fork**.

## Filter

**Filter** shows the filter above **What's new** and **All files**, and narrows both. Mirrors and
forks changed upstream aren't filtered. Two parts, both applied:

- **By copies**: **All**, **Mirrored**, **Forked** or **Neither** (files you have no copy of).
  Shown when the source has mirrors or forks, or while set.
- **By tag**: the chips ([tags.md](tags.md#filter)). Opening the filter reads the source's tags.

Each part is a test a file passes or not (`Keep`). Lists show "n of m" once the filter has an
answer; copies need none, tags wait for theirs. **Mark as seen** acknowledges hidden changes too,
and says so; files ticked earlier stay ticked, and the buttons count them. Per source, kept
across checks as ticks are, and gone with the view. **Hide filter** keeps what is set and stops
applying it.

**Ticks.** A folder's tick box is ticked, half or clear; selecting it ticks all or clears all. It
leaves out forked files, so ticking a folder never re-forks. Ticks are per file across the
lists, persist like open folders, and don't count files a later check doesn't list.

## Code

Pure: `src/core/check/check.ts`, `file-tree.ts`, `selection.ts`, `filter.ts`. Vault: `src/vault/check/check.ts`. UI:
`src/ui/check-view.ts`, `check-source.ts`, `file-rows.ts`, `source-ui.ts`, `check-actions.ts`,
`fork-change.ts`, `tree.ts`, `filter-panel.ts`. Preview: [preview.md](preview.md).
