# ghosting-index

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

> **Status: Draft.** The methodology ([SPEC.md](SPEC.md), v0.2.0) is under review; the reference
> implementation is being built. Looking for **job boards to join the first edition** of the
> NoGhosting Index. [See below ↓](#-job-boards-join-the-first-edition)

Open-source building blocks for job boards that want to measure **candidate ghosting**: how often,
and at which recruitment stage, candidates are left without an answer.

The job board runs the study on its own infrastructure and remains the data controller.
NoGhosting provides the methodology and the code, and receives only an **aggregated report with no
personal data**. Reports from many job boards make up the **NoGhosting Index**, published as a
general phenomenon, never naming companies.

---

## 🤝 Job boards: join the first edition

The first edition of the Index is being shaped together with the job boards that take part.

**Job boards that join now get, free of charge:**

- ✅ Help mapping your job categories and application flow onto the methodology
- ✅ Hands-on support integrating the building blocks into your stack, done personally by the author
- ✅ Your own quarterly results (per stage, per category) before the Index is published
- ✅ A say in the open methodology questions ([SPEC §16](SPEC.md#16-open-questions))

**In return:** an aggregated quarterly report in the [standard format](SPEC.md#12-report), and
honest feedback.

👉 **Interested?** See [Contact](#-built-by) below or visit [noghosting.org](https://noghosting.org).

---

## The problem

Candidates apply, go through interviews, hear "we'll get back to you next week", and then nothing.
Everyone knows ghosting happens, but nobody can say how often, at which stage, or whether it is
getting better. Surveys measure perception; job boards see the applications but not what happens
after the candidate clicks "apply".

## How it works

1. **The candidate declares the application.** After "apply at source", the job board asks
   "Did you send your application?" with a separate, unticked checkbox to join the study.
2. **Short check-ins.** At day 14 and day 30 since the last information from the company, the
   candidate gets a one-click question: "Has the company contacted you?" (signed link, no login).
3. **Any process information resets the clock**, including "decision next week", not only a stage
   change. The stage (`applied` / `in_process` / `final`) is tracked separately.
4. **30 days of silence, confirmed by the candidate = a ghosting incident** at the current stage.
   A candidate who doesn't answer is recorded as a non-response, never counted either way.
   Silence after the final interview weighs more than silence after sending a CV.
5. **Follow-up at day 60.** Did the company reply late? A late reply is recorded, but it does not
   undo the ghosting.
6. **Quarterly report.** The job board computes an aggregated report (per-stage rates, a combined
   index with explicit weights, feedback-loop metrics), applies anonymisation thresholds, and sends
   it to NoGhosting as a JSON file.

Full rules, definitions and denominators: **[SPEC.md](SPEC.md)**.

## Principles

- **The job board is the data controller.** Like Firebase and FirebaseUI: we ship building blocks
  (logic, hooks, UI examples); the job board owns the database, auth, access policies and message
  delivery.
- **Only aggregates leave the job board.** No candidate, application or company identifiers, no
  company names, no individual event dates, no free text.
- **No naming and shaming.** Results are published as a general phenomenon: scale, stages,
  categories, consequences. No rankings.
- **Biased low, not high.** Where the method has to guess, it errs towards *under*-counting
  ghosting.
- **Spec first.** Any job board on any stack can implement [SPEC.md](SPEC.md) and check itself
  against shared test vectors.

## What's in this repo

| Part | | Status |
| --- | --- | --- |
| [SPEC.md](SPEC.md) | Technology-agnostic methodology: data model, schedule, metrics, anonymisation, report format | 🚧 draft 0.2.0 |
| `test-vectors/` | JSON fixtures (events + `now` → expected state; aggregation sets → expected report) for checking any implementation | 🔜 |
| `@noghosting/ghosting-index` | Pure TypeScript core: zero dependencies, zero I/O, ESM. Runs in the browser, Node and Deno (Supabase Edge Functions) | 🔜 |
| `@noghosting/ghosting-index/server` | Signed "one click, no login" answer links (HMAC via WebCrypto) | 🔜 |
| `@noghosting/react` | Headless hooks (`useApplyPrompt`, `useCheckIn`, `useTracker`) + example components to copy | 🔜 |
| `schema/report.schema.json` | JSON Schema of the report | 🔜 |
| `templates/rodo/` | GDPR templates (PL/EN): consent checkbox, privacy-notice excerpt, retention recommendations | 🔜 |
| `examples/supabase/` | Illustration: events table and a scheduling Edge Function | 🔜 |

Priorities and order: **[ROADMAP.md](ROADMAP.md)**. Why it's built this way:
[decision records](docs/adr/README.md).

## Architecture

```
┌──────────────────────── Job board (data controller) ────────────────────────┐
│                                                                             │
│   UI (modal, tracker, check-in screens)      Backend (DB, schedule, mail)   │
│        │ @noghosting/react (optional)              │                        │
│        └──────────────┬────────────────────────────┘                        │
│                       ▼                                                     │
│        @noghosting/ghosting-index   deriveState · dueCheckIns ·             │
│        (pure logic, no I/O)         applyAnswer · buildReport               │
│                                                                             │
└──────────────────────────────────┬──────────────────────────────────────────┘
                                   │ aggregated JSON report (quarterly)
                                   ▼
                     NoGhosting → NoGhosting Index (general phenomenon)
```

## Key concepts

- **Process information**: any contact from the company about the application (invitation,
  moving forward, timeline information, rejection, offer). An automatic "we received your CV"
  does not count.
- **Anchor**: the moment of the latest process information; the 14/30-day clock runs from it.
- **Ghosting incident**: 30 days without process information while the application is open,
  explicitly confirmed by the candidate, attributed to the stage the candidate was at.
- **Late reply**: the company replies after an incident. Recorded, but the incident stays.
- **Broken promise**: an incident after the company gave a timeline ("decision next week").
- **State is derived, not stored**: the job board stores events; `deriveState(events, now)`
  computes the current state, so a methodology fix needs no data migration.

## Tech stack (reference implementation)

- **Language**: TypeScript, ESM, zero runtime dependencies
- **Runtimes**: browser, Node, Deno (`npm:` imports, Supabase Edge Functions)
- **Crypto**: WebCrypto only
- **Monorepo**: npm workspaces

---

## 👋 Built by

**Oskar Trapczyński**, Full-stack Developer (TypeScript · React · NestJS · PostgreSQL)

I build software that removes friction from business processes. The NoGhosting Index started from
a simple question: everyone complains about ghosting in recruitment, but how common is it really,
and where in the process does it happen? Measuring it honestly is the first step to fixing it.
See also [ghosting-prevention](https://github.com/NoGhosting/ghosting-prevention), the
recruiter-side tool.

**I'm open to full-time roles and freelance projects**, especially in process automation, system
integrations and full-stack product development.

- 💼 LinkedIn: [oskar-trapczynski](https://www.linkedin.com/in/oskar-trapczynski/)
- ✉️ Email: [oskar.trapczynski@gmail.com](mailto:oskar.trapczynski@gmail.com)
- 🐙 GitHub: [@oskartrapczynski](https://github.com/oskartrapczynski)

## Contributing

Feedback on the methodology is as valuable as code: from job boards, recruiters, researchers and
candidates. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
