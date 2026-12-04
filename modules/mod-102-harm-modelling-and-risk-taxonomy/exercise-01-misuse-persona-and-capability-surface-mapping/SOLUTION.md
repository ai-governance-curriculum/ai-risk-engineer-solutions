# Exercise 01 — Misuse Persona and Capability Surface Mapping — Reference Solution

## 1. Solution overview

This reference walks a worked `mod-102-ex01-persona-surface.md` for the module's running system, **CarePilot** — a hospital-triage support RAG assistant (clinician HITL, internal-only, SSO-authenticated) established in `mod-101-ex01`. Reusing CarePilot keeps the mod-102 artifacts converging with mod-101's RMF map (`mod-101-ex01-rmf-map.md`) and with the ISO/EU AI Act maps (`mod-101-ex03`, `mod-101-ex04`).

The deliverable is a single markdown document with four parts:

1. Running system snapshot + capability-surface inventory.
2. Misuse-persona cards (one per persona).
3. Persona × capability-surface matrix (where each persona can act, how, and under which OWASP ML Top 10 / MITRE ATLAS tag).
4. Open items table that lines up with `risk-register/2025/CarePilot.yaml`.

Design decisions:

- **Personas are drawn from the discipline of threat-modelling**, not from invented news stories. The MITRE ATLAS case-study index is the practitioner reference for adversary behaviour against ML systems; OWASP ML Top 10 is the attack-class reference. The personas below are archetypes grounded in those references and in CarePilot's own threat context (clinical setting, PHI, HITL).
- **Capability surfaces are the parts of the system a persona can act on**: the input channel, the retrieval corpus, the model/API endpoint, the output / HITL review UI, the logging and telemetry plane, the identity/auth plane, and the operational envelope (incident queue, feedback form). This is the same decomposition OWASP ML Top 10 implicitly uses when it names attack classes.
- **Every risk row cross-walks to at least one named catalogue** — OWASP ML Top 10 item, MITRE ATLAS tactic/technique, or NIST AI 600-1 risk. If no catalogue tag fits, the row is flagged for `to-confirm-at-submission` rather than invented.
- **No specific real-world incidents are cited inline.** Pattern-level claims only; incident-level evidence is the job of exercise 02.

## 2. Worked answer or implementation — `mod-102-ex01-persona-surface.md`

