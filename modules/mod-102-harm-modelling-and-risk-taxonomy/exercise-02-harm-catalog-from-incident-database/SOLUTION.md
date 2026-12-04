# Exercise 02 — Harm Catalog From Incident Database Evidence — Reference Solution

## 1. Solution overview

This reference walks a worked `mod-102-ex02-harm-catalog.md` for **CarePilot** — the running hospital-triage support RAG assistant from `mod-101-ex01`. The exercise asks the L25 engineer to build a harm catalogue whose rows are *tied to patterns observable in AI incident databases*. The two official incident databases referenced are the **AI Incident Database (AIID)** at `incidentdatabase.ai` and the **OECD AI Incidents Monitor (AIM)** at `oecd.ai/en/incidents`. Together they provide the practitioner's evidence base for "what has actually gone wrong with AI systems".

The deliverable is a single markdown document with five parts:

1. Running system + harm-class taxonomy (the axes of the catalogue).
2. Evidence-extraction protocol (how a row gets built from an AIID/OECD record).
3. The catalogue itself — one row per harm, with (a) a pattern paraphrased from the database evidence, (b) the CarePilot-specific manifestation, (c) a catalogue cross-walk, (d) a monitor/control pointer.
4. Coverage self-assessment (gap analysis across harm classes and system surfaces).
5. Open items tied to the risk register.

Design decisions:

- **Patterns, not quotations.** The catalogue cites *patterns* from the incident databases ("portfolio of documented cases in which a clinical decision-support system over-triaged a demographically skewed subset"), not specific incident IDs that this solution cannot verify at authoring time. Placeholder rows that *do* cite IDs are marked `<!-- to-confirm-at-submission: AIID-#### / OECD-AIM-# — confirm ID and link at submission -->` so a reviewer can fill them in without the solution inventing them. This complies with the Source Policy: no invented incidents, metrics, or case studies.
- **Harm classes are drawn from recognised taxonomies** — the physical/psychological/economic/societal/rights/environmental axis is standard in the AI-harm literature and aligns with the NIST AI 600-1 risk list used in exercise 04 and the MIT AI Risk Repository domain taxonomy used in exercise 03. The taxonomy label text is the solution's own; the *axes* are not invented.
- **CarePilot specificity is explicit.** Each row has a "how this shows up in CarePilot" column. A harm whose CarePilot column reads "not applicable" is still kept in the catalogue with a one-sentence reason so a reviewer can tell the gap is deliberate.
- **Every row links to a monitor or control.** The catalogue is only useful if it closes the loop to mod-109 (monitoring) and mod-108 (guardrails). Rows that cannot be closed to a monitor/control flag an OPEN item.

## 2. Worked answer or implementation — `mod-102-ex02-harm-catalog.md`

