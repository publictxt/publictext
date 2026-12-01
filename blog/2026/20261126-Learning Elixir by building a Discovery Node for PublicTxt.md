---
aliases:
  - Learning Erlang by building a Discovery Node for PublicTxt
tags:
  - publictxt
  - erlang
  - publictxt-web
  - design
  - dev/planned
  - sticky
  - learning
rating: "4"
---
# 20261126-Learning Elixir by building a Discovery Node for PublicTxt
## Why Elixir now

[PublicTxt](../../wiki/publictxt/PublicTxt.md) v1 (personal storage and publishing) is now working for me day to day, through [my Obsidian Plugins for PublicTxt](../../wiki/publictxt/projects/obsidian-plugins/Obsidian%20Plugins%20for%20PublicTxt.md) and [PublicTxt Pages](../../wiki/publictxt/projects/publictxt-pages/PublicTxt%20Pages.md) for publishing. Community aggregation has already started: the [Obsidian-PublicTxt-Remotes Plugin](../../wiki/publictxt/projects/obsidian-plugins/publictxt-remotes/Obsidian%20PublicTxt%20Remotes%20Plugin.md) pulls in content from subscribed repos on one machine, and community features in PublicTxt-Pages are coming along. The next step is a hosted aggregator that follows repos at scale.

That's also my excuse to learn [Elixir](../../wiki/Computer-Science/Languages/Elixir.md) properly, not through toy exercises but through a project that needs what Elixir/Erlang is good at: lots of small, independent, long-lived things that sometimes fail. I started [PublicTxt](../../wiki/publictxt/PublicTxt.md) in [.NET](../../wiki/publictxt/projects/PublicTxt.net.md) because it was the tool at hand. The aggregator's shape is very [Erlang](../../wiki/Computer-Science/Languages/Erlang.md)/[Elixir](../../wiki/Computer-Science/Languages/Elixir.md)

## The problem

PublicTxt is a decentralised, Git-backed knowledge platform. Each person keeps their notes and bookmarks as plain Markdown in their own Git repo. [CuratedCommons](../../wiki/publictxt/projects/CuratedCommons.md) is the curation layer on top: social bookmarking across many repos.

The stack is free. But following hundreds or thousands of repos, keeping an index fresh and pushing updates to readers is work someone has to run. That's where [PublicTxt Web](../../wiki/publictxt/projects/publictxt-web/PublicTxt%20Web.md) comes in: [a hosted service](../../wiki/publictxt/projects/publictxt-web/PublicTxt%20Web%20Hosting.md) that aggregates, indexes and, potentially, offers convenient paid hosting, without locking anyone in.

## The shape of the solution

In Elixir, every followed repo gets its own process. Each one wakes on a timer, fetches, parses what changed and reports back. If a repo is broken, slow or gone, only its own process crashes, and a supervisor restarts it. Everything else carries on. In most stacks you'd hand-build that isolation; in Elixir/Erlang it's the default.

The pieces:

- **Followers**, one per repo, under a supervisor that restarts them independently.
- **An index process**: the only writer to a fast in-memory table. Readers query the table directly; only writes queue. 
- **A committer** that periodically snapshots the index into a public Git repo.
- **An API and feed layer** for queries and live updates.

see [PublicTxt Aggregator](../../wiki/publictxt/projects/publictxt-web/PublicTxt%20Aggregator.md), [PublicTxt Aggregator - Elixir Design Log](../../wiki/publictxt/projects/publictxt-web/PublicTxt%20Aggregator%20-%20Elixir%20Design%20Log.md)

## Lessons along the way

A few ideas clicked while designing this:

- **Crashes stay local.** Processes share no memory. Links tie fates together on purpose; monitors just let you watch. A room shouldn't die because one user did.
- **Single writer beats locks.** One process owning the index means updates are applied one at a time, so they can't conflict. And because an in-memory table dies with its owner, you give it to a stable process, never a fragile one.
- **Duplicates are a key choice.** Keying bookmarks on a hash of the normalised URL makes repeat updates harmless overwrites, and merging the same resource from many repos is exactly where shared tags start to emerge.
- **Mailboxes have no ceiling.** If followers fire and forget, a busy index drowns. Making them wait for a reply caps each follower at one message in flight. That's backpressure: slowness flows back to the producers.

## The twist: the index as a discovery node

The in-memory index is for speed. But committing a snapshot to a public Git repo turns it into something more: a free, persistent discovery layer. Anyone can clone it and find PublicTxt repos without my server existing at all.

That makes each server just one node. Nodes can follow each other's index repos and trust lists, and discovery spreads without a central registry.

see [PublicTxt Index Repository](../../wiki/publictxt/projects/publictxt-web/PublicTxt%20Index%20Repository.md) and [discovery-index](../../wiki/publictxt/projects/publictxt-web/discovery-index.md)

## Consent and trust

Inclusion is opt-in, plus a list of already-public repos I trust. Public isn't quite the same as consent to aggregation, so nodes should honour an opt-out flag and respect licences. Indexing links and tags is a lighter touch than republishing content.

The trust list itself lives in Git, so others can follow my curation, which makes it [CuratedCommons](../../wiki/publictxt/projects/CuratedCommons.md) for repos. To stop trust from sprawling, following is limited to a hop or two.

## What's next

Theory's done. The first piece of code is a single follower: one Elixir [GenServer](Erlang%20gen_server) polling one repo on a timer. Small, but it's the seed of the whole thing. Phoenix, for the API and live feeds, comes after the core works.

### An Elixir prototype evaluation sprint

- **Goal:** learn OTP hands-on, test whether Elixir suits [PublicTxt Web](../../wiki/publictxt/projects/publictxt-web/PublicTxt%20Web.md), and check how reliable Claude's Elixir output is.
- **Time-box:** about 5 days.
- **How:** build it with Claude Code one module at a time, and read and question each module before moving on.

### Scope

1. `mix new follower --sup`: an app with a top supervisor.
2. A DynamicSupervisor that starts followers.
3. A follower GenServer that polls a repo on a timer, runs `git fetch` and reports changed files. Test with two repos, one of yours and one Agora garden, each behind its own adapter.
4. An index GenServer that owns an ETS table keyed by resource_id. Followers use `call`, so you get backpressure.
5. A committer that writes a JSON snapshot to a local folder on a timer, with no Git push yet.
6. A crash test: point one follower at a bogus repo, then confirm it restarts while the others carry on.

**Out of scope:** real parsing (only paths and front matter tags), Phoenix, Git pushes and ActivityPub.

### Evaluate at the end

- Was it productive?
- Could I review and defend the code?
- Is OTP clicking?