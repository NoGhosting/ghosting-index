# ADR-0014: Check-in limit of 10 per application and 180 days

**Status:** Accepted · **Date:** 2026-12-07

## Context

SPEC 0.1.0 limited check-ins to 8 per application and 180 days. In a process where the company
keeps the candidate informed, but no more often than every 14 days, every cycle costs one
check-in, so 8 check-ins run out around day 112. The application would then be closed as
`expired` although it is a model case of no ghosting, and its closure would be lost.

## Decision

- At most **10 check-ins** per application (all kinds together), and **no check-in is sent later
  than 180 days** after the application. Answers to check-ins already sent are accepted within
  their 30-day window.
- When a check-in is due but cannot be sent: `active` → `expired`; `ghosted` → `ghosted_final`
  with late reply unknown.
- Both values are provisional for 0.x and will be reviewed after the first full quarter of real
  data.

## Alternatives considered

- **Keep 8**: cuts off long, communicative processes.
- **Time limit only**: no hard cap on messages if a job board's implementation misbehaves.

## Consequences

- At most 10 messages per application, roughly matching one check-in every 14–18 days over 180
  days.
- Expiry rules are explicit and testable in the test vectors.
