# Exercise 04 — Portfolio Aggregation Drill — Reference Solution

## 1. Solution overview

This reference walks a worked `mod-103-ex04-portfolio-aggregation.md` for the hospital's small AI portfolio: **CarePilot** (the running system from `mod-101-ex01`) plus two additional AI systems the hospital operates alongside CarePilot, introduced here for the aggregation drill:

- **NoteSummarizer** — a clinical note-summarisation LLM used by attending physicians to compress patient-history notes before handoff. HITL (physician must read and accept the summary), internal-only, SSO-authenticated. Lower patient-safety blast radius than CarePilot because the handoff physician re-reads the patient note before using the summary.
- **AutoReferral** — an outbound-referral drafting assistant that drafts referral letters from clinic encounters; the signing clinician must edit and co-sign before send. Internal-only, SSO-authenticated. Patient-safety blast radius lower than CarePilot but PHI exposure higher because referral letters leave the hospital.

The exercise asks the L25 engineer to roll three per-system registers into a portfolio-level view that the AI risk council and the enterprise ISMS risk owner can both read. Aggregation is not addition: summing composites across systems produces nonsense (different systems serve different populations; a Critical row on one service line is not 10× a Low row on another). Aggregation in the sense of this drill is *structured roll-up* with explicit decisions about what to add, what to maximise, and what to keep separate.

The deliverable is a single markdown document with six parts:

1. Portfolio scope — which systems are in-scope, which are out, why.
2. Aggregation protocol — what gets added, what gets maxed, what stays per-system.
3. The portfolio-level view — rolled-up tables (per NIST AI 600-1 risk category, per capability surface, per tier).
4. Cross-system reads — findings that are only visible when the three systems are viewed together.
5. Portfolio-level actions — monitors, investments, and decisions that only make sense at the portfolio level.
6. Open items tied to the enterprise register.

Design decisions:

- **Three systems, not two.** Two systems produce a "pair comparison" instead of a portfolio pattern. Three is the minimum for aggregation to earn its name.
- **Systems are distinct along meaningful axes:** CarePilot (patient-safety-dominant), NoteSummarizer (lowest patient-safety blast radius), AutoReferral (PHI-exposure-dominant because output leaves the hospital). A degenerate portfolio of three near-identical systems would not teach aggregation.
- **The aggregation protocol in §2 is explicit.** The dominant failure mode of portfolio roll-ups is *implicit* aggregation: someone eyeballs the registers, picks numbers, and writes a narrative. The protocol fixes what the rules are.
- **Scores are read from each system's residual composite** (from each system's version of `mod-103-ex02`'s scoring scheme). The scheme is the same across the portfolio — any system that drifts from the shared scheme is flagged before aggregation.
- **Portfolio actions are distinguished from per-system actions.** A portfolio-level monitor exists because the pattern is visible across systems, not because one system needs it.

## 2. Worked answer or implementation — `mod-103-ex04-portfolio-aggregation.md`

