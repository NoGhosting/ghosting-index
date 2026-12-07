# ADR-0002: Ship building blocks; the job board is the data controller

**Status:** Accepted · **Date:** 2026-12-07

## Context

Measuring ghosting requires asking candidates about their applications over weeks. That means
storing personal data, sending messages and handling consent. Job boards already have candidate
accounts, databases, auth and messaging, and they differ widely in stack.

## Decision

Follow a "Firebase / FirebaseUI" model: NoGhosting ships building blocks (methodology, pure
logic, headless hooks, example UI). The job board implements and wires everything itself:
database, auth, access policies (e.g. RLS), message delivery. **The job board is the data
controller**; NoGhosting takes no responsibility for the data flow and never receives personal
data.

## Alternatives considered

- **Hosted NoGhosting service** (job boards send events, we run check-ins): NoGhosting becomes a
  processor of candidate data, needs DPAs with every job board and a production service to run.
  Too heavy for a study, and a harder sell to job boards.
- **Full drop-in app**: would have to adapt to every stack and auth system; job boards prefer
  owning their UX.

## Consequences

- Library code does no I/O and assumes no database.
- Each job board does more integration work; examples and templates (Supabase, GDPR) reduce it.
- Data quality depends on each job board's implementation, hence the test vectors (ADR-0009).
