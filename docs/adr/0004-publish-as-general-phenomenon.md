# ADR-0004: Publish as a general phenomenon, defer company recognitions

**Status:** Accepted · **Date:** 2026-12-07

## Context

Data about ghosting is naturally tempting to turn into a company ranking. That would make job
boards reluctant to take part (their customers are the companies), invite legal disputes, and
shift attention from the phenomenon to individual employers.

## Decision

Results are published only as a **general phenomenon**: scale, distribution by stage and
category, consequences. No rankings, no naming of companies. A purely positive list of companies
that ghost the least (`recognitions`) is **deferred** until the study is widely known
(SPEC §15).

## Alternatives considered

- **Public "worst offenders" list**: maximum media impact, but kills job board participation.
- **Positive list from the start**: still raises the question "who is not on the list?" before
  the study has credibility.

## Consequences

- Reports never contain company identifiers or names (enforced in SPEC §11).
- Recognitions will need their own methodology (minimum volume, Wilson lower bound, company
  consent rules) and a new ADR when picked up.
