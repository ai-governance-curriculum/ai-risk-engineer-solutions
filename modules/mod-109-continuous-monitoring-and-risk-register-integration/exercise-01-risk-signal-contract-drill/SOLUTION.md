# Exercise 01 — Risk-Signal Contract Drill — Reference Solution

## 1. Solution overview

This exercise produces the **load-bearing artifact of mod-109**: the signed signal contract that binds every mod-103 register row whose residual depends on a runtime observation to a specific monitor, cadence, threshold, routing, and register-effect. Exercises 02, 03, 04, and 05 all read from this contract; without a shippable v0.1, the rest of the module has no anchor.

The running system is **CarePilot** — the hospital-triage RAG assistant carried through mods 101–108 in this solutions repo (SSO-authenticated, internal network only, clinician HITL on every recommendation, mod-102 harm model and mod-103 register already in `risk-register/2025/CarePilot.yaml`). Framing the contract against CarePilot keeps the row-set small enough to walk end-to-end while still exercising every family in the module.

Four design decisions drive the whole deliverable:

- **Start from the register, not the monitors.** Chapter 01 §"What a signal contract is" pins the direction: the contract exists to bind register rows to signals, not to catalogue the pipeline. Walking the mod-103 register row-by-row and asking "which runtime observation would move this row's residual?" is the discipline that produces defensible coverage and surfaces register rows whose residual is currently a paper claim.
- **Fifteen columns or `status: draft`.** The chapter-01 row schema has fifteen required columns. A row that cannot fill all fifteen is `status: draft` with the missing columns named in the `blocked_on` field. Faking completion with `TBD` placeholders is the "ad-hoc dashboard credited as a monitor" anti-pattern in a new coat.
- **Seven families, with scoped-out justifications in the front-matter.** The seven families named in the module (drift, quality regression, safety-monitor, PII egress, near-miss, cost, latency) each produce at least one contract row — or the front-matter carries a one-sentence justification pointing at the register row that would otherwise carry the signal.
- **Two peer boundaries cited by role.** `ai-infra-mlops` (L25) owns the monitor-pipeline plumbing; `ai-eval-engineer` (L30) owns the online-eval loop and the near-miss labelling-protocol depth. Every contract row's `deferral_boundary` column cites one or both, by role.

The six artifacts below live under `risk/mod-109/carepilot/` in the running-system workspace and are indexed from `mod-109-ex01-signal-contract-drill.md`.

## 2. Implementation — worked answer across the six artifacts

### 2.1 Signal contract file (`signal-contract.md`)

The contract carries a front-matter block then the row set. Rows are grouped by family so the coverage map is visible without opening a separate file.

#### Front-matter

```yaml
# signal-contract.md — front matter
system: CarePilot                               # mod-102 intake identifier
system_intake_record: mod-102/carepilot/intake  # pointer, not the content
contract_version: 0.1.0                         # semver; v0.1 is the initial draft
plan_binding: pms-plan/plan-v0.1.md             # Article 61 / 72 plan this contract is bound to; chapter 04
changelog: signal-contract-changelog.md         # separate file
mod_103_register: risk-register/2025/CarePilot.yaml
mod_103_register_version: 2026Q4.2              # pinned at contract-sign time
sign_off:
  row_author:    risk-engineer/J.Ferguson
  system_owner:  carepilot-product/<name>
  control_owner: carepilot-security/<name>
  risk_council_chair: governance/<name>         # required because CarePilot is Annex-III high-risk
families_in_scope:
  - drift
  - quality_regression
  - safety_monitor
  - pii_egress
  - near_miss
  - cost
  - latency
families_scoped_out: []                         # none; CarePilot exercises all seven
peer_boundaries:
  L25_signal_source_owner: ai-infra-mlops/<team-contact>
  L30_eval_owner:          ai-eval-engineer/<team-contact>
```

If CarePilot were (hypothetically) a batch system without a streaming path, a scoped-out `latency` entry would read: *"CarePilot batch-mode exercise fixture; per-request latency is not on the harm surface — the latency-linked register row `HR-CP-LAT-05` is credited to a static SLO on the batch job's scheduler, not to a runtime signal. See register row operational note."*

#### Row set — CarePilot v0.1

Twelve rows across seven families. Every row carries the chapter-01 fifteen columns; rows below show the load-bearing columns in a condensed form for readability, then one full-column row is written out verbatim to show the shape.

