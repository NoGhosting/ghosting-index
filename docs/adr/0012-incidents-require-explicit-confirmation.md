# ADR-0012: Ghosting incidents require explicit confirmation by the candidate

**Status:** Accepted · **Date:** 2026-12-07

## Context

In SPEC 0.1.0 an incident occurred after 30 days without reported process information,
regardless of whether the candidate answered the check-ins. Inactive candidates (who simply stop
answering) would then be counted as ghosted. Automatically attributing a result to silence of
the candidate would be the easiest way to discredit the whole study.

## Decision

- A ghosting incident is counted **only when the candidate explicitly confirms** that the company
  has not contacted them: a `no_contact` answer to the day-30 `confirmation` check-in (within its
  30-day answer window), or a self-report with a contact date later than anchor + 30 days.
- The incident is dated anchor + 30 days, even if confirmed later.
- **Not answering is recorded, never interpreted.** The application is `awaiting_confirmation`
  and, without an answer by day 60, closed as `no_response`. Its cycle result is unknown and it
  is excluded from the numerator and denominator of the stage.
- The share of answered confirmation check-ins is reported as `response_rate`.
- Reports are generated no earlier than 60 days after the period ends, so all confirmation (and
  follow-up) windows for incidents dated in the period have closed.

## Alternatives considered

- **Count silence of the candidate as ghosting** (0.1.0): overstates ghosting; indefensible in
  public.
- **Count silence of the candidate as no ghosting**: understates ghosting just as arbitrarily.
- **Impute results from responding candidates**: a statistical assumption the public cannot check.

## Consequences

- Published rates are based only on explicit answers; the method errs towards under-counting.
- Low `response_rate` is visible and becomes a quality signal for a job board's implementation
  (message timing, one-click links).
- Results are available later (≥ 60 days after the quarter).
