# ADR-0008: Derive application state from events

**Status:** Accepted · **Date:** 2026-12-07

## Context

The methodology will evolve while data is being collected. If job boards stored the computed
state (e.g. `ghosted`), every rule fix would require a data migration in each job board's
database, done differently by each.

## Decision

Job boards store **events** (application, check-in sent, answer, self-report). The current state
is **derived**: `deriveState(events, now)` returns state, stage, incidents and the check-in
schedule. Stored state, if any, is only a cache.

## Alternatives considered

- **Stored state machine**: simpler queries, but rule changes need migrations and are hard to
  apply consistently across job boards.

## Consequences

- A new methodology version is applied by upgrading the package and recomputing.
- `now` is always an explicit input, which makes the logic deterministic and testable.
- Job boards that need fast queries (e.g. "who gets a check-in today") may cache derived state,
  refreshed from events.