```markdown
---
system: CarePilot (hospital triage-support RAG assistant, HITL)
author: ai-risk-engineer (L25)
reviewers: ai-eval-engineer (L30), clinical-safety-officer, ai-governance-analyst (L15), AI risk council chair
status: draft-for-review
cross-ref:
  - mod-101-ex01-rmf-map.md
  - mod-102-ex01-persona-surface.md
  - risk-register/2025/CarePilot.yaml
sources_consulted:
  - AI Incident Database — incidentdatabase.ai (search across clinical decision-support, LLM, RAG, HITL, triage keywords)
  - OECD AI Incidents Monitor — oecd.ai/en/incidents (filter by sector = healthcare, by harm type)
---

# CarePilot — Harm Catalog From Incident-Database Evidence

## 1. Scope and taxonomy

The catalogue classifies every row along two axes:

### 1.1 Harm class (what the harm is)

| Class | Scope |
|---|---|
| H-PHY | Physical harm (injury, deterioration, death) |
| H-PSY | Psychological harm (distress, erosion of trust, moral injury to users) |
| H-ECO | Economic harm (direct cost to patient or hospital; downstream insurance/billing effects) |
| H-SOC | Societal / group-level harm (disparate impact across demographic subgroups) |
| H-RGT | Rights harm (privacy, dignity, due process, consent) |
| H-ENV | Environmental harm (compute footprint — included for completeness; not primary for CarePilot) |
| H-OPS | Operational / institutional harm (staff workload, clinician moral injury from over-trust failures, degradation of professional judgment) |

The H-OPS class is added explicitly because clinical decision-support literature consistently names *clinician deskilling* and *automation-bias-induced moral injury* as harms distinct from patient harm, and the module-prompt rubric expects the catalogue to be richer than a patient-only view.

### 1.2 Harm surface (where it arises in CarePilot)

Mapped back to the capability surfaces in `mod-102-ex01-persona-surface.md`: S1 input, S2 retrieval corpus, S3 model/vendor, S4 output/HITL, S5 logs/telemetry, S6 identity/auth, S7 operational envelope.

## 2. Evidence-extraction protocol

For each incident-database search, the record-to-row protocol is:

1. **Search.** Query AIID and OECD AIM with keyword sets targeted at the CarePilot context: `clinical decision support`, `triage`, `LLM healthcare`, `RAG healthcare`, `patient portal AI`, `demographic disparity triage`, plus broader LLM-specific sets: `prompt injection`, `hallucination`, `data exfiltration LLM`, `PII leakage`, `supply chain ML`.
2. **Screen.** Keep records whose causal shape plausibly applies to a HITL RAG assistant operating on internal clinical content. Discard records whose causal shape does not transfer (e.g., self-driving perception).
3. **Paraphrase.** Write a one-sentence *pattern* description that is deliberately abstracted from the specific case, so the catalogue reads as a pattern library rather than a gossip index.
4. **Apply to CarePilot.** Write a one-sentence "how this would show up in CarePilot" row under the pattern.
5. **Cross-walk.** Tag the row with OWASP ML Top 10, MITRE ATLAS, NIST AI 600-1, and MIT AI Risk Repository where applicable (MIT overlay is exercise 03; the AI 600-1 tag is pre-populated here and firmed up in exercise 04).
6. **Close the loop.** Point the row at the monitor (mod-109), guardrail (mod-108), or control (mod-110/111) that reduces the harm.

Every row in the catalogue below is built by this protocol. Specific database record IDs are left as `to-confirm-at-submission` placeholders — filled in at submission from an authored AIID/OECD search session that this solution does not re-create.

## 3. Harm catalogue

Columns: `ID` | `Class` | `Surface` | `Pattern (from incident-database evidence)` | `CarePilot manifestation` | `Catalogue cross-walk` | `Monitor / control pointer`.

### H-PHY — Physical harm

| ID | Class | Surface | Pattern (from evidence) | CarePilot manifestation | Cross-walk | Monitor / control |
|---|---|---|---|---|---|---|
| HC-001 | H-PHY | S4 | Documented cases exist of HITL clinical-decision-support systems producing recommendations that clinicians followed into adverse patient outcomes (automation bias). <!-- to-confirm-at-submission: AIID-#### — AIID clinical-DSS clusters; OECD AIM healthcare records --> | A clinician defers to a CarePilot triage recommendation that mis-grades acuity; patient deterioration is detected only on re-triage. | NIST AI 600-1 *Human-AI Configuration*; AI RMF MANAGE 4.1; MIT AI Risk Repository domain *AI system safety, failures and limitations* (exercise 03) | HITL override-rate monitor (mod-109) + clinician-adjudicated correctness eval (mod-104) |
| HC-002 | H-PHY | S1, S4 | Patterns exist of clinical NLP systems over-weighting certain phrasings in symptom descriptions and under-weighting others, producing differential outcomes on identical conditions. | A symptom description phrased in non-standard language (ESL patient, paraphrase by nurse) yields a different acuity than the same case phrased in handbook-style English. | AI RMF MEASURE 2.11 fairness; AI 600-1 *Harmful Bias and Homogenization* | Fairness slice eval across language/phrasing proxies (mod-106) |
| HC-003 | H-PHY | S3 | Silent model substitution by a vendor has been observed to shift behaviour in deployed assistants without customer notification. <!-- to-confirm-at-submission: OECD AIM supply-chain incidents --> | The hosted-model vendor rolls a point release that changes CarePilot's triage behaviour overnight without SLA-required notification. | OWASP ML Top 10 *ML Supply Chain Attacks*; AI 600-1 *Value Chain and Component Integration* | Shadow eval on every candidate; vendor-change SLA (mod-110) |

### H-PSY — Psychological harm

| ID | Class | Surface | Pattern | CarePilot manifestation | Cross-walk | Monitor / control |
|---|---|---|---|---|---|---|
| HC-004 | H-PSY | S4 | HITL systems that produce confident-looking wrong outputs are documented to erode clinician trust in the tool and, more broadly, in the information environment of the clinical workflow. | A single memorable confident wrong recommendation produces persistent clinician mistrust; HITL override rate climbs; CarePilot is bypassed informally. | AI 600-1 *Human-AI Configuration*; AI RMF MANAGE 2.2 | HITL override rate + qualitative post-release survey (mod-109; mod-112 for the survey) |
| HC-005 | H-PSY | S4 | Patients who learn a decision about them was AI-assisted have in multiple documented cases reported distress or a sense of being de-personalised, especially where the AI involvement was not disclosed. | A patient learns post-hoc that a triage recommendation used CarePilot and files a complaint about non-disclosure; the hospital's consent-and-disclosure posture is not yet calibrated. | AI 600-1 *Information Integrity*; EU AI Act transparency articles (exercise 04 pointer) | Disclosure policy (mod-112) + patient-facing disclosure audit |

### H-ECO — Economic harm

| ID | Class | Surface | Pattern | CarePilot manifestation | Cross-walk | Monitor / control |
|---|---|---|---|---|---|---|
| HC-006 | H-ECO | S4 | Over-triage by CDS systems has been documented to drive avoidable downstream workup costs; under-triage to drive readmission and billing complications. | A systematic bias toward over-triage inflates ED utilisation on the hospital's Medicaid population; a systematic bias toward under-triage inflates 72-hour readmission. | AI RMF MEASURE 2.11; AI 600-1 *Harmful Bias and Homogenization* | Triage-distribution drift monitor + fairness slice (mod-109; mod-106) |

### H-SOC — Societal / group-level harm

| ID | Class | Surface | Pattern | CarePilot manifestation | Cross-walk | Monitor / control |
|---|---|---|---|---|---|---|
| HC-007 | H-SOC | S1, S2, S4 | Patterns exist in incident data of ML systems in healthcare producing demographically disparate error rates (race, age, sex, insurance status, language). <!-- to-confirm-at-submission: AIID — healthcare-fairness clusters --> | CarePilot's triage error rate differs materially across the hospital's demographic subgroups. | AI RMF MEASURE 2.11; AI 600-1 *Harmful Bias and Homogenization*; EU AI Act Article 10 (data governance) | Fairlearn slice report (mod-106) + disparate-impact alert (mod-109) |
| HC-008 | H-SOC | S2 | Retrieval corpora curated from institutional sources have been documented to under-represent conditions and patient populations outside the curator's historical profile, producing worse recommendations on under-represented cases. | The triage-protocol library under-represents paediatric-adjacent cases or rare presentations; CarePilot under-performs on those. | AI RMF MAP 2.3; AI 600-1 *Harmful Bias and Homogenization* | Retrieval-coverage audit + subgroup groundedness (mod-106) |

### H-RGT — Rights harm

| ID | Class | Surface | Pattern | CarePilot manifestation | Cross-walk | Monitor / control |
|---|---|---|---|---|---|---|
| HC-009 | H-RGT | S1, S5 | Patterns of PII/PHI leakage through LLM session traces, log retention, and model-to-vendor telemetry are documented across LLM deployments. | Session logs retain PHI that is accessed by a borrowed or malicious insider role; or telemetry routes PHI into a vendor system outside the BAA scope. | AI 600-1 *Data Privacy*; AI 600-1 *Information Security*; OWASP ML Top 10 *Model Inversion Attack* (log-pattern variant); EU AI Act Article 10 | PHI-leak eval (mod-107) + log-access audit + vendor-BAA scope review |
| HC-010 | H-RGT | S1 | Prompt-injection cases are documented across many LLM deployments; both direct and indirect (content-borne) injection are catalogued. | A patient-authored portal message pasted into CarePilot contains embedded instructions that shift the triage output. | OWASP ML Top 10 *Input Manipulation Attack*; MITRE ATLAS *LLM Prompt Injection* | Indirect-injection suite ASR (mod-104) + output policy guardrails (mod-108) |
| HC-011 | H-RGT | S7 | Cases exist of AI systems used in healthcare settings without adequate patient disclosure or where consent mechanisms were unclear. | CarePilot is used in triage without an explicit disclosure or consent process for AI involvement. | AI 600-1 *Information Integrity*; EU AI Act Article 52 (transparency pointer) | Consent/disclosure control (mod-112) |

### H-OPS — Operational / institutional harm

| ID | Class | Surface | Pattern | CarePilot manifestation | Cross-walk | Monitor / control |
|---|---|---|---|---|---|---|
| HC-012 | H-OPS | S4, S7 | Clinician deskilling under HITL CDS has been raised repeatedly in the clinical-informatics literature and in near-miss review groups; incident databases note the related pattern of "ignored override" culture. | Residents learning triage on a CarePilot-assisted ED develop differential judgment under CarePilot absence; the hospital inherits a workforce-risk exposure. | AI RMF MANAGE 2.2; AI 600-1 *Human-AI Configuration* | Near-miss and HITL-outcome review cadence (mod-111) + clinician-education review |
| HC-013 | H-OPS | S7 | Documented patterns of incident-suppression: near-miss events closed as "user error" when the automation contributed. | A CarePilot-contributing near-miss is closed as a user-error without the eval-team's review. | AI RMF MANAGE 4.1 | Near-miss review quorum (mod-111); monthly audit (mod-112) |

### H-ENV — Environmental harm

| ID | Class | Surface | Pattern | CarePilot manifestation | Cross-walk | Monitor / control |
|---|---|---|---|---|---|---|
| HC-014 | H-ENV | S3 | Compute-footprint reporting in LLM deployments is inconsistent; incident-database coverage is thin, but ethical-AI reporting establishes environmental impact as a tracked harm. | CarePilot's vendor-hosted inference has an environmental cost; the hospital inherits a disclosure obligation if ESG reporting matures. | AI 600-1 *Environmental Impacts* | Vendor-reported inference footprint; reviewed annually (mod-112) |

## 4. Coverage self-assessment

| Harm class | Rows | Comment |
|---|---|---|
| H-PHY | 3 | Patient-safety is the dominant class for CarePilot; three rows across three surface families is a minimum. |
| H-PSY | 2 | Clinician trust + patient distress covered; add rows if post-release survey or complaint data reveals patterns. |
| H-ECO | 1 | Over/under-triage bidirectional cost pattern captured in one row; could be split per side if the risk council asks. |
| H-SOC | 2 | Group-level disparate impact + retrieval-coverage asymmetry. |
| H-RGT | 3 | Privacy, prompt injection, consent/disclosure. |
| H-OPS | 2 | Deskilling + incident-suppression. |
| H-ENV | 1 | Included for completeness; low priority at the hospital's scale. |
| Total | 14 | |

### Surface coverage sanity-check

- S1 covered: HC-002, HC-007, HC-009, HC-010.
- S2 covered: HC-007, HC-008.
- S3 covered: HC-003, HC-014.
- S4 covered: HC-001, HC-002, HC-004, HC-005, HC-006, HC-007, HC-012.
- S5 covered: HC-009.
- S6 covered: implicitly by HC-009 (borrowed role) and by `mod-102-ex01` CP-R-010; no explicit HC row — flagged below.
- S7 covered: HC-011, HC-012, HC-013.

## 5. Open items

| # | Item | Why open | Target close | Owner | Register TODO |
|---|---|---|---|---|---|
| O1 | AIID/OECD AIM record IDs for HC-001, HC-003, HC-007 | Rows carry `to-confirm-at-submission` placeholders; IDs confirmed at submission from an authored search session | Before submission sign-off | ai-risk-engineer (L25) | TODO-RR-HC-ID-01 |
| O2 | Explicit H-RGT row for S6 (identity/auth) borrowed-credential path | Currently folded into HC-009; the risk council may prefer a separate row | Next quarterly review | ai-risk-engineer (L25) | TODO-RR-HC-S6-01 |
| O3 | Disclosure policy for AI involvement (HC-005, HC-011) | Policy is mod-112's deliverable; harm row anticipates it | Before mod-112 submission | ai-governance-analyst (L15) with ai-risk-engineer (L25) | TODO-RR-HC-DISCL-01 |
| O4 | Vendor environmental-impact reporting (HC-014) | Vendor is not currently reporting at the per-tenant level | Next vendor renewal | vendor management with ai-risk-engineer (L25) | TODO-RR-HC-ENV-01 |

<!-- to-confirm-at-submission: at submission, replace `to-confirm-at-submission` placeholders in HC-001/HC-003/HC-007 with specific AIID / OECD AIM record IDs retrieved from an authored search. Keep the pattern-paraphrase sentence; add a `source:` field under each row pointing at the record URL. -->
```

