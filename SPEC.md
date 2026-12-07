# NoGhosting Index: candidate ghosting study specification for job boards

> Specification version: **0.2.0 (draft)** · Status: under review · License: MIT
>
> This document is technology-agnostic. It describes **what** a job board measures and **how**
> results are computed, so that reports from different job boards are comparable. The
> `@noghosting/*` packages are the reference implementation for TypeScript/React. A job board on
> a different stack implements this specification itself and checks conformance against the test
> vectors (`test-vectors/`).

The key words **MUST**, **MUST NOT**, **SHOULD** and **MAY** are to be interpreted as described
in RFC 2119.

---

## 1. Goal and scope

**Goal:** measure how often, and at which recruitment stage, candidates are left without an
answer (ghosting), and how well the feedback loop is closed. Results are published only as a
general phenomenon: scale, distribution by stage and category, consequences.

**In scope:**
- data model for applications and events,
- check-in schedule for the candidate,
- classification rules (when ghosting occurs and at which stage),
- metrics and their denominators,
- anonymisation rules,
- format of the report submitted to NoGhosting.

**Out of scope** (decisions and implementation of the job board):
- candidate login and identity, permissions, database access policies,
- data storage, backups, retention,
- message delivery (e-mail, push, SMS) and its visual design,
- legal basis for processing and privacy notices (templates are in `templates/rodo/`).

## 2. Division of responsibilities

The job board is the **data controller** for candidate data. NoGhosting provides the methodology
and code, and receives only an aggregated report with no personal data.

```mermaid
flowchart LR
  subgraph Portal["Job board (data controller)"]
    UI["Job board UI<br/>modal, tracker, check-ins"]
    BE["Job board backend<br/>database, schedule, delivery"]
    LIB["@noghosting/ghosting-index<br/>(logic, no I/O)"]
    UI <--> BE
    UI -. uses .-> LIB
    BE -. uses .-> LIB
  end
  K(("Candidate")) <--> UI
  BE -- "JSON report<br/>(aggregated, no personal data)" --> NG["NoGhosting<br/>NoGhosting Index"]
  NG -- "publication: general phenomenon,<br/>no companies named" --> P(("Public"))
```

| Area | Job board | NoGhosting |
|---|---|---|
| Candidate data, consent, GDPR | ✅ | ❌ (no access) |
| Database, schedule, sending check-ins | ✅ | ❌ |
| UI (modal, tracker, check-in screens) | ✅ (may use hooks and examples) | provides building blocks |
| Classification and aggregation logic | uses the package or implements the SPEC | ✅ maintains |
| Quarterly report | generates and submits | receives, merges, publishes |

## 3. Flow

```mermaid
sequenceDiagram
  autonumber
  actor K as Candidate
  participant UI as Job board UI
  participant BE as Job board backend
  participant NG as NoGhosting

  K->>UI: "Apply at source" (go to the job ad)
  UI->>K: Modal: "Did you send your application?" + study consent checkbox
  K->>UI: Yes + consent
  UI->>BE: save application (stage = applied, anchor = now, consent_version)
  loop daily
    BE->>BE: dueCheckIns(now) → who gets a check-in
    BE->>K: check-in (signed link, one click)
    K->>BE: answer → applyAnswer()
  end
  Note over BE: 30 days without information,<br/>confirmed by the candidate = ghosting at the current stage
  BE->>BE: buildReport(period) (quarterly, ≥60 days after period end)
  BE->>NG: JSON report
```

## 4. Terms

| Term | Definition |
|---|---|
| **Application** | A single declaration by the candidate that they applied for a specific job ad, with consent to take part in the study. Applications without consent are not part of the study. |
| **Stage** | The candidate's position in the process, as declared by the candidate (section 5). |
| **Process information** | Any contact from the company with the candidate about this application: invitation, moving forward, timeline information ("decision next week"), rejection, offer. An automatic confirmation of receipt of the CV **is not** process information. |
| **Anchor** | The moment of the most recent process information (initially: the moment of application). The clock runs from it. |
| **Cycle** | The time from one anchor to the next process information, closure, or end of the application. Every cycle belongs to the stage the candidate was at when it started. |
| **Check-in** | A short question to the candidate, sent according to the schedule (section 6). Kinds: `first` (day 14), `confirmation` (day 30), `follow_up` (day 60). |
| **Ghosting incident** | 30 days without process information since the anchor while the application is open, **explicitly confirmed by the candidate** (section 6.2). Attributed to the stage of the cycle. Dated anchor + 30 days. |
| **Late reply** | Process information that reaches the candidate after a ghosting incident. It does **not** cancel the incident. |
| **Broken promise** | A ghosting incident whose anchor was timeline information (`timeline_info`). |
| **Closure** | The end of an application with an explicit outcome: rejection or offer. |

