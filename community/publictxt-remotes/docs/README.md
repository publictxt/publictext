---
mirror_remote: publictxt-remotes
mirror_repo: https://github.com/publictxt/obsidian-publictxt-remotes
mirror_path: docs/README.md
mirror_branch: rename/markdown-remotes
mirror_commit: 097db6e6998e3af0aad727717d0d8d0b194930b1
mirror_blob: fb31da3229e4bcbf475ffba2046cc589204f47b5
mirror_date: 2026-12-17T11:48:28+02:00
---
# Docs

Design docs for Markdown Remotes: built for PublicTxt, works with any git repo of Markdown.
Read only what the task needs.

| File | Holds |
|---|---|
| [intent.md](intent.md) | Why the plugin exists, the decisions that shape it, what's open |
| [naming.md](naming.md) | Vocabulary, frozen ids, where the code lives |
| [features/](features/) | What each feature does: the reference. One file per feature |
| [plans/](plans/) | What's planned and not built: none now. A plan goes once built |

Features:

| File | Covers |
|---|---|
| [sources.md](features/sources.md) | `data.json`, follow notes, canonical URL, settings tab, state |
| [check.md](features/check.md) | A check, and the check view |
| [tags.md](features/tags.md) | Tags of a source's pages: the filter, the tag index, followed tags |
| [git.md](features/git.md) | `RemoteHost` over the git CLI: clones, commands, errors |
| [local.md](features/local.md) | Local sources, local copies, making a repo, snapshot |
| [preview.md](features/preview.md) | Previewing an upstream page before mirroring or forking |
| [copy-safety.md](features/copy-safety.md) | Checking pages before they are written, and asking first |
| [mirror.md](features/mirror.md) | Mirror provenance; mirror, update, stop |
| [fork.md](features/fork.md) | Fork provenance; the fork modal |
| [compare.md](features/compare.md) | A fork or mirror beside its upstream file, in the Upstream view |
| [fork-update.md](features/fork-update.md) | Overwrite, write alongside, keep, detach; update selected forks |
| [lists.md](features/lists.md) | Mirror and fork lists in follow notes |
| [links.md](features/links.md) | A note's links: converting their form, matching broken ones, both |

Each feature file ends with its code. Nothing is released yet: everything, ids included, can
still change until the first release.