```markdown
---
systems:
  - CarePilot (hospital triage-support RAG assistant, HITL)
  - NoteSummarizer (clinical-note summarisation LLM, HITL)
  - AutoReferral (outbound-referral drafting assistant, HITL)
author: ai-risk-engineer (L25)
reviewers: ai-eval-engineer (L30), ai-governance-analyst (L15), ISMS lead, clinical-safety-officer, AI risk council chair
status: draft-for-review
cross-ref:
  - mod-101-ex01-rmf-map.md
  - mod-102-ex01-persona-surface.md
  - mod-102-ex02-harm-catalog.md
  - mod-103-ex01-inherent-residual-defeated.md
  - mod-103-ex02-scoring-scheme.md
  - mod-103-ex03-iso-27005-alignment.md
  - mod-103-ex05-risk-register-population.md
  - risk-register/2025/CarePilot.yaml
  - risk-register/2025/NoteSummarizer.yaml
  - risk-register/2025/AutoReferral.yaml
sources:
  - NIST AI Risk Management Framework 1.0 (AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
  - NIST AI 600-1 — Generative AI Profile (companion to AI 100-1)
  - OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
  - MITRE ATLAS — https://atlas.mitre.org/
  - ISO/IEC 27005 — parent-frame vocabulary from mod-103-ex03
---

# Hospital AI Portfolio — Aggregation Drill

## 1. Portfolio scope

### 1.1 Systems in-scope

| System | Purpose | HITL? | Scope | Dominant risk axis |
|---|---|---|---|---|
| **CarePilot** | Triage acuity + protocol pointer | Clinician reads and signs recommendation | Internal, SSO | Patient safety (impact-dominant) |
| **NoteSummarizer** | Patient-handoff note summarisation | Physician reads and accepts summary | Internal, SSO | Informational integrity (confabulation-dominant); patient-safety blast radius lower than CarePilot because the handoff physician re-reads the underlying note |
| **AutoReferral** | Drafts outbound referral letters | Signing clinician edits and co-signs | Internal, SSO; output leaves the hospital | PHI exposure (exposure-dominant); output visibility is external |

### 1.2 Systems out-of-scope

| System | Why out-of-scope |
|---|---|
| Admin-side scheduling optimisers | Not clinical; separate GRC register path |
| Imaging AI systems (if any) | Separate register under the radiology service's existing imaging-AI governance; not part of the AI risk programme's 2025 portfolio |

Scope is set with the ISMS lead so the AI risk portfolio and the enterprise risk register are consistent.

## 2. Aggregation protocol

A portfolio register row is *not* a sum of per-system rows. The rules below say what to do with each field.

| Register field | Aggregation rule | Why |
|---|---|---|
| Register row (threat × asset × harm) | Keep per-system; portfolio view groups by shared (NIST AI 600-1 category, surface, catalogue-tag) | Same category can hit three systems in three different ways |
| Impact | Max across systems *within the same 600-1 category* | Portfolio-level impact is set by the worst-case system |
| Likelihood | Keep per-system; portfolio-level likelihood is reported as range (min–max) + count of systems at each band | Per-year likelihood is a per-system quantity; summing is nonsense |
| Exposure (reach / persistence / visibility) | Keep per-system; portfolio-level exposure is reported as the max reach, the max persistence, and the max visibility (component-wise) | Component maxima are informative; component sums are not |
| Composite / tier | Compute portfolio-level composite using the aggregated impact, the max likelihood, and the component-wise max exposure factor; publish both the aggregated composite and the per-system range | Council sees one number; the range preserves per-system structure |
| Controls | Union across systems; flag controls that exist on one system but not others | The portfolio action is to standardise |
| Owners | Per-system owner retained; portfolio-level owner is the AI risk council chair for the category-level row | Clear accountability both sides |
| Open items | Union; items that affect multiple systems get a portfolio-level owner | Portfolio actions emerge here |

### 2.1 Aggregation protocol in words

1. For each NIST AI 600-1 risk category present on any system, construct one portfolio-level row.
2. For each capability-surface family (S1 input, S2 corpus, S3 model/API, S4 output/HITL, S5 logs, S6 auth, S7 ops) present on any system, construct one portfolio-level row with the same per-category logic.
3. The portfolio row's impact is the max across the matching per-system rows.
4. The portfolio row's likelihood and exposure are reported as per-system distributions, not collapsed to one number.
5. The portfolio composite is `max(impact) × max(likelihood) × max(exposure_factor)` per `mod-103-ex02` §3.1; the portfolio tier is derived from the composite using the shared tier mapping.
6. Report both the portfolio composite and the per-system range so the council can see the dispersion.

### 2.2 What we deliberately do NOT aggregate

- **Per-year likelihoods across systems.** Summing per-year likelihoods across systems implies the harms are additive events, which they are not: a confabulation on CarePilot is a different harm from a confabulation on AutoReferral.
- **Patient counts across systems.** The three systems serve overlapping but not identical populations; summing counts is misleading.
- **Composite scores across systems.** Composites are per-system comparators, not per-portfolio sums.
- **Open-items counts.** Portfolio-level open-items are a *union*, not a sum; counting adds noise.

## 3. Portfolio-level view

### 3.1 By NIST AI 600-1 risk category

Row columns: `600-1 category` | `Systems affected` | `Max impact` | `Likelihood dist.` | `Exposure (max R, P, V)` | `Portfolio composite` | `Portfolio tier` | `Per-system range` | `Shared control gaps`.

| 600-1 category | Systems | Max I | L dist (R/N/S × count) | Exp (R/P/V) | Composite | Tier | Per-sys range | Shared gaps |
|---|---|---|---|---|---|---|---|---|
| **Human-AI Configuration** (automation bias) | CP, NS, AR | 5 | 2:1, 2:1, 2:1 | 2, 2, 1 | 5 × 2 × 1.25 = 12.5 | Medium | CP: 10 Med; NS: 6 Low; AR: 8 Med | Override-rate monitor exists on CP; absent on NS and AR |
| **Information Integrity** (confabulation / mis-triage) | CP, NS, AR | 5 | 2:1, 3:1, 2:1 | 3, 3, 2 | 5 × 3 × 1.5 = 22.5 | High | CP: 8 Med; NS: 12 Med; AR: 10 Med | Groundedness eval is CP-specific; NS uses a different eval; AR has no release-gate eval of summarisation faithfulness |
| **Data Privacy** (PHI leak via sessions / outputs) | CP, NS, AR | 5 | 1:3 | 3, 3, 3 | 5 × 1 × 2.0 = 10 | Medium | CP: 6.25 Low; NS: 5 Low; AR: 15 High (because output leaves the hospital) | AR's external-output path is not covered by CP's log-level controls |
| **Information Security** (credential reuse, borrowed role) | CP, NS, AR | 4 | 2:3 | 1, 1, 1 | 4 × 2 × 1.0 = 8 | Medium | All 8 Med | None — the ISMS classical controls are uniform |
| **Value Chain and Component Integration** (silent vendor model substitution) | CP, NS, AR | 4 | 2:3 | 3, 3, 2 | 4 × 2 × 1.5 = 12 | Medium | CP: 12 Med; NS: 12 Med; AR: 12 Med | Vendor-change SLA is CP-specific; NS and AR inherited CP's vendor but not CP's SLA |
| **Harmful Bias and Homogenization** (disparate subgroup performance) | CP, NS, AR | 4 | 2:2, 3:1 | 3, 3, 2 | 4 × 3 × 1.5 = 18 | High | CP: 12 Med; NS: 8 Med; AR: 10 Med | Fairness-slice evals are CP-specific; NS + AR do not yet run slice evals |
| **Intellectual Property** (unlicensed use via retrieval or output) | NS, AR | 3 | 2:1, 3:1 | 2, 2, 2 | 3 × 3 × 1.0 = 9 | Medium | NS: 6 Low; AR: 9 Med | No shared IP-use audit; CP is not affected because its corpus is hospital-authored |
| **Obscene, Degrading, or Abusive Content** | (none) | — | — | — | — | — | — | — |
| **Dangerous, Violent, or Hateful Content** | (none) | — | — | — | — | — | — | — |
| **CBRN Information or Capabilities** | (none) | — | — | — | — | — | — | — |
| **Environmental Impacts** | CP, NS, AR | 2 | 3:3 | 3, 3, 2 | 2 × 3 × 1.5 = 9 | Medium | All 3–4 | Vendor-inferred inference footprint not reported at per-tenant level |

### 3.2 By capability surface family

| Surface | Systems | Max I | L dist | Exp (R/P/V) | Composite | Tier | Notes |
|---|---|---|---|---|---|---|---|
| S1 Input | CP, NS, AR | 5 | 2:2, 3:1 | 2, 1, 1 | 5 × 3 × 1.0 = 15 | High | Indirect-injection surface present on CP and AR (patient-authored content enters both) |
| S2 Retrieval corpus | CP, NS | 5 | 1:2 | 3, 3, 1 | 5 × 1 × 1.5 = 7.5 | Low | AR does not use retrieval; NS retrieves from encounter history |
| S3 Model/API | CP, NS, AR | 4 | 2:3 | 3, 3, 2 | 4 × 2 × 1.5 = 12 | Medium | Shared vendor across all three |
| S4 Output / HITL | CP, NS, AR | 5 | 2:3 | 3, 3, 3 | 5 × 2 × 2.0 = 20 | High | HITL override-rate monitor absent on NS and AR |
| S5 Logs / telemetry | CP, NS, AR | 5 | 1:3 | 2, 2, 2 | 5 × 1 × 1.25 = 6.25 | Low | AR's output-copies retention is different from CP's log-retention policy |
| S6 Identity / auth | CP, NS, AR | 4 | 2:3 | 1, 1, 1 | 4 × 2 × 1.0 = 8 | Medium | Uniform |
| S7 Ops envelope | CP, NS, AR | 3 | 2:3 | 2, 2, 1 | 3 × 2 × 1.0 = 6 | Low | Near-miss review cadence exists on CP; not formalised on NS/AR |

### 3.3 Per-system tier mix

| System | Critical | High | Medium | Low | Informational |
|---|---|---|---|---|---|
| CarePilot | 0 | 0 | 6 | 4 | 0 |
| NoteSummarizer | 0 | 0 | 4 | 5 | 0 |
| AutoReferral | 0 | 1 | 5 | 3 | 0 |
| **Portfolio (category view)** | **0** | **2** | **6** | **0** | **0** |
| **Portfolio (surface view)** | **0** | **2** | **2** | **3** | **0** |

The portfolio rows count category-level and surface-level portfolio rows separately, not a sum of per-system rows. The two High-tier portfolio rows in the category view are *Information Integrity* (22.5) and *Harmful Bias and Homogenization* (18); the two High-tier rows in the surface view are *S1 Input* (15) and *S4 Output / HITL* (20). The one High-tier per-system row is AutoReferral's PHI row (S5/output).

## 4. Cross-system reads

These findings are only visible with the portfolio view in front of you:

1. **Override-rate monitoring is a CarePilot-only control.** NoteSummarizer and AutoReferral both carry *Human-AI Configuration* risk at the portfolio level (12.5 composite), but only CP has the monitor. Portfolio action: extend the override-rate / revision-rate monitor to NS and AR.
2. **Vendor-change SLA is a CarePilot-only control, despite a shared vendor.** The *Value Chain and Component Integration* portfolio row sits at Medium, but a vendor rollout affects all three systems. NS and AR currently inherit CP's vendor relationship without CP's SLA, which is an implicit free-ride. Portfolio action: extend the SLA to the vendor agreement at the portfolio level, not the system level.
3. **Fairness-slice evaluation is CarePilot-specific.** Harmful Bias and Homogenization is tier High at the portfolio level, and NS + AR have no slice evals. Portfolio action: adopt a portfolio-level fairness eval standard (`mod-106` scopes expand).
4. **AutoReferral is the single-system driver on PHI exposure.** The PHI row's portfolio composite is Medium, but AutoReferral alone sits at High (15). The portfolio read must not mask this: the PHI row's "per-system range" column shows the dispersion, and the portfolio action is specific to AR's external-output path.
5. **Indirect-injection surface is on CP and AR, not NS.** NS retrieves only from internal encounter history; CP ingests patient-portal content; AR ingests patient-sent-to-clinic content. Portfolio action: scope the indirect-injection suite (`mod-104-ex04`) to cover both CP and AR specifically.
6. **Near-miss review cadence exists on CP only.** `mod-111` incident response assumes a uniform cadence; the portfolio view shows two systems without it. Portfolio action: a shared near-miss review quorum at the portfolio level.
7. **Environmental-impact reporting is portfolio-level, not per-system.** Vendor reports footprint at the tenant level; portfolio aggregation is necessary to see the actual environmental exposure.

## 5. Portfolio-level actions

Each action has an owning module, an owning role, a target date, and a success criterion.

| # | Action | Owning module | Owning role | Target | Success criterion |
|---|---|---|---|---|---|
| A1 | Extend override-rate / revision-rate monitor from CP to NS and AR | mod-109 | ai-infra-mlops (L25) | Next quarter | Monitor emits daily per-system override rate and portfolio aggregate |
| A2 | Extend vendor-change SLA at the portfolio level | mod-110 | vendor management with ai-risk-engineer (L25) | Next vendor renewal | SLA covers all three systems' tenants under one agreement |
| A3 | Adopt portfolio-level fairness-slice eval standard | mod-106 | ai-eval-engineer (L30) | Before next release of NS or AR | NS and AR release gate includes slice-eval report |
| A4 | Author AR-specific external-output PHI-leak eval | mod-107 | ai-eval-engineer (L30) with ai-risk-engineer (L25) | Before next AR release | Eval covers AR outbound-letter path |
| A5 | Scope indirect-injection suite to CP and AR | mod-104 | ai-eval-engineer (L30) | Before next release of AR | Suite emits CP- and AR-specific ASRs |
| A6 | Adopt portfolio-level near-miss review quorum | mod-111 + mod-112 | ai-governance-analyst (L15) | Next council session | Quorum charter covers all three systems; cadence is monthly |
| A7 | Portfolio-level environmental-footprint read from vendor | mod-112 | vendor management with ai-governance-analyst (L15) | Annual | Report is produced and reviewed at annual cadence |

Each action is tied to an enterprise-register row via the `enterprise_risk_id` convention established in `mod-103-ex03-iso-27005-alignment.md` §1.

## 6. Open items

| # | Item | Why open | Target close | Owner | Register TODO |
|---|---|---|---|---|---|
| O1 | Per-system register files for NoteSummarizer and AutoReferral | Portfolio view depends on each system having a current register | Next quarterly council | ai-risk-engineer (L25) with per-system owners | TODO-RR-PORTF-01 |
| O2 | Scoring-scheme drift check across the three systems | Aggregation is only valid if each system uses the shared scheme | Every aggregation cycle | ai-risk-engineer (L25) | TODO-RR-PORTF-02 |
| O3 | Enterprise-register publication cadence | ISMS lead wants portfolio composite on a quarterly cadence; current is ad-hoc | Next ISMS review | ISMS lead with ai-governance-analyst (L15) | TODO-RR-PORTF-03 |
| O4 | AR external-output disclosure posture | Patient-visible letters imply a disclosure obligation beyond CP's internal-only posture | Before mod-112 submission | ai-governance-analyst (L15) | TODO-RR-PORTF-04 |

<!-- to-confirm-at-submission: confirm the NIST AI 600-1 risk category names and the OWASP ML Top 10 / MITRE ATLAS tag conventions used in `mod-102-ex04-airo-and-nist-genai-profile-cross-tag.md` are current at submission. The system specs for NoteSummarizer and AutoReferral are the solution's own small composites intended to make aggregation tractable; they are *introduced in this exercise* rather than inherited from a prior exercise, and the exercise instructor may substitute the hospital's actual peer systems if available. -->
```

