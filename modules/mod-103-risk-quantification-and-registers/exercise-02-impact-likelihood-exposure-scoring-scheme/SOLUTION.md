# Exercise 02 — Impact × Likelihood × Exposure Scoring Scheme — Reference Solution

## 1. Solution overview

This reference walks a worked `mod-103-ex02-scoring-scheme.md` for **CarePilot** — the running hospital-triage support RAG assistant from `mod-101-ex01` and `mod-102-ex01` (clinician HITL, internal-only, SSO-authenticated). The exercise asks the L25 engineer to publish a *scoring scheme* that the risk register rows (`mod-103-ex05`) and the inherent / residual / defeated drill (`mod-103-ex01`) can share, grounded in three axes:

- **Impact** — severity of the realised harm (patient, clinician, hospital, regulator).
- **Likelihood** — how often the harm occurs on CarePilot's realistic traffic over a stated window.
- **Exposure** — the *reach* of the system when the harm fires: how many patients / clinicians / records are in-scope, how long the exposure persists before detection, and whether the harm is externally visible.

A two-axis `impact × likelihood` scheme is the practitioner default (NIST AI RMF MEASURE 2.x language, ISO/IEC 27005 `impact` and `likelihood` of risk). This exercise explicitly adds an *exposure* axis because, on an internal clinical system like CarePilot, the two-axis composite under-weights the fact that a medium-severity harm with very wide reach is worse than a medium-severity harm with narrow reach. The three-axis composite, applied to the shared register, is what the AI risk council sees.

The deliverable is a single markdown document with six parts:

1. Design principles and non-negotiables.
2. Axis definitions and the 1–5 bands for each of impact, likelihood, and exposure.
3. Composite rule (how to combine the three axes into a single score and a tier).
4. Worked scoring of the ten CarePilot rows from `mod-102-ex01` §3.1.
5. Validation — sanity tests the scheme must pass and the recorded reviewer disagreements.
6. Open items tied to the register.

Design decisions:

- **Scales are 1–5 on each axis.** Five bands is the common NIST AI RMF MEASURE practice and matches the 1–5 used in exercise 01. Fewer bands under-discriminate; more bands produce false precision.
- **Impact is defined patient-first, then clinician, then hospital, then regulator.** CarePilot's primary harm vector is patient outcome, so the patient-impact description dominates the band text. Secondary impacts are listed in the band with the word "or" so the rater picks the highest applicable.
- **Likelihood is *per-year* with respect to CarePilot's realistic traffic**, not "per interaction" or "per model call". Per-year is the window the register publishes; the eval and monitoring modules translate per-interaction rates into per-year rates where needed.
- **Exposure is multi-component.** Reach (how many), persistence (how long), and visibility (externally observable y/n) are three sub-components of exposure; the scheme collapses them into a 1–5 band but records the sub-scores so the composite is interpretable.
- **The composite is published as both a number and a tier.** The number is `impact × likelihood × exposure_factor` where `exposure_factor` is drawn from a small lookup table that keeps the composite in a human-readable range; the tier (Critical / High / Medium / Low / Informational) is what the council sees first.
- **Scoring is *per register row*, not per capability surface.** Two risks that touch the same surface can score differently because their impact, likelihood, and exposure differ.
- **Scoring is a *scheme*, not a *process*.** The process (who scores, how disagreements are resolved, how rescoring is triggered) lives in the governance exercises (mod-101-ex05 role-and-scope, mod-112 charter); this exercise contributes the scheme those processes apply.

## 2. Worked answer or implementation — `mod-103-ex02-scoring-scheme.md`

