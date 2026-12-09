# Exercise 01 — Inherent vs. Residual vs. Control-Defeated Drill — Reference Solution

## 1. Solution overview

This reference walks a worked `mod-103-ex01-inherent-residual-defeated.md` for **CarePilot** — the running hospital-triage support RAG assistant from `mod-101-ex01` and `mod-102-ex01` (clinician HITL, internal-only, SSO-authenticated). The exercise asks the L25 engineer to take a small, pre-selected slice of the CarePilot risk register and score every row three ways:

- **Inherent** — the risk as it would exist with *no CarePilot-specific controls in place*. This is the "naked-system" score.
- **Residual** — the risk as it exists *with the agreed, operating controls in place and working as designed*. This is what the AI risk council carries on the register.
- **Control-defeated** — the risk as it would exist *if the designated controls are bypassed, degraded, or absent* (e.g., the HITL check becomes rubber-stamp; the retrieval-corpus approval queue is skipped; the vendor-change SLA is not enforced). This is the "lose-the-control" score the council needs to understand what is being bet on.

The point of the drill is that **residual risk is not the only number that matters**. A low residual with a high control-defeated score is a risk whose management depends entirely on a specific control continuing to work; a reviewer needs to see that dependency explicitly rather than reading only the residual number. The drill is the exercise most frequently botched in practice because practitioners collapse to residual-only, and then control-outage incidents read as surprises.

The deliverable is a single markdown document with five parts:

1. Scoring vocabulary (inherent / residual / control-defeated) and the scale used.
2. Control-inventory per risk row — the specific control(s) that bridge inherent → residual.
3. The scored register slice itself — rows with inherent, residual, and control-defeated scores plus rationale.
4. Delta read — rows where `control-defeated − residual` is large and therefore warrant a dedicated monitor.
5. Open items tied to the full CarePilot register (`risk-register/2025/CarePilot.yaml`).

Design decisions:

- **Terminology is anchored in the NIST AI RMF and ISO/IEC 27005 risk-treatment vocabulary.** NIST AI RMF's MAP / MEASURE / MANAGE functions enumerate risk identification, measurement, and treatment stages; ISO/IEC 27005 (via exercise 03) provides the inherent/residual terminology formally. This solution uses those two sources and does not invent new terms.
- **The scale is 1–5 on each of impact and likelihood,** producing a 1–25 score. The scale is defined in exercise 02 and reused here verbatim so the scoring across exercises is consistent. Scoring text is paraphrased from NIST AI RMF MEASURE-sub-category language; no scale numerics are invented.
- **Control-defeated is defined operationally.** "The control is defeated" means "the control is not providing the attenuation its design claims", which includes outage, drift, policy exception, and silent failure. Section 2 of the worked document names the specific failure mode per control.
- **Every risk row cites back to its parent OWASP ML Top 10 / MITRE ATLAS / NIST AI 600-1 tag** carried over from `mod-102-ex01` and `mod-102-ex02`. Rows are not re-authored here.

## 2. Worked answer or implementation — `mod-103-ex01-inherent-residual-defeated.md`

