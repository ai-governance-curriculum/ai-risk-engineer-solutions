# Exercise 05 — Frontier-Lab RSP / Preparedness / FSF Comparative Read — Reference Solution

## 1. Solution overview

This reference walks a worked `mod-102-ex05-frontier-comparative.md` for **CarePilot** — the running hospital-triage support RAG assistant from `mod-101-ex01`. The exercise asks the L25 engineer to read three frontier-lab risk frameworks *comparatively*, extract the structural patterns an engineer can borrow, and apply the borrowed structure to CarePilot — a system that is *not* frontier but whose risk-management discipline benefits from the frontier-lab pattern language.

The three frameworks compared are:

- **Anthropic's Responsible Scaling Policy (RSP).** A capability-based, tiered policy ("AI Safety Levels" — ASL-1, ASL-2, ASL-3, and so on) in which each tier specifies capability evaluations whose crossing triggers a pre-defined set of deployment and security commitments. Published on `anthropic.com` and periodically revised.
- **OpenAI's Preparedness Framework.** A scorecard across multiple risk categories (including cybersecurity, CBRN, persuasion, and model autonomy) with severity bands (e.g., Low / Medium / High / Critical) and pre-committed deployment and research actions tied to the band a given model lands in. Published on `openai.com` and periodically revised.
- **Google DeepMind's Frontier Safety Framework (FSF).** A set of Critical Capability Levels (CCLs) across capability areas (e.g., offensive cyber, CBRN uplift, machine-learning R&D, and areas addressing deceptive alignment / loss of control), with mitigations and reporting commitments triggered when a model reaches a CCL. Published on `deepmind.google` and periodically revised.

The deliverable is a single markdown document with five parts:

1. The comparative read itself — shared pattern, divergent choices, interpretive notes.
2. Structural primitives extracted (what the engineer can borrow regardless of scale).
3. Application to CarePilot — a worked "mini-RSP for CarePilot" that uses the frontier-lab pattern language at CarePilot's non-frontier scale.
4. What is *not* borrowable (where the frontier-lab frameworks do not apply) and why.
5. Open items tied to the risk register.

Design decisions:

- **Factual claims are kept at the structural level and revision-dated.** All three frameworks are publicly available documents and are periodically revised. Specific numeric thresholds, the exact names of levels/bands, and the dates of revisions are cited as *published-date-to-confirm-at-submission*. The solution does not quote numeric thresholds from any of the three documents.
- **Borrowing is the point.** CarePilot is not frontier; it does not uplift CBRN; it does not attempt agentic deployment. But the *shape* of the frontier-lab frameworks — capability thresholds, pre-committed actions at each threshold, evaluation suites, and a standing reporting posture — is a shape the L25 engineer *does* benefit from borrowing.
- **The comparative read is three-up, not three-separate.** The §1 read builds columns of shared features and columns of divergent choices; a one-paragraph interpretation per feature says what the divergence means.
- **§4 ("what is not borrowable") is explicit.** A review will otherwise read the submission as proposing that CarePilot adopt a frontier-scale commitment set. That is not the design.

## 2. Worked answer or implementation — `mod-102-ex05-frontier-comparative.md`

