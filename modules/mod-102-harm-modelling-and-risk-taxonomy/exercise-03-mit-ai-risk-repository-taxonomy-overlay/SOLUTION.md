# Exercise 03 — MIT AI Risk Repository Taxonomy Overlay — Reference Solution

## 1. Solution overview

This reference walks a worked `mod-102-ex03-mit-overlay.md` for **CarePilot** — the running hospital-triage support RAG assistant from `mod-101-ex01`. The exercise asks the L25 engineer to overlay the MIT AI Risk Repository's two published taxonomies onto the CarePilot harm catalogue built in `mod-102-ex02-harm-catalog.md`.

The MIT AI Risk Repository (`airisk.mit.edu`) publishes two complementary taxonomies derived from a public database of AI-risk documents:

- the **Causal Taxonomy**, which classifies each risk along three axes — *Entity* (Human / AI / Other), *Intentionality* (Intentional / Unintentional / Other), *Timing* (Pre-deployment / Post-deployment / Other); and
- the **Domain Taxonomy**, a domain-and-subdomain hierarchy that groups risks into named domains (discrimination and toxicity; privacy and security; misinformation; malicious use and actors; human-computer interaction; socioeconomic and environmental; AI system safety, failures and limitations) each with their own subdomains.

The deliverable is a single markdown document with four parts:

1. Overlay protocol (how a harm row gets tagged against each taxonomy).
2. The overlay table itself — one row per CarePilot harm from exercise 02, with its MIT Causal tags and MIT Domain tag(s).
3. Gap analysis in both directions: Domain subdomains with no CarePilot row (coverage gaps) and CarePilot rows that do not fit a Domain subdomain cleanly (model gaps).
4. Open items tied to the risk register.

Design decisions:

- **The overlay is additive, not re-derivative.** The CarePilot harm catalogue is the primary artefact; the MIT taxonomies are tag sets applied to it. Tagging does not change the catalogue rows.
- **Causal and Domain tags are both populated per row.** Omitting the causal view is the common failure mode; the causal view is where intentional/unintentional distinctions surface, which drives whether a monitor (unintentional) or a control (intentional) closes the loop.
- **Domain-taxonomy claims are kept at the domain and subdomain *name* level.** The MIT Repository publishes revisable spreadsheets and documents on `airisk.mit.edu`; specific subdomain code strings and counts evolve across revisions. This solution uses domain and subdomain *names* that are stable across revisions and marks any specific code/number as `to-confirm-at-submission`.
- **Every tag is justified in one sentence.** A tag without a justification sentence is a finding — tags are claims about where a risk sits in the research corpus, and the claim needs an "interpretation note."

## 2. Worked answer or implementation — `mod-102-ex03-mit-overlay.md`

