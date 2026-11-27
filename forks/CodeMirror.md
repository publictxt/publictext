---
fork_remote: pwiki
fork_path: 01-projects/Obsidian-Plugins/CodeMirror.md
fork_branch: master
fork_commit: cdf357918248066434faecc29fa26c983fa52f3c
fork_blob: e0761bfeb435781abbabcf99e686d8e1b6c02b83
fork_date: 2026-11-27T13:46:38+02:00
---

### CM6 = CodeMirror 6
- The text editor library [Obsidian](../wiki/Computer-Science/Software/Obsidian/Obsidian.md) uses for its **Edit mode** (Source + Live Preview). Replaced CM5 in Obsidian 0.14+.
- Modular, functional, immutable-state design. Fits your FP leanings.
- Reading mode is **not** CM6. It’s rendered HTML (use post-processors there).

### Core concepts

**`EditorState`**: immutable snapshot (doc text, selection, extensions’ state). Never mutated.

**`Transaction`**: describes a change (text edits, selection, effects). Dispatching one produces a new state.

**`EditorView`**: the DOM layer. Renders state; `view.dispatch(tr)` is the only write path.

**`Extension`**: everything is one. Keymaps, themes, decorations, listeners. Composable arrays.

**`StateField`**: custom state that lives inside `EditorState`, updated per transaction via a pure `update(value, tr)`.

**`StateEffect`**: typed messages you attach to transactions to drive your fields (like actions in Redux).

**`Facet`**: a way for multiple extensions to contribute/combine config values.

**`ViewPlugin`**: class with view lifecycle (`update`, `destroy`). For DOM-coupled stuff and viewport-aware work.

**`Decoration`**: visual markup over the doc without changing text:

- `Decoration.mark`: style a range (CSS class)
- `Decoration.widget`: inject a DOM element at a position
- `Decoration.replace`: swap a range for a widget (how Live Preview hides markdown syntax)
- `Decoration.line`: style a whole line

Decorations must be sorted by position. Build with `RangeSetBuilder` (add in order) or `Decoration.set(ranges, true)`.



### Resources

- codemirror.net/docs/guide (read the full guide, ~1 hr)
- codemirror.net/examples (decoration, zebra stripes, tooltips)
- Source: Obsidian Style Settings, Obsidian Vim, Dataview’s inline-field decorations