# Decision Records

Short records of significant decisions: the context, the decision, the alternatives we rejected,
and the consequences. They explain *why* the methodology and the code look the way they do.
In this project the methodology is the product, so methodology decisions are recorded here too,
not only technical ones.

## Rules

- One decision per file: `NNNN-short-title.md`, numbered in order.
- Records are not rewritten once accepted. To change a decision, add a new ADR that
  **supersedes** the old one and update the old one's status.
- A pull request that changes a methodology rule or an architecture principle adds or supersedes
  an ADR. See [CONTRIBUTING.md](../../CONTRIBUTING.md).
- Template: [`0000-template.md`](0000-template.md).

Status values: `Proposed` · `Accepted` · `Superseded by ADR-NNNN` · `Deprecated`.

## Index

| # | Decision | Status |
|---|---|---|
| [0001](0001-record-decisions.md) | Record decisions | Accepted |
| [0002](0002-building-blocks-job-board-is-data-controller.md) | Ship building blocks; the job board is the data controller | Accepted |
| [0003](0003-only-aggregated-reports-leave-the-job-board.md) | Only aggregated reports leave the job board | Accepted |
| [0004](0004-publish-as-general-phenomenon.md) | Publish as a general phenomenon, defer company recognitions | Accepted |
| [0005](0005-clock-resets-on-any-process-information.md) | Clock resets on any process information; stage tracked separately | Accepted |
| [0006](0006-per-stage-results-and-weighted-index.md) | Per-stage results plus one combined index with explicit weights | Superseded by ADR-0011 |
| [0007](0007-canonical-dimensions-mapped-by-job-boards.md) | Canonical dimensions mapped by job boards; only stage is required | Accepted |
| [0008](0008-derive-state-from-events.md) | Derive application state from events | Accepted |
| [0009](0009-spec-first-with-test-vectors.md) | Spec first, conformance via language-agnostic test vectors | Accepted |
| [0010](0010-pure-runtime-agnostic-core.md) | Pure, zero-dependency, runtime-agnostic core package | Accepted |
| [0011](0011-approve-weights-null-index-when-suppressed.md) | Approve weights 1/2/3; no combined index when a stage is suppressed | Accepted |
| [0012](0012-incidents-require-explicit-confirmation.md) | Ghosting incidents require explicit confirmation by the candidate | Accepted |
| [0013](0013-follow-up-check-in-late-reply-keeps-incident.md) | Follow-up check-in at day 60; a late reply never removes an incident | Accepted |
| [0014](0014-check-in-limit-10-and-180-days.md) | Check-in limit of 10 per application and 180 days | Accepted |

Source of truth for the rules themselves: [SPEC.md](../../SPEC.md).