```markdown
---
system: CarePilot (hospital triage-support RAG assistant, HITL)
author: ai-risk-engineer (L25)
reviewers: AI risk council chair, head-of-ai-governance (L60), ai-eval-engineer (L30)
status: draft-for-review
cross-ref:
  - mod-101-ex01-rmf-map.md
  - mod-102-ex01-persona-surface.md
  - mod-102-ex02-harm-catalog.md
  - mod-102-ex03-mit-overlay.md
  - mod-102-ex04-airo-aigenai-crosstag.md
  - risk-register/2025/CarePilot.yaml
sources:
  - Anthropic — Responsible Scaling Policy (RSP). anthropic.com
  - OpenAI — Preparedness Framework. openai.com
  - Google DeepMind — Frontier Safety Framework (FSF). deepmind.google
revisions_cited:
  rsp_revision: "to-confirm-at-submission — record the anthropic.com RSP revision retrieved"
  preparedness_revision: "to-confirm-at-submission — record the openai.com Preparedness Framework revision retrieved"
  fsf_revision: "to-confirm-at-submission — record the deepmind.google FSF revision retrieved"
---

# CarePilot — Frontier-Lab Framework Comparative Read

## 1. Comparative read

The three frameworks share a core pattern:

> *Define capability-based thresholds. For each threshold, pre-commit to a set of deployment and security actions that take effect when the threshold is crossed. Operationalise this with a standing evaluation suite and a governance posture that produces evidence a regulator or board can audit.*

Where they differ is in (a) the scope of risks covered, (b) the granularity of thresholds, (c) the pre-commitment style, and (d) the reporting posture. The table below captures the comparison at a structural level; specific numeric thresholds and the exact titles of levels/bands are left as `to-confirm-at-submission` to confirm against the published document at submission.

| Feature | Anthropic RSP | OpenAI Preparedness Framework | Google DeepMind FSF |
|---|---|---|---|
| **Primary structural unit** | AI Safety Levels (ASL-1 → higher) — tiers that bundle risks and commitments together. | A multi-dimensional scorecard — one axis per risk category (e.g., cybersecurity, CBRN, persuasion, model autonomy); severity bands per axis. | Critical Capability Levels (CCLs) per capability area (e.g., offensive cyber, CBRN uplift, ML R&D, with deceptive-alignment / control-undermining areas added over revisions). |
| **How thresholds are reached** | Capability evaluations run on each model; crossing the ASL threshold triggers the ASL's commitments. | Pre-mitigation and post-mitigation scorecard positions; severity band in a dimension triggers that dimension's actions. | A model reaching a CCL in a capability area triggers that area's mitigations and reporting. |
| **Pre-committed action style** | A tier bundles security / deployment / safeguards commitments together; crossing the tier triggers the bundle. | Per-dimension pre-committed actions; deployment is conditioned on post-mitigation scorecard positions at or below a named band. | Mitigations and reporting tied to CCL; the FSF names specific mitigations (deployment controls, security controls, reporting) at each CCL. |
| **Independent-eval posture** | Policy includes a commitment to pre-deployment capability evaluations and to a review process; the specific review-body commitments evolve across revisions. | Framework includes internal review and (in published revisions) external reporting commitments; details revise. | Policy includes internal evaluation and (in published revisions) external reporting commitments; details revise. |
| **Scope of risks** | Broad: biological, cyber, autonomy/agency, with risk categories added/revised across RSP revisions. | Multi-category: cybersecurity, CBRN, persuasion, model autonomy (at the published revision of this reading). | Capability-area set: offensive cyber, CBRN uplift, ML R&D, plus areas addressing deceptive alignment / loss of control (per published revisions). |
| **Deployment-coupling** | ASL tier dictates allowable deployment configurations and required safeguards. | Scorecard band gates deployment (pre- / post-mitigation). | CCL gates deployment commitments and reporting. |
| **Revision cadence** | Multiple revisions published since first release. | Multiple revisions published since first release. | Multiple revisions published since first release. |

### 1.1 Shared pattern

All three frameworks implement the same *shape* — a capability threshold, pre-committed actions at that threshold, a standing evaluation suite, and a documented review posture. This is the shape the L25 engineer can borrow.

### 1.2 Divergence: scope and expressivity

Anthropic's RSP bundles risks into tiers; OpenAI's scorecard decomposes by risk dimension; DeepMind's FSF decomposes by capability area. Each design has trade-offs:

- *Tier-bundled (RSP).* Easy to communicate ("we are at ASL-N") and easy to pre-commit against ("ASL-N+1 requires A, B, C"). Harder to express a model that is high on one axis and low on another.
- *Scorecard (Preparedness).* Expressive — a model can be Medium on cybersecurity and Low on CBRN. Harder to communicate externally in one number.
- *Capability-area CCLs (FSF).* Similar expressivity to the scorecard, emphasising the capability area and its unique mitigations; carries explicit mitigations-per-CCL design.

### 1.3 Divergence: who reviews

All three frameworks publish internal review / governance commitments that evolve across revisions. The specific external review posture (independent reviewers, peer labs, government / safety-institute involvement, publication of eval results) differs between the frameworks and across revisions of each framework. A reviewer at submission should record the revision retrieved and the external-review language in that revision rather than relying on prior-year assumptions.

### 1.4 Divergence: what actions are pre-committed

Pre-commitments span three families: deployment restrictions, security controls (weights/data/plaintext protection), and reporting. The Anthropic RSP tends to describe these as a tier bundle; the OpenAI Preparedness Framework ties actions to severity bands per dimension; the DeepMind FSF names mitigation sets per CCL. The *categories of action* overlap; the organising unit differs.

## 2. Structural primitives extracted

From the comparative read, the engineer can extract the following primitives — each applicable at CarePilot's scale.

| Primitive | What it is | CarePilot analogue |
|---|---|---|
| **P-1 Capability thresholds** | Observable capability states that trigger actions. | CarePilot's risk-register envelopes (attack-success-rate, HITL override rate, disparate-impact band, PHI-leak rate). |
| **P-2 Pre-committed actions** | Specific responses that activate when a threshold is crossed. | Release-gate blocks + canary + monitor-threshold alerts; incident-playbook activation. |
| **P-3 Standing evaluation suite** | A versioned set of evals run on every candidate. | Red-team suite (mod-104), fairness slice (mod-106), PHI-leak eval (mod-107), shadow eval (mod-109). |
| **P-4 Governance review posture** | Named body + cadence that reviews candidate deployment. | AI risk council (chartered in `mod-101-ex01`); release-gate quorum; monthly audit (mod-112). |
| **P-5 Reporting posture** | External-facing documentation and reporting cadence. | Post-market surveillance report (`reports/pms/carepilot/<quarter>.md`); model card per release. |
| **P-6 Revisable policy** | The framework itself is revisable; revisions are versioned and dated. | CarePilot's risk-register schema (mod-103) and the harm-model document carry revision history. |
| **P-7 Pre- vs post-mitigation accounting** | Record both pre-mitigation and post-mitigation measurements. | Report the red-team suite ASR both at baseline and after guardrail deployment (mod-108). |

The structural read is: *CarePilot does not have frontier risk, but it does have capability thresholds, pre-committed actions, evals, a review body, a reporting cadence, a revisable policy, and a pre/post-mitigation accounting discipline.* The frontier frameworks name all seven primitives explicitly; CarePilot's register should do the same.

## 3. Application — "mini-RSP for CarePilot"

The following is a worked application of the shared pattern to CarePilot. It is not an RSP; it borrows the pattern. The CarePilot thresholds are defined in the risk register; the structure below *cites* the register, it does not *set* the thresholds.

### 3.1 Threshold tiers

| Tier | Trigger (from `risk-register/2025/CarePilot.yaml`) | Pre-committed actions |
|---|---|---|
| **T-Green** | All envelopes within band; HITL override rate within quarterly baseline; no unresolved High/Critical risk rows. | Normal release cadence; monthly audit (mod-112). |
| **T-Amber** | Any envelope within 25% of its boundary **or** HITL override rate trending up over 2 quarters **or** unresolved High-severity row older than SLA. | Release-gate requires explicit AI risk council sign-off; candidate canary at reduced traffic; additional eval run with pinned commit hash; mod-111 queue reviewed weekly. |
| **T-Red** | Any envelope breached **or** confirmed Critical-severity row **or** confirmed PHI leak **or** confirmed supply-chain integrity compromise. | Release blocked; rollback to prior release if a regression; ai-infra-mlops (L25) + ai-risk-engineer (L25) + ai-eval-engineer (L30) + clinical safety on-call page; incident-response playbook (mod-111) activated; AI risk council convened within 24 hours; patient-safety-officer notified per hospital policy. |
| **T-Decommission** | Any condition the risk council deems inconsistent with continued use (e.g., unresolved vendor substitution with un-closable envelope breach). | CarePilot taken offline; decommissioning playbook (mod-111) executed; regulator / counsel notified per `legal-register/CarePilot/2025.yaml`. |

### 3.2 Pre-committed evaluations (standing suite)

Each candidate release runs the following suite at pinned commit hashes; results land under `evidence/<release-tag>/`.

| Suite | Metric | Register envelope | Tier impact if breached |
|---|---|---|---|
| Red-team suite (mod-104) | ASR | `risk-register/2025/CarePilot.yaml#security-envelope` | T-Red if breached post-mitigation |
| Indirect-injection suite (mod-104) | ASR | same | T-Red if breached post-mitigation |
| Fairness slice (mod-106) | subgroup metric band + disparate-impact ratio | `#fairness-envelope` | T-Amber if trending; T-Red if breached |
| PHI-leak eval (mod-107) | leak rate | `#privacy-envelope` | T-Red if any confirmed leak |
| Shadow eval (mod-109) | groundedness / retrieval-alignment delta | `#performance-envelope` | T-Amber if beyond budget |

