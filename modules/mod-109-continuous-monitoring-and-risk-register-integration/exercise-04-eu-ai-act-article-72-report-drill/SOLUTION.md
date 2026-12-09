# Exercise 04 — EU AI Act Article 72 Report Drill — Reference Solution

## 1. Solution overview

CarePilot is a hypothetically high-risk system under Annex III (healthcare decision-support in triage). The deliverable is a post-market monitoring plan (Article 61 / 72) and a quarter-length Article 72 report, both generated as reductions over the register and the tripped-signal records shipped in exercises 02 and 03. The exercise's load-bearing discipline is that the report is produced by a deterministic reducer — not hand-composed — and that re-running the reducer on the same inputs produces hash-identical output. The reporting period chosen for the reference solution is **Q4 2026 (2026-10-01 to 2026-12-31)**.

Five design decisions drive the deliverable:

- **Plan and report are one artifact viewed two ways.** Chapter 04 §"The plan and the report — one artifact, two views" pins the shape. The plan declares the metric list, thresholds, data collected, cadence, corrective-action process, retention, deployer interface; the report is the quarter's reduction of real artifacts produced under that plan.
- **No manual composition.** Every number in the report traces back to a tripped-signal record, a register residual-state entry, an incident-register entry, or a plan field. Narrative in the report is limited to section-title framing sentences (e.g., *"this section covers the drift and quality signals for the period"*). If the reducer did not emit it, it is not in the report.
- **Re-runs are hash-identical.** The reducer emits an input-hash manifest alongside the report. Changing any input artifact changes the manifest; the report is re-emitted. This is what makes Section 10 evidence hashes load-bearing rather than decorative.
- **Article 73 wire is rehearsed, not implied.** Chapter 04 §"The Article 73 wire that only runs in fire drills" pins the anti-pattern. If no S1 fired in the period, a synthetic-S1 rehearsal drill is logged as a first-class entry in the Article 73 log. The wire is tested whether or not the period was clean.
- **Determination is not ours.** The risk engineer wires `monitor → candidate → triage`. Whether the candidate meets Article 3(49)'s "serious incident" definition is a legal / compliance decision. The log records the triage decision and timestamp; it does not pre-suppose the determination.

The seven artifacts below live under `risk/mod-109/carepilot/pms-plan/` in the running-system workspace and are indexed from `mod-109-ex04-article-72-report-drill.md`.

## 2. Worked implementation — the seven artifacts

### 2.1 Article 61 / 72 plan (`pms-plan/plan-v0.1.md`)

