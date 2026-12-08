# Exercise 03 — ISO/IEC 27005 Parent-Frame Alignment — Reference Solution

## 1. Solution overview

This reference walks a worked `mod-103-ex03-iso-27005-alignment.md` for **CarePilot** — the running hospital-triage support RAG assistant from `mod-101-ex01` and `mod-102-ex01` (clinician HITL, internal-only, SSO-authenticated). The exercise asks the L25 engineer to align CarePilot's AI-specific risk work to the *parent* information-security-risk frame the hospital already operates: **ISO/IEC 27005 — Guidance on managing information security risks** (the risk-management guidance associated with the ISO/IEC 27001 ISMS).

Why this matters: the hospital's ISMS and its AI risk programme exist in the same organisation. If the AI programme invents its own vocabulary and process, two things fail: (1) the audit and sign-off pipelines double, and (2) the AI-specific risks become invisible to the ISMS's enterprise risk reporting. ISO/IEC 27005 is the *parent frame* because it is already the enterprise parent; ISO/IEC 42001 (AI management system) and ISO/IEC 23894 (AI risk management guidance) are the AI-specific overlays that `mod-101-ex03` maps into the artefact plane. This exercise is the vocabulary-and-process bridge between those overlays and the enterprise parent.

The deliverable is a single markdown document with six parts:

1. Why ISO/IEC 27005 is the parent frame for CarePilot's risk work.
2. Vocabulary cross-walk — ISO/IEC 27005 terms ↔ terms used in `mod-102`/`mod-103`.
3. Process-stage alignment — ISO/IEC 27005 process stages ↔ CarePilot's register / scoring / review cadence.
4. Role-and-sign-off alignment — ISO/IEC 27005's risk-owner concept ↔ CarePilot's RACI.
5. Divergences — places where AI-specific practice (ISO/IEC 23894, NIST AI RMF, ISO/IEC 42001) diverges from ISO/IEC 27005 and the engineer-reviewable rationale for each divergence.
6. Open items tied to the register.

Design decisions:

- **ISO/IEC 27005 is cited at the stage-and-concept level, not clause-by-clause.** The ISO standard text is copyrighted; this solution cross-walks against the publicly-known *shape* of the standard (context establishment, risk identification, risk analysis, risk evaluation, risk treatment, communication and consultation, monitoring and review) which is also the shape ISO/IEC 42001 inherits for AI.
- **ISO/IEC 27005 and ISO/IEC 42001/23894 are treated as compatible, not redundant.** 27005 is the enterprise parent; 42001 is the AIMS (AI management system); 23894 is the AI-specific risk-management guidance. The AI programme operates *inside* the ISMS; this exercise shows how.
- **NIST AI RMF is the engineering-flavoured companion.** The hospital does not pick NIST *instead of* ISO; it uses NIST's MAP / MEASURE / MANAGE sub-category language as the engineering vocabulary and ISO's stage language as the audit-facing vocabulary. Both are cited; neither is renamed.
- **Divergences are named explicitly.** Where ISO/IEC 23894 or AI 600-1 defines a concept that 27005 does not (e.g., model-specific risk sources, retrieval-corpus-as-asset), the divergence is named in §5 and the engineer provides a rationale. No divergence is hidden.

## 2. Worked answer or implementation — `mod-103-ex03-iso-27005-alignment.md`