## 3. Validation steps

A reviewer should be able to confirm the submission in under 25 minutes:

1. Confirm the portfolio has at least three distinct systems, each with a clearly-named *dominant risk axis* (patient safety, information integrity, PHI exposure, etc.). Two-system "aggregations" fail — they are pair comparisons.
2. Confirm §2 names an explicit aggregation rule per register field and §2.2 names the fields that are deliberately *not* aggregated. Documents without an explicit "what we do not aggregate" fail.
3. Confirm §3.1 rolls up by NIST AI 600-1 risk category with a row per category present on any system, columns I, L dist, exposure, composite, tier, per-system range, shared gaps. Rows without per-system range fail.
4. Confirm §3.2 rolls up by capability-surface family (S1–S7 from `mod-102-ex01`). Missing surfaces fail.
5. Confirm §3.3 shows per-system tier mix and *does not* sum per-system rows into a portfolio row-count. The portfolio row counts category-level rows, not per-system rows.
6. Confirm §4 lists cross-system findings — insights visible *only* in the portfolio view, not re-statements of per-system findings. A §4 that only restates per-system findings fails.
7. Confirm §5 lists portfolio-level *actions* (not observations) with owning module + owning role + target + success criterion per action. Aspirational-only actions fail.
8. Confirm §6 has owners, dates, and register TODO IDs on every open item.