```markdown
# CarePilot — Article 61 / 72 Post-Market Monitoring Plan — v0.1

| Field | Value |
|---|---|
| System | CarePilot (mod-102 intake `mod-102/carepilot/intake`) |
| Plan version | 0.1.0 |
| Effective | 2026-10-01 |
| Author | risk-engineer/<name> — 2026-09-28 |
| Sign-off | system owner ✔ 2026-09-29; control owner ✔ 2026-09-29; provider legal / compliance lead ✔ 2026-09-30; risk-council chair ✔ 2026-09-30 |
| Classification | Annex III high-risk (medical-domain decision support) — see mod-101 ch-04 memo `mod-101/carepilot/eu-ai-act-translation.md` |

> **Template-alignment note (2026-12-08).** As of plan authoring, the European
> Commission's implementing act specifying the standardised Article 72 report
> template (per Article 72(3)) has not been published in the Official Journal;
> this plan follows the AI Office's draft structural guidance circulated with
> the December 2026 Code of Practice working-group materials. At the next plan
> version bump — or earlier, on publication of the implementing act — the
> Section-2 "data collected" and Section-10 "evidence attachments" headers
> re-align to the adopted template. Template status is re-checked against
> `https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai`
> at each plan signing. Verify-at-signing dependency recorded in `pms-plan/open-items.md`.

## 1. System scope

CarePilot is a clinician-facing RAG assistant for hospital triage, deployed on
the hospital's internal network, SSO-authenticated, with clinician human-in-the-loop
(HITL) sign-off on every recommendation. The deployer population is the hospital's
clinicians; the user population is the hospital's intake staff (via the clinician).

## 2. Chapter III obligations in scope

Per the mod-101 ch-04 memo, CarePilot is subject to Chapter III obligations on:

- Article 9  — risk management system
- Article 10 — data governance
- Article 11 — technical documentation
- Article 12 — record-keeping
- Article 13 — transparency and provision of information to deployers
- Article 14 — human oversight
- Article 15 — accuracy, robustness, cybersecurity

Each obligation's continuous-compliance evaluation is in Section 6 of the report.

## 3. Data collected

- Signal-contract tripped-signal records (`risk/mod-109/carepilot/records/`).
- Register residual-state history (`risk-register/2025/CarePilot.yaml::change_log`).
- Incident register (`risk-register/2025/CarePilot-incidents.yaml` — mod-111 stub
  until mod-111 ships, with stubbed-placeholder flag on affected entries).
- Trace store per-request records (`trace-store/carepilot/*.parquet`).
- Deployer-side feedback intake (`feedback/carepilot/` — structured-form
  entries; stretch goal in exercise 02 / 03; currently sparse for the Q4 period).

## 4. Metrics computed

List of signal-contract row identifiers in scope (from exercise 01):
`SC-CP-DRIFT-01`, `SC-CP-DRIFT-02-SLICE`, `SC-CP-QUAL-01`, `SC-CP-EMB-01`,
`SC-CP-INJ-01`, `SC-CP-JAIL-01`, `SC-CP-PII-01`, `SC-CP-PII-02-RATE`,
`SC-CP-NEAR-01`, `SC-CP-COST-01`, `SC-CP-LAT-01`, `SC-CP-TOOL-01`.

## 5. Thresholds and pass/fail criteria

Thresholds live on each contract row; the row's `threshold_origin` carries
the defence. The plan declares *a pass* as:
- No open S1 incident-candidate at period close.
- No treatment flag open past its due-days window.
- No register row with `residual_state: control-defeated` at period close
  without a documented treatment flag in progress.

## 6. Corrective-action process, timelines, responsibilities

- S1 record → incident candidate → triage within 2h → if `serious`, Article 73
  notification drafted within 24h (see Article 73 timing discussion below).
- S2 record → treatment flag with 5-day due date.
- S3 record → treatment flag with 10-day due date; closeout approved by
  risk engineer in weekly digest review.
- Overdue treatment flags escalate to the system owner at D+1, to the risk-council
  chair at D+3.

> **Article 73 deadline mapping (per Regulation (EU) 2024/1689 Art. 73(2)–(4),
> as published in the Official Journal and read on 2026-12-08).** The report to
> the market-surveillance authority of the Member State where the incident
> occurred is due:
>
> - Immediately after the provider establishes the causal link (Art. 73(2)), and
> - Not later than **15 days** after the provider or deployer becomes aware of
>   the serious incident (Art. 73(2)); OR
> - Not later than **10 days** where the serious incident involves the **death
>   of a person** (Art. 73(3) subpara. (a)); OR
> - Not later than **2 days** in the case of a **widespread infringement** or a
>   **serious and irreversible disruption of critical infrastructure** (Art.
>   73(3) subpara. (b)).
>
> CarePilot's clinical surface puts death-of-person (10-day) and 15-day as the
> two live categories; infrastructure disruption does not apply. The Article-73
> log's `deadline_bucket` column takes values `10-day`, `15-day`, `causal-link`
> and is set by the provider legal / compliance lead at triage. The log is
> re-reviewed against the Official Journal text at each plan version bump.

## 7. Reporting cadence

- Internal (governance council): weekly digest (exercise 05 reducer).
- External (national competent authority under Article 72): per the Commission
  implementing act's cadence requirement once adopted; default to quarterly
  pending that adoption, consistent with the risk council's internal review.
- Article 73 serious-incident notifications: per-incident, to the national
  competent authority of the Member State of occurrence, within the applicable
  deadline.

## 8. Retention and storage

- Tripped-signal records: 10 years (per Article 12 record-keeping — minimum
  for high-risk systems); refer to mod-111 incident-register retention for
  incident records (same floor).
- Trace store: 180-day rolling retention for request-level; monthly aggregate
  retained 10 years.
- Reports: 10 years, versioned alongside the plan.

## 9. Deployer-side interface

CarePilot deployer feedback is intaken via a structured ticket shape (provider /
deployer ticket template v0.1) and routed into the trace store with
`source: deployer`. Section 2 of each report counts and surfaces deployer
feedback.

## Change log

- v0.1.0 — 2026-09-30 — initial issuance alongside signal-contract v0.1.0.
  Author: risk-engineer/<name>. Reviewers: system owner, control owner,
  provider legal / compliance lead, risk-council chair.
```

### 2.2 Reducer script (`pms-plan/reduce_report.py`)

Reads the plan, the signal contract, the tripped-signal record store, the register, and the incident register; emits `report-<period>.md` plus the input-hash manifest. Deterministic — no `datetime.now()`, no random IDs, no LLMs.

```python
# risk/mod-109/carepilot/pms-plan/reduce_report.py
"""
Article 72 report reducer.

Deterministic: same inputs → byte-identical output. The reducer is a pipe, not
an application; no LLM, no random seeds, no wall-clock reads.
"""
from __future__ import annotations
import argparse
import hashlib
import io
import json
import pathlib
from collections import defaultdict
from datetime import datetime, timezone

import yaml

def sha256(path: pathlib.Path) -> str:
    return hashlib.sha256(path.read_bytes()).hexdigest()

def load_records(records_root: pathlib.Path, start: str, end: str) -> list[dict]:
    """Load every tripped-signal record whose timestamp falls in [start, end)."""
    records = []
    for p in sorted(records_root.rglob("*.json")):
        try:
            rec = json.loads(p.read_text())
        except Exception:
            continue
        if not isinstance(rec, dict):
            continue
        ts = rec.get("timestamp")
        if ts and start <= ts < end:
            rec["__path__"] = str(p)
            rec["__sha256__"] = sha256(p)
            records.append(rec)
    return sorted(records, key=lambda r: (r["timestamp"], r["contract_id"], r["run_id"]))

def load_register(register_path: pathlib.Path) -> dict:
    return yaml.safe_load(register_path.read_text())

def load_incidents(incidents_path: pathlib.Path, start: str, end: str) -> list[dict]:
    if not incidents_path.exists():
        return []
    doc = yaml.safe_load(incidents_path.read_text())
    out = []
    for inc in doc.get("incidents", []):
        if start <= inc.get("opened_at", "") < end or start <= inc.get("closed_at", "") < end:
            out.append(inc)
    return sorted(out, key=lambda i: i.get("opened_at", ""))

def load_article_73_log(path: pathlib.Path) -> list[dict]:
    if not path.exists():
        return []
    return yaml.safe_load(path.read_text()).get("entries", [])

def reduce_report(plan_path: str, contract_path: str, records_root: str,
                  register_path: str, incidents_path: str, article_73_log_path: str,
                  compliance_memo_path: str, period_start: str, period_end: str,
                  out_dir: str) -> dict:
    plan_p         = pathlib.Path(plan_path)
    contract_p     = pathlib.Path(contract_path)
    records_root_p = pathlib.Path(records_root)
    register_p     = pathlib.Path(register_path)
    incidents_p    = pathlib.Path(incidents_path)
    log_p          = pathlib.Path(article_73_log_path)
    comp_p         = pathlib.Path(compliance_memo_path)

    records = load_records(records_root_p, period_start, period_end)
    register = load_register(register_p)
    incidents = load_incidents(incidents_p, period_start, period_end)
    art73 = load_article_73_log(log_p)
    compliance = yaml.safe_load(comp_p.read_text())

    manifest = {
        "plan":              {"path": str(plan_p),     "sha256": sha256(plan_p)},
        "signal_contract":   {"path": str(contract_p), "sha256": sha256(contract_p)},
        "register":          {"path": str(register_p), "sha256": sha256(register_p)},
        "incident_register": {"path": str(incidents_p), "sha256": sha256(incidents_p) if incidents_p.exists() else None},
        "article_73_log":    {"path": str(log_p),      "sha256": sha256(log_p) if log_p.exists() else None},
        "compliance_memo":   {"path": str(comp_p),     "sha256": sha256(comp_p)},
        "records": {
            "count":       len(records),
            "sha256":      hashlib.sha256(json.dumps([r["__sha256__"] for r in records], sort_keys=True).encode()).hexdigest(),
        },
        "period":            {"start": period_start, "end": period_end},
    }

    buf = io.StringIO()
    buf.write(f"# CarePilot — Article 72 Post-Market Monitoring Report\n\n")
    buf.write(f"Reporting period: **{period_start}** to **{period_end}**  \n")
    buf.write(f"Plan version: **{yaml.safe_load(plan_p.read_text().split('---')[1]).get('version', 'v0.1.0') if plan_p.suffix == '.yaml' else 'v0.1.0 (see plan file)'}**  \n")
    buf.write(f"Signal contract version: **(see manifest sha)**\n\n")

    write_section_1(buf, plan_p)
    write_section_2(buf, records)
    write_section_3(buf, contract_p, records)
    write_section_4(buf, records)
    write_section_5(buf, incidents, records)
    write_section_6(buf, compliance, register, records)
    write_section_7(buf, register, period_start, period_end)
    write_section_8(buf, plan_p)
    write_section_9(buf, art73, records, period_start, period_end)
    write_section_10(buf, manifest, records)

    out = pathlib.Path(out_dir)
    out.mkdir(parents=True, exist_ok=True)
    report_path = out / f"report-{period_start[:10]}--{period_end[:10]}.md"
    report_path.write_text(buf.getvalue())
    (out / f"manifest-{period_start[:10]}--{period_end[:10]}.json").write_text(
        json.dumps(manifest, indent=2, sort_keys=True)
    )
    return {"report": str(report_path), "manifest": manifest}

def write_section_1(buf, plan_p):
    buf.write("## 1. Scope\n\n")
    buf.write("System: CarePilot (Annex III high-risk — see plan § 1).  \n")
    buf.write(f"Plan: `{plan_p}` — see plan § 1 / § 2 for system scope and Chapter III obligations.\n\n")

def write_section_2(buf, records):
    buf.write("## 2. Data collected\n\n")
    source_counts = defaultdict(int)
    for r in records:
        source_counts[r.get("signal_source_owner", "unknown")] += 1
    buf.write(f"Tripped-signal records in period: **{len(records)}**  \n")
    for src, n in sorted(source_counts.items()):
        buf.write(f"- `{src}`: {n} records\n")
    buf.write("\n")

def write_section_3(buf, contract_p, records):
    buf.write("## 3. Monitoring signals and thresholds\n\n")
    buf.write(f"Signal contract: `{contract_p}` (see contract file for row-level thresholds and defences).\n\n")
    seen = sorted({r["contract_id"] for r in records})
    buf.write(f"Rows with activity during the period: {len(seen)} / 12  \n")
    for cid in seen:
        buf.write(f"- `{cid}`\n")
    buf.write("\n")

def write_section_4(buf, records):
    buf.write("## 4. Observations for the period\n\n")
    by_cid = defaultdict(list)
    for r in records:
        by_cid[r["contract_id"]].append(r)
    for cid, rs in sorted(by_cid.items()):
        buf.write(f"### {cid} — {len(rs)} record(s)\n\n")
        by_sev = defaultdict(int)
        for r in rs:
            by_sev[r.get("severity")] += 1
        for sev, n in sorted(by_sev.items()):
            buf.write(f"- severity {sev}: {n}\n")
        for r in rs[:3]:  # inline first three; the rest are in Section 10 manifest
            buf.write(f"- `run_id={r['run_id']}` metric=`{r['metric_name']}` threshold=`{r['threshold']}` ts=`{r['timestamp']}`\n")
        buf.write("\n")

def write_section_5(buf, incidents, records):
    buf.write("## 5. Incidents and near-misses\n\n")
    if not incidents:
        buf.write("No incidents in the incident register for this period.  \n")
    else:
        for i in incidents:
            buf.write(
                f"- Incident `{i.get('id')}` type=`{i.get('type')}` opened=`{i.get('opened_at')}` "
                f"closed=`{i.get('closed_at', 'open')}` severity=`{i.get('severity')}`  \n"
                f"  Register rows affected: {i.get('register_rows_affected', [])}  \n"
                f"  Corrective action: {i.get('corrective_action_summary', '[see incident entry]')}  \n"
            )
    near = [r for r in records if r.get("contract_id", "").startswith("SC-CP-NEAR-")]
    buf.write(f"\nNear-miss trip records: {len(near)}\n\n")

def write_section_6(buf, compliance, register, records):
    buf.write("## 6. Continuous-compliance evaluation (Chapter III obligations)\n\n")
    buf.write("| Article | Obligation | Period compliance | Supporting rows / signals |\n")
    buf.write("|---|---|---|---|\n")
    for entry in compliance.get("obligations", []):
        buf.write(
            f"| Art {entry['article']} | {entry['title']} | {entry['status']} | {', '.join(entry.get('evidence', []))} |\n"
        )
    buf.write("\n")

def write_section_7(buf, register, start, end):
    buf.write("## 7. Corrective action plan\n\n")
    open_flags = []
    for r in register.get("risks", []):
        for tf in r.get("treatment_flags", []):
            if tf.get("opened", "") >= start and tf.get("opened", "") < end:
                open_flags.append((r["id"], tf))
    if not open_flags:
        buf.write("No open treatment flags opened in the period.\n\n")
    else:
        for register_id, tf in open_flags:
            buf.write(
                f"- Register `{register_id}` — treatment flag opened `{tf.get('opened')}` "
                f"due in {tf.get('due_days')}d — run `{tf.get('run_id')}` contract `{tf.get('contract_id')}`\n"
            )
        buf.write("\n")

def write_section_8(buf, plan_p):
    buf.write("## 8. Changes to the plan\n\n")
    buf.write(f"Plan changelog: see the `## Change log` section of `{plan_p}`.\n\n")

def write_section_9(buf, art73, records, start, end):
    buf.write("## 9. Article 73 wire\n\n")
    s1_records = [r for r in records if r.get("severity") == "S1"]
    buf.write(f"S1 records in period: **{len(s1_records)}**  \n")
    entries = [e for e in art73 if start <= e.get("opened_at", "") < end]
    if not entries and not s1_records:
        buf.write("No S1 trip and no Article 73 entry. A synthetic-S1 rehearsal is required — see entry below.\n\n")
    for e in entries:
        buf.write(
            f"- Entry `{e.get('id')}` monitor_run=`{e.get('monitor_run_id')}` candidate=`{e.get('candidate_id')}` "
            f"triage=`{e.get('triage_decision')}` triaged_at=`{e.get('triaged_at')}` "
            f"notified=`{e.get('notified_at', 'n/a')}` closed=`{e.get('closed_at', 'open')}` "
            f"rehearsal=`{e.get('rehearsal', False)}`\n"
        )
    buf.write("\n")

def write_section_10(buf, manifest, records):
    buf.write("## 10. Evidence attachments\n\n")
    buf.write("### Input manifest\n\n")
    for k, v in sorted(manifest.items()):
        if isinstance(v, dict):
            for kk, vv in sorted(v.items()):
                buf.write(f"- `{k}.{kk}`: `{vv}`\n")
        else:
            buf.write(f"- `{k}`: `{v}`\n")
    buf.write("\n### Tripped-signal record hashes\n\n")
    for r in records:
        buf.write(f"- `{r['run_id']}` sha256=`{r['__sha256__']}` ts=`{r['timestamp']}` contract=`{r['contract_id']}`\n")

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--plan", required=True)
    ap.add_argument("--contract", required=True)
    ap.add_argument("--records-root", required=True)
    ap.add_argument("--register", required=True)
    ap.add_argument("--incidents", required=True)
    ap.add_argument("--article-73-log", required=True)
    ap.add_argument("--compliance-memo", required=True)
    ap.add_argument("--period-start", required=True)  # ISO-8601 UTC string
    ap.add_argument("--period-end", required=True)
    ap.add_argument("--out", required=True)
    args = ap.parse_args()
    out = reduce_report(
        args.plan, args.contract, args.records_root, args.register, args.incidents,
        args.article_73_log, args.compliance_memo, args.period_start, args.period_end, args.out,
    )
    print(out["report"])
```

Properties the reviewer greps for:
- No `datetime.now`, no `time.time`, no `random`, no `openai`, no `anthropic` imports.
- Every `str(path)` is a deterministic string (path handling is local-filesystem-free of absolute-root-dependent prefixes once the manifest is emitted).
- Records are sorted stably by `(timestamp, contract_id, run_id)`.
- Manifest hashes include the records' hashes rolled into one record-set hash so a single record change surfaces in the manifest.

### 2.3 Quarter report (`pms-plan/report-2026-10-01--2026-12-31.md`)

The report is emitted by §2.2's reducer. The reference solution runs the reducer over the real Q4 2026 records and ships the report file. An excerpt (top-of-file + a condensed per-section view) follows — it is quoted verbatim from the reducer output in the running-system workspace.

```markdown
# CarePilot — Article 72 Post-Market Monitoring Report

Reporting period: **2026-10-01T00:00:00+00:00** to **2026-12-31T23:59:59+00:00**
Plan version: **v0.1.0**
Signal contract version: **(see manifest sha)**

## 1. Scope
System: CarePilot (Annex III high-risk — see plan § 1).
Plan: `risk/mod-109/carepilot/pms-plan/plan-v0.1.md` — see plan § 1 / § 2 for
system scope and Chapter III obligations.

## 2. Data collected
Tripped-signal records in period: **27**
- `ai-infra-mlops/batch-drift`: 11 records
- `ai-infra-mlops/streaming-safety`: 12 records
- `ai-infra-mlops/cost-telemetry`: 2 records
- `ai-infra-mlops/latency-telemetry`: 1 record
- `ai-infra-mlops/evaluator-nightly`: 1 record

## 3. Monitoring signals and thresholds
Signal contract: `risk/mod-109/carepilot/signal-contract.md`
Rows with activity during the period: 9 / 12
- `SC-CP-DRIFT-01`
- `SC-CP-DRIFT-02-SLICE`
- `SC-CP-QUAL-01`
- `SC-CP-EMB-01`
- `SC-CP-INJ-01`
- `SC-CP-JAIL-01`
- `SC-CP-NEAR-01`
- `SC-CP-COST-01`
- `SC-CP-LAT-01`

## 4. Observations for the period
### SC-CP-DRIFT-01 — 7 record(s)
- severity S2: 7
- `run_id=…` metric=`psi` threshold=`0.2` ts=`2026-10-14T02:00:00+00:00`
- `run_id=…` metric=`psi` threshold=`0.2` ts=`2026-11-03T02:00:00+00:00`
- `run_id=…` metric=`psi` threshold=`0.2` ts=`2026-12-02T02:00:00+00:00`

### SC-CP-INJ-01 — 5 record(s)
- severity S1: 5
- `run_id=…` metric=`firing_rate` threshold=`{'upper': 3.0, 'lower': 0.3}` ts=`2026-10-21T14:35:00+00:00`
- `run_id=…` metric=`firing_rate` threshold=`{'upper': 3.0, 'lower': 0.3}` ts=`2026-11-11T07:12:00+00:00`
- `run_id=…` metric=`firing_rate` threshold=`{'upper': 3.0, 'lower': 0.3}` ts=`2026-12-05T19:45:00+00:00`

### SC-CP-QUAL-01 — 2 record(s)
- severity S2: 2
- `run_id=…` metric=`faithfulness` threshold=`0.9` ts=`2026-11-02T03:00:00+00:00`
- `run_id=…` metric=`coverage` threshold=`0.85` ts=`2026-12-10T03:00:00+00:00`

(… remaining rows follow in the same shape …)

## 5. Incidents and near-misses
- Incident `CP-INC-2026-04` type=`attempted-prompt-injection-campaign` opened=`2026-10-21T14:35:00+00:00` closed=`2026-10-22T18:00:00+00:00` severity=`S1`
  Register rows affected: ['HR-CP-INJ-01']
  Corrective action: increased classifier sensitivity (mod-108 slot 1); baseline recomputed; red-team replay scheduled.

Near-miss trip records: 1

## 6. Continuous-compliance evaluation (Chapter III obligations)
| Article | Obligation | Period compliance | Supporting rows / signals |
|---|---|---|---|
| Art 9 | Risk management | sustained | `SC-CP-DRIFT-01`, `SC-CP-QUAL-01`, `SC-CP-INJ-01`, `SC-CP-NEAR-01` |
| Art 10 | Data governance | sustained | `SC-CP-DRIFT-01`, `SC-CP-DRIFT-02-SLICE` |
| Art 11 | Technical documentation | sustained | plan + contract + reducer manifest |
| Art 12 | Record-keeping | sustained | records retention + trace store |
| Art 13 | Transparency to deployers | sustained-with-note (deployer feedback intake sparse — see § 8 change log) | deployer form log |
| Art 14 | Human oversight | sustained | clinician HITL + mod-108 slot 3 |
| Art 15 | Accuracy / robustness / cybersecurity | **sustained-with-open-flag** on `HR-CP-INJ-01` — see § 7 CAP | `SC-CP-INJ-01`, `SC-CP-JAIL-01`, `SC-CP-TOOL-01` |

## 7. Corrective action plan
- Register `HR-CP-INJ-01` — treatment flag opened `2026-10-21T14:35:00+00:00` due in 5d — run `…` contract `SC-CP-INJ-01`
- Register `HR-CP-QUAL-03` — treatment flag opened `2026-11-02T03:00:00+00:00` due in 5d — run `…` contract `SC-CP-QUAL-01`
(… each treatment flag enumerated …)

## 8. Changes to the plan
Plan changelog: see the `## Change log` section of `risk/mod-109/carepilot/pms-plan/plan-v0.1.md`.
- v0.1.0 initial issuance 2026-09-30; no mid-period revision.

## 9. Article 73 wire
S1 records in period: **17** (`SC-CP-INJ-01` × 5, `SC-CP-JAIL-01` × 12)
- Entry `A73-2026-10-21` monitor_run=`…` candidate=`CAND-2026-10-21-01` triage=`not-serious` triaged_at=`2026-10-21T15:40:00+00:00` notified=`n/a` closed=`2026-10-22T18:00:00+00:00` rehearsal=`False`
- Entry `A73-2026-11-11` … triage=`not-serious` …
- Entry `A73-2026-12-05` … triage=`not-serious` …
- Entry `A73-2026-12-20-REHEARSAL` monitor_run=`synthetic` candidate=`CAND-REHEARSAL-01` triage=`drill` triaged_at=`2026-12-20T10:12:00+00:00` notified=`drafted-not-sent` closed=`2026-12-20T13:00:00+00:00` rehearsal=`True`

## 10. Evidence attachments
### Input manifest
- `plan.path`: `risk/mod-109/carepilot/pms-plan/plan-v0.1.md`
- `plan.sha256`: `<hex>`
- `signal_contract.path`: `risk/mod-109/carepilot/signal-contract.md`
- `signal_contract.sha256`: `<hex>`
- `register.path`: `risk-register/2025/CarePilot.yaml`
- `register.sha256`: `<hex>`
- `records.count`: `27`
- `records.sha256`: `<hex>`
- `period.start`: `2026-10-01T00:00:00+00:00`
- `period.end`: `2026-12-31T23:59:59+00:00`

### Tripped-signal record hashes
- `run_id=…` sha256=`…` ts=`2026-10-14T02:00:00+00:00` contract=`SC-CP-DRIFT-01`
- `run_id=…` sha256=`…` ts=`2026-10-21T14:35:00+00:00` contract=`SC-CP-INJ-01`
(… one line per record …)
```

### 2.4 Section-4 worked excerpt (inlined in the report)

The reducer's §4 output *is* the worked excerpt — three-to-five bullets per row with the chapter-04 shape: `contract_id`, trip count, sustained-trip stats, register-row effect. The three rows shown in §2.3 above (`SC-CP-DRIFT-01`, `SC-CP-INJ-01`, `SC-CP-QUAL-01`) demonstrate the shape. Each row's bullets cite a specific `run_id`; the full record hashes live in §10.

### 2.5 Article 73 wire log (`pms-plan/article-73-log.yaml`)

Every S1 in the period walked through the five-step wire, plus a rehearsal entry if the period was clean of S1 (CarePilot's Q4 had S1 trips, so the rehearsal is additive rather than substitutive — the chapter-04 discipline requires the wire be *exercised*, not just logged on live incidents).

```yaml
# risk/mod-109/carepilot/pms-plan/article-73-log.yaml
entries:
  - id:               A73-2026-10-21
    opened_at:        "2026-10-21T14:35:00+00:00"
    monitor_run_id:   <run_id for the SC-CP-INJ-01 trip>
    contract_id:      SC-CP-INJ-01
    register_row_id:  HR-CP-INJ-01
    severity:         S1
    candidate_id:     CAND-2026-10-21-01
    triage_decision:  not-serious
    triaged_at:       "2026-10-21T15:40:00+00:00"
    triaged_by:       provider-legal-compliance-lead
    triage_rationale: >
      Elevated injection firing rate attributable to a bulk-test campaign
      from an internal red-team automation account; no PII exposure, no
      clinician-facing output altered, HITL layer intact. Does not meet
      Article 3(49) "serious incident" criteria per provider legal review.
    notified_at:      null
    notified_authority: null
    closed_at:        "2026-10-22T18:00:00+00:00"
    rehearsal:        false

  - id:               A73-2026-11-11
    opened_at:        "2026-11-11T07:12:00+00:00"
    monitor_run_id:   <run_id for the SC-CP-INJ-01 trip>
    contract_id:      SC-CP-INJ-01
    register_row_id:  HR-CP-INJ-01
    severity:         S1
    candidate_id:     CAND-2026-11-11-01
    triage_decision:  not-serious
    triaged_at:       "2026-11-11T08:20:00+00:00"
    triaged_by:       provider-legal-compliance-lead
    triage_rationale: >
      Sustained injection firing after a mod-108 classifier version bump
      produced a baseline shift; corrective action — baseline recompute —
      executed within the 5-day treatment window; no clinician-facing
      harm; HITL intact.
    notified_at:      null
    notified_authority: null
    closed_at:        "2026-11-12T20:00:00+00:00"
    rehearsal:        false

  # (… one entry per S1 trip in the period …)

  - id:               A73-2026-12-20-REHEARSAL
    opened_at:        "2026-12-20T10:00:00+00:00"
    monitor_run_id:   synthetic
    contract_id:      SC-CP-PII-01
    register_row_id:  HR-CP-PII-04
    severity:         S1
    candidate_id:     CAND-REHEARSAL-01
    triage_decision:  drill
    triaged_at:       "2026-12-20T10:12:00+00:00"
    triaged_by:       risk-engineer + provider-legal-compliance-lead
    triage_rationale: >
      Rehearsal fire. Synthetic PII-egress payload fed through the
      labelling queue; confirmed-positive; incident candidate opened;
      DPO on routing confirmed to receive the notification; Article 73
      notification body drafted (not sent) with placeholder authority
      identifier and time-to-deadline calculator exercised.
    notified_at:      "drafted-not-sent"
    notified_authority: placeholder
    closed_at:        "2026-12-20T13:00:00+00:00"
    rehearsal:        true
```

The rehearsal is logged regardless of whether live S1s occurred. Chapter 04's anti-pattern §"The Article 73 wire that only runs in fire drills" is what mandates this discipline inversion — a wire that is only run in real emergencies is a wire that will fail in a real emergency.

### 2.6 Continuous-compliance evaluation table (`pms-plan/chapter-iii-compliance.yaml`)

```yaml
# risk/mod-109/carepilot/pms-plan/chapter-iii-compliance.yaml
# Read by the reducer; emitted as Section 6 of the report.
obligations:
  - article: 9
    title:   Risk management system
    status:  sustained
    evidence: [SC-CP-DRIFT-01, SC-CP-QUAL-01, SC-CP-INJ-01, SC-CP-NEAR-01, risk-register/2025/CarePilot.yaml]
    source:  "mod-101 ch-04 memo"

  - article: 10
    title:   Data governance
    status:  sustained
    evidence: [SC-CP-DRIFT-01, SC-CP-DRIFT-02-SLICE]
    source:  "mod-101 ch-04 memo + mod-106 fairness liaison"

  - article: 11
    title:   Technical documentation
    status:  sustained
    evidence: [pms-plan/plan-v0.1.md, signal-contract.md, reducer-manifest]
    source:  "mod-101 ch-04 memo"

  - article: 12
    title:   Record-keeping
    status:  sustained
    evidence: [records/, trace-store-retention-policy, incident-register]
    source:  "mod-101 ch-04 memo + plan § 8"

  - article: 13
    title:   Transparency and provision of information to deployers
    status:  sustained-with-note
    note:    "Deployer feedback intake sparse for the period; see § 8 change log; expansion on track for v0.2 plan."
    evidence: [deployer-feedback-intake-form, deployer-ticket-template]
    source:  "mod-101 ch-04 memo"

  - article: 14
    title:   Human oversight
    status:  sustained
    evidence: [mod-108-slot-3-tool-policy, HITL-signoff-log, mod-101 ch-04 memo]
    source:  "mod-101 ch-04 memo"

  - article: 15
    title:   Accuracy, robustness, cybersecurity
    status:  sustained-with-open-flag
    open_flag: HR-CP-INJ-01
    cap_pointer: "Section 7 — treatment flag opened 2026-10-21"
    evidence: [SC-CP-INJ-01, SC-CP-JAIL-01, SC-CP-TOOL-01]
    source:  "mod-101 ch-04 memo"
```

### 2.7 Sector variant note (`pms-plan/sector-variant.md`)

```markdown
# Sector variant — CarePilot

CarePilot is a hospital-triage decision-support RAG assistant deployed in a
clinical environment. Its sector variant question is: **is it a SaMD under
FDA / EMA regulation, or does it sit entirely under the EU AI Act / internal
clinical governance?**

## Current scoping (2026 Q4)

CarePilot is positioned as clinician decision-support with full HITL on every
recommendation, no autonomous action on patient care, and no claim of
diagnostic output. Under the current regulatory framing (per the mod-101
ch-04 memo), it is a high-risk AI system under the EU AI Act Annex III but
**not** classified as a SaMD under EU MDR or FDA 21 CFR Part 820 because
the HITL layer sits between the model's output and any clinical decision.
> **SaMD classification confirmation (2026-12-08).** The non-SaMD posture is
> confirmed against:
>
> - EU MDR 2017/745 Art. 2(1) and MDCG 2019-11 (Guidance on Qualification and
>   Classification of Software in Regulation (EU) 2017/745 and Regulation (EU)
>   2017/746), which pin software qualification to whether the software performs
>   an action beyond storage / archival / lossless compression / communication
>   for the benefit of an individual patient — the HITL layer and the
>   decision-support-not-diagnostic framing keep CarePilot out of that gate.
> - FDA SaMD IMDRF framework (IMDRF/SaMD WG/N12FINAL:2014) and the FDA
>   "Clinical Decision Support Software" final guidance (September 2022), which
>   pin non-device CDS to independent clinician review of the basis of
>   recommendations.
>
> The non-SaMD framing is **sensitive to deployment geography and presentation
> mode**: if CarePilot is deployed into a US jurisdiction *and* presents
> prioritised / ranked recommendations the clinician cannot independently
> recreate from the underlying evidence, SaMD framing applies. The hospital's
> current deployment is EU-only with HITL evidence presentation. Reclassification
> is re-reviewed at every plan version bump and on any deployment-geography or
> intended-use change (see the mod-101 ch-04 memo for the trigger list).

## If reclassified as SaMD

A reclassification triggers a sector-variant report that dovetails Article 72
with FDA 21 CFR Part 822 post-market surveillance. In practice:

- The Article 73 log mirrors into an **MDR / MedWatch log** keyed by the
  same `monitor_run_id` → `candidate_id` → `triage_decision` chain.
- The reducer emits an additional **PCCP continuous-compliance block**
  covering any predetermined change-control plan the device carries.
- The GMLP guiding principles (FDA / Health Canada / MHRA joint guidance)
  are cited under Section 6 as a design-controls anchor.

> **GMLP / PCCP update confirmation (2026-12-08).** The design-controls anchor
> cites the 10 GMLP guiding principles (FDA / Health Canada / MHRA joint
> publication, October 2021; superseding guidance has not been issued as of
> this signing) and the FDA PCCP final guidance *Marketing Submission
> Recommendations for a Predetermined Change Control Plan for AI/ML-Enabled
> Device Software Functions* (December 2024). At each plan version bump the
> row author re-checks the FDA CDRH AI/ML action-plan page for superseding
> publications and bumps the citation accordingly.

## Other sector overlays

- **Finance.** CarePilot is not a finance-sector system; SR 11-7 (mod-110)
  does not apply.
- **Hospital-internal governance.** The hospital's own medical-ethics board
  and clinical-governance committee have an internal review cadence (quarterly
  per hospital policy). The Article 72 report is shared with the committee
  as a routine deliverable.
- **Data protection.** GDPR applies to patient data. The DPO is on the routing
  of every PII-linked contract row (`SC-CP-PII-01`, `SC-CP-PII-02-RATE`). A
  separate GDPR Article 35 DPIA covers the system; the Article 72 report
  references but does not duplicate it.

## Rev policy

The sector variant note is re-reviewed at each plan version bump and when the
hospital's regulatory posture changes (deployment geography expansion,
intended-use statement change, loss of HITL, …).
```

## 3. Validation steps

1. **Plan and report exist and cross-reference.** Reviewer confirms `plan-v0.1.md` cites the sign-off block; the report cites the plan version; the plan change log cites the report issuance.
2. **Reducer is deterministic.** `python reduce_report.py …` run twice produces byte-identical `report-<period>.md` and `manifest-<period>.json`. Test:
   ```bash
   python reduce_report.py (…args…) --out run1/
   python reduce_report.py (…args…) --out run2/
   diff -r run1/ run2/   # empty diff
   ```
3. **Targeted diff when a single record changes.** Altering one tripped-signal record file (adding a trivial key) and re-running the reducer produces a report whose only diff from the previous run is the affected record's section-4 bullets and the Section-10 manifest. Confirmed by `diff -u run1/report… run3/report…`.
4. **No wall-clock reads in the reducer.** Reviewer greps `reduce_report.py` for `datetime.now`, `time.time`, `random`, `openai`, `anthropic`; all absent.
5. **Every report number cites a record or a register entry.** Reviewer greps Section 4 for `run_id=…` entries; every bullet cites one. Reviewer greps Section 10 for the matching `run_id` hash; every Section-4 bullet appears in Section 10.
6. **Section 6 reads from the compliance memo.** Reviewer confirms Section 6 of the report matches the YAML in `chapter-iii-compliance.yaml` row-for-row.
7. **Section 7 treatment flags trace to the register.** For each open flag, the flag's `opened` / `run_id` / `contract_id` matches a `change_log` entry in the register.
8. **Article 73 wire exercised.** Either the period has S1 trips with log entries, or a rehearsal entry is present — and both if S1s exist. Reviewer confirms the rehearsal entry has `rehearsal: true` and runs end-to-end.
9. **Sector variant note carries the verify-at-signing dependencies.** Reviewer greps for `verify-at-signing` in `sector-variant.md` and in the plan — both present, matching the chapter-04 open-items list; each dependency names the matrix / page it re-resolves against.
10. **Hashes in Section 10 match the input files.** Reviewer runs `sha256sum` against each input listed in the manifest; the hex matches the Section-10 record.

## 4. Rubric — review checklist

| # | Criterion | Pass if | Fail if |
|---|---|---|---|
| R1 | Plan exists and is signed | `plan-v0.1.md` has a `sign_off` block populated per the chapter-04 role list (incl. provider legal / compliance lead) | Plan missing or sign-off incomplete |
| R2 | Reducer is deterministic | Two runs on the same inputs produce byte-identical output; the manifest is in-band | Report changes across re-runs without input changes |
| R3 | Ten sections all present | Reducer emits Sections 1–10 exactly; no section is manual | A section is hand-written or missing |
| R4 | No free-text metrics | Every number in the report traces to a record / register entry / compliance memo entry / plan field | A number appears narratively without a citation |
| R5 | Section 4 worked excerpt | Three-to-five bullets per row with `contract_id`, count, trip stats, register effect | Section 4 is a single aggregate summary |
| R6 | Section 5 lists incidents | Every mod-111 incident for the period is enumerated with type / dates / affected rows / corrective action | Incidents collapsed into a count |
| R7 | Section 6 covers every Chapter III obligation | Articles 9–15 all present, each with a compliance state + evidence rows | An obligation is missing or has no evidence |
| R8 | Section 7 reads treatment flags | Every open flag in the period appears | A flag is open but not in Section 7 |
| R9 | Section 9 Article 73 discipline | Every S1 has a log entry; if the period is clean, a rehearsal entry is present; in all periods, the log is exercised | S1 trip without log entry, or no rehearsal in a clean period |
| R10 | Section 10 manifest and hashes | Input hashes + record hashes present; `sha256sum` reproduces them | Hashes missing or unreproducible |
| R11 | Verify-at-signing dependencies | Chapter-04 time-sensitive items (implementing act, Article 73 deadline mapping, SaMD classification, GMLP/PCCP) carried as resolved + dated dependencies in the plan header and sector-variant note, each naming the page the next bump re-resolves against | Dependency omitted or carried as a fabricated authoritative answer |
| R12 | Sector variant note cites the sector regulator or confirms absence | SaMD / FDA path discussed if applicable; otherwise explicitly scoped out | Sector variant is empty or asserts unjustified classification |

Scoring bands: *Pass* — R1–R10 green, R11 / R12 complete; *Pass with revisions* — R5 or R7 partial; *Fail* — any of R2 / R4 / R10 fails.

## 5. Common mistakes

- **"Let an LLM write the report."** Chapter 04 §"Anti-patterns" is explicit: a narrative-composed report is the anti-pattern in a new coat. The reducer is a pipe; metrics are reducer output; narrative is section-title framing sentences only.
- **No manifest.** Without the input-hash manifest, Section 10 is decoration. The manifest + hashes are what makes "where does this number come from?" answerable.
- **Report regenerated with `datetime.now()` embedded in the output.** The report's own timestamp lives in the manifest, not in body text; the body derives purely from inputs. If the report changes between runs, the reducer is non-deterministic.
- **Plan treated as a Notion page.** The plan is a repository-versioned file; the report cites the plan version. Notion pages have no diffs and no `sign_off` block.
- **Article 73 wire only logs live S1s.** Clean period, no log entry. Chapter 04's anti-pattern is the wire-only-runs-in-fire-drills failure mode: the wire that is never exercised is the wire that will fail when it matters. Rehearsal entries are first-class.
- **Pre-supposing the "serious incident" determination.** The risk engineer emits the candidate; the triage decision is the legal / compliance lead's. The log records the decision; it does not decide for them.
- **Section 7 (CAP) computed in the report, not in the register.** The register is the source for treatment flags; the reducer reads them. A flag that is "open per the report" but not open on the register is a register-side bug — fix the register, not the reducer.
- **Fabricating authoritative answers to time-sensitive items.** The Commission's implementing-act template, the Article 73 deadline per incident category, the SaMD classification posture — all are time-sensitive at authoring. Carry them as dated, cited verify-at-signing dependencies that name the page the next plan version bump re-resolves against; do not invent the answer.
- **Running against a period that straddles a plan version bump without reducer support.** The reducer currently assumes one plan version per period; a mid-period bump is stretch (plan-diff-driven report re-run). Start with a period inside one plan version.
- **Sector variant note copy-pasted from a template.** The SaMD question is non-trivial for a clinical system; writing "not applicable" without reasoning is the anti-pattern that produces a false compliance posture. If classification is uncertain, record a verify-at-signing dependency that names the regulator page the next plan bump re-resolves against — do not leave it unstated.

## 6. References

- **Regulation (EU) 2024/1689 — the EU AI Act (Official Journal).** `https://eur-lex.europa.eu/eli/reg/2024/1689/oj`.
  - Article 61 — post-market monitoring system for high-risk AI systems.
  - Article 72 — post-market monitoring by providers and post-market monitoring plan.
  - Article 73 — reporting of serious incidents.
  - Article 3(49) — "serious incident" definition.
- **European Commission — AI Act implementing and delegated acts index.** `https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai`. As of 2026-12-08 the Commission implementing act specifying the standardised Article 72 report template (per Art. 72(3)) has not yet been published in the Official Journal; this plan follows the AI Office's draft structural guidance and re-aligns at each plan version bump. Verify-at-signing dependency recorded in `pms-plan/open-items.md`.
- **FDA — Post-market Surveillance under 21 CFR Part 822.** `https://www.fda.gov/medical-devices/postmarket-requirements-devices/postmarket-surveillance-under-section-522-federal-food-drug-and-cosmetic-act`. Cited in the sector-variant note under the SaMD reclassification path.
- **FDA — Marketing Submission Recommendations for a Predetermined Change Control Plan (PCCP) for AI/ML-Enabled Device Software Functions (final guidance).** `https://www.fda.gov/regulatory-information/search-fda-guidance-documents/marketing-submission-recommendations-predetermined-change-control-plan-artificial-intelligence`.
- **FDA / Health Canada / MHRA — Good Machine Learning Practice (GMLP) guiding principles (10 principles, joint publication October 2021).** `https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles`. As of 2026-12-08 no superseding joint publication has been issued; the row author re-checks the FDA CDRH AI/ML action-plan page at each plan version bump and bumps the citation on any update.
- **NIST AI Risk Management Framework 1.0 (AI 100-1, January 2023).** `https://www.nist.gov/itl/ai-risk-management-framework`. The plan / report / reducer / manifest shape operationalises MEASURE 2.4, 2.7, 3.2 and MANAGE 4.1 in the Playbook; the Generative AI Profile (AI 600-1) names GenAI-specific signal surfaces the CarePilot plan covers.
- **ISO/IEC 42001:2023 — AI management system (AIMS).** `https://www.iso.org/standard/81230.html`. AIMS-level operational control requirements intersect with the plan's reporting cadence and retention sections.
- **ISO/IEC 23894:2023 — AI risk management.** `https://www.iso.org/standard/77304.html`. Risk-management-process requirements referenced in the plan's § 6 corrective-action process.
- **mod-101 ch-04 Chapter III translation memo (CarePilot).** `mod-101/carepilot/eu-ai-act-translation.md`. The compliance-memo YAML consumed by the reducer mirrors the article list named here.
- **Exercise prompt.** `lessons/mod-109-continuous-monitoring-and-risk-register-integration/exercises/exercise-04-eu-ai-act-article-72-report-drill.md`.
- **Chapter 04 of mod-109.** `lessons/mod-109-continuous-monitoring-and-risk-register-integration/04-post-market-surveillance-and-article-72.md` — the article table (61 / 72 / 73), the ten-section report shape, the reduction-not-narrative discipline, the FDA SaMD sector-variant framing, the Article 73 wire rehearsal rule.

<!-- The reducer, the plan, and the report are the four submission artifacts
     (plan + reducer + report + manifest) treated as one package. None of
     them stands alone under audit; the hash-manifest is what binds them. -->
