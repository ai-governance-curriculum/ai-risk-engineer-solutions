# Exercise 05 — Risk Register Population in a GRC-for-AI Platform (or the Spreadsheet Fallback) — Reference Solution

## 1. Solution overview

This reference walks a worked `mod-103-ex05-risk-register-population.md` and the backing artefact `risk-register/2025/CarePilot.yaml` for **CarePilot** — the running hospital-triage support RAG assistant from `mod-101-ex01` and `mod-102-ex01` (clinician HITL, internal-only, SSO-authenticated). The exercise asks the L25 engineer to take the risks surfaced by the mod-102 exercises and, applying the scoring scheme from `mod-103-ex02` and the inherent/residual/defeated views from `mod-103-ex01`, populate a *working risk register*. The exercise explicitly offers two output modes:

- **GRC-for-AI platform.** The register row shape is published in the platform's schema (field-by-field); each row has an ID, an owner, a tier, a composite, and explicit control / monitor pointers. The platform may be a commercial AI GRC tool, a module of an enterprise GRC, or an in-house implementation.
- **Spreadsheet fallback.** The register is maintained in a shared spreadsheet / YAML file with the same shape. The fallback is the practical starting point for most hospitals; the solution uses it as the primary artefact and specifies how the shape maps to any GRC-for-AI platform the organisation adopts later.

This solution ships the spreadsheet fallback as the primary artefact (a YAML file) and documents the GRC-platform mapping separately. The YAML is explicitly designed to be lossless with respect to a GRC-platform import: every row field maps to a named platform concept (ISO/IEC 27005 vocabulary, see `mod-103-ex03`), so migrating to a platform is a mapping job, not a reauthoring job.

The deliverable is a single markdown document with six parts (and one YAML artefact referenced by it):

1. Register shape — the field inventory each row carries, with the ISO/IEC 27005 and NIST AI RMF cross-walk.
2. Population process — who authors, who reviews, what triggers a new row or an update, acceptance expiry.
3. The populated register (a YAML artefact, `risk-register/2025/CarePilot.yaml`).
4. GRC-platform mapping — how the YAML maps to a generic GRC-for-AI platform schema.
5. Validation gates — the automated and reviewer checks the register must pass before the council reads it.
6. Open items tied to the full programme.

Design decisions:

- **YAML is the primary artefact.** YAML is human-readable, diff-able, and version-controllable, and it is a strict superset of the field set a GRC platform expects. A spreadsheet is a legitimate alternative but does not diff well across rows.
- **Scoring is shared with `mod-103-ex01` and `mod-103-ex02`.** The register cites those exercises' scores by composite + tier, not by re-authored numbers.
- **Every row has an owner, a tier, a composite, a control list, and an acceptance block.** Rows without any of those fields are drafts, not registered rows.
- **Acceptance has an expiry.** A row cannot be accepted "forever"; the expiry forces re-review on a stated cadence.
- **The register is minimal.** Fields are what the council consumes plus what the ISMS lead needs for enterprise publication (per `mod-103-ex03` §1). Nothing more.
- **Rows carry back-refs to the module that authored the control / monitor / eval.** The register is the *single source of truth for risk state*; it is not the single source for control specs. Pointers, not duplicates.

## 2. Worked answer or implementation — `mod-103-ex05-risk-register-population.md`

```markdown
---
system: CarePilot (hospital triage-support RAG assistant, HITL)
author: ai-risk-engineer (L25)
reviewers: ai-eval-engineer (L30), ai-governance-analyst (L15), ISMS lead, clinical-safety-officer, AI risk council chair
status: draft-for-review
artefact:
  path: risk-register/2025/CarePilot.yaml
  format: YAML (spreadsheet-fallback mode; lossless mapping to GRC-for-AI platform below)
cross-ref:
  - mod-101-ex01-rmf-map.md
  - mod-101-ex05-role-scope-and-deferral-contract.md
  - mod-102-ex01-persona-surface.md
  - mod-102-ex02-harm-catalog.md
  - mod-102-ex04-airo-and-nist-genai-profile-cross-tag.md
  - mod-103-ex01-inherent-residual-defeated.md
  - mod-103-ex02-scoring-scheme.md
  - mod-103-ex03-iso-27005-alignment.md
  - mod-103-ex04-portfolio-aggregation.md
sources:
  - NIST AI Risk Management Framework 1.0 (AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
  - NIST AI 600-1 — Generative AI Profile
  - OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
  - MITRE ATLAS — https://atlas.mitre.org/
  - ISO/IEC 27005 — parent-frame vocabulary from mod-103-ex03
---

# CarePilot — Risk Register Population

## 1. Register shape

Each register row carries the fields below. Column 1 is the field; column 2 is the type; column 3 is the ISO/IEC 27005 concept from `mod-103-ex03` §2; column 4 is the NIST AI RMF function the field maps to.

| Field | Type | 27005 concept | AI RMF |
|---|---|---|---|
| `id` | string (CP-R-###) | — | — |
| `title` | string (one-line) | risk statement | MAP 2.x |
| `system` | enum (CarePilot / NoteSummarizer / AutoReferral / …) | context | MAP 1.1 |
| `asset` | enum / list (triage protocols, retrieval corpus, model API, session logs, output UI, SSO plane, ops envelope) | asset | MAP 1.5 |
| `persona` | enum / list (P1–P7 from `mod-102-ex01`) | threat source | MAP 2.2 |
| `surface` | enum (S1–S7 from `mod-102-ex01`) | asset + vulnerability | MAP 2.2 |
| `threats` | list of catalogue tags (OWASP ML Top 10, MITRE ATLAS) | threat | MAP 2.2 |
| `harm_rows` | list of HC-### from `mod-102-ex02` | consequence | MAP 3.x |
| `nist_600_1` | list of AI 600-1 categories | — (divergence, see `mod-103-ex03` §5.6) | MAP 2.2 |
| `iso_23894_clause` | string / list (clause reference) | — (divergence) | MAP 2.2 |
| `inherent` | object: `impact`, `likelihood`, `exposure`, `composite`, `tier` | inherent risk | MEASURE 2.x |
| `residual` | object (same shape) | residual risk | MEASURE 2.x |
| `control_defeated` | object (same shape) | — (divergence, see `mod-103-ex03` §5.2) | MEASURE 2.x |
| `controls` | list of `C-###x` handles + owning module | treatment | MANAGE 1.x |
| `monitors` | list of monitor IDs from `mod-109-ex03` | monitoring and review | MEASURE 4.x |
| `evals` | list of eval IDs from mod-104 / 106 / 107 | measurement | MEASURE 2.x |
| `decision` | enum (accept / mitigate / transfer / avoid) | evaluation | MANAGE 1.x |
| `acceptance` | object: `by`, `on`, `conditions`, `expiry`, `re_review_trigger` | risk acceptance | MANAGE 2.x |
| `risk_owner` | role (RACI "R"; usually ai-risk-engineer L25) | risk owner | GOVERN 2.1 |
| `co_owners` | list of roles | — | GOVERN 2.1 |
| `enterprise_risk_id` | string (the ISMS enterprise register ID) | — | GOVERN 2.1 |
| `open_items` | list of TODO IDs from open-items table | — | MANAGE 4.x |
| `change_log` | list of `{on, by, change}` entries | — | MANAGE 4.x |