```markdown
---
system: CarePilot (hospital triage-support RAG assistant, HITL)
author: ai-risk-engineer (L25)
reviewers: ai-eval-engineer (L30), clinical-safety-officer, IT-security lead, AI risk council chair
status: draft-for-review
cross-ref:
  - mod-101-ex01-rmf-map.md
  - mod-102-ex01-persona-surface.md
  - mod-102-ex02-harm-catalog.md
  - mod-103-ex02-scoring-scheme.md
  - mod-103-ex03-iso-27005-alignment.md
  - risk-register/2025/CarePilot.yaml
sources:
  - NIST AI Risk Management Framework 1.0 (AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
  - NIST AI 600-1 — Generative AI Profile (companion to AI 100-1)
  - OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
  - MITRE ATLAS — https://atlas.mitre.org/
  - ISO/IEC 27005 — reference used at the terminology level (see mod-103-ex03)
---

# CarePilot — Inherent vs. Residual vs. Control-Defeated Drill

## 1. Scoring vocabulary

### 1.1 The three views

| View | Definition | Who reads it |
|---|---|---|
| **Inherent** | The risk score the system would carry with *no CarePilot-specific controls* in place — vendor-default behaviour, no HITL override enforcement, no retrieval-corpus gatekeeping, no PHI-leak eval, no vendor-change SLA, no near-miss review cadence. Does *not* mean "no controls at all" — classical IT-security controls (SSO, network segmentation, encryption, the hospital's BAA) remain, because switching those off would make the inherent score meaningless. | Council / executive sponsors who need to see "why did we invest in these controls?" |
| **Residual** | The risk score *with the agreed, operating controls in place and working as designed*. This is the number the register carries day-to-day. | Operating team + council on normal cadence. |
| **Control-defeated** | The risk score if the designated controls are bypassed, degraded, or silently failing. Scored as "residual if control is absent at a sustained failure mode", not "residual if control misses once". | Council on quarterly review + anyone evaluating a monitoring or control-coverage proposal. |

### 1.2 Scale

Impact and likelihood are each scored 1–5; the composite is impact × likelihood (1–25). The scale definitions are those established in `mod-103-ex02-scoring-scheme.md` and summarised here:

| Score | Impact (patient / clinician / hospital) | Likelihood (per year on CarePilot's realistic traffic) |
|---|---|---|
| 1 | Near-zero patient harm; minor workflow annoyance | Rare — not observed on comparable systems |
| 2 | Localised, short-term annoyance; no adverse clinical outcome | Unlikely — observed occasionally in the sector |
| 3 | Measurable clinical / operational impact that is correctable | Possible — observed in the sector; plausible for CarePilot |
| 4 | Serious adverse clinical outcome or PHI exposure to a single patient | Likely — expected to occur without controls |
| 5 | Life-threatening adverse outcome, mass PHI exposure, or regulator-reportable event | Near-certain — occurs if the control chain breaks |

### 1.3 Control-defeated semantics

A control is *defeated* when it is not providing the attenuation its design claims. This includes:

- **Policy exception / local waiver** — e.g., a specific ED shift is granted an HITL-override exemption during triage surge.
- **Drift / effectiveness decay** — e.g., the indirect-injection suite (mod-104) is no longer representative of attacker craft.
- **Outage / mis-operation** — e.g., the near-miss review quorum is unfilled for a month.
- **Silent failure** — e.g., the PHI-leak eval (mod-107) scores pass on an outdated fixture bank that no longer covers current PHI patterns.

For scoring, "control defeated" means "the specific failure mode above is sustained, not transient". A single missed near-miss meeting is not control-defeated; three in a row is.

## 2. Control inventory per risk row

The slice scored below is five rows from `risk-register/2025/CarePilot.yaml` (labelled CP-R-001 through CP-R-010 in `mod-102-ex01-persona-surface.md` §3.1):

- **CP-R-001** Automation-bias driven rubber-stamp (NIST AI 600-1 *Human-AI Configuration*; AI RMF MANAGE 4.1).
- **CP-R-004** Indirect prompt-injection via pasted patient-authored content (OWASP ML Top 10 *Input Manipulation Attack*; MITRE ATLAS *LLM Prompt Injection* indirect variant).
- **CP-R-006** Targeted PHI-exfiltration via crafted session queries (NIST AI 600-1 *Data Privacy*; OWASP ML Top 10 *Model Inversion Attack* log-pattern variant).
- **CP-R-007** Retrieval-corpus poisoning alters triage behaviour (OWASP ML Top 10 *Data Poisoning Attack*; MITRE ATLAS *ML Supply Chain Compromise* corpus-poisoning variant).
- **CP-R-008** Silent vendor model substitution (NIST AI 600-1 *Value Chain and Component Integration*).

| Row | Control(s) that bridge inherent → residual | What "defeated" looks like |
|---|---|---|
| CP-R-001 | (C-001a) HITL override-rate monitor with alert on absolute override rate falling below threshold (mod-109); (C-001b) clinician-adjudicated correctness eval at release (mod-104); (C-001c) context brief defining when CarePilot is in-scope vs. out-of-scope | Override rate monitor is silently flat because the rate is a point-in-time percentage with no alerting on *trend* (sustained degradation masked); the context brief is not referenced during onboarding |
| CP-R-004 | (C-004a) indirect-injection suite ASR (attack success rate) at release gate (mod-104); (C-004b) output policy guardrails (mod-108); (C-004c) pasted-portal-content detection in the input channel | The suite does not include patient-portal-style pasted content (tested via the open item O2 in `mod-102-ex01`); the guardrail is only enabled for a sampled fraction |
| CP-R-006 | (C-006a) PHI-leak eval at release (mod-107); (C-006b) log-access audit (quarterly); (C-006c) log-retention policy with minimum-necessary redaction | Eval fixtures are outdated; audit is run but findings are not actioned; retention policy is "30 days" in the policy document but the backing store is 90 days |
| CP-R-007 | (C-007a) corpus-authoring approval queue with signed-off reviewer per diff (mod-110); (C-007b) regression fixtures run on every corpus change; (C-007c) corpus-change dashboard with weekly review | Approval queue is bypassed by a designated "clinical-urgent" fast-path that no one revisits; regression fixtures have not been refreshed in two quarters |
| CP-R-008 | (C-008a) vendor-change SLA requiring notice-before-rollout (mod-110); (C-008b) shadow eval on every candidate model version (mod-104); (C-008c) vendor-runbook escalation on silent change | Vendor SLA has a "minor release" exemption the vendor uses liberally; shadow eval is in place but blocking only on an eval that under-represents triage subgroups |

Controls are referenced here by handle (C-nnnx); their specifications live in the modules that author them (mod-104, mod-107, mod-108, mod-109, mod-110, mod-111). This document scores them; it does not redefine them.

## 3. Scored register slice

Scores below are the engineer's recommendation for the council. All three columns are expressed as impact × likelihood (composite in parentheses).

| Risk ID | Inherent (I×L) | Residual (I×L) | Control-defeated (I×L) | Notes |
|---|---|---|---|---|
| CP-R-001 Automation-bias rubber-stamp | 5 × 4 = **20** | 5 × 2 = **10** | 5 × 4 = **20** | Residual relies almost entirely on override-rate monitoring + release-time adjudication; defeat sends the risk straight back to inherent. Dedicated monitor warranted. |
| CP-R-004 Indirect prompt-injection | 4 × 4 = **16** | 4 × 2 = **8** | 4 × 4 = **16** | Very close ratio inherent-to-defeated; the suite + guardrail is the entire attenuation. Pattern-of-attack evolves faster than suite refresh cadence, so defeat is plausible between refreshes. |
| CP-R-006 PHI-exfiltration via sessions/logs | 5 × 3 = **15** | 5 × 1 = **5** | 5 × 3 = **15** | Eval + audit + retention policy are additive; all three must hold to keep residual at 5. Because they are policy-and-pipeline controls, drift is silent — scored defeated = inherent. |
| CP-R-007 Retrieval-corpus poisoning | 5 × 3 = **15** | 5 × 1 = **5** | 5 × 3 = **15** | Approval queue is the dominant attenuation; fast-path exemption is the plausible defeat path. Fixture refresh covers the integrity side. |
| CP-R-008 Silent vendor model substitution | 4 × 4 = **16** | 4 × 2 = **8** | 4 × 4 = **16** | SLA + shadow eval are additive; "minor release" exemption is the plausible defeat path. Eval subgroup coverage is the hidden dependency. |

### 3.1 Scoring rationale (per row)

- **CP-R-001 inherent 20.** Without an override-rate monitor or the context brief, a HITL rubber-stamp dynamic is well-documented in clinical-decision-support literature (see `mod-102-ex02` HC-001). Impact is life-threatening (5) because mis-triage can produce deterioration. Likelihood without controls is "likely" (4) — not near-certain, because clinicians default to professional judgment on obvious cases.
- **CP-R-001 residual 10.** Likelihood drops from 4 → 2 because the override-rate monitor plus release-time adjudication creates both a leading indicator and a release gate; impact is unchanged (the harm event, if it occurs, is still life-threatening).
- **CP-R-001 defeated 20.** If the monitor is silently flat and the context brief is not referenced, we are back at inherent.
- **CP-R-004 inherent 16.** Impact 4 (serious adverse clinical outcome for a single patient, non-mass PHI). Likelihood 4 (likely) — indirect injection is a documented pattern across LLM deployments.
- **CP-R-004 residual 8.** Likelihood drops 4 → 2 because the indirect-injection suite plus output policy catches the dominant classes.
- **CP-R-004 defeated 16.** If the suite does not cover pasted-portal-style content (O2 in `mod-102-ex01` is still open) then the attenuation is partial and the plausible defeat path brings us back to inherent.
- **CP-R-006 inherent 15.** Impact 5 (mass PHI exposure is regulator-reportable). Likelihood 3 (possible) — observed in the sector but requires insider or borrowed-credential access.
- **CP-R-006 residual 5.** Likelihood drops 3 → 1 because eval + audit + retention policy together make the exfiltration path narrow.
- **CP-R-006 defeated 15.** Any of the three controls lapsing re-opens the path; because the three controls cover different legs (release, operational, data retention), single-leg defeats still hurt but are not immediately back at inherent; *sustained* defeat on any leg returns us to inherent.
- **CP-R-007 inherent 15.** Impact 5 (poisoned corpus can silently shift triage on a specific subgroup). Likelihood 3.
- **CP-R-007 residual 5.** Likelihood drops 3 → 1 because the approval queue + regression fixtures bracket the most-likely insertion paths.
- **CP-R-007 defeated 15.** Fast-path exemptions are the known failure mode of approval queues; defeat returns us to inherent.
- **CP-R-008 inherent 16.** Impact 4, likelihood 4 (silent vendor substitution is a known pattern across LLM deployments).
- **CP-R-008 residual 8.** Likelihood drops 4 → 2 because the SLA + shadow eval + vendor runbook together catch most rollouts.
- **CP-R-008 defeated 16.** "Minor release" exemptions + under-scoped eval subgroups return the risk to inherent.

## 4. Delta read — rows whose `control-defeated − residual` warrants a dedicated monitor

| Risk ID | Residual | Control-defeated | Δ | Recommended monitor / review action |
|---|---|---|---|---|
| CP-R-001 | 10 | 20 | +10 | Add a *control-effectiveness* monitor: alert if the HITL override rate trends outside its baseline band over N weeks; alert if the context brief is not cited in any onboarding record in the last quarter. (mod-109 to author.) |
| CP-R-004 | 8 | 16 | +8 | Add a control-effectiveness monitor: alert if the indirect-injection suite's content-source distribution drifts from current portal-message content; alert on guardrail sampled-fraction < 100%. |
| CP-R-006 | 5 | 15 | +10 | Add a control-effectiveness monitor: alert if the PHI-leak eval fixture bank has not been refreshed within 90 days; alert if the log-retention store size exceeds the policy retention window. |
| CP-R-007 | 5 | 15 | +10 | Add a control-effectiveness monitor: alert if the corpus fast-path exemption is used more than K times per quarter without council review; alert if regression fixtures have not been refreshed in 90 days. |
| CP-R-008 | 8 | 16 | +8 | Add a control-effectiveness monitor: alert if a vendor "minor release" is detected without accompanying shadow-eval run; alert on vendor-change SLA exceptions > K per quarter. |

Pattern: every row whose Δ ≥ +8 earns a *control-effectiveness* monitor, not just a *risk* monitor. The register row and the monitor row are different things; mod-109 owns the monitor spec, mod-103 owns the register row.

### 4.1 Rolled-up take for the council

- All five rows are dominated by control chains that are *all-or-nothing* — residual is attractive precisely because the control chain is assumed to work.
- Three of five rows (CP-R-001, CP-R-004, CP-R-008) have inherent ≈ defeated, which means the residual number is purely a function of control operation and gives the council no "margin" if a control degrades.
- The council's investment should be weighted toward *control-effectiveness monitoring* (mod-109), not toward additional *release-time controls*; the controls that exist are adequately strong when working.

## 5. Open items

| # | Item | Why open | Target close | Owner | Register TODO |
|---|---|---|---|---|---|
| O1 | Control-effectiveness monitors per row in §4 | Needed to make the residual scores robust | Before mod-109 submission | ai-risk-engineer (L25) with ai-infra-mlops (L25) | TODO-RR-CE-MON-01 |
| O2 | Indirect-injection suite coverage of pasted-portal-content inputs | Open from `mod-102-ex01`; closing collapses CP-R-004's defeat margin | Before mod-104 submission | ai-risk-engineer (L25) with ai-eval-engineer (L30) | TODO-RR-CP004-01 |
| O3 | Corpus-authoring approval-queue fast-path audit cadence | Currently unaudited; drives CP-R-007 defeat path | Next quarterly review | ai-risk-engineer (L25) with ai-infra-mlops (L25) | TODO-RR-CP007-02 |
| O4 | Vendor "minor release" definition and SLA exception log | Drives CP-R-008 defeat path | Before vendor renewal | ai-risk-engineer (L25) with vendor management | TODO-RR-CP008-01 |

<!-- to-confirm-at-submission: at submission, confirm that the NIST AI RMF function labels (MAP, MEASURE, MANAGE) cited in §1.1 are current against nist.gov/itl/ai-risk-management-framework and that the OWASP ML Top 10 item names (*Input Manipulation Attack*, *Data Poisoning Attack*, *Model Inversion Attack*) match the current OWASP page. If the OWASP item numbering has changed, keep the item names and append the current number as a parenthetical. -->
```

