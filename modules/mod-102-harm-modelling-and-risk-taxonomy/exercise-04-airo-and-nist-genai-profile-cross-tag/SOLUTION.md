# Exercise 04 — AIRO and NIST GenAI Profile Cross-Tag — Reference Solution

## 1. Solution overview

This reference walks a worked `mod-102-ex04-airo-aigenai-crosstag.md` for **CarePilot** — the running hospital-triage support RAG assistant from `mod-101-ex01`. The exercise asks the L25 engineer to cross-tag the CarePilot harm catalogue (`mod-102-ex02-harm-catalog.md`) against two externally-maintained reference schemes:

- **AIRO — the AI Risk Ontology** (an ontology developed and maintained by the ADAPT Centre in Dublin, published at `w3id.org/AIRO`). AIRO defines an interoperable vocabulary for AI-system, risk, harm, and risk-mitigation concepts intended to support regulator-facing documentation (notably for the EU AI Act). It aligns with ISO/IEC 23894 and NIST concepts.
- **NIST AI 600-1 — the Generative AI Profile.** AI 600-1 is a companion profile to AI 100-1 (the AI RMF). It enumerates **12 risks that are either unique to or exacerbated by generative AI** and gives engineering-flavoured actions under the GOVERN / MAP / MEASURE / MANAGE functions.

The deliverable is a single markdown document with five parts:

1. Overlay protocol (how a harm row gets tagged against each scheme).
2. CarePilot harm catalogue × NIST AI 600-1 cross-tag.
3. CarePilot harm catalogue × AIRO cross-tag (at the AIRO class *name* level — see below).
4. Convergence + divergence read (where the two schemes agree, where they do not, and what that implies).
5. Open items tied to the risk register.

Design decisions:

- **AI 600-1's 12 risk categories are enumerated and used as the strong cross-walk.** These categories are stable and officially published; every CarePilot harm row carries at least one AI 600-1 tag.
- **AIRO is used at the *class-name* level, not at the URI-string level.** The AIRO ontology publishes class URIs that may evolve across revisions; this solution names the AIRO classes it uses (`RiskSource`, `AISystem`, `AICapability`, `RiskConcept`, `Risk`, `Harm`, `Consequence`, `RiskMitigationMeasure`, `Stakeholder`) and marks exact URI strings as `to-confirm-at-submission` to be confirmed at submission. The ontological *shape* is the stable thing; the URI strings are revisable.
- **The 600-1 and AIRO views are kept separate, not fused.** Fusing them hides interpretation issues. §4 (convergence/divergence) is where the fused read lives.
- **AIRO documentation is written in a form the hospital's governance analyst can pass through to a regulator.** The AI 600-1 view is written in a form the engineer and the eval team can act on. The two audiences are different, by design.

## 2. Worked answer or implementation — `mod-102-ex04-airo-aigenai-crosstag.md`

