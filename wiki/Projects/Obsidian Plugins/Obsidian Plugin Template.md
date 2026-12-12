---
tags:
  - dev
  - obsidian
  - plugin
  - template
bookmark: https://github.com/jaysen/obsidian-plugin-template
fork_remote: txt
fork_repo: https://github.com/jaysen/txt
fork_path: wiki/Projects/Obsidian Plugins/Obsidian Plugin Template.md
fork_branch: master
fork_commit: 2a1fb4b689c47236c4a71eb1afd5d5c7772d13cd
fork_blob: f48afdba488a66f0f7d5d61c6a3d4eb9ae922654
fork_date: 2026-12-12T13:55:02+02:00
---
[GitHub](GitHub.md) repo: https://github.com/jaysen/obsidian-plugin-template
see [Obsidian Plugin Development](Obsidian%20Plugin%20Development.md) and [Obsidian Plugin Standard](Obsidian%20Plugin%20Standard.md)


<!-- template:start -->

Start every plugin here. It follows `docs/plugin-standard.md` (layers enforced by lint), has
agent instructions (`AGENTS.md`, `CLAUDE.md`) and the docs layout (`docs/intent.md`, `naming.md`, `features/`,
`plans/`), general Obsidian reference in `docs/obsidian/`, and one example feature, **word count**, that crosses every layer with tests.

## Start a new plugin

```bash
rsync -a --exclude node_modules --exclude .git --exclude main.js \
  ~/Projects/Obsidian/obsidian-plugin-template/ ~/Projects/<where>/obsidian-<id>/
cd ~/Projects/<where>/obsidian-<id>
node init-plugin.mjs <id> "<Plugin Name>" "<One-line description.>"
npm install && npm run build && npm run lint && npm test
git init && git add -A && git commit -m "Start from the plugin template"
```

`init-plugin.mjs` replaces the placeholders (`template-plugin`, `Template Plugin`, `TemplatePlugin`,
`TemplateSettings`, `TemplateSettingTab`, the description), removes this section, then deletes itself.

Then:

1. Write `docs/intent.md`: why, and the first decisions. Set `isDesktopOnly` and `minAppVersion` in `manifest.json`.
2. Build the first feature (with a plan in `docs/plans/` if it spans several commits).
3. Remove the example: `src/core/word-count.ts`, `src/vault/word-count.ts`, `src/ui/word-count-modal.ts`,
   `tests/word-count.test.ts`, `docs/features/word-count.md`, its command, ribbon icon, setting, CSS rule, and its rows
   in `docs/README.md` and `docs/naming.md`.
4. The licence is GPL-3.0-or-later (`LICENSE`, `package.json`). Change both if a plugin needs another.
<!-- template:end -->
# Template Plugin

Template plugin description.

## Features

- **Show word count**: the active note's word count, from the command palette or the ribbon.

## Settings

- **Skip front matter**: leave a note's properties out of its word count.

## Install

Until it is in **Community plugins**: copy `main.js`, `manifest.json` and `styles.css` from the latest release to
`<Vault>/.obsidian/plugins/template-plugin/`, then enable it in **Settings → Community plugins**.

## Privacy

No network access, no telemetry. It reads and writes only inside the vault.

## Development

See `AGENTS.md`. `npm install`, then `npm run dev` to rebuild on change; `npm run build`, `npm run lint`, `npm test`.

## Licence

GPL-3.0-or-later. See `LICENSE`.