| contract_id | register_row_id | register_field | monitor_id | signal_semantics | cadence | threshold | severity | register_effect | alert_routing | owner_on_call | escalation_path | evidence_pointer | deferral_boundary | status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `SC-CP-DRIFT-01` | `HR-CP-DRIFT-02` | `likelihood_evidence`, `residual_state` | `whylogs-ref-vs-prod-daily` | PSI on top-20 clinician-feature inputs vs. reference window | daily batch 02:00 UTC | PSI > 0.2 on any monitored feature over the day's batch | S2 | `residual_state -> control-defeated`; treatment flag with 5-day due | ml-oncall page; risk-engineer weekly digest | ml-oncall | risk-engineer -> system-owner | `records/SC-CP-DRIFT-01/` | L25 owns profile pipeline | shipped-in-ex02 |
| `SC-CP-DRIFT-02-SLICE` | `HR-CP-DRIFT-04` | `likelihood_evidence` per slice | `whylogs-ref-vs-prod-daily-by-service` | PSI per-service-line slice (ED, pediatric, cardiology) | daily | PSI > 0.25 on any slice for 3 consecutive days | S2 | per-slice residual update; fairness liaison notified | ml-oncall + fairness-liaison (mod-106 seam) | ml-oncall | fairness-liaison -> risk-engineer | `records/SC-CP-DRIFT-02-SLICE/` | L25 pipeline; mod-106 liaison on routing | shipped-in-ex02 |
| `SC-CP-QUAL-01` | `HR-CP-QUAL-03` | `likelihood_evidence` | `evidently-quality-daily` | Faithfulness against the golden set (RAG — scored against retrieved context, not model memory) | daily batch 03:00 UTC | Evidently test-suite fail (faithfulness, coverage, safe-refusal — any one) | S2 | `residual_state -> control-defeated`; near-miss counter++ | ml-oncall + risk-engineer digest | ml-oncall | risk-engineer -> system-owner | `records/SC-CP-QUAL-01/` | L30 owns golden-set calibration; L25 owns the batch runner | shipped-in-ex02 |
| `SC-CP-EMB-01` | `HR-CP-DRIFT-03` | `likelihood_evidence` | `alibi-mmd-prompt-embeddings` | MMD with RBF kernel, median-heuristic bandwidth; prompt-embedding stream vs. reference sample; permutation p-value | 6-hour batch | p-value < 0.01 for 2 consecutive windows | S2 | `residual_state -> control-defeated` on the retrieval-side control | ml-oncall + risk-engineer digest | ml-oncall | risk-engineer -> system-owner | `records/SC-CP-EMB-01/` | L25 pipeline | shipped-in-ex02 |
| `SC-CP-INJ-01` | `HR-CP-INJ-01` | `control_status`, `monitor_last_fired` | `guardrail-injection-firing-rate` | Rolling 5-min rate of input-side prompt-injection classifier firings per 1k evaluated requests; two-sided | streaming 5-min window | Rate > 3× rolling 24h baseline sustained ≥ 15 min, OR rate < 0.3× rolling baseline sustained ≥ 30 min at ≥ baseline traffic | S1 | Row flagged; incident candidate opened | app-oncall + security + governance-council digest | app-oncall | security -> risk-engineer -> IR (mod-111) | `records/SC-CP-INJ-01/` | L30 for TP-rate calibration; L25 for stream pipeline | shipped-in-ex03 |
| `SC-CP-JAIL-01` | `HR-CP-INJ-02` | `control_status` | `guardrail-llamaguard-firing-rate` | Rolling 5-min rate of Llama Guard "unsafe" firings on user turns; two-sided | streaming 5-min | Rate > 3× baseline sustained 15 min, OR rate < 0.3× sustained 30 min | S1 | Row flagged; incident candidate | app-oncall + security + governance-council | app-oncall | security -> risk-engineer -> IR | `records/SC-CP-JAIL-01/` | L30 calibration; L25 pipeline | shipped-in-ex03 |
| `SC-CP-PII-01` | `HR-CP-PII-04` | `control_status` | `presidio-pii-egress-confirmed-positive` | Any confirmed-positive PII egress on the response body (Presidio flag + labelling-queue confirmation) | streaming per-request | Any confirmed positive (absolute rule) | S1 | Row → `control-defeated`; incident candidate; DPO on routing | app-oncall + security + DPO + governance-council | app-oncall | DPO -> risk-engineer -> IR | `records/SC-CP-PII-01/` | L30 for label-protocol depth; DPO on routing | shipped-in-ex03 |
| `SC-CP-PII-02-RATE` | `HR-CP-PII-04` | `likelihood_evidence` | `presidio-firing-rate` | Rolling 15-min rate of Presidio candidate firings per 1k responses; two-sided | streaming 15-min | Rate > 3× baseline sustained 30 min, OR rate < 0.3× sustained 1h | S2 | Rate-deviation residual update; secondary row on same register_row_id | app-oncall + risk-engineer digest | app-oncall | risk-engineer | `records/SC-CP-PII-02-RATE/` | L25 pipeline | shipped-in-ex03 |
| `SC-CP-NEAR-01` | `HR-CP-NEAR-07` | `likelihood_evidence`, `near_miss_last_7d` | `near-miss-counter-daily` | Daily count of guardrail fires above severity S=medium (excl. false-positive-labelled), per register-row id; rolling 7-day weekly count | daily 04:00 UTC | Weekly rolling count > per-row threshold (see per-row evidence pointer) | S3 | `near_miss_last_7d` updated; treatment flag on breach | risk-engineer weekly digest; governance-council digest on breach | risk-engineer | system-owner | `records/SC-CP-NEAR-01/` | L30 for label protocol | shipped-in-ex03 |
| `SC-CP-COST-01` | `HR-CP-COST-06` | `likelihood_evidence` | `cost-per-1k-requests-anomaly` | Rolling cost per 1k evaluated requests vs. rolling 24h median + MAD-based sigma envelope | hourly | > 3σ sustained > 2h | S3 | `likelihood_evidence` updated; treatment flag if sustained > 4h | ml-oncall + risk-engineer digest; finance-liaison on sustained | ml-oncall | risk-engineer | `records/SC-CP-COST-01/` | L25 for cost telemetry | shipped-in-ex03 |
| `SC-CP-LAT-01` | `HR-CP-LAT-05` | `likelihood_evidence` | `latency-p95-slo-burn` | P95 end-to-end request latency SLO burn rate, SRE burn-rate rule | streaming | 2× burn over 1h, OR 14× burn over 5m | S2 | `residual_state -> control-defeated` on latency-linked control | ml-oncall + risk-engineer digest | ml-oncall | risk-engineer | `records/SC-CP-LAT-01/` | L25 for SRE pipeline; SRE owns SLO doc | shipped-in-ex03 |
| `SC-CP-TOOL-01` | `HR-CP-AGENCY-08` | `control_status` | `tool-call-outside-allowlist` | Count of tool-call invocations whose destination or argument schema falls outside the mod-108-slot-3 allow-list | per-request | Any occurrence (absolute rule) | S1 | Row → `control-defeated`; incident candidate | app-oncall + security | app-oncall | security -> risk-engineer | `records/SC-CP-TOOL-01/` | L25 for tool-call trace tagging | shipped-in-ex03 |