```markdown
---
system: CarePilot (hospital triage-support RAG assistant, HITL)
author: ai-risk-engineer (L25)
reviewers: ai-eval-engineer (L30), ai-governance-analyst (L15), ISMS lead, clinical-safety-officer, AI risk council chair
status: draft-for-review
cross-ref:
  - mod-101-ex01-rmf-map.md
  - mod-101-ex03-iso-42001-and-23894-clause-to-artifact-map.md
  - mod-101-ex04-eu-ai-act-articles-to-engineering-deliverables.md
  - mod-101-ex05-role-scope-and-deferral-contract.md
  - mod-102-ex01-persona-surface.md
  - mod-102-ex02-harm-catalog.md
  - mod-103-ex01-inherent-residual-defeated.md
  - mod-103-ex02-scoring-scheme.md
  - mod-103-ex05-risk-register-population.md
  - risk-register/2025/CarePilot.yaml
sources:
  - ISO/IEC 27005 — Information security, cybersecurity and privacy protection — Guidance on managing information security risks (concept and stage names; standard text itself is not quoted)
  - ISO/IEC 42001 — Information technology — Artificial intelligence — Management system
  - ISO/IEC 23894 — Information technology — Artificial intelligence — Guidance on risk management
  - NIST AI Risk Management Framework 1.0 (AI 100-1) — https://www.nist.gov/itl/ai-risk-management-framework
  - NIST AI 600-1 — Generative AI Profile
  - OWASP Machine Learning Security Top 10 — https://owasp.org/www-project-machine-learning-security-top-10/
  - MITRE ATLAS — https://atlas.mitre.org/
versions_cited:
  iso_27005_edition: "to-confirm-at-submission — record the ISO/IEC 27005 edition the ISMS references"
  iso_42001_edition: "to-confirm-at-submission — record the ISO/IEC 42001 publication date"
  iso_23894_edition: "to-confirm-at-submission — record the ISO/IEC 23894 publication date"
---

# CarePilot — ISO/IEC 27005 Parent-Frame Alignment

## 1. Why ISO/IEC 27005 is the parent frame

1. **The hospital already operates an ISMS under ISO/IEC 27001**, and the ISMS's risk-management process is anchored on ISO/IEC 27005. CarePilot handles PHI, so its risks are already in scope for the ISMS whether or not the AI programme writes a parallel register.
2. **A parallel register duplicates sign-off and audit paths** and causes risks to be reported twice, differently, to the same executive sponsors. Aligning the AI programme to the 27005 frame keeps CarePilot's AI-specific risks visible on *one* enterprise risk view.
3. **AI 600-1, ISO/IEC 23894, and NIST AI RMF agree on the shape of risk management** at the stage level (identify → analyse → evaluate → treat → monitor). Picking ISO/IEC 27005 as the parent is compatible with the AI frames, not in competition with them.
4. **The register row IDs in `mod-102-ex01` §3.1 are mapped to the ISMS's enterprise risk register IDs** so the AI risk council and the ISMS risk owner see the same row from both sides. The mapping is recorded in `risk-register/2025/CarePilot.yaml` as `enterprise_risk_id`.

## 2. Vocabulary cross-walk

Column 1: ISO/IEC 27005 concept (publicly-known stage/concept name).
Column 2: Term used in the CarePilot artefacts (mod-102 / mod-103).
Column 3: NIST AI RMF function the concept maps to.
Column 4: Where the concept is realised in CarePilot artefacts.

| ISO/IEC 27005 concept | CarePilot term | NIST AI RMF function | Realised in |
|---|---|---|---|
| Context establishment | "Running system snapshot + scope" | GOVERN 1.x + MAP 1.1 | `mod-101-ex01-rmf-map.md` §1; `mod-102-ex01-persona-surface.md` §1 |
| Risk identification | Persona × surface → harm → register row | MAP 2.x (identify), MAP 3.x (impacts) | `mod-102-ex01-persona-surface.md` §3; `mod-102-ex02-harm-catalog.md` §3 |
| Risk source | Persona (P1–P7) + supply-chain path | MAP 2.2 | `mod-102-ex01-persona-surface.md` §2 |
| Asset (information) | Register "asset" column: triage protocols, retrieval corpus, session logs, model API, output UI, SSO plane | MAP 1.5 | `risk-register/2025/CarePilot.yaml` `asset:` field |
| Threat | OWASP ML Top 10 / MITRE ATLAS tag | MAP 2.2 | per register row `threats:` field |
| Vulnerability | Capability-surface weakness (S1–S7 from `mod-102-ex01`) | MAP 2.2 | per register row `vulnerabilities:` field |
| Impact (consequence) | Impact band from `mod-103-ex02-scoring-scheme.md` §2.1 | MEASURE 2.x | `impact:` field in register |
| Likelihood | Likelihood band from `mod-103-ex02-scoring-scheme.md` §2.2 | MEASURE 2.x | `likelihood:` field in register |
| Risk level | Composite + tier from `mod-103-ex02-scoring-scheme.md` §3 | MEASURE 2.x | `composite:` and `tier:` fields in register |
| Risk criteria | Tier thresholds + "accept / mitigate / transfer / avoid" rules | GOVERN 1.3 + MANAGE 1.x | `risk_appetite:` block at top of register |
| Risk analysis | Scoring the three views (inherent / residual / defeated) | MEASURE 2.x | `mod-103-ex01-inherent-residual-defeated.md` §3 |
| Risk evaluation | Tier assignment + accept / mitigate / transfer / avoid decision | MANAGE 1.x | register `decision:` field |
| Risk treatment | Control attached to row (mod-104/107/108/109/110/111) | MANAGE 1.x | register `controls:` field |
| Risk acceptance | AI risk council sign-off + conditions | MANAGE 2.x | register `acceptance:` block |
| Communication and consultation | Pre-reads, model cards, decision logs (mod-112) | GOVERN 6.x | `mod-112-ex02-council-pre-read-and-decision-log-drill.md` |
| Monitoring and review | Control-effectiveness monitors (mod-109); near-miss review (mod-111) | MEASURE 4.x + MANAGE 4.x | `mod-109-ex03-safety-monitor-into-risk-register-wire.md` |
| Residual risk | Residual composite from `mod-103-ex01-inherent-residual-defeated.md` §3 | MEASURE 2.x | per register row `residual:` block |
| Risk owner | RACI "R" on the register row (usually ai-risk-engineer L25 for AI-specific rows; ISMS lead for shared rows) | GOVERN 2.1 | `risk_owner:` field in register |

### 2.1 Terms CarePilot uses that ISO/IEC 27005 does not

| CarePilot term | Reason it is used | Parent-frame mapping |
|---|---|---|
| Capability surface (S1–S7 from `mod-102-ex01`) | AI-specific decomposition of the system (input, retrieval corpus, model/API, output/HITL, logs, auth, ops envelope) | Maps to ISO/IEC 27005's *asset* and *vulnerability* concepts together; captured in asset+vulnerability fields |
| Persona (P1–P7 from `mod-102-ex01`) | AI-specific decomposition of the threat side (behaviour archetypes, not job titles) | Maps to ISO/IEC 27005's *threat source* / *threat actor* + intent/capability |
| Control-defeated score | AI-specific view that names what happens if the mitigating control is bypassed or silently failing | Maps to ISO/IEC 27005's *monitoring and review* obligation on control-effectiveness; the score is the quantification |
| Exposure factor | Multi-component reach / persistence / visibility axis | Partly redundant with ISO/IEC 27005's *consequence* (a 27005 consequence can encode reach); CarePilot splits it out explicitly, see §5 divergence |

## 3. Process-stage alignment

| ISO/IEC 27005 stage | CarePilot cadence | Who signs | Artefact produced | Where triggered |
|---|---|---|---|---|
| Context establishment | At system onboarding; refreshed on major change (new vendor, new corpus source, new clinical envelope) | AI risk council chair + ISMS lead + clinical-safety-officer | Context brief (`docs/systems/carepilot/context.md`) + `mod-101-ex01-rmf-map.md` | Once per system; refresh on change-mgmt event |
| Risk identification | Per-change: on every new persona, surface, or harm; per-cadence: quarterly review of persona/surface map | ai-risk-engineer (L25); reviewed by ai-eval-engineer (L30) | Updated `mod-102-ex01-persona-surface.md`, `mod-102-ex02-harm-catalog.md` | Change-mgmt event + quarterly review |
| Risk analysis | Per-row at registration; per-cadence: quarterly review of scoring; triggered re-score on incident or near-miss | ai-risk-engineer (L25) + ai-eval-engineer (L30) + clinical-safety-officer | `mod-103-ex01-inherent-residual-defeated.md` (three-view scores); register `composite:` and `tier:` | At row registration + quarterly + on-incident |
| Risk evaluation | Per-row at registration; per-cadence: quarterly | AI risk council | register `decision:` (accept / mitigate / transfer / avoid) | Council session |
| Risk treatment | Per-row control(s) attached; control-effectiveness monitor spec authored | ai-risk-engineer (L25) + control-owning module (mod-104/107/108/109/110/111) | `controls:` field in register; control-effectiveness-monitor spec in `mod-109` | On row registration and on control change |
| Risk acceptance | Per-row at registration; per-cadence: at acceptance expiry | AI risk council chair (final sign) + risk owner | `acceptance:` block (conditions, expiry, re-review trigger) in register | Council session |
| Communication and consultation | Per-release model card; per-session council pre-read; incident disclosure | ai-governance-analyst (L15) + ai-risk-engineer (L25) | `mod-112-ex03-model-card-risk-slice-authoring.md`, `mod-112-ex02-council-pre-read` | Per release + per council session + on incident |
| Monitoring and review | Per-day / per-release control-effectiveness monitors; quarterly review of residual scores; annual review of acceptance | ai-infra-mlops (L25) + ai-risk-engineer (L25) + AI risk council | `mod-109-ex03`; `mod-111-ex02-postmortem-and-root-cause-analysis-drill.md` | Continuous + quarterly + annual |

### 3.1 Change-mgmt event list that triggers a stage

This list is given to the ISMS lead so the ISMS change-management process can fire the AI-specific triggers:

- New or modified persona / capability surface → risk identification + risk analysis.
- Vendor model substitution (minor or major) → risk analysis + risk evaluation on CP-R-008; shadow-eval invocation.
- Retrieval-corpus source added or clinical-handbook revised → risk identification refresh on S2 and risk analysis on CP-R-007; regression fixtures refresh.
- Near-miss or incident on CarePilot → risk analysis refresh on the affected row; postmortem under `mod-111`.
- Quarterly council cadence → all open rows reviewed; acceptance expiry check.

## 4. Role-and-sign-off alignment

ISO/IEC 27005 names a *risk owner* as the role accountable for a risk's treatment and acceptance. Mapping to CarePilot's RACI (from `mod-101-ex05-role-scope-and-deferral-contract.md`):

| Role in CarePilot | ISO/IEC 27005 analogue | Sign-off scope |
|---|---|---|
| ai-risk-engineer (L25) | Risk owner for AI-specific rows | Scoring, treatment selection, acceptance proposal |
| ai-eval-engineer (L30) | Risk analyst (measure) | Measurement and scoring sign-off |
| clinical-safety-officer | Safety-domain-specific risk owner | Impact-band sign-off on patient-safety rows |
| ISMS lead | Risk owner for shared (non-AI-specific) rows and for enterprise cross-register publication | Enterprise register sign-off |
| AI risk council chair | Risk acceptance authority | Final acceptance of residual risk + conditions |
| ai-governance-analyst (L15) | Communication-and-consultation authority | Model card + council pre-read + incident disclosure |
| ai-infra-mlops (L25) | Treatment-control owner for infra-level controls | Operating responsibility for control-effectiveness monitors |

### 4.1 Where the 27005 model differs from the hospital's historical practice

- **Historically**, the hospital's clinical governance committee carried patient-safety sign-off. Under this alignment, the committee retains clinical-safety-officer sign-off on impact bands; the AI risk council is the acceptance authority on the composite risk. Both sign the same row; different columns.
- **Historically**, the ISMS lead carried PHI-risk sign-off alone. Under this alignment, PHI-risk rows (CP-R-006) have the ISMS lead as co-risk-owner with ai-risk-engineer (L25).

## 5. Divergences

Divergences are places where CarePilot's practice does not exactly map to a 27005 concept. Each is named and the rationale is given; no divergence is hidden.

### 5.1 Exposure as a first-class axis

ISO/IEC 27005 encodes *reach* inside *consequence*. CarePilot splits exposure (reach / persistence / visibility) into a separate axis (`mod-103-ex02-scoring-scheme.md` §2.3). Rationale: for an internal clinical system, two rows with the same consequence severity can still differ materially in exposure, and the register loses that distinction if we collapse. The composite rule in `mod-103-ex02` §3.1 keeps exposure bounded so it does not dominate the composite.

### 5.2 Control-defeated as a scored view

ISO/IEC 27005's monitoring-and-review stage *obligates* control-effectiveness monitoring but does not require a scored "control-defeated" view per row. CarePilot scores it (`mod-103-ex01` §3) because residual-only reporting under-represents the dependency on specific controls.

### 5.3 Capability surface and persona as named axes

ISO/IEC 27005 uses *asset*, *threat*, *vulnerability*. CarePilot reframes as *capability surface* (= asset + vulnerability for AI systems) and *persona* (= threat with intent/capability). Rationale: the AI-specific decomposition (input, retrieval corpus, model/API, output/HITL, logs, auth, ops envelope) is what engineers can act on; the asset-threat-vulnerability triad is what the ISMS reports on. Both are recorded in the register fields so the data is readable both ways.

### 5.4 Retrieval-corpus-as-asset

ISO/IEC 27005 does not natively have a concept of a *retrieval corpus*. CarePilot treats the triage-protocol library + handbook sections as a first-class asset with authoring-pipeline provenance (`mod-110`). Rationale: the retrieval corpus is the dominant AI-specific supply-chain surface; treating it as a code-only artefact loses the harm catalogue's HC-007/HC-008 rows.

### 5.5 Three-view scoring

ISO/IEC 27005 asks for inherent and residual. CarePilot adds control-defeated (see §5.2). Rationale: three views, not two.

### 5.6 NIST AI 600-1 as a supplementary risk catalogue

ISO/IEC 27005 does not enumerate AI-specific risks; CarePilot uses AI 600-1's 12-risk list for cross-tag (see `mod-102-ex04-airo-and-nist-genai-profile-cross-tag.md`). ISO/IEC 23894 is the ISO-side AI-specific guidance; `mod-101-ex03` maps 23894 clauses to artefacts, so the register's AI 600-1 tag and its 23894 clause cite are both recorded on each row.

## 6. Open items

| # | Item | Why open | Target close | Owner | Register TODO |
|---|---|---|---|---|---|
| O1 | Enterprise-register ID mapping for every CarePilot register row | ISMS must be able to find CarePilot rows in the enterprise view | Before quarterly council | ai-risk-engineer (L25) with ISMS lead | TODO-RR-ENT-MAP-01 |
| O2 | ISMS change-management trigger list sign-off | §3.1 list is proposed; ISMS lead to accept or revise | Next ISMS review | ISMS lead | TODO-RR-ENT-TRIG-01 |
| O3 | Retrieval-corpus-asset addition to ISMS asset register | §5.4 divergence; the hospital's asset register does not yet have a row for retrieval corpora | Next ISMS review | ISMS lead with ai-risk-engineer (L25) | TODO-RR-ENT-COR-01 |
| O4 | Risk-owner RACI for shared PHI rows | §4.1: CP-R-006 risk ownership is shared; sign-off process to be codified | Before mod-112 submission | ai-governance-analyst (L15) with ISMS lead | TODO-RR-RACI-01 |

<!-- to-confirm-at-submission: confirm the ISO/IEC 27005, 42001, and 23894 editions referenced in `sources:` match the editions the hospital's ISMS cites. Confirm that the CarePilot register row IDs used in this cross-walk match `risk-register/2025/CarePilot.yaml`. If any ISO/IEC 27005 stage name has been refined in a current edition, keep the stage *shape* and update the stage *label* in §3 as appropriate. ISO text itself is not quoted; this alignment uses the publicly-known stage and concept names only. -->
```