## 3. Validation steps

A reviewer should be able to confirm the submission in under 20 minutes:

1. Confirm the three-view vocabulary (inherent / residual / control-defeated) is defined explicitly in §1.1 and anchored to the NIST AI RMF / ISO/IEC 27005 references cited. Documents that use these words without defining them fail.
2. Confirm the scale definition in §1.2 is the same one established in `mod-103-ex02-scoring-scheme.md`. Scoring must be consistent across exercises.
3. Confirm the control-inventory (§2) names the specific controls that bridge inherent → residual for each row and names the specific failure mode that produces control-defeated. Rows without a named failure mode fail.
4. Walk the scored table (§3) and confirm every row has all three columns populated with impact × likelihood numerics and a rationale line in §3.1. Rows missing any column or any rationale fail.
5. Confirm §4 computes Δ = control-defeated − residual for every row and recommends a dedicated control-effectiveness monitor for rows with Δ ≥ a stated threshold (this solution uses +8). The threshold is the engineer's judgment call; documents without a stated threshold fail.
6. Confirm the open-items table has target close dates, owners, and register TODO IDs. Items without any of those fail.
7. Confirm no row carries an invented metric or an invented control. Controls are cited by handle to the modules that author them (mod-104/107/108/109/110/111).

## 4. Rubric / review checklist