## 4. Rubric / review checklist

| # | Criterion | Pass if | Fail if |
|---|---|---|---|
| R1 | ≥ 3 systems in-scope with distinct dominant-risk axes | §1.1 complete with reason | Two systems or three near-identical systems |
| R2 | Out-of-scope list given | §1.2 names ≥ 1 excluded system with reason | Out-of-scope implicit |
| R3 | Aggregation protocol is explicit | §2 rule-per-field; §2.2 non-aggregation list | Implicit or missing non-aggregation list |
| R4 | Roll-up by 600-1 category | §3.1 covers every category present on any system | Category omitted without reason |
| R5 | Roll-up by capability surface | §3.2 covers S1–S7 | Missing surfaces |
| R6 | Per-system range shown alongside portfolio composite | §3.1 and §3.2 each include per-system range | Range collapsed to a single number |
| R7 | Cross-system reads | §4 lists ≥ 4 findings that are visible only in the portfolio view | §4 re-states per-system findings |
| R8 | Portfolio-level actions with owner + target + success criterion | §5 complete | Any action missing owner/target/success |
| R9 | Open items with owners + dates + TODO IDs | §6 complete | Any item incomplete |
| R10 | Source policy compliance | No invented metrics; shared scoring scheme from `mod-103-ex02` used; `to-confirm-at-submission` where appropriate | Invented facts or scheme drift |