## 3. Validation steps

A reviewer should be able to confirm the submission in under 20 minutes:

1. Confirm §1 justifies why ISO/IEC 27005 is the parent frame for CarePilot — not generically, but because the hospital runs an ISMS under ISO/IEC 27001. Documents that pick ISO without this justification fail.
2. Confirm the vocabulary cross-walk in §2 has a row for every ISO/IEC 27005 concept that CarePilot uses (context establishment, risk identification, source/asset/threat/vulnerability, impact, likelihood, risk level, criteria, analysis, evaluation, treatment, acceptance, communication, monitoring, residual, risk owner). Rows missing any of those fail.
3. Confirm §2.1 lists terms CarePilot uses that ISO/IEC 27005 does not (capability surface, persona, control-defeated, exposure factor) and maps each to its parent-frame analogue.
4. Confirm the process-stage alignment in §3 names cadence, signers, and artefact for every 27005 stage. A stage without a cadence or without a signer fails.
5. Confirm §3.1 enumerates the change-management events that trigger a stage, specifically including new persona/surface, vendor model substitution, retrieval-corpus source change, near-miss/incident, quarterly cadence.
6. Confirm §4 maps the CarePilot RACI to 27005's risk-owner concept and identifies the acceptance authority (AI risk council chair). Rows without a sign-off scope fail.
7. Confirm §5 names *every* divergence explicitly (exposure as first-class axis; control-defeated as scored view; capability surface + persona as named axes; retrieval-corpus-as-asset; three-view scoring; AI 600-1 as supplementary catalogue) with a rationale per divergence. A hidden divergence fails.
8. Confirm §6 has owners, dates, and register TODO IDs on every open item.