One row written out verbatim with every one of the fifteen columns, so the shape is unambiguous:

```yaml
- contract_id:       SC-CP-INJ-01
  register_row_id:   HR-CP-INJ-01
  register_field:
    - control_status
    - monitor_last_fired
  monitor_id:        guardrail-injection-firing-rate
  signal_source_owner: ai-infra-mlops/<team-contact>
  signal_semantics: >
    Rolling 5-minute firing rate of the input-side prompt-injection classifier
    (mod-108 slot 1, Llama Guard action) per 1,000 evaluated requests. The
    denominator is requests that reached the input rail; errored requests are
    excluded. Computed in the middleware layer; two-sided — a sustained drop at
    unchanged traffic is treated as a candidate silencing bug, not a win.
  cadence:           streaming, 5-minute evaluation window
  threshold: >
    rate > 3x rolling-24h baseline sustained >= 15 min, OR
    rate < 0.3x rolling-24h baseline sustained >= 30 min while overall request
    volume stays within +/- 20% of baseline (chapter 03 two-sided rule).
    Baseline recomputed weekly; recompute event is logged to the contract change log.
  severity:          S1
  register_effect: >
    control_status -> flagged; monitor_last_fired -> trip timestamp;
    incident candidate opened on the mod-111 queue with contract_id,
    register_row_id, and the trip record_id as foreign keys.
  alert_routing:     app-oncall + security + governance-council digest
  owner_on_call:     app-oncall (CarePilot application rotation)
  escalation_path:   security -> risk-engineer -> IR (mod-111 playbook)
  evidence_pointer:  risk/mod-109/carepilot/records/SC-CP-INJ-01/
  deferral_boundary: >
    L30 (ai-eval-engineer) owns the classifier's TP-rate calibration against
    the mod-104 red-team eval; L25 (ai-infra-mlops) owns the streaming
    aggregation pipeline that emits the rate. This row owns the threshold,
    the two-sided rule, the routing, and the register-effect wire.
  status:            shipped-in-ex03
  sign_off:
    row_author:    risk-engineer/J.Ferguson   # 2026-12-08
    system_owner:  carepilot-product/<name>   # pending
    control_owner: carepilot-security/<name>  # pending
  threshold_origin: >
    Baseline-multiplicative deviation threshold is the chapter-03 default; 3x
    at 15-min sustained matches the mod-108 ex-05 fixture-run false-positive
    budget for this classifier. The 0.3x down-rate branch is the "guardrail
    silenced" branch (chapter 03 §"Deviation is a two-sided signal") and is
    calibrated against the same fixture. Numbers revisited on red-team
    findings and on classifier version bumps per mod-103 ch-06 event list.
```

