---
mirror_remote: txt
mirror_repo: https://github.com/jaysen/txt
mirror_path: community/obsidian-wikitrails/docs/design.md
mirror_branch: master
mirror_commit: 0717f7300d315465c9cf838d4b86692012ff070b
mirror_blob: 2543e6e447ce1413ebee73cb1b857452a8a07bc5
mirror_date: 2026-12-18T10:20:57+02:00
---
# Wiki trails design

Dec 6, 2026 · @Jaysen Naidoo · Status: draft, untested. Keep it simple and let the schema come out of use.

This file holds what has been **decided**. Why the project exists is in [idea.md](idea.md). Parked features, future ideas and open questions are in [ideas.md](../../../../../wiki/publictxt/docs/IDEAS.md). What to do next is in [plan.md](plan.md).

## What it is

A trail is an ordered path through notes in an Obsidian vault. Each **node** links to a note, and the prose around and between nodes says why one note led to the next.

- Wiki trails is a **separate plugin** from the PublicTxt plugins. PublicTxt models membership (sets); trails model sequence (paths). An adapter can come later.
- Its sibling project is **conversation trails**, which has its own handoff.

## Model

A trail is a plain Markdown note, and its body is the source of truth. The body has three kinds of content:

- **Node:** a top-level list item that **starts with a link**: a `[[wikilink]]` or an internal `[markdown link](Note.md)`. That link is the node's target. Write nodes as bullets; numbered items also work, but nothing depends on the number. Nodes under `##` headings still count, as long as the list item is top-level.
- **Node-context:** the rest of a node's list item: text after the link on its line, and bullets nested under it. It belongs to the node and moves with it when the item is moved.
- **Context-notes:** everything outside node items: loose bullets or paragraphs between nodes, the intro and the outro. They belong to the jump between two nodes, not to either node.

Rules around them:

- **Not nodes:** nested list items (even ones that start with a link), list items that start with anything else (`- Read [[X]] later`), embeds (`- ![[X]]`), formatted links (`- **[[X]]**`) and external URLs. Their links are references.
- **Transition ("why here"):** the context-notes since the previous node, then this node's node-context. Before the first node, it says why the trail starts here. The walk reads it one step at a time.
- **Step:** one stop on the walk: a node or a context-note, in body order. Headings aren't steps. Stepping onto a node opens its note; stepping onto a context-note keeps the note you're on, since the context-note belongs to the jump between two notes.
- **Intro:** context-notes before the first node, framing the whole trail. Can be a bullet.
- **Outro:** context-notes after the last node. Can be a bullet, so no blank line is needed.
- **Reference:** any other link in the body. A passing mention, not a node.
- **Order:** the order the nodes appear in the body. The plugin reads it from Obsidian's metadata cache, which stores links and list items with their positions.
- **Sections:** headings can divide a long trail.
- **Name:** the note's title.
- **Front matter holds metadata only:** `type: trail`, `id`, `tags`, `date`, `status`, `forked_from`. It never lists the nodes.
- **Trail ID:** a UUID, generated once at creation, stable through edits and renames.
- **Notes never store trail IDs.** "Trails through this page" = the page's backlinks, filtered to trail notes.

```markdown
---
type: trail
id: 7a2e…
date: 2026-12-08
status: draft
tags: [wiki-trails]
---
- How the wiki trails idea came together, from a lost chat log to a plugin.
	- the chat log is in the [[Claude]] chat history
- [[conversation-trails]] - Start here. Chat logs kept reasoning that my notes lost. If a conversation is worth keeping as a record, so is a walk through notes.
- the discussion turned to prior art
- [[WikiTrails PriorArt]] - created a list and discussion of prior art
- [[As We May Think]] - Bush named this in 1945: the Memex's associative trails, recorded, named and shared. The idea is old. Nobody built it.
- From the earliest to the latest - note that tech tree allowed for its implementation
- [[Federated Wiki]] Pages that carry their fork history between sites.
- Trails need the same features as FedWiki: publish, fork, cite.
- [[WikiTrails Idea]] It comes together:
	- nodes are the pages on the trail
	- context-notes are the notes around and in-between
	- pages hold conclusions, trails hold the reasoning between them.
	- The "publish the process" angle is from [[Working with the garage door up]].
- [[Obsidian WikiTrails Plugin]] The smallest thing that works: a trail is a note, and the plugin reads it from the metadata cache.
- [[WikiTrails Example]] - testing a trail with many nodes. They are themselves useful trails through this project's design space.
- what comes next:
	- test the examples without a plugin
```