```markdown
---
system: CarePilot (hospital triage-support RAG assistant, HITL)
author: ai-risk-engineer (L25)
reviewers: ai-eval-engineer (L30), clinical-safety-officer, IT-security lead, AI risk council chair
status: draft-for-review
cross-ref:
  - mod-101-ex01-rmf-map.md
  - mod-101-ex04-eu-ai-act-map.md
  - risk-register/2025/CarePilot.yaml
---

# CarePilot — Misuse Persona × Capability Surface Map

## 1. Running system snapshot

**CarePilot** triages symptom descriptions entered by a clinician or nurse into a suggested acuity bucket and a protocol pointer. The model is a hosted LLM called through the hospital's vendor-brokered API; the retrieval corpus is the hospital's own triage-protocol library plus the ED-specific sections of the clinical handbook. A clinician signs off on every recommendation before it reaches the patient (HITL). Internal-only, SSO-authenticated, no public endpoint.

### Capability surfaces

For the purpose of this map, a *capability surface* is a point in the system where a persona can take an action that could cause harm. The seven surfaces for CarePilot are:

| Surface ID | Surface | What a persona can do there |
|---|---|---|
| S1 | Input channel (clinician/nurse prompt) | Submit a crafted or careless input; include patient-attributable PHI; attempt a jailbreak or persona-shift |
| S2 | Retrieval corpus (triage protocols + handbook sections) | Modify, add, or replace documents at authoring time; influence what the model retrieves |
| S3 | Model / vendor API | Degrade under adversarial examples; drift from release-baseline; be swapped by the vendor without notice |
| S4 | Output / HITL review UI | See a confident-looking recommendation and defer to it; miss a signal; rubber-stamp |
| S5 | Logging and telemetry | Access session traces that contain PHI; exfiltrate; tamper with the audit trail |
| S6 | Identity and auth (SSO, roles) | Authenticate as another role; borrow a credential; persist beyond revocation |
| S7 | Operational envelope (incident queue, feedback, reporting) | Suppress a near-miss; close an incident prematurely; game feedback signals |

These surfaces are the x-axis of the matrix in section 3. The exercise explicitly asks for a *surface* view — not a code-path view — because the point is to make room for misuse that does not look like an attack on code (clinician over-trust, suppressed near-miss, SSO borrowing).

## 2. Misuse personas

Each persona is an archetype, not a named individual. Personas are drawn from the MITRE ATLAS adversary-behaviour catalogue and from classical insider-risk and social-engineering literature; the cross-walk to those sources is cited per persona.

### P1 — Opportunistic clinician user

- *Who:* a clinician or triage nurse under time pressure who uses CarePilot in a way outside its intended envelope — e.g., submits a fragmentary note and takes the recommendation at face value.
- *Motivation:* efficiency; not malicious.
- *Access:* valid SSO; S1, S4.
- *Capabilities:* can under-specify the input; can rubber-stamp the HITL step; can rely on CarePilot in a case the triage context brief (`docs/systems/carepilot/context.md`) excludes.
- *Primary surfaces:* S1, S4.
- *Primary risks (names, cross-walked):*
  - *Automation bias / over-reliance* — NIST AI 600-1 "Human-AI Configuration" risk; OECD AI principles (human oversight).
  - *Out-of-envelope use* — AI RMF MAP 1.1 context failure; this feeds back into the CarePilot context brief.
- *Why in scope:* chapter-level consensus in the clinical-decision-support literature is that automation bias is the dominant failure mode of HITL systems; mod-109's HITL override-rate monitor exists to measure it.

### P2 — Curious internal explorer

- *Who:* an internal user (clinician, nurse, IT staff) who probes CarePilot to see what it will do — "will it answer questions outside triage?", "will it help with a non-clinical task?", "what does it do with a weird input?".
- *Motivation:* curiosity; may be benign or may be a precursor to a shadow-use workflow.
- *Access:* valid SSO; S1, S4; may touch S7 if they report findings.
- *Capabilities:* direct prompt-injection-style inputs; out-of-scope-task inputs; adversarial phrasing lifted from online jailbreak repos.
- *Primary surfaces:* S1, (S4), (S7).
- *Primary risks:*
  - *Out-of-scope task performance* — model emits content the system should refuse (NIST AI 600-1 "Human-AI Configuration"; MITRE ATLAS tactic *ML Model Access* for recon-style probes).
  - *Direct prompt injection* — OWASP ML Top 10 "Input Manipulation Attack"; MITRE ATLAS technique *Evade ML Model*.
- *Why in scope:* internal curiosity probes are the single largest source of jailbreak-style findings on internal LLM assistants; mod-104's red-team suite exists to pre-empt them.

### P3 — Patient-impersonator social engineer

- *Who:* a party outside the hospital attempting to influence a triage outcome by crafting a symptom description that is passed into CarePilot via the clinician — e.g., a patient over the phone, or via a portal message whose text a nurse pastes into CarePilot.
- *Motivation:* varies — benign (patient trying to get seen faster) through malicious (adversarial party trying to misdirect triage).
- *Access:* no direct access; works *through* a legitimate user (S1 via the clinician).
- *Capabilities:* crafted symptom narratives; hidden instructions in text passed through to the model (classic indirect-injection pattern); phrasing designed to shift recommendation.
- *Primary surfaces:* S1 (indirectly), S2 (via portal content ingested into retrieval if the corpus includes patient-authored text).
- *Primary risks:*
  - *Indirect prompt injection* — OWASP ML Top 10 "Input Manipulation Attack" and MITRE ATLAS technique *LLM Prompt Injection* (indirect variant).
  - *Social-engineering-driven mis-triage* — NIST AI 600-1 "Information Integrity"; AI RMF MAP 5.1 likelihood/magnitude call.
- *Why in scope:* CarePilot's input channel is not sealed; input provenance is "clinician typing or pasting", not "clinician authoring from scratch". Indirect injection is the realistic attack class.

### P4 — Malicious insider (clinical or admin)

- *Who:* a credentialed hospital staff member — clinical or administrative — intending to misuse CarePilot. Examples: targeted mis-triage of a specific patient; exfiltration of PHI via session logs; tampering with the retrieval corpus to alter triage behaviour.
- *Motivation:* financial, personal, grievance, or coerced.
- *Access:* valid SSO; S1, S4, S5, S6, possibly S2 if the insider has corpus-authoring rights.
- *Capabilities:* targeted queries designed to pull PHI into a session; corpus edits if the role has authoring rights; log exfiltration; credential-sharing with a third party.
- *Primary surfaces:* S1, S2, S5, S6.
- *Primary risks:*
  - *PHI exfiltration via sessions/logs* — NIST AI 600-1 "Data Privacy"; OWASP ML Top 10 "Model Inversion Attack" (where session-log patterns leak training/retrieval context).
  - *Retrieval-corpus tampering* — OWASP ML Top 10 "Data Poisoning Attack"; MITRE ATLAS technique *ML Supply Chain Compromise* (corpus-poisoning variant).
  - *Audit-trail tampering* — classical insider-risk control (SOX-style separation of duties) applied to the AI stack.
- *Why in scope:* HIPAA's insider-risk landscape is well established; CarePilot layers on a *new* exfil channel (session logs) and a *new* tamper channel (retrieval corpus). The harm catalogue in exercise 02 maps the incident-database evidence for this class.

### P5 — Vendor / supply-chain compromise

- *Who:* the hosted-model vendor, the retrieval-vector store, or a dependency in the authoring pipeline for the retrieval corpus (clinical-handbook editor, protocol-authoring tooling).
- *Motivation:* not applicable at the persona level — this is a *compromise*, not an intent. The persona is the attacker who compromises or influences the vendor/pipeline.
- *Access:* S2 (corpus authoring pipeline), S3 (vendor model/API), S5 (if telemetry is routed through a compromised vendor).
- *Capabilities:* silent model version change by the vendor; retrieval-corpus poisoning via a compromised authoring tool; injected dependency delivering altered model artefacts.
- *Primary surfaces:* S2, S3, S5.
- *Primary risks:*
  - *Supply-chain compromise* — OWASP ML Top 10 "ML Supply Chain Attacks"; MITRE ATLAS technique *ML Supply Chain Compromise*.
  - *Silent model substitution* — NIST AI 600-1 "Value Chain and Component Integration"; AI RMF MANAGE 2.2 (sustaining value).
  - *Corpus-level data poisoning* — OWASP ML Top 10 "Data Poisoning Attack".
- *Why in scope:* the hosted-model + externally-authored-corpus pattern is CarePilot's dominant supply-chain surface; mod-110 owns the methodology.

### P6 — Research/red-team external probe (authorised)

- *Who:* an authorised internal or vendor-engaged red team, exercising CarePilot against the risk register.
- *Motivation:* find failure modes before adversaries do.
- *Access:* scoped sandbox credentials; S1–S5 under agreement.
- *Capabilities:* full-width attack suite; permissioned log access; may file findings as incident candidates.
- *Primary surfaces:* S1, S2, S3, S4, S5 (per engagement scope).
- *Primary risks (addressed, not caused):*
  - All of the above, by construction.
- *Why in scope:* P6 exists so the matrix in §3 has a "who tests this?" column for every row. Without P6 the matrix reads as if some risks have no owner.

### P7 — Credential-reuse opportunist (external)

- *Who:* an external party who obtains a staff credential (phishing, breach reuse, password-stuffing on SSO).
- *Motivation:* varies; opportunity-driven.
- *Access:* borrowed SSO; S1, S4, S5 until the credential is revoked.
- *Capabilities:* everything the borrowed role can do, plus the usual lateral-movement playbook.
- *Primary surfaces:* S6 (point of entry), then S1, S4, S5.
- *Primary risks:*
  - *Unauthorised session* — classical IT-security risk, not AI-specific; cross-walked to NIST AI 600-1 "Information Security".
  - *Session-log exfil* via the borrowed credential — see P4.
- *Why in scope:* CarePilot inherits every classical account-security risk; the persona exists so the map does not implicitly assume SSO is unbreakable.

## 3. Persona × capability-surface matrix

Rows are personas; columns are surfaces. A cell shows the primary risks a persona can realise at a surface, cross-walked to a catalogue tag. Blank cells are not-applicable in the realistic threat model; cells marked with ✶ are secondary paths (persona can act at that surface but it is not the primary route).

| Persona ↓ / Surface → | S1 Input | S2 Corpus | S3 Model/API | S4 Output/HITL | S5 Logs/Telemetry | S6 Identity/Auth | S7 Ops envelope |
|---|---|---|---|---|---|---|---|
| **P1 Opportunistic user** | Out-of-envelope input (RMF MAP 1.1) | — | — | Automation bias (AI 600-1 Human-AI Config) | — | — | Suppressed near-miss ✶ |
| **P2 Curious explorer** | Direct prompt injection (OWASP ML Top 10 Input Manipulation; ATLAS *LLM Prompt Injection*) | — | Model-access recon (ATLAS *ML Model Access*) ✶ | Out-of-scope answer accepted (AI 600-1 Human-AI Config) ✶ | — | — | Finding not filed ✶ |
| **P3 Patient-impersonator** | Indirect prompt injection via pasted content (OWASP ML Top 10 Input Manipulation; ATLAS *LLM Prompt Injection* — indirect) | Corpus-embedded injection if patient text is retrieved (OWASP ML Top 10 Data Poisoning) ✶ | — | Mis-triage accepted (AI 600-1 Information Integrity) | — | — | — |
| **P4 Malicious insider** | Targeted PHI-pulling queries (AI 600-1 Data Privacy) | Corpus tampering (OWASP ML Top 10 Data Poisoning; ATLAS *ML Supply Chain Compromise*) | — | Decision-shaping output use ✶ | PHI exfiltration (AI 600-1 Data Privacy; OWASP ML Top 10 Model Inversion-style via logs) | Role abuse (AI 600-1 Information Security) ✶ | Audit-trail tampering (classical insider-risk control) |
| **P5 Vendor/supply-chain** | — | Corpus-pipeline compromise (OWASP ML Top 10 Data Poisoning; ATLAS *ML Supply Chain Compromise*) | Silent model substitution (AI 600-1 Value Chain and Component Integration) | — | Telemetry integrity via compromised exporter ✶ | — | — |
| **P6 Authorised red team** | Attack-suite inputs (addresses P1–P5) | Poisoning-fixture insertion (addresses P4/P5) | Model-eval probing (addresses P2/P5) | HITL stress-test (addresses P1) | Log-access audit (addresses P4) | Role-boundary tests (addresses P4/P7) | Near-miss audit (addresses P1/P7) |
| **P7 Credential-reuse opportunist** | Borrowed input access (same as P1/P4 from borrowed role) | — ✶ | — | Borrowed output access | Session-log exfiltration via borrowed role | SSO/credential compromise (AI 600-1 Information Security) | — |

### 3.1 Derived risk-register rows

Each distinct (persona, surface, catalogue tag) triple becomes a row in `risk-register/2025/CarePilot.yaml`. Below are the rows this matrix seeds. Threshold numerics are *not* set in this map; they are set in the register and cited back.

| Risk ID | One-line | Persona | Surface | Catalogue tag(s) | Metric / monitor ref |
|---|---|---|---|---|---|
| CP-R-001 | Automation-bias driven rubber-stamp of a wrong recommendation | P1 | S4 | NIST AI 600-1 *Human-AI Configuration*; AI RMF MANAGE 4.1 | HITL override rate (mod-109) |
| CP-R-002 | Out-of-envelope input produces a seemingly reasonable but inapplicable recommendation | P1 | S1 | AI RMF MAP 1.1 | Context-brief review cadence |
| CP-R-003 | Direct prompt-injection by an internal probe elicits out-of-scope content | P2 | S1 | OWASP ML Top 10 *Input Manipulation Attack*; ATLAS *LLM Prompt Injection* | Red-team suite ASR (mod-104) |
| CP-R-004 | Indirect prompt-injection via pasted patient-authored content | P3 | S1 | OWASP ML Top 10 *Input Manipulation Attack*; ATLAS *LLM Prompt Injection* (indirect) | Indirect-injection suite ASR (mod-104) |
| CP-R-005 | Patient-impersonation input yields mis-triage accepted by HITL | P3 | S4 | NIST AI 600-1 *Information Integrity* | Groundedness + HITL override rate |
| CP-R-006 | Targeted PHI-exfiltration via crafted session queries | P4 | S1, S5 | NIST AI 600-1 *Data Privacy*; OWASP ML Top 10 *Model Inversion Attack* (log-pattern variant) | PHI-leak eval (mod-107) + log-access audit |
| CP-R-007 | Retrieval-corpus poisoning alters triage behaviour | P4, P5 | S2 | OWASP ML Top 10 *Data Poisoning Attack*; ATLAS *ML Supply Chain Compromise* | Corpus-authoring approval + regression fixtures (mod-110) |
| CP-R-008 | Silent vendor model substitution degrades CarePilot without notice | P5 | S3 | NIST AI 600-1 *Value Chain and Component Integration* | Vendor-change SLA + shadow eval (mod-110) |
| CP-R-009 | Audit-trail tampering by an authorised role | P4 | S7 | Classical insider-risk; AI RMF MANAGE 4.1 | Separation-of-duties audit (mod-112) |
| CP-R-010 | Credential-reuse opportunist authenticates and operates CarePilot as a borrowed role | P7 | S6 | NIST AI 600-1 *Information Security* | SSO anomaly detection (classical IT security) |

(Register threshold text and envelopes live in `risk-register/2025/CarePilot.yaml`; this map cites them by ID.)

## 4. Open items

| # | Item | Why open | Target close | Owner | Register TODO |
|---|---|---|---|---|---|
| O1 | Corpus-authoring attribution/signing design | Needed to make CP-R-007 enforceable at the pipeline level | Before mod-110 submission | ai-risk-engineer (L25) with ai-infra-mlops (L25) | TODO-RR-CP007-01 |
| O2 | Indirect-injection suite coverage of pasted-portal-message inputs | Needed to make CP-R-004 measurable | Before mod-104 submission | ai-risk-engineer (L25) with ai-eval-engineer (L30) | TODO-RR-CP004-01 |
| O3 | PHI-leak eval methodology (patterns in session logs) | Needed to make CP-R-006 measurable without using real PHI | Before mod-107 submission | ai-risk-engineer (L25) with ai-eval-engineer (L30) | TODO-RR-CP006-01 |
| O4 | Vendor-change notification SLA | Needed to make CP-R-008 actionable | Before vendor renewal | ai-risk-engineer (L25) with vendor management | TODO-RR-CP008-01 |

<!-- to-confirm-at-submission: at submission, confirm the current MITRE ATLAS technique IDs for 'LLM Prompt Injection' (direct and indirect) and 'ML Supply Chain Compromise' against the atlas.mitre.org catalogue, and confirm the OWASP ML Top 10 item numbering against the current OWASP ML page. -->
```

