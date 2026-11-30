---
status: active
updated: 2026-11-30
aliases: [Aggregator, Discovery Node, Beacon, Discovery Service]
---
# PublicTxt Aggregator

Part of [PublicTxt Web](PublicTxt%20Web.md).

A server that follows many content repos (PublicTxt and other Git-backed knowledge commons), keeps a fast in-memory index of their bookmarks, tags and pages, and commits snapshots of that index to an [PublicTxt Index Repository](PublicTxt%20Index%20Repository.md).

The aggregator is the **engine**; the index repo is the **durable output**. Discovery keeps working from the last committed index repos even when no aggregator is running.

```
content repos ──git fetch──► Aggregator (followers → in-memory index) ──commit──► index repo
                                   │
                                   └── API / live feeds ──► clients
```

## Responsibilities

- Follow source repos: fetch on a schedule (or webhook) and detect what changed.
- Parse changed files into index records using the [spec's](../../docs/spec/publictxt-spec.md) Document model: paths, front matter, tags, links and bookmarks.
- Merge records from many repos by `resource_id`. Shared tags emerge here.
- Serve queries and live feeds to clients.
- Commit snapshots in the [Discovery Index](../../spec/discovery-index.md) format.
- Enforce consent: opt-in, the trust list and opt-out flags.

**Not its job:** hosting or editing user content, or republishing full page bodies (metadata, links and tags only, unless the licence and consent allow more).

## Design (current)

One process per followed repo. Failures stay local. A single writer owns the index.

| Piece | Role | Notes |
| --- | --- | --- |
| Follower supervisor | DynamicSupervisor; starts and restarts followers independently | A broken repo only crashes its own follower |
| Follower | GenServer per repo; timer → `git fetch` → diff → report | Uses `call` to the index (backpressure); a call timeout is an expected error → back off, don't crash |
| Source adapter | Per source type: PublicTxt, Agora garden, … | Maps source formats into the index model |
| Index | GenServer owning an ETS table keyed by `resource_id` | Single writer; readers query ETS directly; rebuilt from the index repo on restart |
| Committer | On a timer, writes a deterministic snapshot and commits it if anything changed | No diff, no commit |
| API / feeds | Phoenix: query API, live updates, later ActivityPub | After the core works; format-neutral JSON so any client can use it |

Detail and reasoning: [design log](design-log/README.md).

## Sources

- PublicTxt content repos (opt-in or trust-listed)
- Other Git-stored knowledge commons, starting with Flancian's Agora gardens
- Other index repos (federation: see [PublicTxt Index Repository](PublicTxt%20Index%20Repository.md))
- Later, possibly: service connectors (Hypothesis, Raindrop) via adapters

## Consent and trust

- Inclusion is **opt-in**, or the repo appears on the trust list (already-public repos the operator vouches for).
- The aggregator honours an **opt-out flag** in the source repo (format: `spec/consent-and-trust.md`, todo) and respects licences.
- The trust list is published in the index repo, so others can follow the curation ([CuratedCommons](../../projects/CuratedCommons.md) for repos).
- Transitive following stops after 1–2 hops.

## Constraints (to quantify)

- Git host rate limits: use conditional fetches (`git ls-remote` before `fetch`), backoff and per-host budgets; prefer webhooks where they're available.
- Initial scale target: TBD (for example 1,000 repos at a 15-minute poll interval on one small VM).
- Snapshot frequency vs index repo growth: TBD.

## Open questions

- [ ] Finalise the [Discovery Index](../../spec/discovery-index.md) format before building the committer.
- [ ] Opt-out flag location and semantics.
- [ ] Canonical repo URL form (spec §13.2). It's the repo key everywhere.
- [ ] Multi-author community repos: authorship resolution (front matter → manifest → commit author).
- [ ] Stack: Elixir vs .NET/F#. Decide after the Elixir spike and record it as an ADR.
- [ ] Threat model: spam repos, trust-list poisoning, malicious Markdown.

## Status

Elixir prototype spike in progress (about 5 days): supervisor, followers, ETS index, local JSON snapshot, crash test. Out of scope for now: real parsing, Phoenix, Git push and ActivityPub.
