---
mirror_remote: publictxt-remotes
mirror_repo: https://github.com/publictxt/obsidian-publictxt-remotes
mirror_path: docs/features/check.md
mirror_branch: feat/fork-folder-per-remote
mirror_commit: e302bd8ff8187e779db2ec8a6f5f04e22165ea85
mirror_blob: 07d480088162b12f6524d5a1aeb6052e1a57a428
mirror_date: 2026-12-23T20:39:26+02:00
---
# Check

Open the check view to [check a source](#sources), [browse its files](#an-open-source) or [filter the list](#filter). For a first walkthrough, see [Preview your first page](../../../../README.md#preview-your-first-page).

| To find out… | Select |
|---|---|
| Which branches have new commits | [**Peek all**](#peek) |
| Which files changed since you last marked a source as seen | The check button beside that source |
| Which mirrors and forks need attention across all sources | **Check all**, then expand **Needs you** |

**Mark as seen** acknowledges all changes in the source, including hidden ones. Mirrors and forks keep their own update status. See [what a check finds](#what-a-check-finds) for the comparison rules.

## Check view

**Open check view** (command, ribbon) opens it in the right sidebar, checking nothing.

### Sources

Every followed source is listed, checked or not, a line each. The check button on a source's row
checks that source. Over the list, for every source, whatever **Find a source** leaves:

- **Peek all**: which have new commits ([Peek](#peek)).
- **Check all**: checks each in turn; each result shows as it comes.
- **Expand all** opens every group. **Collapse all** closes the open source, and puts the groups
  back as they start.

One check or peek runs at a time; its progress is beside the buttons.

What a check found is in memory only; `checkedAt` is saved per source. State is saved from what
it is when the check ends, so a source acknowledged meanwhile stays acknowledged. It is also when
the state of sources no longer followed is dropped, unless a follow note can't be read.

Groups (`inbox()`), each in the order of the follow notes' paths, empty ones left out:

| Group | Sources with |
|---|---|
| **Needs you** | An error, or mirrors or forks changed upstream |
| **New to read** | Only pages in **What's new** that aren't up to date |
| **New commits** | None of the above, and new commits at the last peek. **Check these** checks them |
| **Nothing new** | Neither; closed until opened. **Other changes** alone don't count as new |
| **Not checked this session** | No check since the plugin loaded |

A source keeps its group until its next check or peek, so it stays put while it is dealt with. One
that lands in a closed **Nothing new** gets a notice, or, if the source is open,
opens the group.

**Find a source**, from six sources on, leaves those whose name has every word typed, and opens
every group.

A source's row: remote name (opens the follow note), branch, summary (`New 4 · Mirrors 1 ·
Forks 2`, with `Other 3` for a source with followed tags; a check mark for "Nothing new"; or "Error"), or when it
was last checked. Sources start closed; one not checked this session can't be opened. One is
open at a time: opening another closes it. It stays open across checks until the view closes.

The open source has an accent border and a tinted header, which stays at the top until the end
of its list as you scroll. Its toolbar scrolls with the files.

### Peek

A peek asks where a source's branch is upstream (`RemoteHost.peek()`, `ls-remote`), four sources
at a time. It makes no clone, fetches nothing and saves nothing; it is kept in memory until the
source's next check. The commit is compared with the head of the last check this session, else
with `seenCommit` (`peekNews()`):

- **New commits**: another one, or none was seen yet. They may not touch `include`: only a check
  can tell.
- **No new commits**: the same. Mirrors and forks may still be behind it.
- **Can't be reached**: the error is on hover.

### An open source

First, for a source with a folder on this computer:

- **Local** / **Remote**: hosted sources with a local copy; the one in use marked. Selecting
  one saves `checkFrom` and checks that source alone. Disabled during a check.
- **Snapshot**: local sources, and local copies while **Local** is chosen ([local.md](local.md)).

The toolbar wraps to fit the sidebar. Errors or "nothing new" appear below it. Its actions:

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

- **What's new**: a folder tree, folders first with file counts, then files with status
  (A for added, M for modified, D for removed, R for renamed). A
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
- Rows in both show a letter as in **What's new**: M for changed, D for gone upstream.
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
forks changed upstream aren't filtered. Three parts, all applied:

- **By copies**: **All**, **Mirrored**, **Forked** or **Neither** (files you have no copy of).
  Shown when the source has mirrors or forks, or while set.
- **By name**: a button that shows a field. A file passes when its name, extension included, has
  every word typed, in any order and case. Its folders don't count.
- **By tag**: a button that shows the chips ([tags.md](tags.md#filter)). Showing them reads the
  source's tags; until then nothing is read.

**By name** and **By tag** start hidden. Hidden again, a part keeps what is set and stops applying it.

Each part is a test a file passes or not (`Keep`). Lists show "n of m" once the filter has an
answer; copies and names need no reading, tags wait for theirs. **Mark as seen** acknowledges hidden changes too,
and says so; files ticked earlier stay ticked, and the buttons count them. Per source, kept
across checks as ticks are, and gone with the view. **Hide filter** keeps what is set and stops
applying it.

**Ticks.** A folder's tick box is ticked, half or clear; selecting it ticks all or clears all. It
leaves out forked files, so ticking a folder never re-forks. Ticks are per file across the
lists, persist like open folders, and don't count files a later check doesn't list.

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

## Code

Pure: `src/core/check/check.ts`, `inbox.ts` (the list of sources), `peek.ts`, `file-tree.ts`, `selection.ts`,
`filter.ts`. Vault: `src/vault/check/check.ts`, `peek.ts`. Preview: [preview.md](preview.md). UI, in
`src/ui/check/`:

| File | Holds |
|---|---|
| `view.ts` | The view: draws the list, routes clicks and typing |
| `top-bar.ts` | The buttons for every source |
| `group.ts`, `source.ts` | A group's heading; one source, from the parts below |
| `source-row.ts`, `toolbar.ts` | A source's row; the buttons over its lists |
| `file-lists.ts`, `copy-lists.ts` | What's new, other changes, all files; mirrors and forks changed upstream |
| `section.ts`, `file-rows.ts`, `tree.ts` | A list's heading; folders and files; a row in Obsidian's tree style |
| `filter-panel.ts` | The filter, drawn |
| `source-ui.ts`, `filter-ui.ts` | What the user opened, ticked and set, and what the filter leaves |
| `actions.ts` | What a click can do: the `data-action` names |
| `list-actions.ts`, `copy-actions.ts`, `fork-change.ts` | Doing it: to how the source is shown; to mirrors and forks |
| `keep-focus.ts` | Keeping the keyboard's place when the view is drawn again |