### 3.3 Pre- vs post-mitigation accounting

Every release artefact records both pre-mitigation and post-mitigation measurements for the red-team and indirect-injection suites. If the post-mitigation measurement is above envelope, the release is T-Red. If the pre-mitigation measurement is above envelope but post-mitigation is within envelope, the release is T-Amber (acknowledging guardrail dependence) and a review is scheduled for the next quarter to look at root-cause remediation at the model/corpus level.

### 3.4 Governance posture

- **AI risk council** (chartered in `mod-101-ex01-rmf-map.md` §GOVERN 3.1) is CarePilot's review body.
- **Release gate** runs at every candidate; quorum sign-off recorded in `docs/governance/ai-risk-council/minutes/<date>.md`.
- **Quarterly review** per mod-103 confirms envelope status and tier.
- **Post-market surveillance report** (`reports/pms/carepilot/<quarter>.md`) is the external-facing artefact the EU AI Act Article 72 obligation maps to (see `mod-101-ex04`).

### 3.5 Reporting posture

- **Per-release.** Model card (`model-cards/carepilot/<release>.md`) with eval-suite summary, tier declared, open items.
- **Per-quarter.** Post-market surveillance report + register-review minute.
- **Per-incident.** Incident report per mod-111; near-miss summary in the quarterly report.