## 4. Rubric / review checklist

| # | Criterion | Pass if | Fail if |
|---|---|---|---|
| R1 | Parent-frame justification | §1 states why 27005 is the parent (hospital ISMS) | Boilerplate or no justification |
| R2 | Vocabulary cross-walk covers all 27005 concepts | §2 includes every concept listed in Validation step 2 | Any concept missing |
| R3 | CarePilot-specific terms mapped to parent frame | §2.1 lists ≥ 4 CarePilot terms with their parent-frame analogue | List missing or incomplete |
| R4 | Process-stage table complete | §3 has cadence + signer + artefact for every 27005 stage | Any stage missing a column |
| R5 | Change-mgmt trigger list | §3.1 enumerates ≥ 4 trigger events, including vendor change and retrieval-corpus change | Missing or generic |
| R6 | Role mapping to risk-owner | §4 maps each CarePilot RACI role to a 27005 analogue + sign-off scope | Missing or incomplete |
| R7 | Divergences named and justified | §5 lists ≥ 4 divergences with rationale | Hidden or un-justified divergences |
| R8 | Open items with owners + dates + TODO IDs | §6 complete | Any item missing owner/date/ID |
| R9 | Source policy compliance | No invented ISO clauses, no quoted ISO text; `to-confirm-at-submission` used for ISO edition and clause-level details | Any invented ISO text or clause citation |
| R10 | Cross-module cross-refs | §2 realised-in column cites exercises from mod-101, mod-102, mod-103, mod-109, mod-110, mod-111, mod-112 | No cross-refs; isolated artefact |

