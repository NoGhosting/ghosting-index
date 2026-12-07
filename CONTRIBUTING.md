# Contributing to the NoGhosting Index

Thanks for your interest! The project is at the methodology stage, so feedback from people who
know recruitment (job boards, recruiters, researchers, candidates) is just as valuable as code.

## Ways to contribute

- **Methodology feedback.** Is a definition ambiguous? Would a rule over- or under-count
  ghosting? Open an issue referencing the SPEC section.
- **Test vectors.** A tricky real-world sequence of events that the vectors don't cover yet.
- **Implementations for other stacks.** Implement [SPEC.md](SPEC.md) in your language and check
  it against `test-vectors/`. Let us know, so we can link it.
- **Code** for the reference packages (see [ROADMAP.md](ROADMAP.md)).

## Workflow

1. Open an issue first for anything bigger than a small fix, so we can agree on the approach.
2. Branch off `main`: `feat/short-description`, `fix/short-description`, `docs/short-description`.
3. Keep every commit green: once code exists, `npm run build && npm test` must pass, including
   all test vectors.
4. Open a pull request against `main`.
5. Changing an architecture or methodology decision? Add an [ADR](docs/adr/README.md) in the same
   PR.

## Changing the methodology

[SPEC.md](SPEC.md) is the source of truth; code, test vectors, schema and templates follow it.
A change to the methodology (a definition, a rule, a metric, a constant) must, in one PR:

1. update SPEC.md and bump its version (semver: breaking rule changes bump the minor version in
   0.x),
2. update or add test vectors showing the new behaviour,
3. update the reference implementation so all vectors pass,
4. add or supersede an ADR explaining why.

The methodology constants (14 / 30 days, check-in limit, anonymisation threshold of 20) are fixed
per methodology version. Reports computed with different values cannot be part of the Index.

## Commit messages

We use [Conventional Commits](https://www.conventionalcommits.org/):

```
feat(core): derive broken-promise incidents from timeline_info anchors
fix(report): apply secondary suppression per stage
docs(spec): clarify late replies after an incident
test(vectors): add candidate withdrawal at the final stage
```

Types: `feat`, `fix`, `refactor`, `test`, `docs`, `ci`, `chore`.

## Language

Everything in the repo is in English (code, comments, docs, commit messages). The only exception
is `templates/rodo/`, which ships both Polish and English versions.

## Data and privacy

- **Never commit real candidate data, company names or job board data**, not even anonymised
  samples. Test vectors are synthetic.
- Examples use neutral names (`example-portal`, `company-a`).
- The core package does no I/O and assumes no database. Keep it that way: persistence, delivery
  and auth belong to the job board.

## Questions

Open an issue, or reach out directly: contact details are in the [README](README.md#-built-by).