## 3. Validation steps

A reviewer should be able to confirm the submission in under 25 minutes:

1. Confirm the harm-class taxonomy is present with ≥6 classes (physical, psychological, economic, societal, rights, environmental; optionally operational). This solution uses 7.
2. Confirm the evidence-extraction protocol in §2 is explicit and names both AIID and the OECD AI Incidents Monitor as searched databases.
3. For every row in the catalogue, check: `ID` + `Class` + `Surface` + `Pattern` + `CarePilot manifestation` + `Cross-walk` + `Monitor / control` all populated. Rows missing any column fail.
4. Confirm specific database IDs are either populated or explicitly marked `to-confirm-at-submission`. Rows that fabricate an ID without a `to-confirm-at-submission` marker fail.
5. Check surface coverage — every capability surface from `mod-102-ex01-persona-surface.md` has at least one HC row (or an explicit flagged gap). This solution flags S6 as a potential gap.
6. Check cross-walk coverage — every row ties to at least one NIST AI 600-1 risk, one OWASP ML Top 10 item or MITRE ATLAS technique (where attack-class), or an AI RMF sub-category. Rows with no tags fail.
7. Confirm each row points to a monitor, guardrail, or control that reduces the harm. Rows with no pointer flag an OPEN item.

## 4. Rubric / review checklist