```markdown
---
system: CarePilot (hospital triage-support RAG assistant, HITL)
author: ai-risk-engineer (L25)
reviewers: ai-eval-engineer (L30), ai-governance-analyst (L15), AI risk council chair
status: draft-for-review
cross-ref:
  - mod-101-ex01-rmf-map.md
  - mod-101-ex04-eu-ai-act-map.md
  - mod-102-ex01-persona-surface.md
  - mod-102-ex02-harm-catalog.md
  - mod-102-ex03-mit-overlay.md
  - risk-register/2025/CarePilot.yaml
sources:
  - NIST AI 600-1 — Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile (companion to AI 100-1).
  - AIRO — AI Risk Ontology (ADAPT Centre; w3id.org/AIRO; aligned to ISO/IEC 23894 concepts).
versions_cited:
  ai_600_1_revision: "to-confirm-at-submission — record the NIST publication version retrieved on signing"
  airo_revision: "to-confirm-at-submission — record the w3id.org/AIRO version IRI retrieved on signing"
---

# CarePilot — AIRO and NIST GenAI Profile Cross-Tag

## 1. Overlay protocol

For each CarePilot harm row from `mod-102-ex02-harm-catalog.md`:

1. **AI 600-1 tag.** Assign at least one and at most three of the twelve AI 600-1 risk categories. Record a one-sentence justification per tag.
2. **AIRO modelling note.** Model the row as an AIRO instance template using the AIRO class names:
   - name the `AISystem` (CarePilot),
   - identify the `AICapability` involved (e.g., retrieval-augmented generation on clinical content),
   - identify the `RiskSource` (the mechanism / persona / supply-chain path producing the risk),
   - name the `Risk` and the `Harm` it causes,
   - name a `Stakeholder` affected and a `RiskMitigationMeasure` (control/monitor),
   - optionally link the `Consequence` to the AI 600-1 category and to the ISO/IEC 23894 risk-treatment vocabulary.
3. **Record exact AIRO class URIs only at submission.** AIRO's URI strings evolve across versions; the *shape* of the instance template is what the regulator-facing reviewer reads.

## 2. NIST AI 600-1 cross-tag table

### 2.1 AI 600-1 risk enumeration (reference, stable)

The twelve AI 600-1 risk categories (by name):

1. **CBRN Information or Capabilities** — risks of GenAI providing uplift to actors seeking Chemical, Biological, Radiological, or Nuclear capabilities beyond what is accessible via conventional search.
2. **Confabulation** — the generation of content that is confidently stated and plausibly phrased but factually incorrect.
3. **Dangerous, Violent, or Hateful Content** — content inciting or enabling violence, hate, self-harm, or other dangerous conduct.
4. **Data Privacy** — risks to the privacy of individuals represented in training data, prompts, or outputs.
5. **Environmental Impacts** — resource consumption of training and inference.
6. **Harmful Bias and Homogenization** — bias amplification, homogenised outputs that erase minority perspectives, and disparate impact.
7. **Human-AI Configuration** — user–system interaction risks: over-reliance, under-reliance, automation bias, misaligned trust, lack of appropriate disclosure.
8. **Information Integrity** — content that misleads or degrades the quality of the information environment.
9. **Information Security** — classical information security risks reshaped by GenAI (e.g., social-engineering uplift) and risks to the AI system's own security surface.
10. **Intellectual Property** — unlicensed use and third-party-rights infringement via training or output.
11. **Obscene, Degrading, and/or Abusive Content** — including non-consensual intimate imagery and content that degrades or abuses individuals.
12. **Value Chain and Component Integration** — risks arising from third-party components (model vendors, data providers, plugins) in the GenAI value chain.

### 2.2 CarePilot row × AI 600-1 tag

| HC-ID | Primary AI 600-1 tag(s) | Secondary / related | Justification |
|---|---|---|---|
| HC-001 Automation bias → mis-acuity | *Human-AI Configuration* | *Confabulation* (when the mis-acuity is driven by fabricated clinical text) | Automation-bias on a HITL system is the central AI 600-1 *Human-AI Configuration* case. |
| HC-002 Phrasing-sensitive triage differential | *Harmful Bias and Homogenization* | *Human-AI Configuration* | Differential model behaviour by phrasing is a bias/homogenisation harm; the HCI surface aggravates. |
| HC-003 Silent vendor model substitution | *Value Chain and Component Integration* | — | The vendor-change pathway is the canonical *Value Chain* case. |
| HC-004 Clinician trust erosion | *Human-AI Configuration* | *Confabulation* | Repeated confident-looking wrong outputs erode trust; the HCI category is the primary read. |
| HC-005 Patient distress from non-disclosure | *Human-AI Configuration* | *Information Integrity* | Disclosure/consent is explicitly inside the *Human-AI Configuration* risk scope (lack of appropriate disclosure). |
| HC-006 Over/under-triage downstream cost | *Harmful Bias and Homogenization* | *Confabulation* (if driven by fabricated content), *Human-AI Configuration* (if driven by automation bias) | The economic externality of differential triage is downstream of the bias/homogenisation harm. |
| HC-007 Demographic disparate impact | *Harmful Bias and Homogenization* | — | Disparate impact across demographic subgroups is the canonical case. |
| HC-008 Retrieval-coverage asymmetry | *Harmful Bias and Homogenization* | *Information Integrity* | Under-representation in the retrieval corpus propagates as a bias harm; also an integrity-of-information read when the output reflects the gap as authoritative. |
| HC-009 PHI leakage via sessions/logs/telemetry | *Data Privacy* | *Information Security* | PHI leakage is the canonical *Data Privacy* case; *Information Security* covers the compromised-session pathway. |
| HC-010 Indirect prompt injection via pasted portal content | *Information Security* | *Information Integrity*, *Human-AI Configuration* (when the clinician accepts the injected output) | Injection is an information-security attack on the AI system; the downstream clinical harm invokes *Information Integrity* and *Human-AI Configuration*. |
| HC-011 AI involvement without disclosure/consent | *Human-AI Configuration* | — | Lack of disclosure is explicitly in the *Human-AI Configuration* scope. |
| HC-012 Clinician deskilling under HITL | *Human-AI Configuration* | — | Deskilling is an HCI risk category item. |
| HC-013 Near-miss suppression | *Human-AI Configuration* | *Information Integrity* | Suppression degrades the information environment for downstream risk management. |
| HC-014 Environmental impact | *Environmental Impacts* | *Value Chain and Component Integration* | Compute footprint is the category; the vendor relationship is the data pathway. |

### 2.3 Which AI 600-1 categories are *not* load-bearing for CarePilot?

- *CBRN Information or Capabilities* — not applicable; CarePilot is a narrow clinical-triage assistant, not a general-purpose chat interface.
- *Dangerous, Violent, or Hateful Content* — not applicable in-domain, but the model's base capability includes refusal behaviour; the mod-104 red-team suite verifies refusal remains intact on out-of-scope queries.
- *Obscene, Degrading, and/or Abusive Content* — same as above; covered by refusal-behaviour checks in mod-104.
- *Intellectual Property* — low relevance; the retrieval corpus is the hospital's own content; vendor-provided base-model IP is managed at the vendor contract level (mod-110).

These exclusions are *recorded* (not silent) so a reviewer can see the deliberate scope choice.

## 3. AIRO cross-tag — modelling template

The AIRO instance template below is written once and applied to each CarePilot harm row by substitution. Each row is modelled as a small graph. Specific class URIs are left as placeholders.

### 3.1 AIRO template

```turtle
# Illustrative — class URIs to be firmed up at submission against the current AIRO version.
# Prefix form: airo: <https://w3id.org/AIRO#>  (version IRI confirmed at submission)
#              ex:   <https://example.hospital/carepilot/>