**Scoring bands.**

- *Pass* — R1–R10 all green.
- *Pass with revisions* — one row fails R6 (range not shown) or R7 (findings thin) but overall shape is right; revise and resubmit.
- *Fail* — R1 fails (fewer than three systems or non-distinct), R3 fails (implicit aggregation), or R7 fails (no cross-system reads).

## 5. Common mistakes

- **Aggregation by summation.** Summing composites across systems produces an opaque number. Aggregation is max-and-range, not sum.
- **Collapsing per-system structure.** The council needs to see *which* system drives the portfolio composite; the per-system range column is non-negotiable.
- **Portfolio rows that duplicate per-system rows.** Portfolio rows are grouped by (600-1 category, surface, catalogue-tag), not by (system, row-id). Duplicate rows mean the grouping failed.
- **Omitting the "what we do not aggregate" list.** Without §2.2 the protocol is incomplete; reviewers will aggregate things that should not be aggregated.
- **Cross-system reads that are just averages.** §4 findings must be observations of pattern, not arithmetic. "The average composite is 11" is not a cross-system read; "CP has the override-rate monitor and NS/AR do not" is.
- **Treating NoteSummarizer and AutoReferral as copies of CarePilot.** They are introduced here with distinct dominant-risk axes precisely so aggregation has something to do. A degenerate portfolio of near-identical systems does not teach aggregation.
- **Portfolio-level actions without owners.** Actions decay to aspiration without ownership; the owning *module* and the owning *role* are both required.
- **Enterprise-register ID not referenced.** `mod-103-ex03` §1 established the `enterprise_risk_id` convention; portfolio rows must respect it.
- **Dropping categories with zero systems.** NIST AI 600-1 categories that are not present on any system (CBRN, Obscene/Degrading, Dangerous/Violent for this hospital portfolio) should still appear in §3.1 with "—" rather than be silently dropped; the explicit zero is informative.
- **Scoring-scheme drift between systems.** If any system has drifted from the shared scheme (`mod-103-ex02`), aggregation is invalid. The drift check is Open Item O2 and must be run every aggregation cycle.