> **Definition of ghosting (published):** no information whatsoever from the company for 30 days
> after the application or after the most recent process information, as confirmed by the
> candidate. A reply that comes later does not undo the ghosting.

## 5. Stages and weight

| Code | Stage | Severity weight |
|---|---|---|
| `applied` | After sending the CV, before the first substantive contact | 1 |
| `in_process` | Interviews, assignments, tests in progress | 2 |
| `final` | After the last stage, waiting for a decision or offer | 3 |

- The stage MUST be declared by the candidate with every piece of process information that
  changes it.
- The stage never moves backwards automatically. The candidate MAY correct it.
- The weight affects only the combined index (section 9.3). Per-stage results are always
  published separately.

## 6. Check-in schedule

The clock starts at the **anchor** and **resets on every piece of process information**
(not only on a stage change).

### 6.1 Schedule

| Day since anchor | Check-in | Question | Sent when |
|---|---|---|---|
| 14 | `first` | "Has the company contacted you since {anchor date}?" | the application is `active` |
| 30 | `confirmation` | "It has been 30 days since {anchor date}. Has the company contacted you since then?" | the application is `active` |
| 60 | `follow_up` | "Has the company contacted you since we last asked?" | the application is `ghosted` (incident confirmed) |

Answers:

| Code | Candidate's answer | Effect |
|---|---|---|
| `no_contact` | The company has not contacted me (explicit confirmation of silence) | see 6.2 |
| `next_stage` | I moved forward (+ new stage) | anchor = now, stage = new |
| `timeline_info` | I received process information without a decision (e.g. a date) | anchor = now, stage unchanged |
| `rejected` | Rejection | closed: `closed_rejected` |
| `offer` | Offer | closed: `closed_offer` |
| `withdrawn` | I withdrew myself | closed: `withdrawn`, excluded from ghosting denominators |

**Not answering is not an answer.** Silence of the candidate is never interpreted as silence of
the company, nor as contact. It is recorded (state `awaiting_confirmation`, then `no_response`)
and reported separately (`response_rate`).

### 6.2 Incidents, confirmation and late replies

- **Answer window:** a check-in can be answered until the next check-in is sent or 30 days
  after it was sent, whichever comes first. An answer applies to the most recent open check-in.
- **`first` (day 14):** `no_contact` changes nothing. Other answers take effect as in 6.1.
- **`confirmation` (day 30):** once it is sent, the application is `awaiting_confirmation`.
  - `no_contact` → **ghosting incident** at the cycle's stage, dated anchor + 30 days, even if
    the answer comes later within the window. State `ghosted`.
  - Any other answer → no incident; the answer takes effect as in 6.1.
  - No answer within the window (day 60) → the cycle result is **unknown** and the application
    is closed as `no_response`.
- **`follow_up` (day 60):** sent only after a confirmed incident.
  - `no_contact` → `ghosted_final` (no late reply).
  - `next_stage` / `timeline_info` → **late reply** recorded; the application returns to
    `active` with a new anchor (and stage). A later cycle can produce another incident.
  - `rejected` / `offer` → **late reply** recorded; the application is closed. The incident
    remains counted.
  - `withdrawn` → `withdrawn`; the incident remains counted.
  - No answer within the window (day 90) → `ghosted_final`, late reply **unknown**.
- **A late reply never removes an incident.** It is reported as a qualifier of incidents
  (`late_reply_rate`), not as a correction.

### 6.3 Self-reports

The candidate MAY report process information at any time (e.g. in the tracker), without waiting
for a check-in:

- In `active`: anchor = time of the report (or the contact date the candidate gives).
- In `ghosted`: the report is a **late reply** (as an answer to `follow_up`).
- In `awaiting_confirmation`: the job board MUST first ask the pending `confirmation` question
  and apply that answer. If a self-report is recorded without it:
  - with a contact date given by the candidate: date ≤ anchor + 30 days → no incident; date
    later → incident confirmed (dated anchor + 30 days) and late reply recorded;
  - without a contact date: the cycle result is **unknown** (no incident, no outcome at that
    stage for this cycle), and the self-report then takes effect as in 6.1.

When information is reported in an answer to a check-in, its actual date is unknown.
Anchor = time of the answer. This is a **known bias** (the clock may start up to 14 days later
than the contact), which underestimates rather than overestimates ghosting. The job board MAY
ask for the date, in which case anchor = the given date.

### 6.4 Limits

- At most **10 check-ins** per application (all kinds together), and no check-in is sent later
  than **180 days** after `applied_at`. Answers to check-ins already sent are accepted within
  their window.
- When a check-in is due but cannot be sent because of a limit:
  - `active` → closed as `expired` (excluded from denominators for the current cycle),
  - `ghosted` (`follow_up` due) → `ghosted_final`, late reply unknown.

### 6.5 Constants

| Constant | Value |
|---|---|
| First check-in | day 14 since anchor |
| Confirmation check-in, incident threshold | day 30 since anchor |
| Follow-up check-in | day 60 since anchor |
| Answer window | 30 days |
| Check-in limit | 10 per application |
| Time limit | 180 days since application |
| Report delay | ≥ 60 days after the end of the period (section 9) |

These values are methodology constants. A job board MUST NOT change them if its report is to be
included in the NoGhosting Index. The check-in and time limits are provisional for 0.x and will
be reviewed against real data (section 16).

## 7. Application state

```mermaid
stateDiagram-v2
  [*] --> active: application + consent
  active --> active: next_stage / timeline_info (new anchor)
  active --> awaiting_confirmation: day 30, confirmation sent
  awaiting_confirmation --> active: contact reported (no incident)
  awaiting_confirmation --> ghosted: no_contact confirmed (incident)
  awaiting_confirmation --> no_response: no answer by day 60
  ghosted --> active: late reply, next_stage / timeline_info
  ghosted --> ghosted_final: follow_up no_contact / no answer
  active --> closed_rejected: rejected
  active --> closed_offer: offer
  active --> withdrawn: withdrawn
  active --> expired: check-in limit / 180 days
  ghosted --> closed_rejected: late rejection
  ghosted --> closed_offer: late offer
  closed_rejected --> [*]
  closed_offer --> [*]
  withdrawn --> [*]
  expired --> [*]
  no_response --> [*]
  ghosted_final --> [*]
```

`awaiting_confirmation` and `ghosted` can also move to `closed_*` or `withdrawn` directly (an
answer of that kind); omitted from the diagram for readability.

Terminal states: `closed_rejected`, `closed_offer`, `withdrawn`, `expired`, `no_response`,
`ghosted_final`. An application that was `ghosted` and then closed keeps its incident.

Application state is **derived** from the list of events, not stored as the source of truth.
The job board stores events; the function `deriveState(events, now)` returns the current state,
stage, incidents, late replies and the next due check-in. This way, a rule fix in a new
methodology version requires no data migration.

## 8. Data model

### 8.1 Application

| Field | Type | Required | Description |
|---|---|---|---|
| `id` | string | ✅ | identifier assigned by the job board (never leaves the job board) |
| `applied_at` | ISO 8601 UTC | ✅ | moment of the application declaration |
| `consent_version` | string | ✅ | version of the consent text the candidate accepted |
| `company_ref` | string | ✅ | company identifier in the job board (never leaves the job board) |
| `dimensions` | object | ❌ | dimensions from section 10 |

### 8.2 Event

| Field | Type | Description |
|---|---|---|
| `application_id` | string | |
| `at` | ISO 8601 UTC | moment the event was recorded |
| `type` | enum | `applied`, `check_in_sent`, `answer`, `self_report` |
| `check_in` | enum | for `check_in_sent`: `first`, `confirmation`, `follow_up` |
| `answer` | enum | for `answer` / `self_report`: codes from section 6.1 |
| `stage` | enum | stage after the event, when it changes |
| `contact_at` | ISO 8601 UTC | optional: contact date given by the candidate (section 6.3) |