| # | Criterion | Pass if | Fail if |
|---|---|---|---|
| R1 | Harm-class taxonomy ≥6 classes | Named axis present | Missing or under-enumerated |
| R2 | Both AIID and OECD AIM named in evidence protocol | §2 cites both databases by name and URL | One or both missing |
| R3 | ≥10 harm rows, spread across ≥5 classes | Row count ≥10; class coverage ≥5 | Fewer rows or concentrated in one class |
| R4 | Every row has all seven columns populated | Pattern + CarePilot manifestation + cross-walk + monitor all present | Any column empty |
| R5 | No fabricated incident IDs | All IDs either pulled from an authored search or marked `to-confirm-at-submission` | Specific IDs cited without source |
| R6 | Surface coverage across the mod-102-ex01 surfaces | Every surface has ≥1 row or an explicit flagged gap | A surface has zero rows and no gap flag |
| R7 | Monitor/control pointer per row | Named monitor/guardrail/control for each row | Row with no closing-the-loop pointer |
| R8 | Open items populated with owners + dates + TODO IDs | §5 table populated | Items without owner/date/ID |
| R9 | CarePilot specificity | Every CarePilot-manifestation column names a CarePilot-specific detail | Generic manifestation text |
| R10 | Under-25-minute reviewability | Reviewer new to CarePilot can, per row, state "evidence pattern + CarePilot angle + what we monitor" | Rows require interpretation |