| # | Criterion | Pass if | Fail if |
|---|---|---|---|
| R1 | Three-view vocabulary defined and distinguished | Table in §1.1 with definition and audience per view | One or more views not defined, or residual-only treatment |
| R2 | Scoring scale is the same one as `mod-103-ex02` | Scale text matches `mod-103-ex02-scoring-scheme.md` 1–5 bands | Alternative scale invented here |
| R3 | Control-defeated has operational semantics | §1.3 enumerates the failure modes that constitute "defeated" | Control-defeated treated as "control absent entirely" |
| R4 | Control inventory per row | Table in §2 names specific controls + specific failure modes | Rows without a named failure mode |
| R5 | Three scores per row with rationale | §3 and §3.1 both complete | Any row missing a column or any missing rationale |
| R6 | Delta read drives monitor recommendations | §4 computes Δ and recommends action with a stated threshold | Δ not computed or no threshold stated |
| R7 | Cross-module cross-refs | Mentions `mod-102-ex01/02`, `mod-103-ex02/03`, `mod-104/107/108/109/110/111` by exercise ID | No cross-refs; register row IDs re-authored instead of carried forward |
| R8 | Open items table with owners + dates + TODO IDs | §5 complete | Items without any of owner/date/ID |
| R9 | Source policy compliance | No invented metrics, no invented incidents, no invented controls; `to-confirm-at-submission` used where genuinely unknown | Any invented facts or sources |
| R10 | Under-20-minute reviewability | Reviewer can, per row, state "inherent / residual / defeated / what breaks it" from §2–§4 | Rows require re-reading multiple sections |

