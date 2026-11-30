Dated exploration for [PublicTxt Web](../PublicTxt%20Web.md). Entries are append-only.

- When an idea settles, promote it: decisions go to an ADR, contracts to `spec/`, and current design to the component page.
- Then mark the entry `promoted → <link>`.

## Entry format

```
## YYYY-MM-DD — <topic>
Context:   why this came up
Options:   what was considered
Leaning:   current preference + reason
Open:      what would change the leaning
Promoted:  → ADR / spec / page (when settled)
```

## Entries

| Date | Topic | Status |
| --- | --- | --- |
| 2026-11 | [Aggregator in Elixir: process-per-repo, single-writer index, committed snapshots](PublicTxt%20Aggregator%20-%20Elixir%20Design%20Log.md) | Open: promote the design to [PublicTxt Aggregator](../PublicTxt%20Aggregator.md); decisions to ADRs after the spike |
| 2026-11 | Committed indexes vs ADR-0003 | Open: needs an ADR |
| 2026-11 | Node federation: following index repos and trust lists, hop limit | Open: needs `spec/consent-and-trust.md` |