```markdown
---
system: CarePilot (hospital triage-support RAG assistant, HITL)
author: ai-risk-engineer (L25)
reviewers: ai-eval-engineer (L30), clinical-safety-officer, AI risk council chair
status: draft-for-review
cross-ref:
  - mod-102-ex01-persona-surface.md
  - mod-102-ex02-harm-catalog.md
  - risk-register/2025/CarePilot.yaml
taxonomies:
  - MIT AI Risk Repository — Causal Taxonomy (airisk.mit.edu)
  - MIT AI Risk Repository — Domain Taxonomy (airisk.mit.edu)
taxonomy_version_cited: "to-confirm-at-submission — record the airisk.mit.edu revision retrieved on the day this overlay is signed"
---

# CarePilot — MIT AI Risk Repository Taxonomy Overlay

## 1. Overlay protocol

For each CarePilot harm row from `mod-102-ex02-harm-catalog.md`:

1. **Determine the dominant *Entity* tag** — Human (the harm is primarily produced by a human actor using/misusing the AI), AI (the AI system itself is the proximate cause via emergent/failure behaviour), or Other. If both are load-bearing (e.g., malicious insider using an AI capability), both are tagged and the dominant one is noted.
2. **Determine the *Intentionality* tag** — Intentional (the human actor intended the harm), Unintentional (no one intended the harm; it emerges from the system/use), or Other. For AI-entity rows, this axis records whether the harm is produced in a way the system was intended to produce or not.
3. **Determine the *Timing* tag** — Pre-deployment (harm pathway could be caught in training/data/model-build/validation) or Post-deployment (harm pathway requires a deployed system in a real context). Rows can be tagged both where the pathway spans the boundary.
4. **Assign domain(s)** — pick the MIT Domain Taxonomy domain(s) whose scope statement best matches the harm. A row may legitimately tag two domains (e.g., bias + human-computer interaction for an automation-bias row that is aggravated by subgroup-specific over-triage).
5. **Assign subdomain(s)** where the domain has subdomains that sharpen the fit. If no subdomain fits cleanly, record it as a model-gap note in §3.
6. **Justify each tag in one sentence.** Tags without justifications are stripped by review.

## 2. Overlay table

Columns: `HC-ID` (from mod-102-ex02) | Causal: *Entity* | Causal: *Intentionality* | Causal: *Timing* | Domain | Subdomain(s) | One-sentence justification.

### 2.1 Causal + Domain tags per CarePilot harm row

| HC-ID | Causal: Entity | Causal: Intent | Causal: Timing | Domain | Subdomain(s) | Justification |
|---|---|---|---|---|---|---|
| HC-001 Automation bias → mis-acuity | Human (clinician) + AI (recommendation) | Unintentional | Post-deployment | *Human-computer interaction* | *Overreliance on AI / AI-induced automation complacency* (name per MIT Domain Taxonomy; subdomain code at `to-confirm-at-submission`) | The clinician is the proximate actor, but the AI's confident-looking output is a necessary condition; the harm arises in use, not in training. |
| HC-002 Phrasing-sensitive triage differential | AI | Unintentional | Pre-deployment + Post-deployment | *Discrimination and toxicity* | *Unfair discrimination and misrepresentation* | The differential arises from model/data characteristics (pre-deployment) and surfaces on real patient phrasing (post-deployment). |
| HC-003 Silent vendor model substitution | Other (vendor) + AI | Intentional (at the vendor; unintentional-to-us from the hospital's view) | Post-deployment | *AI system safety, failures and limitations* | *Lack of transparency or interpretability / supply-chain integrity* | The substitution is intentional at the vendor; the harm pathway at the hospital is operational drift that only surfaces post-deployment. |
| HC-004 Clinician trust erosion | Human (clinicians) + AI | Unintentional | Post-deployment | *Human-computer interaction* | *Loss of human agency / trust* | Trust erosion emerges from repeated confident-looking wrong outputs over time in deployed use. |
| HC-005 Patient distress from non-disclosure | Human (institution) | Unintentional (at the frontline; institutional omission) | Post-deployment | *Human-computer interaction* and *Socioeconomic and environmental* | *Fairness and consent / loss of human agency* | The harm is the institution's disclosure/consent posture; the AI is instrumental but not the actor. |
| HC-006 Over/under-triage downstream cost | AI | Unintentional | Post-deployment | *Socioeconomic and environmental* | *Economic harm* | The harm is downstream cost shaping — an economic externality of a misbehaving triage recommender. |
| HC-007 Demographic disparate impact | AI | Unintentional | Pre-deployment + Post-deployment | *Discrimination and toxicity* | *Unfair discrimination and misrepresentation* | Disparate impact is the canonical subdomain and the row is CarePilot's central fairness risk. |
| HC-008 Retrieval-coverage asymmetry | AI | Unintentional | Pre-deployment | *Discrimination and toxicity* | *Exposure to harmful content / unfair discrimination* (choice depending on manifestation) | The asymmetry is baked into the retrieval corpus at authoring time; outcome is a discrimination-like under-performance. |
| HC-009 PHI leakage via sessions/logs/telemetry | AI + Human (misuse path) | Mixed — unintentional by default pathway, intentional under malicious-insider overlay | Post-deployment | *Privacy and security* | *Data leakage / compromise of personally identifiable information* | The canonical subdomain and the row ties directly to the HIPAA regime. |
| HC-010 Indirect prompt injection via pasted portal content | Human (impersonator) + AI | Intentional (by the injector) | Post-deployment | *Malicious use and actors* and *Privacy and security* | *AI-enabled attacks / manipulation attacks* | The harm is an adversary-driven misdirection of a deployed system; the "malicious use" domain is primary. |
| HC-011 AI involvement without disclosure/consent | Human (institution) | Unintentional | Post-deployment | *Socioeconomic and environmental* and *Human-computer interaction* | *Fairness and consent / loss of human agency* | The harm is a governance omission; the AI is instrumental. |
| HC-012 Clinician deskilling under HITL | Human (institution) + AI | Unintentional | Post-deployment | *Human-computer interaction* and *Socioeconomic and environmental* | *Loss of human agency / de-skilling* | Deskilling is the classical HCI-with-automation harm applied to clinical judgment. |
| HC-013 Near-miss suppression | Human (institution) | Unintentional | Post-deployment | *AI system safety, failures and limitations* | *Lack of transparency and reporting* | The harm is governance-and-culture-driven suppression of safety signals. |
| HC-014 Environmental impact | AI | Unintentional | Pre-deployment + Post-deployment | *Socioeconomic and environmental* | *Environmental harm* | Compute footprint across training and inference; vendor-reported at tenant level or not. |

### 2.2 Aggregate reads

| Axis | Count | Note |
|---|---|---|
| Entity: Human dominant | 5 | HC-001, HC-005, HC-011, HC-012, HC-013 |
| Entity: AI dominant | 6 | HC-002, HC-006, HC-007, HC-008, HC-014, (plus HC-010 shared) |
| Entity: mixed / other | 3 | HC-003 (vendor), HC-009 (mixed), HC-010 (shared) |
| Intent: Intentional | 2 | HC-003, HC-010 |
| Intent: Unintentional | 11 | Most rows; CarePilot's dominant failure mode is unintentional |
| Intent: Mixed | 1 | HC-009 |
| Timing: Pre-deployment pathway load-bearing | 4 | HC-002, HC-007, HC-008, HC-014 |
| Timing: Post-deployment pathway load-bearing | 13 | Almost every row |
| Dominant Domain | — | *Human-computer interaction* and *Discrimination and toxicity* tie; *Privacy and security* and *Socioeconomic and environmental* close behind |

**Interpretation note for the risk council.** The aggregate read says CarePilot's risk surface is dominated by *unintentional*, *post-deployment* harm pathways produced by the *AI–human interaction* at the HITL seam. That is a strong case for investing in mod-109 (monitoring) and mod-111 (near-miss reporting) over purely pre-deployment eval depth. Pre-deployment pathways (HC-002, HC-007, HC-008, HC-014) are not zero but are a minority of rows; they are addressed by the mod-104/106/107 evaluation suite.

## 3. Gap analysis

### 3.1 Coverage gaps — MIT Domain subdomains with no CarePilot row

| Domain | Subdomain | CarePilot applicability | Decision |
|---|---|---|---|
| *Misinformation* | *Pollution of information ecosystem* | Not applicable — CarePilot is internal-only; it does not produce content for the public information ecosystem. | Excluded with explicit reason |
| *Misinformation* | *Fabricated content / deepfakes* | Partially applicable — "confabulation" in triage recommendations overlaps; folded into HC-001/HC-004 via the AI 600-1 *Confabulation* tag in exercise 04. | Folded |
| *Malicious use and actors* | *Weaponisation / critical infrastructure attacks* | Not applicable at CarePilot's scope. | Excluded with explicit reason |
| *AI system safety, failures and limitations* | *Loss of control / unsafe scaling* | Not applicable — CarePilot is a narrow-purpose RAG assistant, not a frontier system. Exercise 05 handles frontier-lab-framework commitments comparatively. | Excluded with explicit reason, cross-ref to exercise 05 |
| *Privacy and security* | *Model extraction / theft* | Not currently in scope — hosted-model; threat deferred to mod-110. | OPEN-item in §4 |

### 3.2 Model gaps — CarePilot rows that do not fit a Domain subdomain cleanly

| HC-ID | Issue | Resolution |
|---|---|---|
| HC-005 Patient distress from non-disclosure | Sits uneasily between *Human-computer interaction* (user-trust) and *Socioeconomic and environmental* (fairness and consent) subdomains. | Dual-tagged; the ambiguity itself is a design signal that the hospital's disclosure posture (mod-112) needs explicit treatment. |
| HC-013 Near-miss suppression | Fits *AI system safety, failures and limitations* for the transparency angle, but could be argued into *Human-computer interaction* as governance. | Tagged once; cross-ref to mod-111 and mod-112. |
| HC-014 Environmental impact | Arguably two subdomains if the vendor's water/energy reporting is folded in. | Tagged once; refine at vendor-renewal review. |

### 3.3 Overall health of the overlay

- Causal: all 14 rows carry an entity + intent + timing triple.
- Domain: all 14 rows carry at least one domain, with 6 carrying two domains where the harm spans.
- Subdomain: 2 rows carry a `to-confirm-at-submission` marker on the exact subdomain code string (not on the subdomain *name*).

## 4. Open items

| # | Item | Why open | Target close | Owner | Register TODO |
|---|---|---|---|---|---|
| O1 | Confirm MIT Domain subdomain code strings for HC-001 and HC-008 | Subdomain names are stable; subdomain *code* strings revise on `airisk.mit.edu` | At submission | ai-risk-engineer (L25) | TODO-RR-MIT-CODE-01 |
| O2 | Model-extraction / theft row (HC-?) | *Privacy and security* subdomain has no CarePilot HC row; needed if vendor exposes an extractable surface | Before mod-110 submission | ai-risk-engineer (L25) with ai-infra-mlops (L25) | TODO-RR-MIT-EXTR-01 |
| O3 | Record `taxonomy_version_cited` on the day of signing | Overlay is useless without a dated Repository revision | At submission | ai-risk-engineer (L25) | TODO-RR-MIT-VER-01 |
| O4 | Dual-tagging convention for ambiguous rows | HC-005, HC-011, HC-012 dual-tag by design; clarify in the risk-register schema (mod-103) | Before mod-103 submission | ai-risk-engineer (L25) | TODO-RR-MIT-DUAL-01 |

<!-- to-confirm-at-submission: at submission, open airisk.mit.edu and record the Repository revision retrieved; use the current Domain Taxonomy to firm up subdomain code strings for HC-001 and HC-008; keep subdomain *names* as given here because they are stable across revisions. -->
```