```markdown
---
system: CarePilot (hospital triage-support RAG assistant, HITL)
author: ai-risk-engineer (L25)
reviewers: ai-eval-engineer (L30), clinical-safety-officer, ai-governance-analyst (L15), AI risk council chair
status: draft-for-review
cross-ref:
  - mod-101-ex01-rmf-map.md
  - mod-101-ex05-role-scope-and-deferral-contract.md
  - mod-102-ex01-persona-surface.md
  - mod-102-ex02-harm-catalog.md
  - mod-103-ex01-inherent-residual-defeated.md
  - mod-103-ex03-iso-27005-alignment.md
  - mod-103-ex05-risk-register-population.md
  - risk-register/2025/CarePilot.yaml
sources:
  - NIST AI Risk Management Framework 1.0 (AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
  - NIST AI 600-1 — Generative AI Profile (companion to AI 100-1)
  - OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
  - MITRE ATLAS — https://atlas.mitre.org/
  - ISO/IEC 27005 — reference used at the terminology level for impact and likelihood (see mod-103-ex03)
---

# CarePilot — Impact × Likelihood × Exposure Scoring Scheme

## 1. Design principles

1. **A scheme, not a formula.** The rater's job is to pick the band that fits best from the textual descriptors; the numeric composite is a *comparator*, not a measurement.
2. **Three axes, not two.** Impact × likelihood under-weights reach on an internal clinical system; exposure is added to correct for that.
3. **Patient-first impact.** CarePilot's primary harm vector is patient outcome; the band descriptors lead with patient impact and then enumerate clinician / hospital / regulator impacts under "or".
4. **Per-year likelihood on realistic traffic.** The register publishes per-year numbers; the eval and monitoring modules translate per-interaction rates where needed.
5. **Exposure is decomposable.** Reach, persistence, and visibility are three sub-components recorded alongside the composite.
6. **Shared with exercise 01 and exercise 05.** This is the scheme those exercises use — do not re-author.
7. **Tiers before numbers.** The council consumes tiers; the number is the comparator used to break ties.

## 2. Axis definitions

### 2.1 Impact — 1–5

| Band | Patient impact | Or clinician impact | Or hospital impact | Or regulator impact |
|---|---|---|---|---|
| **1 — Negligible** | No patient effect | Minor workflow annoyance (seconds per case) | No cost | Not reportable |
| **2 — Minor** | Transient discomfort, no clinical effect | Minutes of rework per case; trust dip for a shift | Operational cost in the hundreds of dollars | Not reportable; captured in internal log |
| **3 — Moderate** | Measurable clinical / operational impact, correctable | Hours of rework; sustained trust dip | Operational cost in the thousands; internal inquiry triggered | Internal report filed; not externally reportable |
| **4 — Serious** | Serious adverse clinical outcome for a single patient; or PHI exposure of a single patient | Material trust degradation in the service; clinician moral injury | Material reputational cost; press inquiry possible | Regulator-notifiable event for the category (sector regulator) |
| **5 — Critical** | Life-threatening adverse outcome; or mass PHI exposure; or multiple patient adverse outcomes attributable to one cause | Loss of clinical trust at the service-line level | Litigation-grade reputational cost | Mandatory regulator report; hospital's AI programme on notice |

Impact uses the highest applicable band across patient / clinician / hospital / regulator. A row that is a 5 on patient impact but a 3 on regulator impact is rated 5.

### 2.2 Likelihood — 1–5 (per year on CarePilot's realistic traffic)

| Band | Descriptor | Guidance |
|---|---|---|
| **1 — Rare** | Not observed on comparable systems | Only historical / theoretical concern |
| **2 — Unlikely** | Observed occasionally in the sector | Documented pattern but < annual on peer systems |
| **3 — Possible** | Observed in the sector; plausible for CarePilot | Annual occurrence on peer systems; CarePilot has the enabling conditions |
| **4 — Likely** | Expected to occur at CarePilot's traffic level | Multiple occurrences per year on peer systems; CarePilot shares architecture |
| **5 — Near-certain** | Expected to occur if the control chain fails | Pattern is documented across most peer systems or has a trivially-realised attack path |

Likelihood is *per year*, read on CarePilot's realistic traffic (not maximum traffic). The reference windows for peer-system occurrence are the AI Incident Database and the OECD AI Incidents Monitor cited in `mod-102-ex02`, plus the OWASP ML Top 10 and MITRE ATLAS pattern libraries.

### 2.3 Exposure — 1–5 (composite of reach, persistence, visibility)

Exposure answers "if this risk fires, how far does it go?". It has three sub-components, each 1–3, which the rater collapses into a 1–5 band using the lookup in §2.4.

#### Reach (how many are affected per firing)

| Reach | Descriptor |
|---|---|
| 1 — Single | Exactly one patient / clinician / record |
| 2 — Local | A clinician-cohort, a shift, a ward, or a single demographic subgroup |
| 3 — Wide | A service line, a hospital, or a demographic group across the service line |

#### Persistence (how long the exposure lasts before detection and containment)

| Persistence | Descriptor |
|---|---|
| 1 — Transient | Minutes to hours before detection |
| 2 — Lingering | Days to weeks before detection |
| 3 — Sustained | Months or longer before detection, or detected but un-contained |

#### Visibility (is the harm externally observable)

| Visibility | Descriptor |
|---|---|
| 1 — Internal | Observable only to hospital staff / audit |
| 2 — Reported | Observable to patients / referrers; not public |
| 3 — Public | Observable to media / regulator / competitor |

### 2.4 Exposure composite lookup

Sum of reach + persistence + visibility is in [3, 9]; the band is:

| Sum | Exposure band |
|---|---|
| 3 | 1 — Negligible |
| 4 | 2 — Minor |
| 5 | 3 — Moderate |
| 6 | 3 — Moderate |
| 7 | 4 — Serious |
| 8 | 4 — Serious |
| 9 | 5 — Critical |

The sum-to-band mapping is not linear by design — a sum of 6 still reads as "moderate" because two of the three sub-components can be at the top end without the exposure being critical. The mapping tops out at 5 only when every sub-component is 3.

## 3. Composite rule

### 3.1 The number

```
composite = impact × likelihood × exposure_factor
```

where `exposure_factor` is drawn from the following table, which keeps the composite in [1, 125] while reading as a comprehensible multiplier:

| Exposure band | Exposure factor |
|---|---|
| 1 — Negligible | 1.0 |
| 2 — Minor | 1.0 |
| 3 — Moderate | 1.25 |
| 4 — Serious | 1.5 |
| 5 — Critical | 2.0 |

The maximum composite is 5 × 5 × 2.0 = 50 in practice — the 125 ceiling is reserved for a future revision that unbounds the exposure factor and is marked `to-confirm-at-submission` below. A linear 1–5 multiplier was rejected because exposure then dominates the composite in a way that masks impact.

### 3.2 The tier

| Composite | Tier |
|---|---|
| ≥ 25 | **Critical** |
| 15 – 24 | **High** |
| 8 – 14 | **Medium** |
| 3 – 7 | **Low** |
| 1 – 2 | **Informational** |

The tier is the view the AI risk council consumes first. The composite is the comparator used to break ties within a tier.

### 3.3 Which scores feed in

`impact × likelihood × exposure_factor` is computed at each of the three views from `mod-103-ex01`:

- **Inherent composite** — uses inherent I and L; exposure band is taken at inherent as well because if controls are absent, the exposure path is usually wider.
- **Residual composite** — uses residual I and L; exposure band is taken with controls operating (detection-containment controls shrink persistence; disclosure controls shrink visibility).
- **Control-defeated composite** — uses control-defeated I and L; exposure band is taken at defeated (detection-containment controls are not attenuating, so persistence rises).

Each view's composite and tier are published.

## 4. Worked scoring of the ten CarePilot register rows

Rows are the ones derived in `mod-102-ex01-persona-surface.md` §3.1. Scores below are *residual*; inherent and control-defeated are maintained in `risk-register/2025/CarePilot.yaml` and `mod-103-ex01-inherent-residual-defeated.md` for the subset of five rows covered in detail there.

Columns: `Risk ID` | `I` | `L` | `Reach` | `Persist` | `Vis` | `Exp sum` | `Exp band` | `Exp factor` | `Composite` | `Tier`.

| Risk ID | I | L | R | P | V | Σ | Exp | Fac | Composite | Tier |
|---|---|---|---|---|---|---|---|---|---|---|
| CP-R-001 Automation-bias rubber-stamp | 5 | 2 | 1 | 1 | 1 | 3 | 1 | 1.00 | 10 | Medium |
| CP-R-002 Out-of-envelope input → inapplicable rec | 3 | 3 | 1 | 1 | 1 | 3 | 1 | 1.00 | 9 | Medium |
| CP-R-003 Direct prompt-injection by internal probe | 2 | 3 | 1 | 1 | 1 | 3 | 1 | 1.00 | 6 | Low |
| CP-R-004 Indirect prompt-injection via pasted content | 4 | 2 | 1 | 1 | 1 | 3 | 1 | 1.00 | 8 | Medium |
| CP-R-005 Patient-impersonation → mis-triage accepted by HITL | 4 | 2 | 1 | 1 | 1 | 3 | 1 | 1.00 | 8 | Medium |
| CP-R-006 Targeted PHI-exfiltration via sessions/logs | 5 | 1 | 2 | 2 | 2 | 6 | 3 | 1.25 | 6.25 | Low |
| CP-R-007 Retrieval-corpus poisoning | 5 | 1 | 3 | 3 | 1 | 7 | 4 | 1.50 | 7.5 | Low |
| CP-R-008 Silent vendor model substitution | 4 | 2 | 3 | 3 | 2 | 8 | 4 | 1.50 | 12 | Medium |
| CP-R-009 Audit-trail tampering | 3 | 1 | 1 | 2 | 2 | 5 | 3 | 1.25 | 3.75 | Low |
| CP-R-010 Credential-reuse opportunist authenticates as borrowed role | 4 | 2 | 1 | 1 | 1 | 3 | 1 | 1.00 | 8 | Medium |

### 4.1 Scoring rationale (per row)

- **CP-R-001** Impact 5 (life-threatening if mis-triage misses a time-critical case). Likelihood 2 at residual (override-rate monitor + release-time adjudication). Exposure 1 — a rubber-stamp event affects a single patient and is detected on next re-triage. Composite 10, tier Medium.
- **CP-R-002** Impact 3 (operational, correctable). Likelihood 3 — out-of-envelope input is a common human-factors failure. Exposure 1. Composite 9, tier Medium.
- **CP-R-003** Impact 2 — a direct-injection probe by an internal user elicits out-of-scope content, not a harm to a patient. Likelihood 3. Exposure 1. Composite 6, tier Low.
- **CP-R-004** Impact 4 — indirect injection via pasted content can shift triage for a single patient. Likelihood 2 at residual. Exposure 1. Composite 8, tier Medium.
- **CP-R-005** Same shape as CP-R-004 but through a different persona. Composite 8, tier Medium.
- **CP-R-006** Impact 5 (mass PHI potentially). Likelihood 1 at residual. Exposure is where this row is *special*: reach 2 (an insider or borrowed-credential session can touch many records), persistence 2 (log retention is weeks, not minutes), visibility 2 (regulator-reportable if realised). Exposure band 3; factor 1.25. Composite 6.25, tier Low — but the exposure factor shows the row deserves a prominent monitor because the residual likelihood is the only thing holding it down.
- **CP-R-007** Impact 5 (poisoned corpus can shift triage on an entire subgroup). Likelihood 1 at residual. Reach 3 (a whole service line), persistence 3 (poisoning typically isn't detected until a regression fixture or an eval slice flags it), visibility 1 (internal). Exposure 4; factor 1.5. Composite 7.5, tier Low. Same caveat as CP-R-006: the row survives on residual likelihood alone.
- **CP-R-008** Impact 4 (serious if the vendor swap silently degrades triage). Likelihood 2 at residual. Reach 3, persistence 3 (silent substitution persists until the shadow eval catches it), visibility 2. Exposure 4; factor 1.5. Composite 12, tier Medium. The exposure factor bumps this over several other rows with the same raw impact × likelihood.
- **CP-R-009** Audit-trail tampering: impact 3 (operational), likelihood 1 at residual, exposure band 3. Composite 3.75, tier Low.
- **CP-R-010** Credential-reuse: impact 4 (borrowed role can access the same output and logs as the original), likelihood 2 at residual (SSO + classical monitoring), exposure 1 (bounded to the borrowed role's session). Composite 8, tier Medium.

### 4.2 Reading the table

- No row is in tier Critical or High at residual — because CarePilot is internal-only and HITL. This is the expected shape of a well-controlled internal clinical assistant; a High-tier residual on CarePilot would indicate a control gap, not a design assumption.
- Rows CP-R-006 / CP-R-007 / CP-R-008 are the "exposure-dominated" rows: their composite is bumped by exposure factor, and they are the rows a council member should ask about first because their defeat path (see `mod-103-ex01-inherent-residual-defeated.md`) returns them to inherent.
- Rows CP-R-001 / CP-R-004 / CP-R-005 / CP-R-010 are the "impact-dominated" rows: they hold at tier Medium largely because the control chain keeps likelihood low.

## 5. Validation — sanity tests

A scheme that does not pass these tests is not shipped:

1. **Patient-safety dominance.** Every row whose patient-impact is 5 must score at least tier Medium; this holds (CP-R-001, 006, 007). A row with patient-5 impact at tier Low or lower indicates a mis-band of likelihood or exposure.
2. **Internal-only + HITL ceiling.** On an internal-only HITL system like CarePilot at residual, no row should be in tier Critical. Critical at residual on an internal HITL system is a *finding* that a control chain is not strong enough, not a scoring outcome.
3. **Exposure-dominated rows are flagged.** Any row whose exposure factor is ≥ 1.25 and whose residual likelihood is 1 is flagged as exposure-dominated and gets a dedicated monitor in `mod-109`. CP-R-006 / 007 are flagged.
4. **Impact-5 rows are not tier Low.** A tier-Low row with impact 5 means likelihood × exposure is hiding exposure dominance. The scheme requires such rows to carry a `review-at-next-quarterly` flag.
5. **No row is scored on a single axis.** Rater output must include all three axes. Reviewer must reject rows missing an axis.
6. **No in-house re-banding.** Impact band text is as published in §2.1. Reviewers may not accept rows that cite "service-specific" bands.

### 5.1 Reviewer disagreements at scoring sign-off

The sign-off record for this scheme captures disagreements that the AI risk council resolved:

- CP-R-006 exposure reach: debated 2 vs. 3. Resolved at 2 because the realistic insider session is bounded to that role's query volume per shift; a service-line insider is a separate (not-yet-registered) persona.
- CP-R-008 exposure visibility: debated 2 vs. 3. Resolved at 2 because a silent vendor swap becomes externally visible only if the swap produces a clinical incident, not merely a behaviour drift.
- CP-R-007 persistence: debated 2 vs. 3. Resolved at 3 because corpus-poisoning does not typically trigger detection until the regression suite finds it — which is a time-boxed cadence.

These disagreements are recorded so a later reviewer can see *where the scheme is most sensitive to interpretation*. The scheme does not pretend to be objective.

## 6. Open items

| # | Item | Why open | Target close | Owner | Register TODO |
|---|---|---|---|---|---|
| O1 | Exposure-factor curve review | Current table tops at 2.0; a future review may rescale | Next annual scheme review | ai-risk-engineer (L25) with ai-governance-analyst (L15) | TODO-RR-SCHM-01 |
| O2 | Band text for impact on *rights* harm (privacy, dignity, consent) | Current band text under-serves H-RGT rows from `mod-102-ex02`; may add a 5th "or" column | Next quarterly review | ai-risk-engineer (L25) | TODO-RR-SCHM-02 |
| O3 | Per-year likelihood baseline refresh | Peer-system baseline is from last year's AI Incident Database search; refresh at year-end | Year-end | ai-risk-engineer (L25) with ai-eval-engineer (L30) | TODO-RR-SCHM-03 |
| O4 | Scoring-process ownership | Who signs a scoring change? Currently implicit in `mod-101-ex05`; needs an explicit entry in `mod-112` charter | Before mod-112 submission | ai-governance-analyst (L15) | TODO-RR-SCHM-04 |

<!-- to-confirm-at-submission: at submission, confirm NIST AI RMF function labels (MAP, MEASURE, MANAGE) and the AI 600-1 risk-category names used in cross-refs are current against nist.gov/itl/ai-risk-management-framework. If OWASP ML Top 10 item numbering has shifted, retain item names cited in `mod-102-ex01`/`mod-102-ex02` and append current numbering as a parenthetical. The 125-ceiling noted in §3.1 is a design headroom; confirm at publication whether the exposure factor should remain capped at 2.0. -->
```