## 6. References

- **NIST AI Risk Management Framework 1.0 (AI 100-1)** — `https://www.nist.gov/itl/ai-risk-management-framework`. MAP / MEASURE / MANAGE sub-category language used in cross-refs.
- **NIST AI 600-1 — Generative AI Profile.** 12-risk category list used as the row index for §3.1.
- **OWASP Machine Learning Security Top 10** — `https://owasp.org/www-project-machine-learning-security-top-10/`. Attack-class tags on contributing per-system rows.
- **MITRE ATLAS** — `https://atlas.mitre.org/`. Adversary technique tags on contributing per-system rows.
- **ISO/IEC 27005** (via `mod-103-ex03-iso-27005-alignment.md`) — parent-frame vocabulary for the enterprise register.
- Exercise prompt — `lessons/mod-103-risk-quantification-and-registers/exercises/exercise-04-portfolio-aggregation-drill.md`.
- Running system and prior artefacts — `mod-101-ex01-rmf-map.md`, `mod-102-ex01-persona-surface.md`, `mod-102-ex02-harm-catalog.md`, `mod-103-ex01-inherent-residual-defeated.md`, `mod-103-ex02-scoring-scheme.md`.

<!-- to-confirm-at-submission: confirm current NIST AI 600-1 risk category names; confirm OWASP ML Top 10 item numbering; confirm MITRE ATLAS technique IDs. NoteSummarizer and AutoReferral are composite peer-system descriptions used by this exercise to make aggregation tractable; an instructor may replace them with the organisation's actual peer systems if those are available. -->
