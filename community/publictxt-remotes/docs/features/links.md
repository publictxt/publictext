---
mirror_remote: publictxt-remotes
mirror_repo: https://github.com/publictxt/obsidian-publictxt-remotes
mirror_path: docs/features/links.md
mirror_branch: rename/markdown-remotes
mirror_commit: 097db6e6998e3af0aad727717d0d8d0b194930b1
mirror_blob: a115e4a84631aa67f410833e2426322a84e1d521
mirror_date: 2026-12-17T11:48:28+02:00
---
# Links

Links copied from a source were written for upstream, and any note's may not be as the vault
writes them. Two things can be done about them, apart or together (**Fix**):

- **Converting** writes them as the vault writes links: wikilinks or Markdown links (**Use
  [Wikilinks](../../../publictxt-pages/docs/plans/wikilinks.md)**). Markdown links get a relative path to the note, which PublicTxt Pages needs
  for now; wikilinks the shortest.
- **Matching** points the broken ones at notes of the vault.

Which note a link is to is Obsidian's call (`getFirstLinkpathDest`): the plugin never picks
between notes of the same name.

Neither looks at the source. Built for forks, but the commands work on any note, mirrors too:
neither is an edit, so the mirror's next update overwrites it unasked, in upstream's form
([mirror.md](mirror.md)).

**Which links**: the `links` and `embeds` Obsidian's metadata cache finds in the body, so code,
front matter and plain text are never touched. Of those, links to notes (`notePath()`): not web
links, links within the note, other files, or Markdown links without `.md` (perhaps a folder).

## Converting

Each link is written to the note Obsidian finds by it, by the path `rewriterFor()` gives:

- **To Markdown links**: the path relative to the note (`relativePath()`): `[[Obsidian]]` →
  `[Obsidian](../x/Obsidian.md)`.
- **To wikilinks**: the shortest, as `fileToLinktext` gives it: the name when only one note has
  it, else the path from the vault's root.

A link already in the vault's form is rewritten too when its path isn't that one. **New link
format** isn't followed.

A link to no note keeps its path and changes form only (`reformat()`): `[[../cs/b|see]]` ↔
`[see](../cs/b.md)`. Either way the shown words, `#heading`/`#^block` and `!` are kept; a
wikilink gets an alias only when it would show something else, its `|` escaped in a table.

Left: one in that form already, by that path; one the other form can't hold (a title, words that
can't be an alias or a link's text); a Markdown link with a bare `)` in its path; a path with
`| # ^ [ ]`; an alias with `]`.

## Matching

A link is broken when Obsidian finds no note by it. It is pointed at the note Obsidian finds by its file name
alone, without folder or `.md` (`relink()`), by the path converting gives, in the vault's form.
None: left. Of several notes of that name, Obsidian's pick, which may not be the page upstream
meant. A link that works is never touched.

## When

- **After a fork** (a mirror that moves too): the notes just written, by the modal's **Convert
  links** (on each time) and **Match links to existing pages** (off each time); with both off,
  links stay as upstream wrote them. After **Overwrite** and **Write alongside**: converted, not
  matched. It waits up to 10 s for the metadata cache to see each; a sticky notice names any it
  couldn't do and why.
- **Commands**, each on the active note (mirrors too), or on the link under the cursor:

  | Work | This note | Link under cursor |
  |---|---|---|
  | Convert | **Convert links in this note to the vault's link format** (`convert-links`) | **Convert link under cursor to the vault's link format** (`convert-link-at-cursor`) |
  | Match | **Match links in this note** (`match-links`) | **Match link under cursor** (`match-link-at-cursor`) |
  | Both | **Fix links in this note (convert and match)** (`fix-links`) | **Fix link under cursor (convert and match)** (`fix-link-at-cursor`) |

  Converting goes either way, as **Use [Wikilinks](../../../publictxt-pages/docs/plans/wikilinks.md)** says, and the notice names which. Matching
  says how many were matched, and how many have no note of their name. Fixing matches the broken
  links and converts the rest.

## Every fork, mirror or note

**Fix links in all forks (convert and match)** (`fix-fork-links`) fixes, as **Fix links in this
note** does, every note that is a fork ([fork.md](fork.md)); **Fix links in all mirrors (convert
and match)** (`fix-mirror-links`) every mirror ([mirror.md](mirror.md)); **Fix links in all notes
(convert and match)** (`fix-vault-links`) every note of the vault, forks and mirrors too. The fork
and mirror commands don't touch the other kind. A fork for review has its links in a fence, so none.

**Preview first.** Each command looks at every note in turn behind a progress notice, writing
nothing, and opens what it would do in a tab (`markdown-remotes-link-report`): one line for them all (links
it would fix, in how many notes, how many by matching; broken links left; notes it would leave),
then each note with something to say, by path, which opens it in a new tab, beside the preview:
links it would fix, the broken links no note has the name of, as written, or why it would be left.
Notes with nothing to fix aren't listed. No before and after: the vault's git history shows that.

Each note it would change has a checkbox, ticked to start with; **Select all** / **Select none**
ticks or clears them all. **Fix links in N notes**, under the summary when there are links to fix,
fixes the notes ticked, and only those; the same tab then says what was done, as the preview did,
the notes not ticked as the preview found them. Beside it, when
any of them is a mirror: its next update writes its links back as upstream wrote them. A note that
changed since the preview is fixed as it is now, or left if a cached link no longer matches.

The tab is kept with the workspace until closed, one per command: running it again reuses it.
**Fix links** and the checkboxes aren't kept: a preview restored after a restart is only to read, and says to run the
command again.

**Waiting**: for forks and mirrors, as after a fork, up to 10 s for Obsidian to read each note; for
every note, not at all, so an unread note doesn't hold up the rest: it is left, and says so.

A note is written once (`vault.process`), only if a link changed, and not at all if a cached link
position no longer matches the text. The link under the cursor is rewritten in the editor, so it
can be undone; it counts only if the cache still has it where the editor does, and a notice says
why it was left. `fork_*` keys are untouched, so `fork_blob` stays the base, and links changed so
don't count as edits ([fork-update.md](fork-update.md)).

## Code

Pure: `src/core/links/links.ts`, `src/core/copy/link-text.ts`. Vault: `src/vault/links/rewrite.ts` (what a link becomes),
`src/vault/links/links.ts` (the note, after a fork), `src/vault/links/cursor.ts` (the link under the cursor).
Every fork, mirror or note: `src/core/links/report.ts` (pure), `src/vault/links/all.ts`, `src/ui/link-report.ts`.