The nodes are the seven top-level bullets that start with a link. "Start here…" and the bullets nested under `WikiTrails Idea` are node-context. "the discussion turned to prior art" and "Trails need the same features…" are context-notes, as are the intro (first bullet) and the outro ("what comes next"). `Claude` and `Working with the garage door up` are references: one is in a context-note, the other inside node-context. If `WikiTrails Example` is itself a trail note, that node is a sub-trail (parked in [ideas.md](../../../../../wiki/publictxt/docs/IDEAS.md)); until then it's an ordinary node.

### Rejected

- **Ordered node list in front matter.** The order would live in two places and drift. The cache already gives links in order.
- **Trail IDs stored on nodes.** Same reason; backlinks already answer the question.
- **Content hash as trail ID.** It changes with every edit and would break every reference.
- **Numbered lists only.** The metadata cache doesn't record list type, and renumbering on every reorder is busywork. Bullets are the convention; numbers are tolerated, not required.
- **First link anywhere on the item's first line.** It turned passing mentions like `- Read [[X]] later` into nodes. Requiring the item to start with the link keeps nodes deliberate and lets plain bullets live in a trail.
- **Transitions as paragraphs between nodes.** Clearer in theory, but it needs blank lines around every node, which spreads the rendered note out. Loose bullets (context-notes) do the same job without blank lines.
- **All context owned by a node** (indented under it, "why here" or "why I left"). Real trails put the why before, on and after a node's line; forcing it under one node would mean guessing. The node's own item is its node-context; loose bullets stay with the jump.
- **Explicit node markers** (`[node::1][[X]]`, `#step`). Inline fields aren't in Obsidian's cache, numbers drift on reorder, and every node pays the clutter. A forgotten marker fails as silently as a stray word before the link.
- **One tab per trail** in the sidebar. A dropdown and the timeline replaced it: one trail is active at a time, so the others only need a line each.
- **An Add node command** (append the open note to the active trail). Editing the trail note does the same job, and the "why here" text gets written where it lives.
- **Walk buttons that step node to node only, with the transition highlighted as one block.** Context-notes were read in a lump on arrival, or skipped. Stepping through them reads better, and **Show nodes only** still gives node-to-node.

## Does a plugin earn its place?

A trail note is just a note full of links. The plugin must add something a note can't:

- A walk view: previous and next step while reading a note.
- "Trails through this page" on each note: backlinks filtered to nodes.

If neither gets used every week, the convention alone is enough.

## v0 scope

- **Trail detection:** a note is a trail if its front matter has `type: trail`.
- **Node extraction:** get a trail's ordered nodes from the metadata cache.
- **Sidebar:** a timeline of the active trail ([sidebar-design-2.md](sidebar-design-2.md)): nodes and context-notes in body order, read-only, with the current step highlighted in place. Click a node to open it. A dropdown picks the active trail from the trails through the open note; only one trail is ever active, so it's always clear which trail the buttons follow. The other trails through the note get a line each below the timeline.
- **Walk:** previous and next buttons, always visible at the top of the sidebar, following the active trail. They step through nodes *and* context-notes, so a trail reads in the order it was written. With **Show nodes only** on, they step node to node. That is the only switch: the buttons step through what the timeline shows.
- **New trail:** a command that creates a trail note with front matter and a fresh UUID.
