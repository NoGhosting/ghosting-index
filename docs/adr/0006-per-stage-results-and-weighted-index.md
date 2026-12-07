# ADR-0006: Per-stage results plus one combined index with explicit weights

**Status:** Superseded by [ADR-0011](0011-approve-weights-null-index-when-suppressed.md) · **Date:** 2026-12-07

## Context

Ghosting at different stages means different things: after a CV it is common and mildly
harmful, after a final interview it is rare and severe. A single unweighted rate is dominated by
the `applied` stage, where volumes are highest. Yet the public needs one headline number.

## Decision

The report contains **separate results for each stage** (always published) and **one combined
index**: a weighted average of the per-stage rates, with the **weights published alongside**.
The weights are an editorial decision, not a measurement result (SPEC §9.3). The initial
proposal is `applied` 1, `in_process` 2, `final` 3, pending approval (SPEC §16).

## Alternatives considered

- **Per-stage results only**: precise, but no headline number for publication.
- **Single pooled rate**: dominated by stage volumes; not comparable across job boards with
  different funnels.
- **Hidden or data-driven weights**: harder to explain and to criticise openly.

## Consequences

- Averaging rates (not counts) makes the index independent of each job board's funnel shape.
- Changing weights changes the index; weights are therefore part of the methodology version.
