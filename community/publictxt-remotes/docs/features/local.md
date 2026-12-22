---
mirror_remote: publictxt-remotes
mirror_repo: https://github.com/publictxt/obsidian-publictxt-remotes
mirror_path: docs/features/local.md
mirror_branch: feat/select-changed-upstream
mirror_commit: 4005fcce9bef39170c8c4a9efd2bf363ed91d03d
mirror_blob: 203a2bdf2be01c89709fc6bba380b3c83f3a2506
mirror_date: 2026-12-22T17:05:23+02:00
---
# Local sources and local copies

## Local sources

A git repo on this computer. Its follow note says `local: true` and holds no path, so it can be
published and synced. It is cloned and checked like any source, so a check sees only what is
committed.

The plugin writes to the folder (outside the vault) only when asked: **making a repo** and
**snapshot**. Both run the user's git, identity and hooks, one at a time per folder.

### Folder kinds

`inspectLocal()`, from `rev-parse --is-bare-repository --is-inside-git-dir --show-prefix --git-dir`:

| Kind | When | On add | On Snapshot |
|---|---|---|---|
| `missing` | No such folder | Error, not added | Error |
| `unusable` | Inside a `.git` folder, or below a bare repo's top | Error, not added | Error |
| `not-repo` | No repo, or a subfolder of another | Asks: **Make repo and add**, **Add without**, or close | Offers to make a repo |
| `bare` | A bare repo's top | Added; warns if no commits | Error |
| `work` | A working repo's top | Added; warns if nothing committed or `branch` missing | Snapshots |

Warnings are notices; the source is still added.

### Making a repo

`initLocal()`: `init --initial-branch <branch>` (git's default if none), a `.gitignore` unless
one exists (this vault's `configDir`, `.trash/`, `.clones/`, `.DS_Store`), then a snapshot.
Inside another repo it makes a nested one. If it fails partway (hook, no identity) the error
shows and the source isn't added; adding again finds an empty repo and warns.

### Snapshot

**Snapshot** in the check view commits everything changed in the folder; a notice gives the
outcome, and sources are rechecked if it committed. `snapshot()` refuses (`bad-input`) when:

1. The folder isn't the top of a working repo (in a subfolder, `add -A` would stage the
   enclosing repo).
2. HEAD isn't on a branch, or the source names a different `branch`. It never commits to a
   branch that isn't checked out.

Then `status --porcelain -z --untracked-files=all`; if anything, `add -A` and, if the index
differs from HEAD, `commit -m "Snapshot <local ISO time>"`. A failed commit is a `git` error and
leaves changes staged.

## Local copies

A hosted source can also have a working copy here (say, the user's own other vault). Still one
source: the note is the hosted one's and says nothing of the copy, so key, clone, `fork_repo`
and `mirror_repo` stay the hosted URL. The copy's folder in `localPaths` can supply both the git fetch location and a link to the local page.

- **Setting it**: **Local path** beside the **Repo URL** in the source form. Must be a working
  repo's top with a remote whose canonical URL is the source's (`hasRemote()`, `copyProblem()`);
  never made a repo. The settings row says `local copy: /path`.
- **Local or remote**: chosen in the check view, saved in `checkFrom`; until chosen, **Local**.
  **Check now**, mirrors and forks use the current choice.
- **Missing folder is an error**: git's own, naming the folder. The network is never used
  instead; the user selects **Remote**.
- **Snapshot**: offered while **Local** is chosen. A copy that's no longer a repo is an error,
  not an offer.
- **Switching can list every file**: copy and remote can be at different commits, so the seen
  commit isn't an ancestor of head. The reason says the two likely differ.
- **Ahead of origin**: a mirror or fork made from an unpushed commit records a commit the host
  lacks until pushed. Not warned of yet.

## Links to local pages

In **Add source** or **Edit source**, enter a **Local path** and enable **Link to local vault**.
This setting is off by default and saved separately for each source on this computer.
Turning it off removes the link the next time the plugin rewrites the copy.

With the setting on, creating or updating a mirror or fork writes an [Obsidian URI](https://help.obsidian.md/Extending+Obsidian/Obsidian+URI)
in `mirror_source` or `fork_source` when the source has a local folder. This includes a hosted
source with a local copy, even when checking **Remote**. The link opens the working file,
which may differ from the recorded commit. Existing notes get the link on their next rewrite.

For example, `obsidian://open?vault=My%20Notes&file=wiki%2Fx.md` opens `wiki/x.md` in
**My Notes**. The repo root must be a vault registered with Obsidian under its folder name.
The link exposes that name if shared, but leaves out the parent directory.

## Code

Pure: `src/core/remote/local-repo.ts`, `snapshot.ts`, `fetch-from.ts`. Vault: `src/vault/snapshot/snapshot.ts`.