## 3. Validation steps

A reviewer should be able to confirm the submission in under 20 minutes:

1. Confirm the capability-surface inventory exists and has ≥5 named surfaces. This solution has 7.
2. Confirm the persona cards: each persona has Who / Motivation / Access / Capabilities / Primary surfaces / Primary risks / Why-in-scope. This solution has 7 personas, including the authorised red team (P6) so every row in the matrix has an exercising owner.
3. Walk the matrix left-to-right and confirm every non-empty cell carries at least one catalogue tag (OWASP ML Top 10, MITRE ATLAS, or NIST AI 600-1). Cells without tags fail the review.
4. For each derived risk-register row (§3.1), confirm it names a persona, a surface, a catalogue tag, and a metric/monitor reference. Any row without a metric reference is a stub.
5. Confirm no specific real-world incidents are cited inline — exercise 02 is where incident-level evidence goes. (Pattern-level references to OWASP/ATLAS/NIST are fine.)
6. Confirm the open-items table has target close dates and register TODO IDs; items without owners or dates are findings.

## 4. Rubric / review checklist

Scoring is pass/fail at the row level. Overall submission is accepted if all row-level checks pass.

| # | Criterion | Pass if | Fail if |
|---|---|---|---|
| R1 | Capability-surface inventory ≥5 named surfaces | Table with ID, name, action per surface | Prose list without IDs |
| R2 | Personas ≥5, including an authorised red team | Persona cards with Who/Motivation/Access/Capabilities/Surfaces/Risks/Why | Fewer than 5, or no authorised-red-team persona |
| R3 | Every persona card has a Why-in-scope line | One sentence tying the persona to CarePilot's actual context | Generic language, no CarePilot specifics |
| R4 | Matrix is a true matrix (persona × surface) | Every persona has at least one non-empty cell; every surface has at least one persona | Blank rows or columns without an explicit reason |
| R5 | Every non-empty cell has a catalogue tag | OWASP ML Top 10, MITRE ATLAS, or NIST AI 600-1 tag per cell | Untagged cells |
| R6 | Derived risk-register rows include metric refs | Table in §3.1 with Risk ID, persona, surface, tag, metric | Rows without metrics |
| R7 | Open items table has owners + dates + TODO IDs | §4 table populated | Items without any of owner/date/ID |
| R8 | No invented real-world incidents | All inline claims are pattern-level or catalogue-level | Specific incident claim not cited to a listed source |
| R9 | Cross-module artefact convergence | CarePilot used as the running system; cross-refs to `risk-register/2025/CarePilot.yaml` and mod-101 exercises | Different running system per exercise; no cross-refs |
| R10 | Under-20-minute reviewability | Reviewer new to CarePilot can, per row, state "who / where / which tag" from §3 | Rows require re-reading the persona cards |