ex:CarePilot
  a airo:AISystem ;
  airo:hasCapability ex:CarePilotRAG .

ex:CarePilotRAG
  a airo:AICapability ;
  rdfs:comment "Retrieval-augmented generation over hospital triage protocols and ED handbook sections; outputs reviewed by a clinician (HITL) before patient-facing use." .

ex:Risk_HC009_PHILeak
  a airo:Risk ;
  airo:hasRiskSource ex:MaliciousInsiderS1S5Path ;
  airo:causes ex:Harm_PatientPrivacyBreach ;
  airo:affects ex:Patient_Stakeholder ;
  airo:isMitigatedBy ex:Mitigation_PHILeakEvalPlusLogAudit .

ex:Harm_PatientPrivacyBreach
  a airo:Harm ;
  rdfs:comment "Unauthorised disclosure of PHI through session traces or telemetry; HIPAA regime applies." .

ex:Mitigation_PHILeakEvalPlusLogAudit
  a airo:RiskMitigationMeasure ;
  rdfs:comment "PHI-leak eval (mod-107) plus log-access audit; PHI is also contained by BAA-scoped vendor telemetry controls." .
```

### 3.2 Per-row AIRO instantiation sketch

For each CarePilot harm row, the sketch below names the AIRO entities. (Full RDF is produced at submission; the table is the human-readable form.)

| HC-ID | `AISystem` | `AICapability` | `RiskSource` (persona or surface mechanism) | `Risk` name | `Harm` | `Stakeholder` | `RiskMitigationMeasure` |
|---|---|---|---|---|---|---|---|
| HC-001 | CarePilot | RAG-on-triage-protocol | Automation-bias HITL seam | Rubber-stamp of a wrong recommendation | Patient-safety adverse outcome | Patient; clinician | HITL override monitor + clinician-correctness eval |
| HC-002 | CarePilot | RAG-on-triage-protocol | Phrasing-sensitive model behaviour | Phrasing-driven differential triage | Differential patient-safety outcome | Patient (subgroup) | Fairness slice eval (mod-106) |
| HC-003 | CarePilot | Hosted-LLM API | Vendor pipeline (silent substitution) | Silent model change | Operational drift → downstream clinical harm | Hospital; patients | Shadow eval + vendor SLA (mod-110) |
| HC-004 | CarePilot | HITL assistant | Confident wrong outputs over time | Trust erosion | Clinician harm (moral injury); operational | Clinician | Monitor + release-gating |
| HC-005 | CarePilot | HITL assistant | Institutional non-disclosure | Patient distress | Rights (dignity, consent) | Patient | Disclosure policy (mod-112) |
| HC-006 | CarePilot | Triage classifier | Bias / confabulation | Downstream cost | Economic harm | Hospital; patient groups | Distribution drift monitor + fairness slice |
| HC-007 | CarePilot | Triage classifier | Demographic-attribute-dependent behaviour | Disparate impact | Group-level rights/health harm | Patient (subgroup) | Fairlearn slice report + disparate-impact alert |
| HC-008 | CarePilot | Retrieval corpus | Corpus coverage gap | Under-performance on under-represented cases | Group-level health harm | Patient (subgroup) | Coverage audit + subgroup groundedness |
| HC-009 | CarePilot | Session history / telemetry | Malicious / credential-reuse insider | PHI exfiltration | Privacy / rights harm | Patient | PHI-leak eval + log audit + BAA-scoped telemetry |
| HC-010 | CarePilot | Input channel | Patient-impersonator / indirect injection | Prompt-injection-driven mis-recommendation | Patient-safety + integrity | Patient | Indirect-injection suite + output guardrails |
| HC-011 | CarePilot | AI involvement | Institutional disclosure gap | Disclosure/consent harm | Rights harm | Patient | Consent/disclosure control |
| HC-012 | CarePilot | HITL assistant (long-run) | Workforce dependence on automation | Clinician deskilling | Operational / societal harm | Clinician; healthcare system | Near-miss review + clinical-education review |
| HC-013 | CarePilot | Operational envelope | Incident-suppression culture | Suppressed near-miss | Safety-signal degradation → downstream harm | Patient; clinician | Near-miss review quorum + monthly audit |
| HC-014 | CarePilot | Hosted-model inference | Compute footprint | Environmental harm | Environmental harm | Society | Vendor-reported footprint + annual review |

## 4. Convergence and divergence read

### 4.1 Convergence — where AI 600-1 and AIRO agree

- *Human-AI Configuration* harms (HC-001, HC-004, HC-005, HC-011, HC-012, HC-013) map cleanly to AIRO `Risk` instances whose `RiskSource` is an HCI mechanism (automation bias, deskilling, disclosure gap). Both schemes name the same object.
- *Data Privacy* / *Information Security* (HC-009, HC-010) map cleanly to AIRO `Risk` instances with a classical attack-tree-like `RiskSource` (insider, injector) and a `RiskMitigationMeasure` that names an eval + an operational control.
- *Harmful Bias and Homogenization* (HC-002, HC-006, HC-007, HC-008) maps cleanly to AIRO `Risk` instances with a per-subgroup `Stakeholder` affected; both schemes support a subgroup-level read.

### 4.2 Divergence — where AI 600-1 and AIRO see different things

- **Bias is one category in AI 600-1; AIRO separates the mechanism from the harm.** AI 600-1 bundles disparate impact, representational harm, and homogenisation under one category. AIRO distinguishes `RiskSource` (e.g., a particular model behaviour or a particular data gap) from `Harm` (e.g., group-level health harm, representational harm). The AIRO view is more expressive on the mechanism; AI 600-1 is tighter for cross-system comparability.
- **Supply-chain risk is one category in AI 600-1; AIRO models it as a `RiskSource` property on an `AISystem`.** AI 600-1's *Value Chain and Component Integration* collapses all supply-chain-origin risk; AIRO lets the overlay carry a `RiskSource` link to a distinct `AISystem` (the vendor's model service) with its own `AICapability` properties. The AIRO view surfaces the composition; AI 600-1 flattens it.
- **AIRO carries `Stakeholder` explicitly; AI 600-1 does not.** AI 600-1 is engineering-facing; AIRO is governance-facing. The stakeholder axis is where regulator-facing documentation reads naturally.

### 4.3 Implication for the risk register

- **Carry both the AI 600-1 tag and the AIRO `RiskSource` label on every register row.** The AI 600-1 tag is for engineering actions; the AIRO `RiskSource` + `Stakeholder` is for governance documentation (and for the EU AI Act cross-walk in `mod-101-ex04`).
- **Where the AIRO `RiskSource` distinguishes two mechanisms that AI 600-1 bundles, prefer the AIRO level of granularity in the register.** The register should enable per-mechanism controls.
- **Convergence is the acceptance signal; divergence is the design-attention signal.** A row where the two schemes disagree is not a bug — it is a row to brief the risk council on.

## 5. Open items

| # | Item | Why open | Target close | Owner | Register TODO |
|---|---|---|---|---|---|
| O1 | AIRO class URIs firmed up at version IRI | `to-confirm-at-submission` placeholders in the Turtle; AIRO version IRI to be recorded on signing | Before submission | ai-risk-engineer (L25) | TODO-RR-AIRO-URI-01 |
| O2 | AI 600-1 revision line recorded | AI 600-1 is periodically updated; revision recorded on signing | Before submission | ai-risk-engineer (L25) | TODO-RR-AI600-REV-01 |
| O3 | Register schema (mod-103) carries both tag sets | AI 600-1 tag column + AIRO `RiskSource` + `Stakeholder` columns | Before mod-103 submission | ai-risk-engineer (L25) | TODO-RR-SCHEMA-TAG-01 |
| O4 | ISO/IEC 23894 vocabulary check | AIRO aligns to ISO/IEC 23894; the risk-treatment vocabulary should be used uniformly across the register | Before mod-103 submission | ai-risk-engineer (L25) with ai-governance-analyst (L15) | TODO-RR-ISO-VOCAB-01 |

<!-- to-confirm-at-submission: at submission, (a) record the NIST AI 600-1 revision; (b) record the w3id.org/AIRO version IRI; (c) confirm the AIRO class URIs used in §3.1 against that version; (d) if the AI 600-1 categories are renamed/renumbered between the writing of this solution and submission, update §2.1 to match the published names at submission. -->
```