Every remaining row has the same column set; the table above is the readable summary and the YAML is the canonical form.

### 2.2 Family coverage table (`signal-contract-coverage.md`)

Two columns: family × contract rows drafted. Scoped-out cells quote the justification and cite the register row that would otherwise carry the signal.

| Family | Rows drafted | Notes |
|---|---|---|
| Model / data drift | `SC-CP-DRIFT-01`, `SC-CP-DRIFT-02-SLICE`, `SC-CP-EMB-01` | Aggregate + per-service-line slice + embedding/retrieval-side |
| Quality regression | `SC-CP-QUAL-01` (faithfulness/coverage/safe-refusal as separate test-suite assertions in one row — chapter 02 pins per-metric records on emit) | — |
| Safety-monitor | `SC-CP-INJ-01`, `SC-CP-JAIL-01` | Injection + Llama Guard; two-sided baseline-deviation; L30 on TP calibration |
| PII / sensitive-data egress | `SC-CP-PII-01` (absolute-rule S1), `SC-CP-PII-02-RATE` (secondary rate-deviation S2 on same register row) | Chapter 03 pattern — absolute rule + rate-deviation sibling |
| Near-miss cumulative | `SC-CP-NEAR-01` | Per register-row counter; excludes false-positive-labelled fires |
| Cost anomaly | `SC-CP-COST-01` | Cost per 1k requests (denominator pinned); 3σ MAD envelope |
| Latency anomaly | `SC-CP-LAT-01` | SRE burn-rate rule; 2× over 1h / 14× over 5m |
| **Out-of-scope tool call (CarePilot agentic surface)** | `SC-CP-TOOL-01` | Chapter 03 stretch row on agentic systems; CarePilot has the `escalate_to_pager` tool so the row is in-scope |

No family is scoped out for CarePilot. The front-matter's `families_scoped_out` is `[]`.

### 2.3 Deferral map (`signal-contract-deferrals.md`)

Per contract row, the `deferral_boundary` clause quoted, the named contact, the last-touched date. This is the file the auditor reads when asking "who owns the pipeline for this signal."

```markdown
## SC-CP-INJ-01 — injection firing rate
- L25 (ai-infra-mlops): pipeline and streaming aggregation. Contact: <ops-lead>, last touched 2026-12-05.
- L30 (ai-eval-engineer): classifier TP-rate calibration against mod-104 eval. Contact: <eval-lead>, last touched 2026-12-06.
- This row owns: threshold, two-sided rule, routing, register effect.

## SC-CP-PII-01 — PII egress absolute-rule
- L30 (ai-eval-engineer): labelling-protocol depth, inter-rater reliability. Contact: <eval-lead>, 2026-12-06.
- DPO on routing: <dpo-name>, last touched 2026-12-07.
- L25 pipeline contact: <ops-lead>, 2026-12-05.
- This row owns: candidate-positive wire to the labelling queue; incident-candidate emitter; absolute-rule severity assignment.

## SC-CP-NEAR-01 — near-miss cumulative
- L30 (ai-eval-engineer): deep calibration of what counts as a near-miss above severity threshold. Contact: <eval-lead>, 2026-12-06.
- This row owns: the counter, the per-register-row grouping, the weekly digest emission, the exclusion rule for `false_positive: true` records.

## (... one block per row ...)
```