Non-response is not an event: it is the absence of an `answer` within the window.

## 9. Metrics

Report period: calendar quarter. Each outcome belongs to the period in which it occurred
(an incident is dated anchor + 30 days). Cycles in progress at report time are not included.
The report for a period MUST be generated **no earlier than 60 days after the period ends**, so
that confirmation and follow-up windows for incidents dated in the period have closed.

### 9.1 Ghosting by stage

For stage *s*:

```
ghosting_rate(s) = applications with ≥1 confirmed incident at stage s
                   ─────────────────────────────────────────────────────────
                   applications with a known outcome at stage s
```

An application has a **known outcome** at stage *s* when it has a confirmed incident at *s*, or
it left *s* by moving forward, rejection or offer and none of its cycles at *s* ended with an
unknown result. Applications that ended at *s* as `withdrawn`, `expired` or `no_response`
without a confirmed incident at *s* are excluded from the numerator and denominator of *s*.

### 9.2 Feedback loop

| Metric | Definition |
|---|---|
| `response_rate` | share of `confirmation` check-ins answered within their window |
| `closure_rate` | share of applications closed by rejection or offer **without any incident**, among applications with a final outcome (`closed_rejected`, `closed_offer`, `ghosted_final`). A late closure after an incident counts in the denominator, not the numerator. |
| `median_days_to_first_info` | median days from application to the first process information |
| `stage_conversion` | share of applications moving `applied → in_process → final` |
| `broken_promise_rate` | share of cycles anchored by `timeline_info` that ended with a confirmed incident, among such cycles with a known result |
| `late_reply_rate` | share of incidents followed by a late reply, among incidents whose late-reply status is known |

### 9.3 Combined index

Weighted average of per-stage ghosting. **The weights are an editorial decision, not a
measurement result**, and are published together with the result.

```
ghosting_index = Σ w(s) · ghosting_rate(s) / Σ w(s)
```

| Stage | Weight |
|---|---|
| `applied` | 1 |
| `in_process` | 2 |
| `final` | 3 |

The index is computed from per-stage rates, not counts, so it does not depend on the shape of a
job board's funnel.

If any stage is suppressed (section 11), the index is **not published** (`value: null`).
Computing it from the remaining stages would change its meaning, and with public weights and
public rates of the other stages it would reveal the suppressed rate.

## 10. Dimensions (categories)

Dimensions make it possible to show the distribution of results. The job board maps its
categories to canonical lists and declares in the report which dimensions it provides.

| Level | Dimension | Canonical values |
|---|---|---|
| 0 (required) | `stage` | section 5 |
| 1 | `job_category` | `it`, `engineering`, `manufacturing`, `logistics`, `sales`, `customer_service`, `marketing`, `finance`, `hr`, `administration`, `legal`, `healthcare`, `education`, `construction`, `retail_hospitality`, `other` |
| 2 | `company_size` | `micro` (up to 9), `small` (10–49), `medium` (50–249), `large` (250+) (EU classes) |
| 2 | `region` | ISO 3166-2 code (e.g. `PL-24` = Silesian Voivodeship) |
| 2 | `work_mode` | `onsite`, `hybrid`, `remote` |
| 2 | `seniority` | `intern`, `junior`, `mid`, `senior`, `manager` |

- `job_category` is the **job category of the ad**, not the company's industry. Job boards
  usually classify ads by function rather than employers by industry.
- The job board provides a mapping table (`mapping.json`: job board category → canonical value).
  A category without a mapping → `other`.
- A dimension the job board does not know for some ads takes the value `unknown`.
- When merging reports from multiple job boards, only dimensions common to all of them are
  aggregated.

## 11. Anonymisation

- **Group threshold:** a group (table cell) with fewer than **20** resolved applications is
  suppressed (`value: null`, count given as `"<20"`).
- **Secondary suppression:** if exactly one group in a dimension is suppressed and the total is
  known, its value could be reconstructed from the others. In that case the smallest of the
  remaining groups is suppressed as well.
