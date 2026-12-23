---
mirror_remote: publictxt-remotes
mirror_repo: https://github.com/publictxt/obsidian-publictxt-remotes
mirror_path: docs/features/fork.md
mirror_branch: feat/fork-folder-per-remote
mirror_commit: e302bd8ff8187e779db2ec8a6f5f04e22165ea85
mirror_blob: 2ab3e6e17ff2d0c82f5f16777613a96f1f3d16b7
mirror_date: 2026-12-23T20:39:26+02:00
---
# Fork

A fork is the user's own note made from an upstream page. They edit it; upstream changes come
through Compare ([fork-update.md](fork-update.md)).

## Provenance

Flat front matter keys, so Properties can show them. Upstream front matter is kept.

| Key | Value |
|---|---|
| `fork_remote` | The source's remote name |
| `fork_repo` | Canonical repo URL; hosted sources only |
| `fork_source` | [Obsidian link to the local file](local.md#links-to-local-pages), when **Link to local vault** is on |
| `fork_path` | Repo-relative path forked |
| `fork_branch` | Branch forked from |
| `fork_commit` | Head commit at fork time |
| `fork_blob` | Blob at fork time: change marker and merge base |
| `fork_date` | ISO datetime with offset |
| `fork_seen` | Upstream blob dealt with without taking it, or `gone`. Absent until then |
| `fork_review` | `true`: the text is wrapped for review ([copy-safety.md](copy-safety.md#fork-for-review)). Not provenance |
| `fork_replaced` | A link to the newer fork that replaced this note ([One fork per file](#one-fork-per-file)) |

A note is a fork when `fork_path` and `fork_blob` are valid and it has a valid `fork_remote` or
`fork_repo`. Writing a fork sets these and removes other `fork_*` and all `mirror_*` keys, so a
fork of a fork never keeps upstream's provenance. A fork (or mirror) belongs to a source by
`fork_remote` (case-insensitive), else `fork_repo` (`isFrom()`).

### One fork per file

An upstream file has one fork. A newer one replaces it: **Write alongside**
([fork-update.md](fork-update.md#actions)), or forking the file again. The replaced note gets
`fork_replaced: "[[newer]]"`, a link Obsidian keeps up when the newer note moves, and stops being a
fork: not listed, compared or updated. Its other `fork_*` keys stay, as a record. Deleting
`fork_replaced` makes it a fork again. Notes sharing a file's keys some other way (**Make a copy**,
a sync conflict): the latest counts (`theFork()`), the rest are left alone.

## Ways in

**Fork** on a file in What's new, All files, or a mirror gone upstream (at the check's head);
**Fork selected**; **Fork a file from a source**; **Fork this mirror** (active note, no fetch);
**Fork with links** in the Preview view ([preview.md](preview.md#with-links)).
Markdown only; its attachments come with it ([Attachments](#attachments)).

**A mirrored file is moved, not fetched**: `renameFile` (Obsidian updates links to it; mirrors and
the moved note get their text back, `moveMirror()`), keys `mirror_*` → `fork_*`, `fork_date` now,
text unchanged but for its links. Never copied: two notes of one name would split every link by
name. Its own path doesn't count as taken. Of a file mirrored twice (copied by hand), **Fork this
mirror** moves the active note, anything else the first by path. If upstream has moved on, the
next check lists it under Forks.

## The modal

One modal for one file or several.

- **Folders**:
  - **Into the folder**: each file into **Folder** under its own name.
  - **Into the folder, keeping source folders**: `wiki/cs/git.md` + `notes/research` →
    `notes/research/wiki/cs/git.md`.
  - **Same folder as in the source**: the same path in the vault.

  Missing folders are created. Fixed at **Into the folder** when no file has a folder.
- **Folder**: empty is the vault root. Suggests up to 50 vault folders; free text. End slashes
  dropped; `.`/`..` parts or a file path are errors.

Opens on **Same folder as in the source** when `matchFolders` is on and any file has a folder;
else **Into the folder**. **Folder** starts with the source’s **Fork folder** (`fork_folder` in
its follow note). Set it when adding or editing a source. Leave it empty for the vault root.
The old vault-wide value is ignored. Changing the default leaves existing forks in place.
The typed folder survives switching choices. A fork can't go in `follows/`, the clones folder, or a
source's mirror folder ([copy-safety.md](copy-safety.md#where-a-copy-may-go)): the modal says so.
The community folder around the mirror folders is fine.

**One file** also has **Name** (no `.md`): the source name, or the first free `<name> 1`, `2`, …
with a note saying so. It follows the destination until typed in; then it must be free. Empty,
`/` or `\` is an error. An earlier fork of the file is named: the new one replaces it.

**Convert links** and **Match links to existing pages**, applied once the forks are written:
[links.md](links.md).

**Preview**, redrawn on change: "Goes to `<path>`", or a row per file (`source → vault`, "Name
taken." when numbered (case-insensitive), "Replaces an earlier fork.", "Its mirror moves."), plus folders
to be made. An error replaces it and disables **Fork** / **Fork all**. Enter forks. Nothing is
overwritten.

## Writing

Per unmirrored file: fetch blob, create note, add keys (`processFrontMatter`). The blobs are all
read once the modal is answered, and checked before any is written ([copy-safety.md](copy-safety.md)).
Invalid upstream YAML is refused before writing.

- One file: notice, the note opens. Failure shows in the modal, which stays open.
- Several: each in turn, continuing past failures; one notice (sticky if any failed); nothing
  opened. Ticks are cleared.

## Attachments

The files that aren't Markdown a fork links or embeds, found as a mirror's are
([mirror.md](mirror.md#attachments)), when they are **beside the note** upstream: in its folder or
below (`isBeside()`). They go as far from the fork (`besidePath()`): `wiki/cs/git.md` with
`wiki/cs/img/a.png`, forked to `notes/git.md` → `notes/img/a.png`. So the fork's links find them
unchanged, and nothing is written outside the fork's folder.

- **Not beside** (`../assets/a.png`, a shared folder, a name found elsewhere): not copied; the
  notice names them, and their links stay broken.
- **A file already there**: left. The same bytes need nothing (two forks in one folder share an
  image); different ones are the user's, and the notice names them.
- **A forked mirror**: its attachments are copied from the mirror folder, not moved: other mirrors
  may use them. Not fetched.

Copied after the notes are written, before one is opened, so its images show. Then they are the
user's: Compare, overwrite and write alongside don't touch them, and nothing tracks them.

## Code

Pure: `src/core/fork/destination.ts`, `fork.ts`, `src/core/copy/copy.ts`, `attachments.ts`, `src/core/sources/fork-meta.ts`,
`src/core/check/selection.ts`. Vault: `src/vault/fork/fork.ts`, `attachments.ts`, `src/vault/copy/copy.ts`,
`src/vault/sources/forks.ts`. UI: `src/ui/fork-modal.ts`, `fork-preview.ts`, `folder-suggest.ts`, `pick-source.ts` (commands).