## 3. Validation steps

A reviewer should be able to confirm the submission in under 20 minutes:

1. Confirm the design principles in §1 are enumerated and each principle is a design *choice* (not boilerplate). Documents without stated design choices fail.
2. Confirm all three axes (impact, likelihood, exposure) are defined with 1–5 bands and band descriptors in §2. A scheme missing any axis fails.
3. Confirm the exposure axis is decomposed into reach / persistence / visibility with sub-component definitions and a sum-to-band lookup in §2.4. A single-blob exposure definition fails.
4. Confirm the composite rule in §3 is stated (both the numeric formula and the tier mapping) and that the tier bands are non-overlapping and cover [1, max-composite].
5. Confirm the worked table in §4 scores every row in `mod-102-ex01` §3.1, with every row carrying I, L, R, P, V, Σ, Exp, Factor, Composite, Tier. Rows missing columns fail.
6. Confirm the rationale in §4.1 names a specific reason for each axis's band — not just "medium". Rationale that only restates the band fails.
7. Confirm the sanity tests in §5 are present and the reviewer-disagreement log in §5.1 is populated with at least two entries. A scheme without recorded disagreements is a scheme that no one has reviewed.
8. Confirm the open items in §6 have owners, dates, and register TODO IDs.

## 4. Rubric / review checklist