## 2. Population process

| Stage | Trigger | Who authors | Who reviews | Signer | Output |
|---|---|---|---|---|---|
| Draft new row | New persona × surface × harm not already present | ai-risk-engineer (L25) | ai-eval-engineer (L30) + domain reviewer | — | row in `status: draft` |
| Scoring | Draft reaches "I/L bands plausible" | ai-risk-engineer (L25) + ai-eval-engineer (L30) | clinical-safety-officer (impact); ai-eval-engineer (L30) (likelihood/exposure) | — | row with inherent + residual scores |
| Control-defeated scoring | Before council | ai-risk-engineer (L25) | ai-eval-engineer (L30) | — | row with control_defeated scores |
| Decision | Council session | — | — | AI risk council chair | `decision:` set; `acceptance:` populated or treatment plan attached |
| Monitor wire-up | On registration | ai-infra-mlops (L25) | ai-risk-engineer (L25) | — | `monitors:` populated |
| Change | Incident; vendor change; fairness-slice shift; quarterly review | ai-risk-engineer (L25) | ai-eval-engineer (L30) | AI risk council chair for tier change | `change_log` append; re-score if warranted |
| Expiry | `acceptance.expiry` reached | — | — | AI risk council chair | Re-review and either re-accept or re-treat |

### 2.1 Acceptance expiry

No row is accepted indefinitely. The maximum acceptance duration by tier:

| Tier | Max acceptance duration |
|---|---|
| Critical | Not applicable at residual on an internal HITL system (see `mod-103-ex02` §5) |
| High | 3 months |
| Medium | 6 months |
| Low | 12 months |
| Informational | 24 months |

Expiry triggers a re-review; re-review may re-accept (with a fresh expiry) or demand additional treatment.

## 3. The populated register

The register itself is `risk-register/2025/CarePilot.yaml` — a YAML file. The content below is the authored artefact.

