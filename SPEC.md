# NoGhosting Index: candidate ghosting study specification for job boards

> Specification version: **0.1.0 (draft)** · Status: under review · License: MIT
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
  Note over BE: no information for 30 days<br/>since the last information = ghosting at the current stage
  BE->>BE: buildReport(period) (quarterly)
  BE->>NG: JSON report
```

## 4. Terms

| Term | Definition |
|---|---|
| **Application** | A single declaration by the candidate that they applied for a specific job ad, with consent to take part in the study. Applications without consent are not part of the study. |
| **Stage** | The candidate's position in the process, as declared by the candidate (section 5). |
| **Process information** | Any contact from the company with the candidate about this application: invitation, moving forward, timeline information ("decision next week"), rejection, offer. An automatic confirmation of receipt of the CV **is not** process information. |
| **Anchor** | The moment of the most recent process information (initially: the moment of application). The clock runs from it. |
| **Check-in** | A short question to the candidate, sent according to the schedule (section 6). |
| **Ghosting incident** | 30 days without process information since the anchor while the application is not closed. Attributed to the stage the candidate was at when the silence occurred. |
| **Broken promise** | A ghosting incident whose anchor was timeline information (`timeline_info`). |
| **Closure** | The end of an application with an explicit outcome: rejection or offer. |

> **Definition of ghosting (published):** no information whatsoever from the company for 30 days
> after the application or after the most recent process information.

## 5. Stages and weight

| Code | Stage | Severity weight |
|---|---|---|
| `applied` | After sending the CV, before the first substantive contact | lowest |
| `in_process` | Interviews, assignments, tests in progress | medium |
| `final` | After the last stage, waiting for a decision or offer | highest |

- The stage MUST be declared by the candidate with every piece of process information that
  changes it.
- The stage never moves backwards automatically. The candidate MAY correct it.
- The weight affects only the combined index (section 9.3). Per-stage results are always
  published separately.

## 6. Check-in schedule

The clock starts at the **anchor** and **resets on every piece of process information**
(not only on a stage change).

| Day since anchor | Action |
|---|---|
| 14 | Check-in #1: "Has the company contacted you since last time?" |
| 30 | Check-in #2: "It has been 30 days. Has the company contacted you?" |
| 30, no information | Ghosting incident at the current stage. End of automatic check-ins. |

Answers to a check-in:

| Code | Candidate's answer | Effect |
|---|---|---|
| `no_contact` | Silence, no answer | no change (day 30 → incident) |
| `next_stage` | I moved forward (+ new stage) | anchor = now, stage = new |
| `timeline_info` | I received process information without a decision (e.g. a date) | anchor = now, stage unchanged |
| `rejected` | Rejection | closed: closure |
| `offer` | Offer | closed: closure |
| `withdrawn` | I withdrew myself | closed: excluded from ghosting denominators |

Rules:
- The candidate MAY report process information at any time (e.g. in the tracker), without
  waiting for a check-in. In that case anchor = time of the report.
- When the information is reported in an answer to a check-in, its actual date is unknown.
  Anchor = time of the answer. This is a **known bias** (the clock may start up to 14 days later
  than the contact), which underestimates rather than overestimates ghosting. The job board MAY
  ask for the date, in which case anchor = the given date.
- **Limit:** at most 8 check-ins per application and at most 180 days since the application.
  When exceeded, the application is closed as `expired` (excluded from denominators).
- **Late reply:** when, after an incident, the candidate reports a contact on their own, the
  incident **remains** counted, and a `late_reply` is additionally recorded. The clock starts
  over.
- The values 14 / 30 / 8 / 180 are methodology constants. A job board MUST NOT change them if
  its report is to be included in the NoGhosting Index.

## 7. Application state

```mermaid
stateDiagram-v2
  [*] --> active: application + consent
  active --> active: next_stage / timeline_info (anchor = now)
  active --> active: no_contact (day 14)
  active --> ghosted: 30 days without information
  ghosted --> active: late_reply (reported by the candidate)
  active --> closed_rejected: rejected
  active --> closed_offer: offer
  active --> withdrawn: withdrawn
  active --> expired: limit of 8 check-ins / 180 days
  ghosted --> [*]
  closed_rejected --> [*]
  closed_offer --> [*]
  withdrawn --> [*]
  expired --> [*]
```

Application state is **derived** from the list of events, not stored as the source of truth.
The job board stores events; the function `deriveState(events, now)` returns the current state.
This way, a rule fix in a new methodology version requires no data migration.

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
| `at` | ISO 8601 UTC | moment of the event (or the contact date given by the candidate) |
| `type` | enum | `applied`, `check_in_sent`, `answer`, `self_report` |
| `answer` | enum | for `answer` / `self_report`: codes from section 6 |
| `stage` | enum | stage after the event, when it changes |

## 9. Metrics

Report period: calendar quarter. An application belongs to a period when its **outcome**
(incident, closure) occurred in that period. Applications in progress for less than 30 days
since the anchor are not included in denominators.

### 9.1 Ghosting by stage

For stage *s*:

```
ghosting_rate(s) = applications with ≥1 incident at stage s
                   ─────────────────────────────────────────────
                   applications that were at stage s and had an outcome there
                   (incident, moving forward, rejection or offer)
```

`withdrawn` and `expired` applications are excluded from the numerator and denominator of the
stage at which the exclusion occurred.

### 9.2 Feedback loop

| Metric | Definition |
|---|---|
| `closure_rate` | share of applications ending in rejection or offer (among resolved ones) |
| `median_days_to_first_info` | median days from application to the first process information |
| `stage_conversion` | share of applications moving `applied → in_process → final` |
| `broken_promise_rate` | share of `timeline_info` pieces of information followed by an incident |
| `late_reply_rate` | share of incidents after which the candidate reported a late reply |

### 9.3 Combined index

Weighted average of per-stage ghosting. **The weights are an editorial decision, not a
measurement result**, and are published together with the result.

```
ghosting_index = Σ w(s) · ghosting_rate(s) / Σ w(s)
```

| Stage | Weight (proposal, to be decided) |
|---|---|
| `applied` | 1 |
| `in_process` | 2 |
| `final` | 3 |

A stage with a suppressed group (section 11) drops out of both sums; the report then marks the
index as incomplete.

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
  "schema_version": "0.1.0",
  "methodology_version": "0.1.0",
  "portal": "example-portal",
  "period": { "from": "2027-01-01", "to": "2027-03-31" },
  "generated_at": "2027-04-02T08:00:00Z",
  "dimensions_provided": ["stage", "job_category"],
  "totals": {
    "applications_resolved": 4810,
    "ghosting_index": { "value": 0.21, "weights": { "applied": 1, "in_process": 2, "final": 3 }, "complete": true },
    "closure_rate": 0.43,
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

1. Combined index weights (section 9.3): proposal 1/2/3 to be approved.
2. Whether to send one more check-in after an incident (e.g. day 60) to measure late replies, or
   rely only on candidates' own reports.
3. Limit of 8 check-ins / 180 days: to be checked against real data from the first job board.
4. `job_category` list: to be verified against the first job board's categories.