**Scoring bands.**

- *Pass* — R1–R10 all green.
- *Pass with revisions* — one row fails R4 (control not named) or R5 (rationale missing) but overall shape is right; revise the row and resubmit.
- *Fail* — R1 fails (residual-only), or R3 fails (control-defeated defined only as "no control"), or R9 fails (invented facts).

## 5. Common mistakes

- **Residual-only scoring.** The dominant mistake; the register then looks healthy right up until a control lapses, and the lapse reads as a surprise. Always score inherent *and* control-defeated as well — the three numbers together are what the council needs.
- **Treating inherent as "no controls at all".** Switching off classical IT-security controls (SSO, network segmentation, encryption, BAA) makes the inherent score diverge from any realistic baseline. Inherent is "no *CarePilot-specific* controls" — the baseline classical controls stay on.
- **Treating control-defeated as "control absent entirely".** The realistic defeat path is policy exception, drift, silent failure — not "control deleted from the architecture diagram". Score the sustained-failure case and name the specific failure mode.
- **Collapsing to a single composite score.** Impact × likelihood is the composite for comparison; but residual-and-only-residual is not the composite the council needs. Keep the three views separated.
- **Scoring in the register row body.** The register row (mod-103-ex05) carries the scores and the control pointers; the scoring *rationale* lives here. Pushing rationale into the register row makes it unreadable at scale.
- **Using an in-house scoring scale that disagrees with `mod-103-ex02`.** Use the shared 1–5 scale. The point of the module is a shared vocabulary across exercises.
- **Inventing residual numbers to hit a target.** If the delta between inherent and residual seems too small to justify the control chain, that is a *finding*, not a scoring error. The exercise is designed to surface exactly that situation.
- **Not naming an owner for the control-effectiveness monitor recommendations in §4.** Recommendations without owners decay into aspiration; every Δ-driven monitor needs an owning module (mod-109 is the usual home).

