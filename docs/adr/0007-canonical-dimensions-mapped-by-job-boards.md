# ADR-0007: Canonical dimensions mapped by job boards; only stage is required

**Status:** Accepted · **Date:** 2026-12-07

## Context

Every job board has its own category tree. Comparable breakdowns across job boards need common
values, but forcing job boards to collect new data would block participation.

## Decision

The SPEC defines **canonical lists** for dimensions (SPEC §10). Each job board maps its own
categories onto them (`mapping.json`, kept by the job board; unmapped → `other`, unknown →
`unknown`) and declares which dimensions it provides. Only `stage` is required; `job_category`,
`company_size`, `region`, `work_mode` and `seniority` are optional. `job_category` is the
function of the job ad, not the company's industry.

## Alternatives considered

- **Free-form categories per job board**: impossible to merge.
- **All dimensions required**: excludes job boards that lack some data.
- **An external taxonomy (e.g. ISCO)**: groups by skill level rather than function, a poor fit
  for how job boards classify ads.

## Consequences

- Merged reports include only dimensions common to all job boards.
- The canonical lists need review against real job boards (SPEC §16).
