# ADR-0011: Approve weights 1/2/3; no combined index when a stage is suppressed

**Status:** Accepted · **Date:** 2026-12-07 · Supersedes [ADR-0006](0006-per-stage-results-and-weighted-index.md)

## Context

ADR-0006 established per-stage results plus a combined index with explicit weights, leaving the
weights (proposal 1/2/3) open. It also inherited the SPEC 0.1.0 rule that a suppressed stage
drops out of the weighted sums and the index is marked incomplete.

That rule has two problems. Example: `applied` 40%, `in_process` 20%, `final` 10% gives an index
of 18%. If `final` is suppressed, the index becomes (40 + 2·20) / 3 = 27%: it looks worse,
although nothing got worse; only the stage with the lowest rate disappeared (a composition
effect). And computing the index anyway from all stages would reveal the suppressed rate,
because the weights and the other rates are public.

## Decision

- The report contains separate results for each stage (always published) and one combined
  index: the weighted average of the per-stage rates, with the weights published alongside.
- The weights are **`applied` 1, `in_process` 2, `final` 3**. They are an editorial decision and
  part of the methodology version.
- If any stage is suppressed, the combined index is **not published** (`value: null`); per-stage
  results are published as usual.

## Alternatives considered

- **1/2/4 or 1/3/5**: a stronger emphasis on the final stage; harder to explain than a linear
  scale, without a measurement-based reason to prefer them.
- **Index from the remaining stages, marked incomplete**: a different quantity under the same
  name (see Context).
- **Index from all stages despite suppression**: breaks anonymisation.

## Consequences

- Small job boards or narrow breakdowns may have no combined index in some quarters.
- Changing weights requires a new methodology version and an ADR.