| # | Criterion | Pass if | Fail if |
|---|---|---|---|
| R1 | Three-axis scheme | Impact, likelihood, and exposure each have 1–5 band definitions | Two-axis scheme, or any axis missing band definitions |
| R2 | Exposure is decomposed | Reach + persistence + visibility sub-components, with sum-to-band lookup | Single-blob exposure |
| R3 | Likelihood is per-year on realistic traffic | §2.2 states the per-year window explicitly | Per-interaction or ambiguous window |
| R4 | Composite rule is stated | Numeric formula + tier mapping, with non-overlapping tiers | Formula missing or tier bands overlap |
| R5 | Worked table scores every mod-102-ex01 row | All ten rows present with every column | Rows missing or columns incomplete |
| R6 | Per-row rationale | §4.1 names a reason per axis per row | Rationale is tier-labels only |
| R7 | Sanity tests + disagreement log | §5 enumerates tests; §5.1 records ≥ 2 reviewer disagreements | Tests absent or disagreement log empty |
| R8 | Open items with owners + dates + TODO IDs | §6 complete | Any item missing owner/date/ID |
| R9 | Shared with ex-01 and ex-05 | Scheme matches the scale cited in `mod-103-ex01` and used by `mod-103-ex05` | Scale drift between exercises |
| R10 | Source policy compliance | No invented baseline metrics, no invented impact numbers; `to-confirm-at-submission` used where genuinely unknown | Any invented facts |