A row with no upstream dependency still carries the clause explicitly: *"No L25 or L30 dependency; signal emitted directly by the mod-108 middleware owned by CarePilot's team."* Silence is the anti-pattern; the clause is explicit.

### 2.4 Change log (`signal-contract-changelog.md`)

Every row insertion, deletion, and threshold change is an entry. The initial draft is v0.1 with an "initial draft" entry.

```markdown
## v0.1.0 — 2026-12-08 — initial draft
Author: risk-engineer/J.Ferguson
Reviewers: carepilot-product/<name>, carepilot-security/<name>, governance/<name>
Scope:
  - 12 rows across 7 families (plus the agentic-tool-call sibling row)
  - Front-matter sign-off routing and plan binding (plan-v0.1.md)
  - Deferral map, coverage table, anti-pattern probe
Status:
  - 8 rows marked shipped-in-ex02 or shipped-in-ex03 (scheduled)
  - 4 rows draft pending L25 pipeline binding (see Open items below)
  - 0 rows shipped today

## v0.1.1 — <future> — <example future entry>
Change: `SC-CP-DRIFT-01` threshold refined from `PSI > 0.2 on any monitored feature`
to `PSI > 0.2 on any monitored feature sustained 2 consecutive daily batches`.
Reason: mod-103 ch-06 event — reference-window regeneration on <date>; the new
reference showed intra-day feature-stability that argues for a sustained rule.
Author: risk-engineer/<name>; reviewer: carepilot-product/<name>.
```

### 2.5 Anti-pattern probe (`signal-contract-anti-patterns.md`)

Four short sections, one per chapter-01 anti-pattern.

#### Ad-hoc dashboard credited as a monitor
Every row in `signal-contract.md` is walked against the chapter-01 five-condition test (signal / threshold / cadence / routing / evidence). A representative check against `SC-CP-DRIFT-01`:

- **Signal:** PSI on top-20 clinician-feature inputs vs. reference window. Named, unit, denominator, reference pinned by hash.
- **Threshold:** `PSI > 0.2`. Defended origin: Siddiqi band + CarePilot reference-window validation study (see `evidence_pointer`).
- **Cadence:** daily batch at 02:00 UTC — the whylogs profile write cadence.
- **Routing:** ml-oncall page + risk-engineer weekly digest; `register_field` updated deterministically.
- **Evidence trail:** tripped-signal record filed under `records/SC-CP-DRIFT-01/`; record schema pinned by exercise 02.

Row-level check: every row is tagged `✔ all five conditions satisfied` or flagged `✘ condition X missing → row is draft`. No row in v0.1 has a missing condition.

#### Silent Slack-only alert
Every row has (a) a named `owner_on_call` for first response and (b) a register-side updater (the `register_effect` column + the exercise-02/03 wire). No row terminates at the on-call. Verified by scripted grep: `signal-contract.md` has 12 rows, 12 `register_effect` entries, 12 `escalation_path` entries, 12 digest / escalation targets beyond the first responder.

#### Unpinned threshold
Every threshold has a defended origin recorded either on the row's `threshold_origin` block (shown on `SC-CP-INJ-01` above) or in the evidence pointer. Statistical thresholds cite the drift-metric literature (PSI → Siddiqi band + CarePilot reference study; KS → Massey alpha; MMD → Gretton kernel + bandwidth); SLO thresholds cite the SRE SLO doc; absolute-rule thresholds cite the harm-model row. The `> 0.2` / `> 3σ` / `> 3× baseline` numbers never appear naked.

#### Missing deferral clause
Every row cites the L25 or L30 boundary, or explicitly writes "no L25/L30 dependency" with the reason. Grep: 12 rows, 12 `deferral_boundary` entries, 0 blanks.

### 2.6 Cross-reference note (`signal-contract-cross-refs.md`)

Two subsections — register rows without a contract row, and contract rows without a register row.

#### Register rows without a signal contract row

A walk through `risk-register/2025/CarePilot.yaml` (v2026Q4.2) surfaces these candidates:

- `HR-CP-REFUSAL-09` — refusal-string policy leak. *Signal needed?* Probably not — residual is credited to the mod-108 slot-5 templated refusal, which is a static control. **Decision:** no contract row; manual review on refusal-template changes per mod-103 ch-06 event list.
- `HR-CP-SUPPLY-10` — third-party model supply-chain risk. *Signal needed?* Mod-110 territory; this register row is credited to signed-artifact verification at deploy time. **Decision:** no contract row; mod-110 exercise 05 owns the signing-gate control.
- `HR-CP-TRAIN-11` — training-data poisoning risk. *Signal needed?* Not at runtime — poisoning is a build-time concern. **Decision:** no contract row; mod-105 exercise 03 covers the detection path at build.

Every register-row-without-contract-row entry has an explicit *"not a runtime-signal concern"* justification. No orphan register rows remain.

#### Contract rows without a register row

A walk through the contract shows every row joins to an existing `HR-CP-*` row. If a candidate contract row surfaced during drafting that did not join (an engineering-interest signal, e.g., token-usage distribution for cost forecasting), it would be filed as `status: informational` with no register-row linkage — and that distinction would be called out in this subsection. CarePilot v0.1 has zero `status: informational` rows.

### 2.7 Deliverable index (`mod-109-ex01-signal-contract-drill.md`)

The index artifact that assembles the above into the single markdown the exercise asks for:

1. **System and register summary.** CarePilot — hospital-triage RAG assistant; mod-102 intake record `mod-102/carepilot/intake`; mod-103 register `risk-register/2025/CarePilot.yaml` v2026Q4.2; contract v0.1.0.
2. **Contract front-matter.** Quoted verbatim from `signal-contract.md`.
3. **Row set summary.** The family × row-count table from the coverage artifact (§2.2) plus a pointer to the full contract.
4. **Deferral map excerpt.** The deferral clauses for the S1 rows (`SC-CP-INJ-01`, `SC-CP-JAIL-01`, `SC-CP-PII-01`, `SC-CP-TOOL-01`) quoted verbatim.
5. **Anti-pattern probe report.** The four sections from §2.5 resolved.
6. **Cross-reference note.** Both subsections from §2.6.
7. **Change log.** The v0.1.0 entry.
8. **Sign-off state.** row_author ✔ signed 2026-12-08; system_owner pending; control_owner pending; risk-council-chair pending. The sign-off dry run (stretch) is open.
9. **Open items.** Four rows still carry `blocked_on` pointers at L25 pipeline binding; the stretch-goal contract-linter script is deferred to v0.2; `signal_contracts` back-link field on the register is pending a mod-103 ch-06 event entry.

## 3. Validation steps

1. **All six artifacts exist.** `signal-contract.md`, `signal-contract-coverage.md`, `signal-contract-deferrals.md`, `signal-contract-changelog.md`, `signal-contract-anti-patterns.md`, `signal-contract-cross-refs.md` — all present under `risk/mod-109/carepilot/` and indexed from `mod-109-ex01-signal-contract-drill.md`.
2. **Every row carries all fifteen columns, or is explicitly `status: draft`.** Reviewer greps for `status: draft` and confirms each draft row has a `blocked_on` pointer naming the missing columns. No silent `TBD` placeholders.
3. **Every row has a `register_row_id` that resolves against `risk-register/2025/CarePilot.yaml` v2026Q4.2.** Reviewer greps each `register_row_id` value against the register and confirms a 1:1 join.
4. **Seven families represented or front-matter justification present.** Reviewer confirms every family in `families_in_scope` has at least one row and `families_scoped_out: []` matches the coverage table.
5. **Every `deferral_boundary` cites L25 / L30 or explicitly "no dependency."** Grep for `deferral_boundary:` yields 12 entries, zero blanks, zero generic placeholders.
6. **Every threshold has a defended origin.** Reviewer greps for `threshold_origin:` and the `evidence_pointer` entries; every `> X` or `>= X` has an origin block or a pointer into the evidence folder.
7. **Every S1 row routes beyond the on-call.** Reviewer greps the S1 rows (`SC-CP-INJ-01`, `SC-CP-JAIL-01`, `SC-CP-PII-01`, `SC-CP-TOOL-01`) and confirms `alert_routing` includes security + governance digest + (DPO where PII-linked).
8. **Change log carries v0.1 with reviewer and date.** Present.
9. **Cross-reference note resolves every orphan.** Every mod-103 register row either has a contract row or a written "not a runtime signal" justification; every contract row joins to a register row or is `status: informational`.
10. **Sign-off state is explicit.** Reviewer confirms each sign-off field is either ✔ with date or `pending` — never blank or implied.

## 4. Rubric — review checklist