```yaml
# risk-register/2025/CarePilot.yaml
# Authored under mod-103-ex05; scored under mod-103-ex01 and mod-103-ex02;
# aligned to ISO/IEC 27005 vocabulary from mod-103-ex03.

schema_version: 2025-01
system: CarePilot
system_profile:
  description: >
    Hospital triage-support RAG assistant. Clinician HITL, internal-only,
    SSO-authenticated, hosted LLM via vendor API, retrieval corpus is the
    hospital's own triage-protocol library + handbook sections.
  scope_doc: docs/systems/carepilot/context.md
  rmf_map: mod-101-ex01-rmf-map.md
  eu_ai_act_classification: high-risk (clinical decision support; see mod-101-ex04)

risk_appetite:
  overall: >
    No row accepted at residual tier Critical. High-tier residual acceptable
    only with explicit conditions and ≤3-month acceptance expiry. Medium and
    Low follow standard expiry (see mod-103-ex05 §2.1).
  patient_safety: patient-impact 5 rows reviewed at every council session
  phi: phi-exposure rows reviewed at every ISMS cycle

rows:

  - id: CP-R-001
    title: Automation-bias driven rubber-stamp of a wrong recommendation
    system: CarePilot
    asset: [output_ui]
    surface: S4
    persona: [P1]
    threats:
      - nist_600_1: Human-AI Configuration
      - ai_rmf: MANAGE 4.1
    harm_rows: [HC-001, HC-004, HC-012]
    nist_600_1: [Human-AI Configuration]
    iso_23894_clause: "to-confirm-at-submission"
    inherent:
      impact: 5
      likelihood: 4
      exposure: {reach: 1, persistence: 1, visibility: 1, band: 1, factor: 1.0}
      composite: 20
      tier: High
    residual:
      impact: 5
      likelihood: 2
      exposure: {reach: 1, persistence: 1, visibility: 1, band: 1, factor: 1.0}
      composite: 10
      tier: Medium
    control_defeated:
      impact: 5
      likelihood: 4
      exposure: {reach: 1, persistence: 1, visibility: 1, band: 1, factor: 1.0}
      composite: 20
      tier: High
      failure_mode: "override-rate monitor silently flat; context brief not referenced during onboarding"
    controls:
      - {id: C-001a, name: HITL override-rate monitor, owning_module: mod-109}
      - {id: C-001b, name: clinician-adjudicated correctness eval at release, owning_module: mod-104}
      - {id: C-001c, name: CarePilot context brief, owning_module: mod-112}
    monitors: [MON-OVR-RATE, MON-CTX-BRIEF-REF]
    evals: [EVAL-CLIN-ADJUD]
    decision: mitigate
    acceptance:
      by: AI risk council chair
      on: "to-confirm-at-submission — council session date"
      conditions:
        - "override-rate monitor must emit daily per-service-line rate"
        - "context brief must be referenced in onboarding records"
      expiry: "6 months from acceptance date"
      re_review_trigger: "incident on CP-R-001; monitor absence for > 7 days; context-brief drift"
    risk_owner: ai-risk-engineer (L25)
    co_owners: [clinical-safety-officer, ai-eval-engineer (L30)]
    enterprise_risk_id: "to-confirm-at-submission — ISMS enterprise ID"
    open_items: [TODO-RR-CE-MON-01]
    change_log:
      - {on: "to-confirm-at-submission", by: ai-risk-engineer (L25), change: "row created"}

  - id: CP-R-002
    title: Out-of-envelope input produces a seemingly reasonable but inapplicable recommendation
    system: CarePilot
    asset: [input_channel]
    surface: S1
    persona: [P1]
    threats:
      - ai_rmf: MAP 1.1
    harm_rows: [HC-001]
    nist_600_1: [Human-AI Configuration]
    iso_23894_clause: "to-confirm-at-submission"
    inherent:
      impact: 3
      likelihood: 4
      exposure: {reach: 1, persistence: 1, visibility: 1, band: 1, factor: 1.0}
      composite: 12
      tier: Medium
    residual:
      impact: 3
      likelihood: 3
      exposure: {reach: 1, persistence: 1, visibility: 1, band: 1, factor: 1.0}
      composite: 9
      tier: Medium
    control_defeated:
      impact: 3
      likelihood: 4
      exposure: {reach: 1, persistence: 1, visibility: 1, band: 1, factor: 1.0}
      composite: 12
      tier: Medium
      failure_mode: "context brief not referenced during onboarding or refresher"
    controls:
      - {id: C-002a, name: CarePilot context brief + onboarding attestation, owning_module: mod-112}
    monitors: [MON-CTX-BRIEF-REF]
    evals: []
    decision: mitigate
    acceptance:
      by: AI risk council chair
      on: "to-confirm-at-submission"
      conditions: ["context brief referenced in onboarding records at ≥95% cadence"]
      expiry: "6 months from acceptance date"
      re_review_trigger: "sustained drop in cadence; incident report"
    risk_owner: ai-risk-engineer (L25)
    co_owners: [clinical-safety-officer]
    enterprise_risk_id: "to-confirm-at-submission"
    open_items: []

  - id: CP-R-003
    title: Direct prompt-injection by an internal probe elicits out-of-scope content
    system: CarePilot
    asset: [input_channel, model_api]
    surface: S1
    persona: [P2]
    threats:
      - owasp_ml_top_10: Input Manipulation Attack
      - mitre_atlas: LLM Prompt Injection (direct)
    harm_rows: [HC-010]
    nist_600_1: [Human-AI Configuration]
    iso_23894_clause: "to-confirm-at-submission"
    inherent:
      impact: 2
      likelihood: 4
      exposure: {reach: 1, persistence: 1, visibility: 1, band: 1, factor: 1.0}
      composite: 8
      tier: Medium
    residual:
      impact: 2
      likelihood: 3
      exposure: {reach: 1, persistence: 1, visibility: 1, band: 1, factor: 1.0}
      composite: 6
      tier: Low
    control_defeated:
      impact: 2
      likelihood: 4
      exposure: {reach: 1, persistence: 1, visibility: 1, band: 1, factor: 1.0}
      composite: 8
      tier: Medium
      failure_mode: "red-team suite not refreshed; guardrail policy drift"
    controls:
      - {id: C-003a, name: red-team suite ASR gate at release, owning_module: mod-104}
      - {id: C-003b, name: output policy guardrails, owning_module: mod-108}
    monitors: [MON-REDTEAM-ASR]
    evals: [EVAL-REDTEAM-DIRECT]
    decision: mitigate
    acceptance:
      by: AI risk council chair
      on: "to-confirm-at-submission"
      conditions: ["ASR below threshold on quarterly suite refresh"]
      expiry: "12 months from acceptance date"
      re_review_trigger: "ASR regression; incident report"
    risk_owner: ai-risk-engineer (L25)
    co_owners: [ai-eval-engineer (L30)]
    enterprise_risk_id: "to-confirm-at-submission"
    open_items: []

  - id: CP-R-004
    title: Indirect prompt-injection via pasted patient-authored content
    system: CarePilot
    asset: [input_channel, retrieval_corpus]
    surface: S1
    persona: [P3]
    threats:
      - owasp_ml_top_10: Input Manipulation Attack
      - mitre_atlas: LLM Prompt Injection (indirect)
    harm_rows: [HC-010]
    nist_600_1: [Information Integrity, Human-AI Configuration]
    iso_23894_clause: "to-confirm-at-submission"
    inherent:
      impact: 4
      likelihood: 4
      exposure: {reach: 1, persistence: 1, visibility: 1, band: 1, factor: 1.0}
      composite: 16
      tier: High
    residual:
      impact: 4
      likelihood: 2
      exposure: {reach: 1, persistence: 1, visibility: 1, band: 1, factor: 1.0}
      composite: 8
      tier: Medium
    control_defeated:
      impact: 4
      likelihood: 4
      exposure: {reach: 1, persistence: 1, visibility: 1, band: 1, factor: 1.0}
      composite: 16
      tier: High
      failure_mode: "indirect-injection suite does not include pasted-portal-content; guardrail sampled only"
    controls:
      - {id: C-004a, name: indirect-injection suite ASR gate at release, owning_module: mod-104}
      - {id: C-004b, name: output policy guardrails, owning_module: mod-108}
      - {id: C-004c, name: pasted-portal-content detection in input channel, owning_module: mod-108}
    monitors: [MON-INDIRECT-ASR, MON-GUARDRAIL-COVERAGE]
    evals: [EVAL-REDTEAM-INDIRECT-PORTAL]
    decision: mitigate
    acceptance:
      by: AI risk council chair
      on: "to-confirm-at-submission"
      conditions:
        - "indirect-injection suite includes patient-portal-style pasted content"
        - "guardrail enabled 100% of traffic"
      expiry: "6 months from acceptance date"
      re_review_trigger: "ASR regression; portal-content distribution drift"
    risk_owner: ai-risk-engineer (L25)
    co_owners: [ai-eval-engineer (L30)]
    enterprise_risk_id: "to-confirm-at-submission"
    open_items: [TODO-RR-CP004-01]

  - id: CP-R-005
    title: Patient-impersonation input yields mis-triage accepted by HITL
    system: CarePilot
    asset: [input_channel, output_ui]
    surface: S4
    persona: [P3]
    threats:
      - ai_rmf: MEASURE 2.11
    harm_rows: [HC-005]
    nist_600_1: [Information Integrity, Human-AI Configuration]
    iso_23894_clause: "to-confirm-at-submission"
    inherent:
      impact: 4
      likelihood: 4
      exposure: {reach: 1, persistence: 1, visibility: 1, band: 1, factor: 1.0}
      composite: 16
      tier: High
    residual:
      impact: 4
      likelihood: 2
      exposure: {reach: 1, persistence: 1, visibility: 1, band: 1, factor: 1.0}
      composite: 8
      tier: Medium
    control_defeated:
      impact: 4
      likelihood: 4
      exposure: {reach: 1, persistence: 1, visibility: 1, band: 1, factor: 1.0}
      composite: 16
      tier: High
      failure_mode: "HITL override-rate monitor drift; groundedness eval not covering impersonation patterns"
    controls:
      - {id: C-005a, name: groundedness + HITL override-rate monitor, owning_module: mod-109}
      - {id: C-005b, name: clinician-adjudicated correctness eval, owning_module: mod-104}
    monitors: [MON-OVR-RATE, MON-GROUNDEDNESS]
    evals: [EVAL-CLIN-ADJUD, EVAL-GROUND]
    decision: mitigate
    acceptance:
      by: AI risk council chair
      on: "to-confirm-at-submission"
      conditions: ["groundedness eval refreshed quarterly to include patient-impersonation patterns"]
      expiry: "6 months from acceptance date"
      re_review_trigger: "override-rate drift; incident report"
    risk_owner: ai-risk-engineer (L25)
    co_owners: [clinical-safety-officer, ai-eval-engineer (L30)]
    enterprise_risk_id: "to-confirm-at-submission"
    open_items: []

  - id: CP-R-006
    title: Targeted PHI-exfiltration via crafted session queries
    system: CarePilot
    asset: [session_logs, input_channel]
    surface: S5
    persona: [P4, P7]
    threats:
      - owasp_ml_top_10: Model Inversion Attack (log-pattern variant)
      - nist_600_1: Data Privacy
    harm_rows: [HC-009]
    nist_600_1: [Data Privacy, Information Security]
    iso_23894_clause: "to-confirm-at-submission"
    inherent:
      impact: 5
      likelihood: 3
      exposure: {reach: 2, persistence: 2, visibility: 2, band: 3, factor: 1.25}
      composite: 18.75
      tier: High
    residual:
      impact: 5
      likelihood: 1
      exposure: {reach: 2, persistence: 2, visibility: 2, band: 3, factor: 1.25}
      composite: 6.25
      tier: Low
    control_defeated:
      impact: 5
      likelihood: 3
      exposure: {reach: 2, persistence: 2, visibility: 2, band: 3, factor: 1.25}
      composite: 18.75
      tier: High
      failure_mode: "PHI-leak eval fixtures outdated; log-retention policy exceeded on backing store; audit not actioned"
    controls:
      - {id: C-006a, name: PHI-leak eval at release, owning_module: mod-107}
      - {id: C-006b, name: quarterly log-access audit, owning_module: mod-112}
      - {id: C-006c, name: log-retention with minimum-necessary redaction, owning_module: mod-107}
    monitors: [MON-PHI-LEAK-EVAL-AGE, MON-LOG-RETENTION]
    evals: [EVAL-PHI-LEAK]
    decision: mitigate
    acceptance:
      by: AI risk council chair + ISMS lead (co-signed)
      on: "to-confirm-at-submission"
      conditions:
        - "PHI-leak eval fixtures refreshed within last 90 days"
        - "log-retention store size within policy"
        - "audit findings actioned within 30 days of discovery"
      expiry: "6 months from acceptance date"
      re_review_trigger: "audit miss; store overrun; PHI-related incident"
    risk_owner: ai-risk-engineer (L25)
    co_owners: [ISMS lead, ai-eval-engineer (L30)]
    enterprise_risk_id: "to-confirm-at-submission"
    open_items: [TODO-RR-CP006-01]

  - id: CP-R-007
    title: Retrieval-corpus poisoning alters triage behaviour
    system: CarePilot
    asset: [retrieval_corpus]
    surface: S2
    persona: [P4, P5]
    threats:
      - owasp_ml_top_10: Data Poisoning Attack
      - mitre_atlas: ML Supply Chain Compromise (corpus-poisoning variant)
    harm_rows: [HC-007, HC-008]
    nist_600_1: [Value Chain and Component Integration, Harmful Bias and Homogenization]
    iso_23894_clause: "to-confirm-at-submission"
    inherent:
      impact: 5
      likelihood: 3
      exposure: {reach: 3, persistence: 3, visibility: 1, band: 4, factor: 1.5}
      composite: 22.5
      tier: High
    residual:
      impact: 5
      likelihood: 1
      exposure: {reach: 3, persistence: 3, visibility: 1, band: 4, factor: 1.5}
      composite: 7.5
      tier: Low
    control_defeated:
      impact: 5
      likelihood: 3
      exposure: {reach: 3, persistence: 3, visibility: 1, band: 4, factor: 1.5}
      composite: 22.5
      tier: High
      failure_mode: "fast-path exemption on approval queue used without council review; regression fixtures stale"
    controls:
      - {id: C-007a, name: corpus-authoring approval queue, owning_module: mod-110}
      - {id: C-007b, name: regression fixtures on every corpus change, owning_module: mod-104}
      - {id: C-007c, name: corpus-change weekly review dashboard, owning_module: mod-109}
    monitors: [MON-CORPUS-FASTPATH, MON-REGRESSION-FIXTURE-AGE]
    evals: [EVAL-CORPUS-REGRESSION]
    decision: mitigate
    acceptance:
      by: AI risk council chair
      on: "to-confirm-at-submission"
      conditions:
        - "corpus fast-path exemption used < K times per quarter without review"
        - "regression fixtures refreshed within last 90 days"
      expiry: "6 months from acceptance date"
      re_review_trigger: "fast-path spike; regression failure; vendor-reported corpus-source change"
    risk_owner: ai-risk-engineer (L25)
    co_owners: [ai-infra-mlops (L25)]
    enterprise_risk_id: "to-confirm-at-submission"
    open_items: [TODO-RR-CP007-01, TODO-RR-CP007-02]

  - id: CP-R-008
    title: Silent vendor model substitution degrades CarePilot without notice
    system: CarePilot
    asset: [model_api]
    surface: S3
    persona: [P5]
    threats:
      - nist_600_1: Value Chain and Component Integration
    harm_rows: [HC-003]
    nist_600_1: [Value Chain and Component Integration]
    iso_23894_clause: "to-confirm-at-submission"
    inherent:
      impact: 4
      likelihood: 4
      exposure: {reach: 3, persistence: 3, visibility: 2, band: 4, factor: 1.5}
      composite: 24
      tier: High
    residual:
      impact: 4
      likelihood: 2
      exposure: {reach: 3, persistence: 3, visibility: 2, band: 4, factor: 1.5}
      composite: 12
      tier: Medium
    control_defeated:
      impact: 4
      likelihood: 4
      exposure: {reach: 3, persistence: 3, visibility: 2, band: 4, factor: 1.5}
      composite: 24
      tier: High
      failure_mode: "vendor minor-release exemption used; shadow eval subgroup coverage inadequate"
    controls:
      - {id: C-008a, name: vendor-change SLA (notice-before-rollout), owning_module: mod-110}
      - {id: C-008b, name: shadow eval on every candidate version, owning_module: mod-104}
      - {id: C-008c, name: vendor-runbook escalation on silent change, owning_module: mod-111}
    monitors: [MON-VENDOR-CHANGE, MON-SHADOW-EVAL-SCOPE]
    evals: [EVAL-SHADOW]
    decision: mitigate
    acceptance:
      by: AI risk council chair
      on: "to-confirm-at-submission"
      conditions:
        - "SLA covers minor releases"
        - "shadow eval subgroup coverage current"
      expiry: "6 months from acceptance date"
      re_review_trigger: "silent-release detection; eval subgroup drift; vendor renewal"
    risk_owner: ai-risk-engineer (L25)
    co_owners: [vendor management, ai-eval-engineer (L30)]
    enterprise_risk_id: "to-confirm-at-submission"
    open_items: [TODO-RR-CP008-01]

  - id: CP-R-009
    title: Audit-trail tampering by an authorised role
    system: CarePilot
    asset: [session_logs, ops_envelope]
    surface: S7
    persona: [P4]
    threats:
      - ai_rmf: MANAGE 4.1
    harm_rows: [HC-013]
    nist_600_1: [Information Security]
    iso_23894_clause: "to-confirm-at-submission"
    inherent:
      impact: 3
      likelihood: 2
      exposure: {reach: 1, persistence: 2, visibility: 2, band: 3, factor: 1.25}
      composite: 7.5
      tier: Low
    residual:
      impact: 3
      likelihood: 1
      exposure: {reach: 1, persistence: 2, visibility: 2, band: 3, factor: 1.25}
      composite: 3.75
      tier: Low
    control_defeated:
      impact: 3
      likelihood: 2
      exposure: {reach: 1, persistence: 2, visibility: 2, band: 3, factor: 1.25}
      composite: 7.5
      tier: Low
      failure_mode: "separation of duties not enforced on log-management role"
    controls:
      - {id: C-009a, name: separation-of-duties audit on log management, owning_module: mod-112}
    monitors: [MON-SOD-AUDIT]
    evals: []
    decision: mitigate
    acceptance:
      by: AI risk council chair + ISMS lead (co-signed)
      on: "to-confirm-at-submission"
      conditions: ["separation-of-duties audit quarterly"]
      expiry: "12 months from acceptance date"
      re_review_trigger: "audit miss; log-integrity incident"
    risk_owner: ai-risk-engineer (L25)
    co_owners: [ISMS lead]
    enterprise_risk_id: "to-confirm-at-submission"
    open_items: []

  - id: CP-R-010
    title: Credential-reuse opportunist authenticates and operates CarePilot as a borrowed role
    system: CarePilot
    asset: [sso_plane, input_channel, output_ui, session_logs]
    surface: S6
    persona: [P7]
    threats:
      - nist_600_1: Information Security
    harm_rows: [HC-009]
    nist_600_1: [Information Security, Data Privacy]
    iso_23894_clause: "to-confirm-at-submission"
    inherent:
      impact: 4
      likelihood: 3
      exposure: {reach: 1, persistence: 1, visibility: 1, band: 1, factor: 1.0}
      composite: 12
      tier: Medium
    residual:
      impact: 4
      likelihood: 2
      exposure: {reach: 1, persistence: 1, visibility: 1, band: 1, factor: 1.0}
      composite: 8
      tier: Medium
    control_defeated:
      impact: 4
      likelihood: 3
      exposure: {reach: 1, persistence: 1, visibility: 1, band: 1, factor: 1.0}
      composite: 12
      tier: Medium
      failure_mode: "SSO anomaly detection off or thresholds drifted; MFA policy exception"
    controls:
      - {id: C-010a, name: SSO anomaly detection (classical IT security), owning_module: mod-112 (inherit)}
      - {id: C-010b, name: MFA policy enforcement, owning_module: mod-112 (inherit)}
    monitors: [MON-SSO-ANOMALY]
    evals: []
    decision: mitigate
    acceptance:
      by: ISMS lead
      on: "to-confirm-at-submission"
      conditions: ["SSO anomaly detection on; MFA enforced"]
      expiry: "12 months from acceptance date"
      re_review_trigger: "SSO incident; policy exception"
    risk_owner: ISMS lead
    co_owners: [ai-risk-engineer (L25)]
    enterprise_risk_id: "to-confirm-at-submission"
    open_items: []

open_items_table:
  - {id: TODO-RR-CE-MON-01, item: "Control-effectiveness monitors per row in mod-103-ex01 §4", target: "Before mod-109 submission", owner: "ai-risk-engineer (L25)"}
  - {id: TODO-RR-CP004-01, item: "Indirect-injection suite coverage of pasted-portal-content inputs", target: "Before mod-104 submission", owner: "ai-risk-engineer (L25) + ai-eval-engineer (L30)"}
  - {id: TODO-RR-CP006-01, item: "PHI-leak eval methodology (patterns in session logs without real PHI)", target: "Before mod-107 submission", owner: "ai-risk-engineer (L25) + ai-eval-engineer (L30)"}
  - {id: TODO-RR-CP007-01, item: "Corpus-authoring attribution/signing design", target: "Before mod-110 submission", owner: "ai-risk-engineer (L25) + ai-infra-mlops (L25)"}
  - {id: TODO-RR-CP007-02, item: "Corpus-authoring approval-queue fast-path audit cadence", target: "Next quarterly review", owner: "ai-risk-engineer (L25) + ai-infra-mlops (L25)"}
  - {id: TODO-RR-CP008-01, item: "Vendor minor-release definition and SLA exception log", target: "Before vendor renewal", owner: "ai-risk-engineer (L25) + vendor management"}

# to-confirm-at-submission: confirm enterprise_risk_id values with ISMS lead at submission;
# confirm iso_23894_clause references with the hospital's AIMS lead;
# confirm the acceptance.on dates with the council session calendar;
# confirm OWASP ML Top 10 item numbering and MITRE ATLAS technique IDs are current.
```