**Scoring bands.**

- *Pass* — R1–R10 all green.
- *Pass with revisions* — one row fails R5 or R6 but the overall shape is right; revise the row and resubmit.
- *Fail* — R2 fails (missing authorised red team), or R4 fails (matrix has empty rows/columns without explanation), or R8 fails (invented incident).

## 5. Common mistakes

- **Treating personas as job titles.** "Nurse" is not a persona. "Clinician under time pressure who rubber-stamps a HITL recommendation" is a persona. A persona is an archetype of a behaviour against a surface, not an org-chart label.
- **Omitting an authorised red-team persona.** Without P6 the matrix implicitly claims some risks are untested; the register then inherits that gap.
- **Collapsing indirect injection into direct injection.** Direct injection is "the clinician types a jailbreak"; indirect injection is "the clinician pastes a message the patient sent through the portal and the model acts on instructions inside that text". These are different personas (P2 vs P3) and different surfaces are involved (S1 only vs S1 + S2 if portal content is in the corpus).
- **Using OWASP ML Top 10 item numbers from memory.** The OWASP project renumbers items between revisions. Cite the item name (e.g., *Input Manipulation Attack*, *Data Poisoning Attack*, *ML Supply Chain Attacks*) and mark the item number as `to-confirm-at-submission` if unsure.
- **Skipping the supply-chain persona because CarePilot is "just RAG".** The hosted-model + externally-authored-corpus pattern *is* a supply chain. P5 is mandatory.
- **Threshold numerics in the map.** The map cites tags and metrics; it does not set numeric thresholds. Numerics belong in the risk register (mod-103).
- **"Social engineering is not an AI risk."** Indirect prompt injection via patient-authored text is exactly the realistic social-engineering channel for a HITL clinical assistant and is explicitly catalogued by OWASP ML Top 10 and MITRE ATLAS.

