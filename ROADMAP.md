# Roadmap

The NoGhosting Index is built around one idea: **measure ghosting honestly, without NoGhosting
ever touching candidate data.** So the work goes spec first, then a reference implementation that
any job board can drop in, then the first edition of the Index with partner job boards.

Priorities are shaped with the job boards taking part. Want to influence them?
[Get in touch](README.md#-built-by).

Legend: ✅ done · 🚧 in progress · 🔜 next · 💡 later

---

## 1. Methodology 🚧

| Item | Status |
|---|---|
| [SPEC.md](SPEC.md) draft 0.1.0: terms, stages, check-in schedule, state, data model, metrics, anonymisation, report format | ✅ |
| Open questions ([SPEC §16](SPEC.md#16-open-questions)): combined index weights, day-60 check-in, check-in limit, `job_category` list | 🚧 |
| `test-vectors/`: per-application cases (events + `now` → state, stage, incidents, check-in schedule) and aggregation sets (threshold of 20, secondary suppression) | 🔜 |
| `schema/report.schema.json` | 🔜 |

## 2. Reference implementation 🔜

| Item | Status |
|---|---|
| Monorepo (npm workspaces), CI running all test vectors | 🔜 |
| `@noghosting/ghosting-index`: `deriveState`, `dueCheckIns`, `applyAnswer`, `buildReport` (pure TypeScript, zero dependencies, browser / Node / Deno) | 🔜 |
| `@noghosting/ghosting-index/server`: `signAnswerLink` / `verifyAnswerLink` (HMAC via WebCrypto) | 🔜 |
| `@noghosting/react`: headless hooks `useApplyPrompt`, `useCheckIn`, `useTracker` + example components | 🔜 |

## 3. Job board kit 🔜

| Item | Status |
|---|---|
| `templates/rodo/` (PL/EN): consent checkbox, privacy-notice excerpt, retention recommendations (templates for legal review) | 🔜 |
| `examples/supabase/`: events table, scheduling Edge Function (illustration, not a guaranteed deliverable) | 🔜 |
| Integration guide for job boards on other stacks (implementing SPEC + test vectors) | 💡 |

## 4. First edition of the Index 💡

| Item | Status |
|---|---|
| First partner job board live, first full quarter of data | 💡 |
| Review of methodology constants against real data (check-in limit, `job_category` list) | 💡 |
| Merging reports from multiple job boards (common dimensions only) | 💡 |
| First publication: scale of ghosting, distribution by stage and category | 💡 |

## 5. Later 💡

- **Company recognitions** (`recognitions`): a purely positive list of companies that ghost the
  least. Deliberately deferred until the study is widely known ([SPEC §15](SPEC.md#15-planned-beyond-version-0x)).
- **Report submission endpoint** (a JSON file is enough to start with).
- **Feedback on rejection**: did the company give a reason?
- Reference implementations or ports for other stacks (community contributions welcome).
