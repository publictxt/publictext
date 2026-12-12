---
status: parked
updated: 2026-11-30
tags:
  - web
  - web/app
  - publictxt-web
  - hosting
  - paid-feature
---
# Web Hosting

Part of [PublicTxt Web](PublicTxt%20Web.md).

A hosted service, possibly paid, that gives anyone a [PublicTxt](../../PublicTxt.md) site at `yoursite.publictext.net` (or similar). It's built on the [PublicTxt Web Client](PublicTxt%20Web%20Client.md) and a [PublicTxt Aggregator](PublicTxt%20Aggregator.md), so people can take part without touching Git.

The stack stays free. Hosting sells convenience: no Git, no setup, a domain and an aggregator someone else runs.

## What it's for

An open invitation to build public knowledge together:

- **Build on public text.** Collect from other people's public work into your own site.
- **Make it public.** Where source material isn't publicly owned, rewrite it so its substance lives in a public project.
- **Disagree by forking.** Take what you agree with into a site of your own, in a click, and carry on from there.

## Constraints

All of the [PublicTxt Web principles](PublicTxt%20Web.md#principles) apply. Hosting-specific:

- Every hosted site is a Git repo the owner can export, clone or move to a custom domain at any time.
- Hosted and self-hosted users are peers on the network.
- Copyleft: service code is AGPL-compatible.

## Why parked

Depends on the Web Client (also parked, ADR-0008).

**Unparks when:** the Web Client exists and people without Git are using it.

## Open questions

- [ ] Whose Git: the service's own server, or the user's GitHub/GitLab account through OAuth?
- [ ] What's paid for: hosting, custom domains, private repos, storage, aggregator capacity?
- [ ] Moderation and takedown for hosted sites, since the domain is the service's. Needs a policy plus a POPIA/DMCA-style process.
- [ ] `publictext.net`, `publicwiki.net`, or both for different kinds of site.
- [ ] Private or semi-private repos: in scope for v1 hosting?