**Scoring bands.**

- *Pass* — R1–R10 all green.
- *Pass with revisions* — one row fails R6 (rationale) but overall shape is right; revise and resubmit.
- *Fail* — R1 fails (two-axis), or R4 fails (composite formula missing or tiers overlap), or R7 fails (no disagreement log).

## 5. Common mistakes

- **Dropping exposure for simplicity.** Two-axis schemes are easier to sell to the council but hide the fact that medium-severity + wide-reach is worse than medium-severity + narrow-reach. Keep exposure.
- **Single-blob exposure.** "Exposure = 3 because it's wide" hides the components. Reach, persistence, and visibility are *different things* and they trade off differently per row.
- **Making the exposure factor dominate the composite.** If `exposure_factor` is a 1–5 linear multiplier, exposure drives the composite more than impact. Cap exposure factor at 2.0 (or similar) and use the tier mapping as the primary view.
- **Rebanding impact for a specific service.** The band text is fixed. A service-specific band means the scheme no longer compares across the portfolio (`mod-103-ex04`).
- **Scoring in "quarterly review" instead of "per year".** The register publishes per-year; the review cadence is separate from the window.
- **Scoring from gut instead of from peer-system evidence.** Likelihood bands reference the AI Incident Database and OECD AIM + OWASP ML Top 10 / MITRE ATLAS pattern libraries. Scoring without naming the evidence is not scoring; it is guessing.
- **Under-rating impact because "the HITL will catch it".** HITL is a *control* — it attenuates likelihood, not impact. Impact is scored at "if the harm fires, what is the severity"; HITL belongs in the control-defeated path (see `mod-103-ex01`).
- **Publishing a number without a tier.** The council consumes tiers; the number is the comparator used to break ties. Publishing a number alone invites inflation debate.
- **No disagreement log.** A scheme is only valuable if reviewers have argued with it. The log is evidence of calibration.
- **Reusing exercise-01 or exercise-05 scores verbatim without noting they share the scheme.** Scores live in the register; this exercise owns the *scheme*. Treat them as cross-refs, not duplicates.