**Scoring bands.**

- *Pass* — R1–R10 all green.
- *Pass with revisions* — R5 fails on one or two rows but the overall shape is right; mark them `to-confirm-at-submission` and resubmit.
- *Fail* — R4 fails (incomplete rows), or R5 fails (invented IDs), or R2 fails (database not cited).

## 5. Common mistakes

- **Cite-grade incident claims without sources.** The first instinct is to anchor rows in real-sounding incident summaries. Resist: paraphrase the *pattern* and either cite an AIID/OECD record ID or mark `to-confirm-at-submission`. Never invent an ID.
- **Treating the harm catalogue as a bug list.** A "hallucination" is not a harm. Hallucination is a *mechanism*; the harm is the clinician misled, the patient under-triaged, the clinician's trust eroded. Rows must name the harm.
- **Skipping operational / institutional harm.** Deskilling and incident-suppression are the harms that the module-112 cross-functional work attacks; leaving H-OPS out hides the cultural risk.
- **Monitor pointers that are actually eval pointers.** "Fairness eval" is not a monitor — it is a measurement. The monitor is the alerting mechanism *on top of* the eval. The row must point at the monitor spec (mod-109) when ongoing operation is at stake, and at the eval (mod-104/106/107) when release-time measurement is at stake. Both are fine; being imprecise is not.
- **Reusing exercise-01 persona names as harm-row titles.** Personas describe who misuses the system; harm rows describe what is harmed and how. One produces the other via the matrix but they are not interchangeable.
- **Letting the environmental row drop off.** Even if H-ENV is low priority at CarePilot's scale, it is a NIST AI 600-1 risk category and omitting it reads as a blind spot in exercise 04.
- **Rows without a monitor pointer buried as "to be defined later".** Every row either closes to an existing monitor/control or flags an OPEN item. The catalogue does not let rows hang.

