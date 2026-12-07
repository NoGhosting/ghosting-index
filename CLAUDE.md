# CLAUDE.md

Repository `noghosting/ghosting-index` (GitHub organization `noghosting`, MIT license, **public repo**).
Building blocks for job boards that want to measure candidate ghosting: how often, and at which
recruitment stage, candidates are left without an answer.

**[SPEC.md](SPEC.md) is the source of truth.** Code, test vectors, schema and templates must match
it. If code and SPEC diverge, do not silently change the methodology: point out the mismatch and
propose a fix to either the SPEC or the code.

Repo docs: [README.md](README.md) (overview, status), [ROADMAP.md](ROADMAP.md) (status per item;
update it when a stage is finished), [CONTRIBUTING.md](CONTRIBUTING.md) (workflow, methodology
change process), [docs/adr/](docs/adr/README.md) (reasoning behind decisions). A change to a
settled decision or a methodology rule comes with a new or superseding ADR.

## Language

- **Everything in the repo is in English**: code, identifiers, comments, docs (README, SPEC,
  CLAUDE.md), test vectors, schema, commit messages.
- The only exception: `templates/rodo/` ships both PL and EN versions, because the templates are
  meant for Polish candidates and job boards.
- Conversation with the owner in chat is in Polish.

## Model and responsibilities (settled decisions)

These decisions are settled (reasoning in `docs/adr/`). Do not challenge them without a
concrete reason; if you have one, say so explicitly instead of changing the approach.

- **"Like Firebase/FirebaseUI" model:** we ship building blocks (logic, hooks, UI examples).
  The job board implements and wires everything itself: database, auth, RLS, message delivery.
- **The job board is the data controller.** NoGhosting takes no responsibility for the data flow.
  Library code does no I/O, sends nothing, and assumes no particular database.
- **NoGhosting receives only an aggregated JSON report** (a file to start with, no endpoint).
  The NoGhosting Index is built from job boards' reports.
- **Results are published only as a general phenomenon**, without naming companies. Company
  recognitions (positive list) are deferred (SPEC, section 15). Do not implement them.
- **The 14/30-day clock resets on EVERY piece of process information from the company**
  (including "decision next week"), not only on a stage change.
- **Stage is tracked separately** (`applied` / `in_process` / `final`) to weigh severity:
  ghosting at `final` is the most severe, after sending a CV (`applied`) the least.
- **Incidents only on explicit confirmation** by the candidate (`no_contact` to the day-30
  check-in). Candidate non-response is recorded and reported (`response_rate`), never
  interpreted as ghosting or as contact.
- **A late reply never removes an incident**: it is recorded as a qualifier (`late_reply_rate`,
  day-60 follow-up check-in); late closures don't count towards `closure_rate`.
- **Report:** separate results per stage + one combined index with explicit weights 1/2/3;
  the index is `null` when any stage is suppressed.
- **Categories:** job boards map their job categories to canonical lists. Dimensions other than
  stage are optional.
- Methodology constants (14 / 30 days, check-in limit, anonymisation threshold of 20) live in the
  SPEC; do not make them configurable in a way that would let a job board change them in a report
  submitted to the Index.

## First partner

A job ads aggregator. Stack: React + TypeScript + Supabase (Edge Functions on Deno) + Postgres.
This sets priorities (ESM, Deno compatibility via `npm:`, a Supabase example).

**Never put the partner's name anywhere in the repo**: not in code, comments, examples, tests,
docs or commit messages. Use neutral names in examples (e.g. `example-portal`).

## Working rules

- **The owner does git.** Forbidden: `commit`, `push`, `merge`, `checkout`, `switch`, `add`,
  `reset`, `stash`, `rebase` and anything else that changes repo state. Read-only git only
  (`status`, `diff`, `log`, `show`, `blame`).
- **At the end of each stage**, propose a Conventional Commits message (`feat:`, `docs:`, `test:`,
  `chore:` …) with a `Co-Authored-By` line.
- **Stages in order, pausing for the owner's approval** after each one. Do not start the next
  stage without approval.
- **Talk in prose**, not choice forms. Describe questions and options in plain text.
- **Libraries:** check current documentation (e.g. Context7) before using an API; do not rely on
  memory.

## Stage plan

1. CLAUDE.md.
2. Open questions from SPEC section 16 (weights 1/2/3, day-60 check-in, limit of 8 check-ins /
   180 days, `job_category` list) → update SPEC.
3. `test-vectors/`: JSON cases (events + `now` → expected state, stage, incidents, check-in
   schedule), incl. "final interview → decision next week → 30 days of silence" (broken promise),
   candidate withdrawal, late reply after an incident, check-in limit; aggregation sets covering
   the threshold of 20 and secondary suppression.
4. Monorepo (npm workspaces) + package `@noghosting/ghosting-index`: pure TypeScript, zero runtime
   dependencies, zero I/O, ESM, runs in the browser, Node and Deno (`npm:`).
   API: `deriveState(events, now)`, `dueCheckIns(applications, now)`, `applyAnswer`,
   `buildReport(records, opts)`. TDD: tests against `test-vectors/` first.
5. Subpath `/server`: `signAnswerLink` / `verifyAnswerLink` (HMAC via WebCrypto) for
   "one click, no login" links.
6. `@noghosting/react`: headless hooks (`useApplyPrompt`, `useCheckIn`, `useTracker`) + example
   components to copy.
7. `schema/report.schema.json` and `templates/rodo/` (PL/EN: consent checkbox for the voluntary
   check-ins, privacy-notice excerpt, retention recommendations; marked as templates to be
   reviewed by a lawyer).
8. `examples/supabase/` as an illustration (not a guaranteed deliverable): events table, edge
   function with the schedule.

## Technical rules (stages 4+)

- `@noghosting/ghosting-index`: no runtime dependencies, no `Date.now()` in logic (time is always
  passed in as `now`), no Node-specific APIs (`Buffer`, `fs`, Node `crypto`). Crypto only via
  WebCrypto (`globalThis.crypto.subtle`).
- Application state is derived from events (`deriveState`), never stored as the source of truth.
- The reference implementation MUST pass all `test-vectors/` in CI.