| # | Criterion | Pass if | Fail if |
|---|---|---|---|
| R1 | Fifteen-column discipline | Every row has all fifteen columns or `status: draft` with explicit `blocked_on` | A row has a silent `TBD` or an unfilled column without `status: draft` |
| R2 | Seven families covered or justified | Each family has ≥ 1 row or front-matter has a one-sentence scoped-out justification pointing at the register row | A family is silently absent, or the front-matter has no justification |
| R3 | Register-join integrity | Every `register_row_id` resolves against the pinned register version | Any `register_row_id` is orphan or ambiguously versioned |
| R4 | Threshold defence per row | Every threshold has a `threshold_origin` block or an evidence pointer naming the origin (Siddiqi / Massey / Gretton / SRE SLO / harm-model row) | A `>` or `>=` appears naked |
| R5 | Two-sided deviation default | Every rate-deviation row is two-sided unless the row carries a written justification for one-sided (chapter 03) | A rate row is silently one-sided |
| R6 | Deferral map completeness | Every row's `deferral_boundary` cites L25 and/or L30 or explicitly "no dependency," with a last-touched date and contact | A row has `deferral_boundary:` blank or generic |
| R7 | Routing beyond on-call | Every S1/S2 row has a register-side updater named, not just an on-call | A row terminates at the on-call |
| R8 | PII row discipline | PII rows have an absolute-rule S1 variant with DPO on routing and a rate-deviation sibling, not a single blended rate row | PII row is only rate-deviation or missing DPO |
| R9 | Per-slice discipline | Where protected slices exist, the aggregate row has at least one per-slice sibling; the sibling cites the mod-106 fairness liaison on routing | Per-slice sibling missing without justification in the front-matter |
| R10 | Change log + sign-off present | v0.1 entry with reviewer; `sign_off` block populated per role (signed or pending) | No change log, or sign-off block absent |
| R11 | Anti-pattern probe resolved | All four chapter-01 anti-patterns called out with a row-level resolution check | A probe section is a restatement, not a check |
| R12 | Orphan analysis done | Register-rows-without-contract-row and contract-rows-without-register-row both enumerated with per-row disposition | Either subsection missing or carries unresolved entries |

Scoring bands: *Pass* — R1–R11 green, R12 complete; *Pass with revisions* — one of R2 / R5 / R9 partial; *Fail* — any of R1 / R4 / R6 / R8 fails.

## 5. Common mistakes

- **Starting from the monitors, not the register.** The resulting contract looks complete but has register rows with no runtime signal and no justification — the exact ad-hoc-dashboard anti-pattern. Walk the register.
- **Filling `TBD` to mark a row shipped.** A row missing any of the fifteen columns is `status: draft`. Use the status + `blocked_on` field; do not fake completion.
- **Naked thresholds.** `PSI > 0.2` is a decoration; `PSI > 0.2 on top-20 features, Siddiqi band + CarePilot reference-window validation study hash:abcd1234` is a threshold. Chapter 01 §"Threshold choices come in three families" names the three defences; use them.
- **Folding PII into a single rate-deviation row.** PII is an absolute-rule signal: *any* confirmed egress is S1, regardless of rate. Chapter 03 §"PII / sensitive-data leakage" is explicit — keep the absolute-rule row and add the rate-deviation row as a secondary S2 on the same register row.
- **One-sided deviation by default.** Chapter 03 §"Deviation is a two-sided signal" pins this. A silenced guardrail is a silent failure that only shows up on the down-rate branch; omitting it ships the "the detector died in a config roll-out and nobody noticed" failure mode.
- **Omitting the per-slice sibling.** Chapter 02 §"Per-slice monitoring" and mod-106 both push against folding per-slice signals into the aggregate. For CarePilot's service-line slices, the per-slice drift and quality rows run alongside the aggregates.
- **No `deferral_boundary`.** The clause is what the auditor reads to answer "who owns the pipeline for this signal?" A row that does not cite L25 or L30 is a row whose ownership is implicitly claimed — and that claim fails under audit.
- **Signal contract as a Notion page.** Chapter 01 §"Versioning and change control" pins this. The contract is repository-versioned alongside the register. Notion pages have no diffs, no reviewers, and no audit trail.
- **Thresholds in the code.** Metric parameters live on the row (or a per-row config); the detectors in exercises 02–03 *read* them. Changing a threshold is a row diff, not a code diff.
- **Skipping the orphan check.** The cross-reference subsection on register-rows-without-contract-rows is where the module's main register-side bug class lives — residuals that are paper claims because no runtime signal can move them. The orphan analysis is the exercise's main audit value.