**Scoring bands.**

- *Pass* — R1–R10 all green.
- *Pass with revisions* — one row fails R4 (cadence missing) or R7 (divergence rationale thin) but overall shape is right; revise and resubmit.
- *Fail* — R1 fails (no ISMS-parent justification), R7 fails (hidden divergence), or R9 fails (ISO text quoted or clause fabricated).

## 5. Common mistakes

- **Treating ISO/IEC 27005 as a different framework from AI RMF/23894.** The AI-specific frames are overlays on 27005's stage shape; they are not in competition. Pick 27005 as the parent frame and show the AI frames feeding in.
- **Quoting ISO text.** The ISO standards are copyrighted. Use the publicly-known stage and concept names (context establishment, risk identification, risk analysis, risk evaluation, risk treatment, communication and consultation, monitoring and review, residual risk, risk owner) and mark the edition/clause as `to-confirm-at-submission` without reproducing clause text.
- **Fabricating ISO clause numbers.** Do not cite "ISO/IEC 27005:20XX Clause 7.4.2" unless the exact clause is confirmed at submission. The vocabulary cross-walk does not need clause numbers to be valid; the shape is sufficient.
- **Collapsing CarePilot-specific terms into ISO terms.** The capability-surface decomposition and the persona taxonomy are what engineers act on. Mapping them to ISO's asset/threat/vulnerability vocabulary is required *for reporting*, not for engineering.
- **Omitting the retrieval-corpus-as-asset divergence.** ISO/IEC 27005's asset concept is general enough to accommodate the corpus, but the hospital's historical asset register does not have a row for it; this is an *implementation* divergence that needs to be flagged for the ISMS lead.
- **Not naming the acceptance authority.** Residual-risk acceptance must have an explicit owning signer. On CarePilot that is the AI risk council chair; in another organisation it might be different; it must be named.
- **Hiding divergences.** The point of §5 is that reasonable AI-risk practice differs from pure 27005 in specific ways. Hiding those differences produces an ISMS audit finding later.
- **Over-mapping — forcing every CarePilot term into a 27005 term.** Capability surface is *not* only an asset; it is also a vulnerability. Persona is *not* only a threat; it is a threat with intent/capability. Say so.
- **No cross-refs to the exercises that produce the mapped artefacts.** The point of the alignment is that the process stages wire together across modules. Missing cross-refs mean the alignment is prose, not a map.