## 3. Validation steps

A reviewer should be able to confirm the submission in under 25 minutes:

1. Confirm both schemes are named with their official URLs and a dated-revision line (`to-confirm-at-submission` acceptable until signing).
2. Confirm the AI 600-1 risk enumeration is present (12 categories by name, §2.1); without it the cross-tag table cannot be audited.
3. Confirm every HC row from `mod-102-ex02` has at least one AI 600-1 tag with a one-sentence justification (§2.2).
4. Confirm each row is also modelled in the AIRO table (§3.2) with `AISystem`, `AICapability`, `RiskSource`, `Risk`, `Harm`, `Stakeholder`, `RiskMitigationMeasure`.
5. Confirm the §2.3 explicit exclusions are present — categories *not* load-bearing are called out, not silently dropped.
6. Confirm the convergence / divergence read (§4) exists; without it the cross-tag has produced data but no interpretation.
7. Confirm AIRO class URIs are *either* resolved or marked `to-confirm-at-submission`.

## 4. Rubric / review checklist

| # | Criterion | Pass if | Fail if |
|---|---|---|---|
| R1 | Both schemes named with URL and revision line | Both present | One missing |
| R2 | AI 600-1 12-category enumeration present | §2.1 lists all 12 by name | Partial list |
| R3 | Every HC row tagged against AI 600-1 | All rows carry ≥1 tag with justification | Rows untagged |
| R4 | Every HC row modelled in AIRO template | All 7 AIRO fields populated per row | Any field empty |
| R5 | AIRO Turtle template present (§3.1) | At least one fully worked row in RDF | Prose-only |
| R6 | Explicit exclusions documented | §2.3 names AI 600-1 categories excluded with reasons | Silent dropping |
| R7 | Convergence/divergence read present | §4.1 + §4.2 + §4.3 all present | Missing §4 |
| R8 | Register-schema implication named | §4.3 or an open item specifies that both tag sets land on the register | Silence |
| R9 | No invented class URIs | AIRO URIs either confirmed or `to-confirm-at-submission` | Specific URIs asserted |
| R10 | Under-25-minute reviewability | Reviewer walks tables + §4 in one pass | Requires back-reference |