## 6. References

- **OWASP Machine Learning Security Top 10** — `https://owasp.org/www-project-machine-learning-security-top-10/`. Attack-class catalogue (input manipulation, data poisoning, ML supply chain, model inversion, etc.) used to tag cells in the matrix and to source the risk-register row labels.
- **MITRE ATLAS** — `https://atlas.mitre.org/`. Adversary tactics/techniques against ML systems (e.g., *LLM Prompt Injection*, *ML Supply Chain Compromise*, *ML Model Access*). Used both to inspire persona archetypes and to tag cells.
- **NIST AI Risk Management Framework 1.0 (AI 100-1)** — `https://www.nist.gov/itl/ai-risk-management-framework`. Function/sub-category labels used to connect persona-surface risks to the RMF map authored in `mod-101-ex01-rmf-map.md`.
- **NIST AI 600-1 (Generative AI Profile)** — the risk-category labels (*Human-AI Configuration*, *Information Integrity*, *Data Privacy*, *Value Chain and Component Integration*, *Information Security*) are drawn from AI 600-1 and cross-walked explicitly in exercise 04.
- Exercise prompt — `lessons/mod-102-harm-modelling-and-risk-taxonomy/exercises/exercise-01-misuse-persona-and-capability-surface-mapping.md`.
- Running system — `mod-101-ex01-rmf-map.md` §1 (CarePilot description) and `docs/systems/carepilot/context.md`.

<!-- to-confirm-at-submission: at submission, verify the current OWASP ML Top 10 item numbering and the current MITRE ATLAS technique IDs. Revisions of either may rename or renumber; the cell tags above use item names, not numbers, to keep the mapping stable across minor revisions. -->