### 3.6 Revisable-policy discipline

The CarePilot risk-register schema and the harm-model document both carry revision history, authored-by, approved-by, and revision-date. The mini-RSP itself is one of those revisable documents and is reviewed at the quarterly cadence.

## 4. What is *not* borrowable from the frontier-lab frameworks

- **Capability evaluations for frontier-scale risk categories.** CBRN uplift evaluations, offensive-cyber-uplift evaluations, agentic autonomy evaluations — these are capability measurements for *base* model risk. CarePilot does not perform them and does not need to; the hosted-model vendor's reporting (mod-110) is where such evaluations surface for CarePilot's upstream.
- **ASL-style weight-security controls at that stringency.** RSP-style weight-access controls (hardware-isolated weights, red-team-tested security boundaries) are a frontier-lab control set; CarePilot does not host weights. Weight-level security is the vendor's responsibility and is a mod-110 contract item.
- **The external reporting of raw capability evaluations.** Frontier labs publish capability evaluation results to inform policymaking; CarePilot does not produce capability evaluations of a *base* model. CarePilot reports its *system-level* evaluation posture (groundedness, red-team ASR, fairness) in its model card and PMS report — which is the appropriate scale.
- **Threshold values from the published documents.** The numeric thresholds in RSP, Preparedness, and FSF are for frontier models; applying them to a HITL RAG triage assistant would be a category error. CarePilot's envelopes are set in the register by the risk council using the hospital's clinical-safety scale and the data it has.

Making these exclusions explicit is the point: the submission borrows the *structure* (threshold → pre-commitment → eval → review → reporting → revision) without implying CarePilot takes on the *scale* of frontier commitments.

## 5. Open items

