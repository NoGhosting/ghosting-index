# ADR-0013: Follow-up check-in at day 60; a late reply never removes an incident

**Status:** Accepted · **Date:** 2026-12-07

## Context

In SPEC 0.1.0 automatic check-ins stopped after an incident. A company that replied on day 45
was only noticed if the candidate came back to the tracker on their own, so `late_reply_rate`
would be strongly underestimated. The 0.1.0 state diagram also made `ghosted` both terminal and
able to return to `active`.

## Decision

- One `follow_up` check-in is sent at day 60 since the anchor, only after a confirmed incident.
  It counts towards the check-in limit.
- A late reply (any process information after an incident) **does not remove the incident**.
  Thirty days of silence is ghosting, and a late reply shows a weak feedback loop rather than its
  absence. Late replies are reported as a qualifier of incidents (`late_reply_rate`).
- A late rejection or offer closes the application but does **not** count towards
  `closure_rate`.
- After a late `next_stage` / `timeline_info` the application returns to `active` with a new
  anchor; a later cycle can produce another incident. Per-stage rates count "≥1 incident", so
  nothing is double-counted.
- `ghosted` is a non-terminal state; `ghosted_final` is terminal (follow-up answered with
  `no_contact`, or not answered within 30 days).

## Alternatives considered

- **Rely only on self-reports**: no extra message, but `late_reply_rate` measures mostly the
  candidates who come back on their own.
- **Treat a late reply as cancelling the incident**: contradicts the published definition and
  rewards companies for replying after 30+ days.

## Consequences

- One extra message per confirmed incident.
- The publication can distinguish "ghosted, the company replied late" from "ghosted, never
  replied".