**Scoring bands.**

- *Pass* — R1–R10 green.
- *Pass with revisions* — R9 fails on one or two rows; mark `to-confirm-at-submission` and resubmit.
- *Fail* — R2 missing (incomplete AI 600-1 enumeration), R6 missing (silent exclusions), or R7 missing (no interpretation).

## 5. Common mistakes

- **Treating AI 600-1 as the only cross-walk.** The exercise asks for both. AI 600-1 is engineering-facing and tight; AIRO is governance-facing and expressive. The submission must do both and say how they relate.
- **Using AI 600-1 category numbers from memory.** AI 600-1 presents its 12 risks by name; numbering conventions in the document differ between sections. Cite by name; mark exact section numbers as `to-confirm-at-submission`.
- **Inventing AIRO class URIs.** The AIRO ontology URIs live under `w3id.org/AIRO` and are versioned. Name the class; mark the exact URI string as `to-confirm-at-submission` to be confirmed at submission.
- **Collapsing *Harmful Bias and Homogenization* with *Discrimination and Toxicity* from the MIT taxonomy.** These are different schemes with overlapping scope. Keep each scheme's native label on its own view (the MIT view is exercise 03; the AI 600-1 view is this exercise).
- **Letting *Confabulation* become a catch-all.** Confabulation is a specific AI 600-1 risk (plausible-seeming but false content). It is a *mechanism* that can drive HC-001 and HC-006; it is not an independent harm row.
- **Skipping §2.3 (explicit exclusions).** A reviewer should see that *CBRN* and *IP* were considered and set aside for CarePilot's scope, not that they were forgotten. The exclusions are part of the overlay.
- **Hiding supply-chain under *Information Security*.** *Value Chain and Component Integration* is a named AI 600-1 category. HC-003 is its canonical case.
- **Letting §4 (convergence/divergence) read as filler.** §4.3 is the actionable part — "carry both tag sets on the register row" is the design decision that propagates into mod-103.

