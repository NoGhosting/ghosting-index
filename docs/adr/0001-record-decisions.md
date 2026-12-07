# ADR-0001: Record decisions

**Status:** Accepted · **Date:** 2026-12-07

## Context

The NoGhosting Index is a methodology plus building blocks, published openly. Job boards,
researchers and contributors will question its rules ("why 30 days?", "why not count candidates
who stop answering?"). The SPEC states the rules but has no room for the reasoning and the
rejected alternatives.

## Decision

Keep decision records in `docs/adr/`, in a short format (context, decision, alternatives,
consequences), covering both methodology and architecture. Accepted records are immutable;
changes come as superseding records. Decisions made before this ADR are recorded retroactively
(ADR-0002 to ADR-0010).

## Alternatives considered

- **Only SPEC.md / CLAUDE.md**: the SPEC must stay normative and short; reasoning and history
  would bloat it.
- **GitHub Discussions or wiki**: not versioned with the SPEC and the code.

## Consequences

- Methodology-changing PRs carry an ADR, so reviews discuss the decision, not just the wording.
- `CLAUDE.md` keeps one-line summaries and links here for the reasoning.
