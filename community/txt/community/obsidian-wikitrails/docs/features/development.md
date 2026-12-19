---
mirror_remote: txt
mirror_repo: https://github.com/jaysen/txt
mirror_path: community/obsidian-wikitrails/docs/features/development.md
mirror_branch: master
mirror_commit: 0717f7300d315465c9cf838d4b86692012ff070b
mirror_blob: 8ea8b6117814fc313931cf40f2e2fe18554ff663
mirror_date: 2026-12-18T10:20:57+02:00
---
# Development

## Commands

```bash
npm run dev     # rebuild main.js on change
npm run build   # type-check and production build
npm run lint
npm test        # Vitest
```

## Test vault

`wikitrails-test-vault/` is an Obsidian vault for trying the plugin. Its plugin folder, `.obsidian/plugins/wikitrails/`, holds symlinks to the repo's `main.js`, `manifest.json` and `styles.css`, so each build shows up there; reload the plugin (or use the Hot Reload community plugin) to load it. `.obsidian/` is ignored by git, so recreate the symlinks after a fresh clone:

```bash
cd wikitrails-test-vault/.obsidian/plugins/wikitrails
for f in main.js manifest.json styles.css; do ln -sfn "../../../../$f" "$f"; done
```

Edit the vault freely: the tests don't read it.

## Tests

Each test sits next to the code it tests, as `name.test.ts` beside `name.ts`. Helpers the tests share (fakes, loaders, fixtures) go in a `testing/` folder; it holds no tests. Tests run without Obsidian, so they cover pure code: `src/trail/` and `src/settings.ts`.

The trail tests use:

- **`testing/fake-cache.ts`** builds a `CachedMetadata` from the small subset of Markdown the fixtures use. It follows Obsidian's shapes, including the `parent` quirk described in [trail-model.md](trail-model.md), but it is not Obsidian's parser. A difference from the real cache shows up in the vault, not in the tests.
- **`testing/fixtures/`** holds frozen copies of the three test-vault trails as first written. `testing/test-vault.ts` loads them and resolves links against a fixed list of the vault's notes.

To test a new case, add a fixture, rather than editing the vault trails the existing tests rely on.
