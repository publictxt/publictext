---
mirror_remote: publictxt-remotes
mirror_repo: https://github.com/publictxt/obsidian-publictxt-remotes
mirror_path: docs/naming.md
mirror_branch: feat/fork-folder-per-remote
mirror_commit: e302bd8ff8187e779db2ec8a6f5f04e22165ea85
mirror_blob: 0874276365de7a114d1037a41c5664adbd4ec32a
mirror_date: 2026-12-23T20:39:26+02:00
---
# Naming

## Frozen at first release

| Thing | Name |
|---|---|
| Repo | `publictxt/obsidian-markdown-remotes` |
| Plugin `id` / name | `markdown-remotes` / Markdown Remotes |
| View types | `markdown-remotes-check`, `markdown-remotes-upstream`, `markdown-remotes-preview`, `markdown-remotes-link-report` |
| Command ids | `open-check-view`, `mirror-file`, `stop-mirroring`, `fork-mirror`, `fork-file`, `preview-file`, `mirror-with-links`, `fork-with-links`, `compare-fork`, `unwrap-fork`, `convert-links`, `match-links`, `fix-links`, `fix-fork-links`, `fix-mirror-links`, `fix-vault-links`, `convert-link-at-cursor`, `match-link-at-cursor`, `fix-link-at-cursor`, `update-page-lists` |

## Vocabulary

| Word | Means |
|---|---|
| source | A followed repo, hosted or local: a follow note in `follows/` |
| follow | Add a repo as a source. Only repos are followed; pages are mirrored or forked |
| remote name | A source's name: its follow note's file name. Copies record it (`*_remote`) |
| source key | `Source.url`: canonical URL, or `local:<name>` |
| remote | The technical word for a source (plugin name, `*_remote`). Never a folder |
| include | Folder prefixes narrowing "what's new" |
| local source | A source on this computer: `local: true` in its follow note |
| local copy | A hosted source's working copy on this computer |
| snapshot / make a repo | Commit a local folder's changes / `git init` it with a `.gitignore`, then snapshot |
| clone | A source's bare partial clone under `clonesFolder`. Never a page copy |
| mirror | Upstream's copy of a page under the community folder, with `mirror_*` keys; overwritten by updates. Also the action |
| attachment | A file that isn't Markdown a copy links or embeds: a mirror's copied with it (its blob SHA its provenance), a fork's when beside its note |
| fork | The user's own note made from a source file, with `fork_*` keys |
| fork for review | A fork whose text is wrapped whole in a fence, as plain text, with `fork_review: true`. Also the choice |
| copy | A fork or mirror; for forks, one of the notes from one upstream file |
| latest | The copy with the newest `fork_date`: the one compared |
| settled | A copy needing nothing for an upstream blob: its `fork_blob` or `fork_seen` is it |
| compare | A fork, or a mirror, beside the Upstream view |
| preview | An upstream page shown read-only in the Preview view, before it is copied |
| community folder | Holds each source's **mirror folder** (`communityFolder`; the source's `folder`, else its remote name) |
| fork folder | Per-source fork destination (`Source.forkFolder`, `fork_folder` in the follow note) |
| mirror list / fork list | The "Mirrored pages" / "Forked pages" sections in a follow note |
| convert links | Write a note's links in the vault's form: Markdown by a relative path, wikilinks by the shortest |
| match links | Point broken links at the one note of that name |
| fix links | Convert and match: broken links matched, the rest converted |
| check | One look at a source: what's new, mirrors, forks |
| peek | Asking where a source's branch is upstream, fetching nothing: new commits or not |
| tag filter | Included and excluded tags that narrow what's new and all files |
| tag index | The tags of a commit's Markdown files, kept in the clone |
| unread | Of a page: not in the tag index, so its tags aren't known |
| tag combo | One line of `follow_tags`: tags a page needs all of, and tags with `-` it must not have |
| followed tags | A source's tag combos; a page matches when any line does |
| head / blob | The tracked branch's latest commit / a file's git blob SHA |

## Code layout

Laid out by `~/Projects/obsidian-plugin-standard.md`: `main.ts → commands/ → ui/ → vault/ →
core/ + settings.ts`, each importing only from layers below it, enforced by lint. Each feature
has the same subfolder in `core/` and `vault/`; a file in `vault/` is named after its pair in
`core/`. Each feature file in [features/](features/) names its modules. Tests are in
`tests/<module>.test.ts`.

| Folder or file | Holds |
|---|---|
| `src/main.ts` | Lifecycle: data, views, settings tab, ribbon, events; check state and the check view helpers |
| `src/settings.ts` | `data.json`: its schema, defaults, `normalizeData()` |
| `src/commands/index.ts` | `registerCommands()`: every palette command |
| `src/ui/` | Views, modals, settings tab, the parts they draw; `dialogs.ts` makes the vault side's `Dialogs`; `pick-source.ts`, picking a source and a file for the commands |
| `src/ui/check/` | The check view, a file per part ([check.md](features/check.md#code)) |
| `src/vault/` | The Obsidian side, drawing nothing. `dialogs.ts`: what it asks the user, through the UI; `folder.ts`: vault paths and folders |
| `src/vault/remote/` | `git-process.ts`, the only Node imports; `vault-host.ts`, the vault's `RemoteHost` and error text |
| `src/core/` | Pure logic, unit-tested; `validate.ts`, `time.ts` |
| `sources/` | Follow notes, canonical URL, provenance keys, scanning notes |
| `remote/` | `RemoteHost`, `GitHost` (pure: git is injected), local folders, snapshot |
| `check/` | A check and its vault run; file tree; ticks |
| `copy/` | What forks and mirrors share. Imports neither; `fork/` may import `mirror/`, never the reverse |
| `mirror/` | Mirroring, update, stop |
| `preview/` | Previewing an upstream page |
| `compare/` | A copy beside its upstream file: what it is of, the diff; opening one. Imports neither `fork/` nor `mirror/` |
| `fork/` | Fork destination and writing, fork update, review, lists |
| `links/` | A note's links: convert, match, fix; the note, the link under the cursor, every note |
| `tags/` | Tags from text, the tag filter, the tag index, tag combos |
| `snapshot/` | Snapshot and make-a-repo from the vault (`vault/` only) |

The feature rows are subfolders of `src/core/` and `src/vault/`.