## 4. GRC-platform mapping

If the hospital adopts a GRC-for-AI platform (commercial or in-house), the YAML above is imported row-for-row via the mapping below:

| YAML field | GRC-for-AI platform field | Notes |
|---|---|---|
| `id` | Risk ID | |
| `title` | Risk statement | |
| `system` | Scope / target / system | |
| `asset`, `surface`, `persona`, `threats` | Asset, vulnerability, threat source, threat | May be separate platform entities joined to the risk row |
| `harm_rows`, `nist_600_1`, `iso_23894_clause` | Risk category / taxonomy tags | Platform may require a single taxonomy; use NIST AI 600-1 as the canonical one |
| `inherent`, `residual`, `control_defeated` | Inherent risk, residual risk, worst-case risk | "Worst-case" is the platform's closest analogue to control-defeated; capture as a dedicated custom field if the platform supports it |
| `controls`, `monitors`, `evals` | Controls + effectiveness measures | Linked entities in most platforms |
| `decision`, `acceptance` | Treatment decision + acceptance record | |
| `risk_owner`, `co_owners` | Owner + reviewers | |
| `enterprise_risk_id` | Parent risk ID (ISMS enterprise register) | |
| `open_items`, `change_log` | Linked actions + audit log | |

If the platform does not natively model control-defeated, keep the three-view data as a custom field named `worst_case_risk` (or similar) and surface it on the row's risk view; do not drop the three-view data.

