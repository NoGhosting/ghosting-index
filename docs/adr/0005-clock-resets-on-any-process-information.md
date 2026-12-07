# ADR-0005: Clock resets on any process information; stage tracked separately

**Status:** Accepted · **Date:** 2026-12-07

## Context

A recruitment process can be slow without being ghosting: "the decision will come next week" is
communication. Counting only stage changes would label slow but communicative processes as
ghosting. At the same time, silence after a final interview hurts far more than silence after
sending a CV.

## Decision

- The 14/30-day clock runs from the **anchor**, the moment of the most recent process
  information, and **resets on every piece of process information** from the company (including
  timeline information such as "decision next week"), not only on a stage change.
- An automatic "we received your CV" is not process information.
- The **stage** (`applied` / `in_process` / `final`) is tracked separately, to attribute
  incidents and weigh their severity (ADR-0006).
- An incident whose anchor was timeline information is a **broken promise**.

## Alternatives considered

- **Reset only on stage change**: simpler, but overstates ghosting in slow, communicative
  processes.
- **Fixed deadline from the application date**: ignores how long processes legitimately take.

## Consequences

- Candidates must report process information, not only stage changes; check-in answers include
  `timeline_info`.
- Broken promises become measurable (`broken_promise_rate`).
- When information is reported in a check-in answer, its real date is unknown; the anchor is the
  answer time, a known bias that under-counts ghosting (SPEC §6).