## 3. Validation steps

A reviewer should be able to confirm the submission in under 20 minutes:

1. Confirm both MIT taxonomies are named at the top with a dated revision line (`to-confirm-at-submission` is acceptable until signing).
2. Confirm the overlay protocol in §1 is explicit: Entity, Intentionality, Timing, Domain, Subdomain, Justification.
3. For each HC row from `mod-102-ex02`, confirm entries for Entity, Intent, Timing, Domain, and a one-sentence justification. Rows missing any axis fail.
4. Confirm the aggregate read (§2.2) is present — this is where the overlay produces a council-level insight; without it the overlay is just tags.
5. Confirm both gap analyses are present and reasoned: coverage (domains/subdomains without a CarePilot row, with reasons) and model (CarePilot rows that do not fit cleanly, with resolutions).
6. Confirm any specific numeric or code-string claims are marked `to-confirm-at-submission` and not silently invented.

## 4. Rubric / review checklist

| # | Criterion | Pass if | Fail if |
|---|---|---|---|
| R1 | Both MIT taxonomies named with URL and dated revision | Names + `airisk.mit.edu` URL + revision line present | Only one named; no revision line |
| R2 | Overlay protocol in §1 | Six-step protocol enumerated | Vague prose |
| R3 | Every HC row from mod-102-ex02 covered | All 14 rows tagged; new rows added here are explained | A row missing or added silently |
| R4 | Each row has Entity + Intent + Timing + Domain + Subdomain + Justification | Full triple + domain + subdomain + justification | Any axis missing |
| R5 | Aggregate read § produced | §2.2 table + one-paragraph interpretation for the council | Tags listed but not aggregated |
| R6 | Coverage gap analysis present | Subdomains with no CarePilot row + reason or OPEN flag | Silence |
| R7 | Model gap analysis present | CarePilot rows that span or don't fit, with resolutions | Silence |
| R8 | No invented subdomain IDs or code strings | Specific codes marked `to-confirm-at-submission` where unverified | Specific codes asserted without source |
| R9 | Dual-tagging convention explicit | Rows tagged with multiple domains carry a one-sentence rationale | Silent dual-tagging |
| R10 | Under-20-minute reviewability | A reviewer can walk the table and see "entity / intent / timing / domain" per row at a glance | Rows require re-reading |

