# ADR-0003: Only aggregated reports leave the job board

**Status:** Accepted · **Date:** 2026-12-07

## Context

The Index needs data from many job boards, but collecting raw events would make NoGhosting a
recipient of personal data (ADR-0002) and would expose company-level detail.

## Decision

NoGhosting receives only an **aggregated JSON report** per job board and period (SPEC §12),
anonymised per SPEC §11 (threshold of 20, secondary suppression, rounding, no identifiers, no
company names, no event dates, no free text). To start with, the report is a **file**; there is
no submission endpoint. The NoGhosting Index is computed from these reports.

## Alternatives considered

- **Pseudonymised event-level data**: more analytical freedom, but still personal data under the
  GDPR and re-identifiable at small job boards.
- **Submission endpoint from day one**: unnecessary infrastructure for a quarterly cadence with a
  handful of job boards.

## Consequences

- Cross-job-board analysis is limited to what the report contains; new metrics require a new
  report schema version.
- Merging reports is only possible on dimensions common to all job boards.
- An endpoint can be added later without changing the report format.