- Percentages rounded to whole percent, counts to tens.
- The report **MUST NOT** contain identifiers of candidates, applications or companies, company
  names, dates of individual events, or free text from candidates.
- Results are published as a general phenomenon. No rankings and no naming of specific companies.

## 12. Report

Format: JSON conforming to `schema/report.schema.json` (to be prepared). Draft:

```json
{
  "schema_version": "0.2.0",
  "methodology_version": "0.2.0",
  "portal": "example-portal",
  "period": { "from": "2027-01-01", "to": "2027-03-31" },
  "generated_at": "2027-06-02T08:00:00Z",
  "dimensions_provided": ["stage", "job_category"],
  "totals": {
    "applications_resolved": 4810,
    "ghosting_index": { "value": 0.21, "weights": { "applied": 1, "in_process": 2, "final": 3 } },
    "response_rate": 0.68,
    "closure_rate": 0.43,
    "late_reply_rate": 0.17,
    "broken_promise_rate": 0.29,
    "median_days_to_first_info": 8
  },
  "by_stage": [
    { "stage": "applied", "n": 2140, "ghosting_rate": 0.36 }
  ],
  "breakdowns": {
    "job_category": [
      { "value": "it", "stage": "applied", "n": 1320, "ghosting_rate": 0.24 },
      { "value": "legal", "stage": "applied", "n": "<20", "ghosting_rate": null }
    ]
  }
}
```

The numbers in the example are fictitious and illustrate the format only.

## 13. Consent and GDPR

- Taking part in the study is voluntary and requires a separate checkbox when declaring the
  application (it must not be pre-checked). Without consent, the application is not part of the
  study and the job board MUST NOT send check-ins.
- The job board records `consent_version` and the moment of consent. Withdrawing consent closes
  the application as `withdrawn` and stops check-ins.
- Text templates (checkbox, privacy-notice excerpt, retention recommendations) are in
  `templates/rodo/` (PL/EN). They are templates to be reviewed by the job board's lawyer, not
  legal advice.
- Links in check-ins ("one click, no login") MUST be signed (e.g. HMAC with the job board's key),
  so that an answer for someone else's application cannot be forged.

## 14. Implementation conformance

An implementation conforms when, for every file in `test-vectors/` (list of events + `now`), it
returns the expected state, stage, incidents and check-in schedule, and for aggregation sets the
expected report. The reference package passes all vectors in CI.

## 15. Planned (beyond version 0.x)

- **Company recognitions** (`recognitions`): a public, purely positive list of companies that
  ghost the least. Deferred until the study is more widely known, to avoid a dispute about the
  study's purpose. Methodology direction: a minimum number of applications per company, ranking
  by the lower bound of the Wilson interval, no ghosting at the `final` stage, eligibility
  computed at the job board; company consent rules agreed with each job board.
- An endpoint for submitting reports (a JSON file is enough to start with).
- A question about feedback on rejection (whether a reason was given).

## 16. Open questions

1. `job_category` list: to be verified against the first job board's categories.
2. Check-in limit (10) and time limit (180 days): provisional; to be reviewed after the first
   full quarter of real data.

## 17. Changelog

### 0.2.0

- **Incidents require explicit confirmation** by the candidate (`no_contact` to the day-30
  `confirmation` check-in). Candidate non-response is recorded (`awaiting_confirmation`,
  `no_response`), excluded from rates and reported as `response_rate`.
- **Follow-up check-in at day 60** after a confirmed incident, to measure late replies. A late
  reply never removes an incident; late closures do not count towards `closure_rate`.
- New terms: cycle, late reply; check-in kinds `first`, `confirmation`, `follow_up`; answer
  window of 30 days; self-report rules while awaiting confirmation (section 6.3).
- New states `awaiting_confirmation`, `no_response`, `ghosted_final`; `ghosted` is no longer
  terminal (fixes the contradiction in the 0.1.0 state diagram).
- Check-in limit raised from 8 to **10**; limits apply to sending, with explicit expiry rules.
- Combined index weights **1 / 2 / 3** approved; the index is `null` when any stage is
  suppressed (previously computed from the remaining stages and marked incomplete).
- Reports are generated no earlier than 60 days after the end of the period.
- Event field `check_in` and optional `contact_at`.

### 0.1.0

- Initial draft.