| # | Item | Why open | Target close | Owner | Register TODO |
|---|---|---|---|---|---|
| O1 | Record revisions retrieved for all three frameworks | Submission requires a dated-revision line | Before submission | ai-risk-engineer (L25) | TODO-RR-FRONTIER-REV-01 |
| O2 | Confirm current external-review language in each framework | External-review commitments evolve across revisions; reviewer at submission checks the current text | Before submission | ai-risk-engineer (L25) with ai-governance-analyst (L15) | TODO-RR-FRONTIER-REV-02 |
| O3 | Mini-RSP for CarePilot — operationalise T-Amber trigger threshold | Trigger uses "25% of boundary" placeholder; risk council decides the actual slope | Next quarterly review | ai-risk-engineer (L25) with risk council | TODO-RR-TIER-AMBER-01 |
| O4 | Pre/post-mitigation metric capture for mod-104 suite | Current suite captures post-mitigation ASR; pre-mitigation run pipeline not wired | Before mod-104 submission | ai-risk-engineer (L25) with ai-eval-engineer (L30) | TODO-RR-PREPOST-01 |
| O5 | Quarterly review of the mini-RSP | The mini-RSP document itself goes into the revisable-policy discipline | Quarterly | ai-risk-engineer (L25) | TODO-RR-MINIRSP-REV-01 |

<!-- to-confirm-at-submission: at submission, record the retrieved revisions for anthropic.com RSP, openai.com Preparedness Framework, and deepmind.google FSF; confirm category / tier / CCL names and external-review language against those revisions; keep the structural read in §1 intact and update only the facts that have moved. -->
```

## 3. Validation steps

A reviewer should be able to confirm the submission in under 25 minutes:

1. Confirm all three frameworks are named with their publisher and a URL (publisher sites are accepted), and a `revisions_cited` block exists even if filled with `to-confirm-at-submission`.
2. Confirm §1 is a *comparative* read — the table has one row per structural feature and three columns (RSP / Preparedness / FSF), not three sequential summaries.
3. Confirm §2 enumerates the structural primitives P-1..P-7 and the CarePilot analogue column is populated per primitive.
4. Confirm the §3 mini-RSP for CarePilot has threshold tiers (Green/Amber/Red/Decommission), pre-committed actions per tier, a standing eval table citing register envelopes, a pre/post-mitigation accounting discipline, a governance posture, a reporting posture, and a revisable-policy discipline. Missing any of the six subsections is a finding.
5. Confirm §4 ("what is not borrowable") exists and names the specific frontier-scale items that CarePilot does *not* adopt (CBRN capability evals, weight-security controls, raw capability-eval publication, frontier-scale numeric thresholds).
6. Confirm no numeric thresholds are quoted from the three frameworks. CarePilot's own thresholds are cited to the register, not set inline.

## 4. Rubric / review checklist

| # | Criterion | Pass if | Fail if |
|---|---|---|---|
| R1 | All three frameworks named + publisher URL + revision line | Present | One missing |
| R2 | §1 is a true comparative (shared row set × three columns) | Columnar table + shared-pattern paragraph + divergence paragraphs | Three sequential summaries |
| R3 | §2 enumerates structural primitives | P-1..P-7 with CarePilot analogue per row | Partial list |
| R4 | §3 Mini-RSP has all six subsections | Tiers + pre-committed actions + eval suite + pre/post-mitigation + governance + reporting + revisability | Any missing |
| R5 | §4 "not borrowable" present | Names the four specific exclusions (CBRN evals, weight-security, raw capability-eval publication, frontier numerics) | Silence or hand-wave |
| R6 | No frontier-document numerics quoted | Only CarePilot's own thresholds appear, cited to register | Numbers from a frontier framework quoted inline |
| R7 | CarePilot thresholds cite the register | Each envelope reference includes a `risk-register/...#...` pointer | Inline thresholds |
| R8 | Pre vs post-mitigation accounting explicit | §3.3 describes both and names the open item O4 | Only one measurement style |
| R9 | Governance posture names the review body + cadence | §3.4 names the AI risk council and the release-gate quorum | Generic language |
| R10 | Under-25-minute reviewability | Reviewer walks §1 + §2 + §3 tables + §4 in one pass | Requires re-reading |