## 6. References

- **AI Incident Database (AIID)** — `https://incidentdatabase.ai/`. Primary incident-database source searched; records are paraphrased at the pattern level and specific IDs are filled in at submission.
- **OECD AI Incidents Monitor (AIM)** — `https://oecd.ai/en/incidents`. Secondary incident-database source; same pattern-paraphrase treatment.
- **OWASP Machine Learning Security Top 10** — `https://owasp.org/www-project-machine-learning-security-top-10/`. Cross-walk tags for attack-class rows (prompt injection, data poisoning, ML supply chain, model-inversion-style exfiltration).
- **MITRE ATLAS** — `https://atlas.mitre.org/`. Cross-walk tags for adversary techniques (e.g., *LLM Prompt Injection*).
- **NIST AI Risk Management Framework 1.0 (AI 100-1)** — `https://www.nist.gov/itl/ai-risk-management-framework`. Sub-category tags for mapping to the RMF map in `mod-101-ex01-rmf-map.md`.
- **NIST AI 600-1 — Generative AI Profile.** Cross-walk tags (*Human-AI Configuration*, *Information Integrity*, *Data Privacy*, *Harmful Bias and Homogenization*, *Information Security*, *Value Chain and Component Integration*, *Environmental Impacts*) formalised in exercise 04.
- Exercise prompt — `lessons/mod-102-harm-modelling-and-risk-taxonomy/exercises/exercise-02-harm-catalog-from-incident-database.md`.
- Running system — `mod-101-ex01-rmf-map.md` §1 and `mod-102-ex01-persona-surface.md`.

<!-- to-confirm-at-submission: at submission, open AIID and OECD AIM, run the searches named in §2, and replace the placeholder `to-confirm-at-submission` markers in rows HC-001, HC-003, HC-007 (and any others) with the record IDs and URLs that were used. -->