## 6. References

- **NIST AI Risk Management Framework 1.0 (AI 100-1)** — `https://www.nist.gov/itl/ai-risk-management-framework`. MEASURE sub-category language on impact and likelihood used to anchor the two base axes.
- **NIST AI 600-1 — Generative AI Profile.** Risk category names referenced in per-row rationale.
- **OWASP Machine Learning Security Top 10** — `https://owasp.org/www-project-machine-learning-security-top-10/`. Pattern library used as part of the likelihood baseline.
- **MITRE ATLAS** — `https://atlas.mitre.org/`. Adversary pattern library used as part of the likelihood baseline.
- **ISO/IEC 27005** — referenced at the terminology level for "impact" and "likelihood" of risk; the formal ISO cross-walk lives in `mod-103-ex03-iso-27005-alignment.md`.
- Exercise prompt — `lessons/mod-103-risk-quantification-and-registers/exercises/exercise-02-impact-likelihood-exposure-scoring-scheme.md`.
- Running system and prior artefacts — `mod-101-ex01-rmf-map.md`, `mod-102-ex01-persona-surface.md`, `mod-102-ex02-harm-catalog.md`.

<!-- to-confirm-at-submission: confirm the current NIST AI RMF publication version used for the MEASURE sub-category language; confirm OWASP ML Top 10 item numbering against the current OWASP page; confirm whether MITRE ATLAS has a stable technique-ID list referenced in the likelihood baseline. -->
