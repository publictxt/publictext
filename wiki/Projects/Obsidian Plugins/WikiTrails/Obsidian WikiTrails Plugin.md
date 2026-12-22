---
aliases:
  - WikiTrails Obsidian Plugin
tags:
  - idea
  - sticky
  - obsidian
  - plugin
  - wiki
  - publictxt
rating: "4"
bookmark: https://github.com/jaysen/obsidian-wikitrails
fork_remote: txt
fork_repo: https://github.com/jaysen/txt
fork_source: obsidian://open?vault=txt&file=wiki%2FProjects%2FWikiTrails%2FObsidian%20WikiTrails%20Plugin.md
fork_path: wiki/Projects/WikiTrails/Obsidian WikiTrails Plugin.md
fork_branch: master
fork_commit: 9f48d9e6910e980b52ea90167cea50c5fdc78ef0
fork_blob: 4eb0a8f97a0d6e4fa9981b5f99565a84f08a719c
fork_date: 2026-12-22T16:54:09+02:00
---
see the [WikiTrails Idea](WikiTrails%20Idea.md)
repo at https://github.com/jaysen/obsidian-wikitrails

# Wiki trails
A plugin for [Obsidian](https://obsidian.md) that records paths through your notes.

## What it does

### Purpose
- A trail is a path through notes in an Obsidian vault. A trail shows the sequence in which you read the notes. A trail also tells why each note caused you to go to the next note.

### Trail
- A trail is a usual Markdown note. The text of the note is the only source of data for the trail.
- The front matter of a trail contains `type: trail`. The front matter also contains an ID and some other data. The front matter does not contain the nodes.

### Nodes
- A node is a bullet at the top level that starts with a link. The link can be a `[[wikilink]]` or a Markdown link to a note, such as `[text](Note.md)`. The link points to the note for that node.
- A bullet that starts with other text is not a node. A nested bullet is not a node.
- The nodes of a trail come in the sequence in which they are written in the text.
- Each other link in the text is a reference. A reference is not a node.

### Node-context and context-notes
- Node-context is the text after the link on a node's line, and the bullets below the node. When you move a node, its node-context moves with it.
- Context-notes are the bullets and text between nodes. They tell why you went from one node to the next.
- When you arrive at a node, the plugin shows the context-notes since the previous node and then the node-context. This is the transition.

### Intro and outro
- You can write an intro before the first node. The intro tells what the trail is about.
- You can write an outro after the last node. The intro and the outro can be bullets.

### Example

```markdown
---
type: trail
id: 7a2e…
date: 2026-12-08
---
- How the wiki trails idea came together, from a lost chat log to a plugin.
- [[conversation-trails]] - Start here. Chat logs kept reasoning that my notes lost.
- the discussion turned to prior art
- [[As We May Think]] - Bush named this in 1945: the Memex's associative trails. Nobody built it.
- [[WikiTrails Idea]] It comes together.
	- The "publish the process" angle is from [[Working with the garage door up]].
- what comes next:
	- write three more trails by hand
```

- This trail has three nodes: 
	- `conversation-trails`, 
	- `As We May Think` and 
	- `WikiTrails Idea`.
-  `Working with the garage door up` is a reference. 
- The first bullet is the intro. The bullet "what comes next" is the outro. "Start here…", "Bush named…" and the nested bullet are node-context. "the discussion turned to prior art" is a context-note.

### Relation between notes and trails
- A note can be in many trails. A note does not contain data about its trails. To find the trails for a note, the plugin uses the backlinks of the note. It keeps only the backlinks from trail notes.

### Plugin functions
- The plugin has a sidebar. It shows the active trail as a timeline: its nodes and context-notes in order, with the current step highlighted. Click a node to open its note. A dropdown picks the active trail from the trails that go through the open note; the other trails are listed below the timeline.
- The "Previous" and "Next" buttons move you along the active trail, one step at a time. The "Go to next step" and "Go to previous step" commands do the same, so you can bind hotkeys to them.
- To add a note to a trail, edit the trail note: the pencil button in the sidebar opens it.
- Use the "Create new trail" command to make a new trail note.

## Install manually

- Copy `main.js`, `manifest.json` and `styles.css` to `<Vault>/.obsidian/plugins/<plugin-id>/`.
- Reload Obsidian, then enable the plugin in **Settings → Community plugins**.

## Development

Requires Node.js 18 or later.

```bash
npm i          # install dependencies
npm run dev    # build in watch mode
npm run build  # production build
npm run lint   # ESLint, with Obsidian's rules
```

### A GitHub Action lints every commit.

- Why this exists: [docs/idea.md](../../../community/obsidian-wikitrails/docs/idea.md)
- Design decisions: [docs/design.md](../../../../community/txt/community/obsidian-wikitrails/docs/design.md)
- Parked ideas and open questions: [docs/ideas.md](../../../publictxt/docs/IDEAS.md)
- Plan: [docs/plan.md](../../../community/obsidian-wikitrails/docs/plan.md)
- Releasing, funding URLs and the template's other notes: [docs/Obsidian-template-readme.md](../../../community/obsidian-wikitrails/docs/Obsidian-template-readme.md)
- Obsidian API: <https://docs.obsidian.md>
