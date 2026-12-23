---
mirror_remote: publictxt-remotes
mirror_repo: https://github.com/publictxt/obsidian-publictxt-remotes
mirror_path: docs/README.md
mirror_branch: feat/fork-folder-per-remote
mirror_commit: e302bd8ff8187e779db2ec8a6f5f04e22165ea85
mirror_blob: ab268a1b563dc5efbafbb28a4b9be4e8f21ba25c
mirror_date: 2026-12-23T20:39:26+02:00
---
# Markdown Remotes docs

New to the plugin? [Install it](../../../README.md#install-from-git) and [preview your first page](../../../README.md#preview-your-first-page). To decide between a mirror and a fork, see [Keep a page in your vault](../../../README.md#keep-a-page-in-your-vault).

## Find code for a task

Pick the closest feature below. Run `rg -n '^##' docs/features/check.md` with that file's path to locate the relevant section. Jump to its **Code** section for source files. Follow another guide only when the task crosses features.

## Follow and read

- [Sources](features/sources.md) covers settings, follow notes, branches and included folders.
- [Local sources](features/local.md) explains local copies, **Make repo** and **Snapshot**.
- [Check](features/check.md) explains the sidebar, new commits, changed files and filters.
- [Tags](features/tags.md) covers filtering by tag and following tags across checks.
- [Preview](features/preview.md) explains how to read a page before copying it.

## Keep and update pages

- [Copy safety](features/copy-safety.md) explains what the plugin checks before writing a page and when it asks first.
- [Mirrors](features/mirror.md) covers creating, updating and stopping a mirror.
- [Forks](features/fork.md) explains how an editable note tracks its source.
- [Compare](features/compare.md) shows how to review either kind of copy beside the original.
- [Fork updates](features/fork-update.md) covers keeping, replacing, writing alongside and detaching forks.
- [Links](features/links.md) explains link conversion and matching broken links.
- [Lists](features/lists.md) covers adding mirror and fork lists to follow notes.

## Understand the implementation

Start with [project intent](intent.md) for design decisions and open questions, or [naming and layout](naming.md) for vocabulary, identifiers and file locations.

For storage and retrieval, see [source state](features/sources.md), the [tag index](features/tags.md) and [git commands, clones and errors](features/git.md).

The plugin hasn't been released yet. Identifiers may change before the first release.