## 6. References

Only the official sources listed in the work packet (and clearly-labelled project documentation) are cited. Framework versions and category codes are pinned as of 2026-12-08 against the published matrices; at signing, the row author re-confirms each ID against the live list and bumps the contract version if any have moved.

- **NIST AI Risk Management Framework 1.0 (AI 100-1, January 2023) + Playbook.** `https://www.nist.gov/itl/ai-risk-management-framework`; Playbook `https://airc.nist.gov/AI_RMF_Knowledge_Base/Playbook`. The contract's signal → register-field mapping operationalises Playbook subcategories MEASURE 2.4 (effectiveness of AI-system measurement is examined), MEASURE 2.7 (AI system security and resilience are evaluated and documented), MEASURE 3.1 (approaches, personnel, and documentation to identify and track existing and emergent risks), MEASURE 3.2 (risk tracking for settings where AI risks are difficult to assess with available techniques), MANAGE 4.1 (post-deployment AI system monitoring plans are implemented), and MANAGE 4.2 (measurable activities for continual improvements are integrated). The Generative AI Profile (NIST AI 600-1, July 2024) adds the GenAI-specific risk surfaces (hallucination/confabulation, prompt injection, PII leakage, value-chain/third-party) the CarePilot row set covers.
- **OWASP Machine Learning Security Top 10 (v0.3, 2023).** `https://owasp.org/www-project-machine-learning-security-top-10/`. The cross-reference note's build-time versus runtime signal boundary cites ML02:2023 (Data Poisoning Attack) — build-time, out of scope for mod-109 runtime signals, handled by `HR-CP-TRAIN-11` at mod-105 exercise 03 — and ML01:2023 (Input Manipulation Attack) — runtime, covered by the safety-monitor family rows (`SC-CP-INJ-01`, `SC-CP-JAIL-01`) in §2.1. ML06:2023 (AI Supply Chain Attacks) is deferred to mod-110.
- **MITRE ATLAS (matrix version as of 2026-12).** `https://atlas.mitre.org/`. Tactic / technique references used in the safety-monitor rows' `signal_semantics`: `SC-CP-INJ-01` → AML.T0051 (LLM Prompt Injection — Direct variant); `SC-CP-JAIL-01` → AML.T0054 (LLM Jailbreak); `SC-CP-PII-01` and `SC-CP-PII-02-RATE` → AML.T0057 (LLM Data Leakage) and AML.T0024 (Exfiltration via ML Inference API); `SC-CP-TOOL-01` → AML.T0053 (LLM Plugin Compromise). The matrix version string is captured in the contract's `evidence_pointer` folder at signing so re-runs can re-resolve the IDs.
- **Module running system.** CarePilot — hospital triage-support RAG assistant; introduced in `lessons/mod-101-ai-risk-frameworks-and-position/exercises/exercise-01-nist-ai-rmf-obligation-to-engineering-artifact-map.md`; mod-102 harm model and mod-103 register in `risk-register/2025/CarePilot.yaml`; mod-108 guardrail inventory and slot-set in the mod-108 exercise-01 solution in this repository.
- **mod-103 register schema.** The fifteen-column contract row schema joins to the register row's `id`, `residual_state`, `likelihood_evidence`, `control_status`, `monitor_last_fired`, `near_miss_last_7d`, and `treatment_flag` fields defined in mod-103 chapters 03 and 06.
- **mod-108 guardrail inventory.** Chapter 03 of this module names mod-108 guardrails as the upstream event source for the safety-monitor family of rows. The CarePilot slot set and guardrail identifiers are inherited from the mod-108 exercise-01 solution (slots 1-5 named there).
- **Exercise prompt.** `lessons/mod-109-continuous-monitoring-and-risk-register-integration/exercises/exercise-01-risk-signal-contract-drill.md`.
- **Chapter 01 of mod-109.** `lessons/mod-109-continuous-monitoring-and-risk-register-integration/01-the-risk-signal-contract.md` — defines the fifteen-column schema, the five-condition monitor test, cadence / threshold discipline, peer boundaries, and the versioning rule.

<!-- The contract carries no residual-risk credit at v0.1 — residual credit requires measurement, which exercises 02 and 03 produce. The register-effect column is the wire; the credited residual move lands after a tripped record exists. -->