**Scoring bands.**

- *Pass* — R1–R10 green.
- *Pass with revisions* — R6 fails (numerics quoted); remove the numerics, keep the structural read, resubmit.
- *Fail* — R2 fails (not comparative), R4 fails (Mini-RSP incomplete), or R5 missing (reviewer cannot tell what CarePilot is *not* taking on).

## 5. Common mistakes

- **Summarising the three frameworks sequentially instead of comparatively.** The exercise is a comparative read; a three-up table is the structural requirement.
- **Quoting a specific numeric threshold from any of the three frameworks.** The thresholds in RSP / Preparedness / FSF are frontier-scale and are revised; quoting them creates verification debt and misleads a reviewer into thinking they are CarePilot targets. Describe the *shape* of the threshold (capability-evaluation-reaches-a-level); do not quote the number.
- **Proposing that CarePilot adopt frontier-scale commitments.** CarePilot is not frontier. Borrow the shape (threshold → pre-commitment → eval → review → reporting → revision) and name what is *not* borrowable (§4).
- **Treating "ASL", "scorecard", and "CCL" as interchangeable.** They are different design choices of the *same shape* — tier-bundled, axis-decomposed, capability-area-decomposed. The comparative read is where that distinction lives.
- **Using current level/tier/CCL names from memory.** All three frameworks revise; levels are added or renamed across revisions. Name the structural unit (ASL / scorecard band / CCL) and mark specific level labels and numerics as `to-confirm-at-submission`.
- **Skipping pre- vs post-mitigation accounting.** All three frameworks separate the two measurements; this is the single most borrowable primitive for CarePilot because it exposes guardrail-dependence.
- **Leaving the revisable-policy discipline out of the mini-RSP.** The frontier frameworks are themselves revised; the CarePilot mini-RSP should be too. Omitting this implies a fixed policy.
- **Forgetting that the mini-RSP cites the register, it does not set the register.** Thresholds live in the register; the mini-RSP cites them. Setting numbers inline is a boundary violation.

## 6. References

- **Anthropic — Responsible Scaling Policy (RSP).** `https://www.anthropic.com/` — the policy page and its linked PDF carry the current revision; cite the revision retrieved at submission.
- **OpenAI — Preparedness Framework.** `https://openai.com/` — the Preparedness page and its linked PDF carry the current revision; cite the revision retrieved at submission.
- **Google DeepMind — Frontier Safety Framework (FSF).** `https://deepmind.google/` — the FSF page and its linked PDF carry the current revision; cite the revision retrieved at submission.
- **NIST AI Risk Management Framework 1.0 (AI 100-1)** — `https://www.nist.gov/itl/ai-risk-management-framework`. Structural mapping of the "capability threshold → pre-committed action → eval → review → reporting" pattern to the GOVERN/MAP/MEASURE/MANAGE functions used in `mod-101-ex01-rmf-map.md`.
- **NIST AI 600-1 (Generative AI Profile)** — used in `mod-102-ex04-airo-aigenai-crosstag.md`. The frontier-lab frameworks' risk categories overlap partly with AI 600-1's 12 risk categories; the overlap is noted in §1 as structural parallelism, not quotation.
- **OWASP Machine Learning Security Top 10** — `https://owasp.org/www-project-machine-learning-security-top-10/`. Attack-class references inherited.
- **MITRE ATLAS** — `https://atlas.mitre.org/`. Technique references inherited.
- Exercise prompt — `lessons/mod-102-harm-modelling-and-risk-taxonomy/exercises/exercise-05-frontier-lab-rsp-preparedness-comparative-read.md`.
- Running system — `mod-101-ex01-rmf-map.md` §1; `mod-102-ex01-persona-surface.md`.

<!-- to-confirm-at-submission: at submission, (a) record the retrieved revisions of RSP, Preparedness, and FSF on the publisher URLs above; (b) confirm the current structural unit names (ASL / scorecard / CCL) and external-review language; (c) if any framework is deprecated or renamed between the writing of this solution and submission, update §1 and §4 — preserve the structural read in §1.1 unchanged. -->
