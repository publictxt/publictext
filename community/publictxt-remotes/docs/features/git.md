---
mirror_remote: publictxt-remotes
mirror_repo: https://github.com/publictxt/obsidian-publictxt-remotes
mirror_path: docs/features/git.md
mirror_branch: feat/source-inbox
mirror_commit: 54514fe51febe05490709892c3646d7b6358a7e9
mirror_blob: 93e038dc74406eabe5071d207d1403c8ab3de1d1
mirror_date: 2026-12-23T12:53:16+02:00
---
# Git host

`RemoteHost` is all checks, mirrors and forks use. `GitHost` implements it with the git CLI.

**Clones.** One bare partial clone per source: `<clonesFolder>/<host>/<owner>/<repo>.git`, or
`<clonesFolder>/local/<name>-<hash>.git` for a local source (`<hash>`: 32-bit FNV-1a of the key,
so names that clean up alike don't share a clone).

**Where it fetches from** (`fetchFrom()`): a hosted source's URL; a local source's folder, or a
hosted source's local copy when **Local** is chosen, as `fileUrl()` from `localPaths`. Origin is
re-set before each fetch (`remote set-url`), so a moved folder is followed. No folder here: a
`not-found` error.

**Safety.**

- Every command runs as that repo alone (`--git-dir=.`); otherwise git in a non-repo folder
  would walk up and act on the vault's own repo.
- A clone folder that isn't a bare repo (say, emptied by a vault `reset`) is a `git` error
  saying to delete it; it re-clones next check.
- Before each clone or fetch the clones folder gets a `.gitignore` of `*` unless it has one,
  so clones never show in a vault repo.
- No shell, `GIT_TERMINAL_PROMPT=0`, one command at a time per clone (queues shared by every
  host, so check, fork and compare take turns). Five-minute timeout, then a `git` error.

| Method | git |
|---|---|
| (first use) | `clone --bare --filter=blob:none`; `remote.origin.fetch = +refs/heads/*:refs/heads/*` |
| `head` | No `branch`: `ls-remote --symref origin HEAD` for the default. `fetch --prune` unless the commit is already here; `rev-parse` commit and tree |
| `peek` | `ls-remote <remote> HEAD`, or `refs/heads/<branch>`: the commit. Needs no clone, so it isn't queued |
| `tree` | `ls-tree -r -z` of a tree or a commit, blobs only (submodules skipped), at paths that can name a file (`isRepoFilePath()`). Never fetches: one the clone lacks is an error |
| `changes` | `null` if `base` is unknown or not an ancestor (`cat-file -e`, `merge-base --is-ancestor`); else `diff --name-status -z -M`, paths as `tree`: renamed from a path left out, added; renamed to one, removed |
| `blob` | `cat-file blob`, fetched on demand |
| `bytes` | `cat-file blob` read as binary, fetched on demand: an attachment |
| `has` | `cat-file --batch-check`: the blobs the clone holds. Never fetches, so one held was read from upstream once |
| `blobs` | `cat-file --batch` of what is here, then one `fetch` (200 blobs at a time) and another `cat-file` for the rest. What can't be got is left out |
| `prefetch` | Several blobs in one `fetch` before a multi-file fork; failure is ignored |
| `diffStat` | `diff --numstat <from> <to>`; `null` if git fails or the diff is binary |

Git takes a tree with a `..`, `.git` or empty part from any server (`fetch.fsckObjects` is off by
default), and a backslash is a slash once `normalizePath` has it. A file at such a path is left out
of `tree` and `changes`, so nothing upstream names a file outside the folder it is copied to.

`RemoteError` kinds: `no-git` (git won't start), `git` (a command failed), `not-found` (branch
or folder missing), `bad-input` (not a canonical URL or SHA; snapshot refusals).

**Not on demand.** `tree`, `blobs` and `has` run with `GIT_NO_LAZY_FETCH=1`: otherwise a partial clone asks
the remote for each missing object, one at a time.

**The plugin's own files** are in each clone's `publictxt/` ([tags.md](tags.md)).

## Code

Pure: `src/core/remote/host.ts`, `git.ts`, `cat-file.ts`, `clone-files.ts`, `fetch-from.ts`. Node: `src/vault/remote/git-process.ts`. Wiring:
`src/vault/remote/vault-host.ts`.
