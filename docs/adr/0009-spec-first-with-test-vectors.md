# ADR-0009: Spec first, conformance via language-agnostic test vectors

**Status:** Accepted · **Date:** 2026-12-07

## Context

Job boards run different stacks; not all can use a TypeScript package. Reports are only
comparable if every implementation applies the same rules.

## Decision

[SPEC.md](../../SPEC.md) is the source of truth. Conformance is defined by `test-vectors/`: JSON
files with events and `now` → expected state, stage, incidents and check-in schedule, plus
aggregation sets → expected report. The reference packages pass all vectors in CI. Methodology
constants (14 / 30 days, check-in limit, threshold of 20) are fixed per methodology version and
must not be changed in reports submitted to the Index.

## Alternatives considered

- **Reference implementation as the definition**: ties the methodology to one language and makes
  bugs normative.
- **Prose-only SPEC**: ambiguities surface only after reports diverge.

## Consequences

- Every methodology change updates the SPEC, the vectors and the implementation together.
- Implementations in other languages can claim conformance without NoGhosting reviewing them.
