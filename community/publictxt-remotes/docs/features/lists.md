---
mirror_remote: publictxt-remotes
mirror_repo: https://github.com/publictxt/obsidian-publictxt-remotes
mirror_path: docs/features/lists.md
mirror_branch: refactor/plugin-standard
mirror_commit: 8faaaceba8279d57a41a9f821f63c2b16f5327f7
mirror_blob: a8d9822ebf1f3d4742e8c95a8dcb6f302146fec6
mirror_date: 2026-12-12T13:39:41+02:00
---
# Mirror and fork lists

A follow note can end with links to the notes mirrored and forked from its source.

| List | Heading | Kept when |
|---|---|---|
| Mirror list | `## Mirrored pages` | `list_mirrors: true`, or absent and `listMirrors` on |
| Fork list | `## Forked pages` | `list_forks: true`, or absent and `listForks` on |

```markdown
## Mirrored pages

- [git](../community/txt/wiki/cs/git.md)

## Forked pages

- [human computation](../wiki/human%20computation.md)
```

The plugin owns each section, from its heading to the next `#`/`##` heading or the end (so
`###` inside is replaced); nothing outside is touched. Links come from `generateMarkdownLink`
(the vault's link settings), sorted. An empty list has no section: added at the end with the
first entry, removed with the last. Written together, mirrors come first. A heading that appears
twice is left alone with a notice; the other list is still written. A mirror that is forked
moves between lists in one write.

**When.** Debounced, after a mirror or fork is created, renamed, deleted, changes kind or
source; after a follow note changes; when either setting is turned on. Not before the workspace
is ready (a half-loaded cache would empty lists). A note is written only if a kept list changed;
a list no longer kept is left as is. **Update mirror and fork lists in follow notes**
(`update-page-lists`) syncs every note now, skipping lists turned off in the note, whatever the
settings.

## Code

Pure: `src/core/fork/fork-list.ts`. Vault: `src/vault/fork/fork-lists.ts`.