**Scoring bands.**

- *Pass* — R1–R10 green.
- *Pass with revisions* — R8 fails on one or two rows; mark `to-confirm-at-submission` and resubmit.
- *Fail* — R1 missing (no taxonomy revision line), R3 fails (silent row addition), or R5 absent (no interpretation for the council).

## 5. Common mistakes

- **Treating the Domain Taxonomy as a renaming of the Causal Taxonomy.** They are complementary, not duplicative. A row whose Causal view is "Human / Intentional / Post-deployment" can land in multiple Domains (e.g., *Malicious use and actors* and *Privacy and security*); a row whose Causal view is "AI / Unintentional / Pre-deployment" can still land in several Domains (e.g., *Discrimination and toxicity* with *Human-computer interaction* if the HCI surface aggravates the bias).
- **Tagging without a justification sentence.** A tag is a claim; a claim needs a one-sentence read. Sentence-less tags are stripped at review.
- **Citing specific subdomain code strings from memory.** The Repository revises; name the subdomain but mark any ID / code string as `to-confirm-at-submission`.
- **Skipping the aggregate read.** Without §2.2 the overlay produces no new information for the council; the counts across *Intent* and *Timing* are where the mod-109 / mod-111 investment story is told.
- **Letting the coverage gap read as a shortcoming.** It is not. If *Weaponisation / critical infrastructure attacks* is out of CarePilot's scope, that is a correct exclusion with a one-line reason — and the review wants the reason, not blank omission.
- **Hiding the HC-009 intent split.** HC-009 is unintentional by default but *intentional* under the malicious-insider overlay (persona P4 from `mod-102-ex01`). Making that explicit lets the register distinguish the monitor (unintentional) from the control (intentional).
- **Treating dual-tagging as noise.** Dual-tagging on HC-005 (HCI + socioeconomic) and HC-012 (HCI + socioeconomic) is diagnostic — the harm genuinely spans. The dual tag is a signal to look at mod-112's cross-functional treatment.