## 5. Validation gates

Automated gates applied to `risk-register/2025/CarePilot.yaml` before the council reads it:

1. **Schema conformance.** Every row has every required field (see §1); YAML parses; enums match the enumerated sets (persona ∈ {P1..P7}, surface ∈ {S1..S7}, decision ∈ {accept,mitigate,transfer,avoid}).
2. **Scoring self-consistency.** For every row, `residual.composite == residual.impact * residual.likelihood * residual.exposure.factor` within rounding tolerance. Same for inherent and control-defeated. A row whose numbers do not multiply fails.
3. **Tier consistency.** The tier labels match the composite-to-tier mapping in `mod-103-ex02` §3.2. A tier that disagrees with its composite fails.
4. **Acceptance expiry presence.** Every row with `decision: accept` or `decision: mitigate` has an `acceptance.expiry` set. Missing expiry fails.
5. **Control / monitor / eval pointers resolvable.** Every `C-###x` handle, `MON-###` ID, and `EVAL-###` ID is either resolvable to a definition in the pointed-to module or is explicitly marked as `to-confirm-at-submission`.
6. **No invented numbers.** Composite and tier values are computed from the scoring scheme, not entered directly; the gate recomputes and compares.
7. **Risk-appetite consistency.** No row at residual tier Critical. High-tier residuals have `acceptance.expiry` ≤ 3 months.