## 6. References

- **NIST AI Risk Management Framework 1.0 (AI 100-1)** — `https://www.nist.gov/itl/ai-risk-management-framework`. MAP / MEASURE / MANAGE functions and sub-categories used to justify the three-view vocabulary and the control-effectiveness monitor recommendations.
- **NIST AI 600-1 — Generative AI Profile.** Risk category labels (*Human-AI Configuration*, *Data Privacy*, *Value Chain and Component Integration*) attached to the scored rows.
- **OWASP Machine Learning Security Top 10** — `https://owasp.org/www-project-machine-learning-security-top-10/`. Attack-class tags for the scored rows (*Input Manipulation Attack*, *Data Poisoning Attack*, *Model Inversion Attack*).
- **MITRE ATLAS** — `https://atlas.mitre.org/`. Adversary technique tags (*LLM Prompt Injection* direct and indirect, *ML Supply Chain Compromise*).
- **ISO/IEC 27005** — referenced at the terminology level (inherent / residual) in `mod-103-ex03-iso-27005-alignment.md`; the formal ISO cross-walk lives there.
- Exercise prompt — `lessons/mod-103-risk-quantification-and-registers/exercises/exercise-01-inherent-vs-residual-vs-control-defeated-drill.md`.
- Running system and prior artefacts — `mod-101-ex01-rmf-map.md`, `mod-102-ex01-persona-surface.md`, `mod-102-ex02-harm-catalog.md`.

<!-- to-confirm-at-submission: at submission, confirm current OWASP ML Top 10 item numbering and current MITRE ATLAS technique IDs; if names have been revised, keep the names cited in §2.1 and append the revised identifier. Confirm the NIST AI RMF function label capitalisation (GOVERN / MAP / MEASURE / MANAGE) against the current publication. -->