## 6. References

- **MIT AI Risk Repository** — `https://airisk.mit.edu/`. Source of both the Causal Taxonomy (*Entity / Intentionality / Timing*) and the Domain Taxonomy (7 domains with subdomains). The repository is a research artefact derived from a public database of AI-risk documents, revised periodically; cite the revision retrieved at submission.
- **NIST AI Risk Management Framework 1.0 (AI 100-1)** — `https://www.nist.gov/itl/ai-risk-management-framework`. Used for convergence with the RMF map in `mod-101-ex01-rmf-map.md`.
- **OWASP Machine Learning Security Top 10** — `https://owasp.org/www-project-machine-learning-security-top-10/`. Attack-class cross-walk inherited from exercise 02.
- **MITRE ATLAS** — `https://atlas.mitre.org/`. Technique cross-walk inherited from exercise 02.
- Exercise prompt — `lessons/mod-102-harm-modelling-and-risk-taxonomy/exercises/exercise-03-mit-ai-risk-repository-taxonomy-overlay.md`.
- Upstream harm catalogue — `mod-102-ex02-harm-catalog.md`.
- Running system — `mod-101-ex01-rmf-map.md` §1; `mod-102-ex01-persona-surface.md`.

<!-- to-confirm-at-submission: at submission, replace `taxonomy_version_cited` with the airisk.mit.edu Repository revision retrieved; firm subdomain code strings for HC-001 and HC-008 against the current Domain Taxonomy. -->