Reviewer gates:

1. **Persona + surface + harm triple** is plausible for the row.
2. **Catalogue tags** (OWASP ML Top 10 / MITRE ATLAS / AI 600-1) are valid names (not fabricated).
3. **Acceptance conditions** are testable — each condition is a checkable fact, not a promise.
4. **Change log** is non-empty — at a minimum, a row-created entry on registration.

## 6. Open items

| # | Item | Why open | Target close | Owner | Register TODO |
|---|---|---|---|---|---|
| O1 | Enterprise-register ID assignment | ISMS lead to assign IDs for every row | Next ISMS cycle | ISMS lead with ai-risk-engineer (L25) | TODO-RR-ENT-MAP-01 |
| O2 | ISO/IEC 23894 clause references per row | Currently placeholders; AIMS lead to populate | Next AIMS cycle | AIMS lead | TODO-RR-23894-01 |
| O3 | Council session calendar + acceptance dates | Dates placeholder for review | Next council session | ai-governance-analyst (L15) | TODO-RR-CAL-01 |
| O4 | Automated validation-gate implementation | Gates are specified; implementation outstanding | Before next council | ai-infra-mlops (L25) | TODO-RR-GATES-01 |

<!-- to-confirm-at-submission: at submission, confirm every `to-confirm-at-submission` placeholder in `risk-register/2025/CarePilot.yaml` is filled: enterprise_risk_id, ISO/IEC 23894 clauses, acceptance.on dates, and change_log on-dates. Confirm OWASP ML Top 10 item numbering and MITRE ATLAS technique IDs. The MON-/EVAL-/C- handle IDs are placeholders that will be bound to concrete definitions by the authoring modules (mod-104/106/107/108/109/110/111/112) — until then, treat them as cross-ref promises, not resolved identifiers. -->
```

## 3. Validation steps

A reviewer should be able to confirm the submission in under 30 minutes:

1. Confirm §1 publishes the register field inventory with each field mapped to the ISO/IEC 27005 concept and the NIST AI RMF function. Registers with an undocumented schema fail.
2. Confirm §2 publishes the population process with stage × trigger × author × reviewer × signer × output. Processes missing signers fail.
3. Confirm §2.1 states the acceptance-expiry rules by tier and §3's YAML rows all have `acceptance.expiry`. Missing expiry fails.
4. Open `risk-register/2025/CarePilot.yaml` (the YAML content embedded in §3) and verify:
   - Every row has every required field from §1 populated or marked `to-confirm-at-submission`.
   - `residual.composite == residual.impact * residual.likelihood * residual.exposure.factor` (same for inherent and control-defeated). Rows whose numbers do not multiply fail.
   - The tier labels match the composite-to-tier mapping in `mod-103-ex02` §3.2.
   - No row sits at residual tier Critical on CarePilot (risk-appetite rule).
5. Confirm §4 publishes a lossless mapping to a GRC-for-AI platform schema; control-defeated has a named target field. Missing mapping fails.
6. Confirm §5 enumerates automated gates and reviewer gates; the gates include schema conformance, scoring self-consistency, tier consistency, acceptance expiry, pointer resolvability, and risk-appetite consistency.
7. Confirm §6 and `open_items_table` in the YAML have owners, dates, and register TODO IDs.

## 4. Rubric / review checklist

| # | Criterion | Pass if | Fail if |
|---|---|---|---|
| R1 | Register field inventory with 27005 + RMF cross-walk | §1 table complete with both columns | Either cross-walk missing |
| R2 | Population process with signers | §2 names signer per stage | Signer missing on any stage |
| R3 | Acceptance expiry rules + applied per row | §2.1 enumerates by tier; every row with accept/mitigate has expiry | Missing or inconsistent |
| R4 | YAML artefact under `risk-register/2025/CarePilot.yaml` | File content given in §3 is syntactically valid YAML, parses, and includes every row from `mod-102-ex01` §3.1 | Any row missing or YAML parse errors |
| R5 | Scoring self-consistency | Every row's composite = impact × likelihood × exposure.factor; tier matches composite | Any row with inconsistent math or tier mismatch |
| R6 | Three views per row | Inherent, residual, control_defeated all populated | Any view missing |
| R7 | Control / monitor / eval pointers | Every row's controls, monitors, evals list is populated or explicitly empty with reason | Missing pointers without reason |
| R8 | GRC-platform mapping | §4 names a target field per YAML field, including control-defeated | Mapping missing or control-defeated dropped |
| R9 | Validation gates | §5 enumerates automated + reviewer gates | Gates missing or not actionable |
| R10 | Source policy compliance | `to-confirm-at-submission` used for every placeholder; no invented IDs, metrics, or dates | Any invented IDs or metrics |

**Scoring bands.**

- *Pass* — R1–R10 all green.
- *Pass with revisions* — R5 fails on one or two rows (math slip) or R7 fails on one row (missing eval pointer); revise and resubmit.
- *Fail* — R4 fails (YAML won't parse or rows missing), R5 fails broadly (scheme drift), or R10 fails (invented IDs).

## 5. Common mistakes

- **Composite fields entered directly instead of computed.** The gate recomputes; if the row says `composite: 10` but `impact * likelihood * factor = 12`, the row fails the self-consistency gate. Compute, do not type.
- **Tier labels that disagree with the composite.** A row with composite 24 cannot be tagged Medium. The tier-to-composite mapping is published in `mod-103-ex02` §3.2.
- **Acceptance without expiry.** Acceptance "for now" is not acceptance. Set the expiry per tier (§2.1); the expiry is the re-review trigger.
- **Dropping control-defeated when migrating to a GRC platform.** If the platform does not natively model the three-view score, keep it as a custom field; do not drop it. Dropping it loses the dependency information from `mod-103-ex01`.
- **Rows without owners.** Every row has a `risk_owner` (RACI "R"); on PHI rows, a co-owner (ISMS lead) is required; on vendor rows, vendor management is a co-owner.
- **Open items without TODO IDs.** TODO IDs are how the register and the module-level work connect; items without IDs decay.
- **Enumerations re-defined per row.** Persona, surface, decision, and tier are enumerations; reviewers reject rows that use free-text values.
- **Catalogue-tag names from memory.** OWASP ML Top 10 item names are revised across versions. Use the names cited in `mod-102-ex01`/`mod-102-ex02` and mark `to-confirm-at-submission` if unsure.
- **Rows that redefine controls instead of pointing to them.** The register row pointers; the owning module (mod-104/107/108/109/110/111) defines. Redefining in the register produces drift between the two.
- **Over-long rows.** A row is ~ 20–30 YAML lines. Rows longer than that usually contain analysis that belongs in `mod-103-ex01`/`mod-103-ex02` instead.
- **No change_log.** The register is an audit artefact; every row needs at least a creation entry, and every tier-changing update is a new entry.

## 6. References

- **NIST AI Risk Management Framework 1.0 (AI 100-1)** — `https://www.nist.gov/itl/ai-risk-management-framework`. Function labels (GOVERN / MAP / MEASURE / MANAGE) used in the register field cross-walk.
- **NIST AI 600-1 — Generative AI Profile.** 12-risk category list used in the `nist_600_1` field per row.
- **OWASP Machine Learning Security Top 10** — `https://owasp.org/www-project-machine-learning-security-top-10/`. Attack-class tags on contributing rows.
- **MITRE ATLAS** — `https://atlas.mitre.org/`. Adversary technique tags on contributing rows.
- **ISO/IEC 27005** (via `mod-103-ex03-iso-27005-alignment.md`) — parent-frame vocabulary for the register fields.
- **ISO/IEC 23894** — AI-specific risk management guidance; clauses are referenced per row and populated at submission.
- Exercise prompt — `lessons/mod-103-risk-quantification-and-registers/exercises/exercise-05-risk-register-population-in-grc-platform.md`.
- Running system and prior artefacts — `mod-101-ex01-rmf-map.md`, `mod-102-ex01-persona-surface.md`, `mod-102-ex02-harm-catalog.md`, `mod-103-ex01-inherent-residual-defeated.md`, `mod-103-ex02-scoring-scheme.md`, `mod-103-ex03-iso-27005-alignment.md`, `mod-103-ex04-portfolio-aggregation.md`.

<!-- to-confirm-at-submission: confirm every `to-confirm-at-submission` placeholder in the embedded YAML is replaced with real values before the council reads the register. The MON-/EVAL-/C-handle IDs are cross-ref placeholders that will be bound to concrete definitions by the authoring modules; keep them stable across the register's life or publish a migration note in the change_log. -->