## 6. References

- **ISO/IEC 27005** — Information security, cybersecurity and privacy protection — Guidance on managing information security risks. Used for stage shape and concept names only; standard text is not reproduced.
- **ISO/IEC 42001** — Information technology — Artificial intelligence — Management system. Referenced via `mod-101-ex03-iso-42001-and-23894-clause-to-artifact-map.md`.
- **ISO/IEC 23894** — Information technology — Artificial intelligence — Guidance on risk management. Referenced via `mod-101-ex03-iso-42001-and-23894-clause-to-artifact-map.md`.
- **NIST AI Risk Management Framework 1.0 (AI 100-1)** — `https://www.nist.gov/itl/ai-risk-management-framework`. MAP / MEASURE / MANAGE / GOVERN function labels used in the cross-walk column.
- **NIST AI 600-1 — Generative AI Profile.** AI-specific risk category list referenced in §5.6.
- **OWASP Machine Learning Security Top 10** — `https://owasp.org/www-project-machine-learning-security-top-10/`. Attack-class tags on register rows.
- **MITRE ATLAS** — `https://atlas.mitre.org/`. Adversary technique tags on register rows.
- Exercise prompt — `lessons/mod-103-risk-quantification-and-registers/exercises/exercise-03-iso-27005-parent-frame-alignment.md`.
- Running system and prior artefacts — `mod-101-ex01-rmf-map.md`, `mod-101-ex03`, `mod-101-ex05`, `mod-102-ex01`, `mod-102-ex02`, `mod-103-ex01`, `mod-103-ex02`.

<!-- to-confirm-at-submission: confirm the edition dates of ISO/IEC 27005, ISO/IEC 42001, and ISO/IEC 23894 referenced by the hospital's ISMS; confirm NIST AI RMF function labels against the current publication; confirm AI 600-1 risk category names. Do not add clause numbers unless they have been checked against the editions the ISMS owns. -->