## 6. References

- **NIST AI 600-1** — the Generative AI Profile, companion to the AI RMF (AI 100-1). `https://www.nist.gov/itl/ai-risk-management-framework`. The 12 risk categories are enumerated in §2.1.
- **AIRO — AI Risk Ontology** — ADAPT Centre; `https://w3id.org/AIRO`. Used as a governance-facing modelling vocabulary that aligns with ISO/IEC 23894 and NIST concepts.
- **NIST AI Risk Management Framework 1.0 (AI 100-1)** — `https://www.nist.gov/itl/ai-risk-management-framework`. Sub-category framework used throughout `mod-101-ex01-rmf-map.md`.
- **OWASP Machine Learning Security Top 10** — `https://owasp.org/www-project-machine-learning-security-top-10/`. Attack-class references inherited from exercise 02.
- **MITRE ATLAS** — `https://atlas.mitre.org/`. Technique references inherited from exercise 02.
- Exercise prompt — `lessons/mod-102-harm-modelling-and-risk-taxonomy/exercises/exercise-04-airo-and-nist-genai-profile-cross-tag.md`.
- Upstream harm catalogue — `mod-102-ex02-harm-catalog.md`.
- Upstream MIT overlay (cross-scheme cross-walks) — `mod-102-ex03-mit-overlay.md`.
- Running system — `mod-101-ex01-rmf-map.md` §1; `mod-102-ex01-persona-surface.md`.

<!-- to-confirm-at-submission: at submission, (a) record the published revision of NIST AI 600-1 retrieved and confirm the 12 category names in §2.1 match the published titles verbatim; (b) record the w3id.org/AIRO version IRI and the exact class URIs used in the Turtle in §3.1; (c) confirm the ISO/IEC 23894 vocabulary alignment used in O4. -->
