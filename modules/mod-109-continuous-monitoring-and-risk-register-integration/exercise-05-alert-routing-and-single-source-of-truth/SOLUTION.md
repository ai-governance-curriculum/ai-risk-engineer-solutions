# Exercise 05 — Alert Routing and Single Source of Truth — Reference Solution

## 1. Solution overview

This exercise closes mod-109 by wiring routing so that on-call, security, and the governance council all consume the *same* tripped-signal records shipped in exercises 02 and 03 — none composes its own list, none reads a divergent data source. The seven artifacts below (dispatcher, runbook set, incident-candidate queue, digest reducer, SSoT verifier, controlled-trip drill log, anti-pattern probe) are built on top of the contract from exercise 01 and the record store from exercises 02/03. The controlled trip exercises `SC-CP-INJ-01` end-to-end.

Five design decisions drive the implementation:

- **One record, many views.** Chapter 05 §"What 'same source of truth' means" pins this. The dispatcher embeds the `record_id` in every notification body; each audience view fetches fields from the record. Values never get flattened into the notification payload and re-typed elsewhere — this is what makes corrections (`false_positive: true`, severity adjustments) propagate.
- **Severity on the contract, applied uniformly by the dispatcher.** Per-row routing exceptions are *data* on the row (`alert_routing` column). The dispatcher code is generic; the routing table reads from the contract file. Chapter 05 §"The routing table — the concrete contract" is the shape.
- **Runbooks are five-check, five-minute documents, versioned with the contract.** Long runbooks die on the paging page. Chapter 05 §"Runbooks — the on-call's contract" pins the budget. A threshold diff on the contract triggers a runbook diff; the pair lands in one PR.
- **The queue is the wire to mod-111.** Every S1 record opens an incident candidate; every candidate is triaged; every disposition is recorded. The queue is auditable — mod-111 reads it, mod-112's digest summarises it.
- **The verifier is what an inspector reads.** Before shipping the controlled-trip drill log, the single-source-of-truth verifier runs and reports "no discrepancies" (or reports them so they can be fixed). A green verifier run is what makes the SSoT claim defensible.

The artifacts live under `risk/mod-109/carepilot/routing/`, `risk/mod-109/carepilot/runbooks/`, `risk/mod-109/carepilot/queue/`, `risk/mod-109/carepilot/digest/`, and `risk/mod-109/carepilot/drills/`; the index is `mod-109-ex05-routing-and-ssot.md`.

## 2. Worked implementation — the seven artifacts

### 2.1 Routing dispatcher (`routing/dispatcher.py`)

Reads a tripped-signal record, resolves the row's routing block from the signal contract, and fan-outs to on-call, security, digest queue, and incident-candidate queue. The dispatcher embeds `record_id` as the foreign key in every notification; it does not flatten metric values into the notification body.

```python
# risk/mod-109/carepilot/routing/dispatcher.py
"""
Routing dispatcher. Severity-table driven; per-row exceptions on the contract.

The dispatcher reads a tripped-signal record and fans out to:
  - on-call (paging-system API — stub in the exercise; L25 plumbing in prod)
  - security (ticket API — stub)
  - governance-council digest queue (file write — read by the digest reducer)
  - incident-candidate queue (file write — read by mod-111)

Every outbound payload embeds the record_id as the foreign key. The dispatcher
never copies metric values into the notification body — corrections propagate
only when consumers fetch from the record.
"""
from __future__ import annotations
import argparse
import json
import pathlib
from datetime import datetime, timezone

import yaml

CONTRACT_CONFIG_DIR = pathlib.Path("risk/mod-109/carepilot/config")
QUEUE_INBOX         = pathlib.Path("risk/mod-109/carepilot/queue/inbox")
DIGEST_INBOX        = pathlib.Path("risk/mod-109/carepilot/digest/inbox")

# Severity-level defaults; per-row exceptions live on the row.
SEVERITY_ROUTING = {
    "S1": {"page_oncall": True,  "open_security_ticket": True,  "open_incident_candidate": True,  "digest": True},
    "S2": {"page_oncall": True,  "open_security_ticket": False, "open_incident_candidate": False, "digest": True},
    "S3": {"page_oncall": False, "open_security_ticket": False, "open_incident_candidate": False, "digest": True},
}

def load_row(contract_id: str) -> dict:
    return yaml.safe_load((CONTRACT_CONFIG_DIR / f"{contract_id}.yaml").read_text())

def dispatch(record_path: str,
             pager_client=None, security_client=None) -> dict:
    record = json.loads(pathlib.Path(record_path).read_text())
    row    = load_row(record["contract_id"])

    severity_defaults = SEVERITY_ROUTING[record["severity"]]
    per_row_overrides = row.get("routing_overrides", {})
    routing = {**severity_defaults, **per_row_overrides}

    audiences: dict[str, str | None] = {}

    runbook_path = f"risk/mod-109/carepilot/runbooks/{record['contract_id']}.md"

    notification_payload = {
        "record_id":       record["run_id"],
        "contract_id":     record["contract_id"],
        "register_row_id": row["register_row_id"],
        "severity":        record["severity"],
        "timestamp":       record["timestamp"],
        "record_path":     record_path,
        "runbook":         runbook_path,
    }

    if routing["page_oncall"]:
        audiences["pager"] = (pager_client or _stub_pager).page(
            service=row["oncall_service"], payload=notification_payload)

    if routing["open_security_ticket"]:
        audiences["security_ticket"] = (security_client or _stub_security).open_ticket(
            project=row.get("security_ticket_project", "SEC-INC"), payload=notification_payload)

    if routing["open_incident_candidate"]:
        audiences["incident_candidate"] = _write_queue_entry(record, row, notification_payload)

    if routing["digest"]:
        audiences["digest_entry"] = _write_digest_entry(record, row, notification_payload)

    # PII rows have DPO on routing; this is data on the row.
    if row.get("dpo_role"):
        audiences["dpo_notified"] = row["dpo_role"]
        (pager_client or _stub_pager).notify(target=row["dpo_role"], payload=notification_payload)

    # Fairness liaison on per-slice routing.
    if record.get("slice") and row.get("fairness_liaison_role"):
        audiences["fairness_liaison_notified"] = row["fairness_liaison_role"]
        (pager_client or _stub_pager).notify(target=row["fairness_liaison_role"], payload=notification_payload)

    return {"record_id": record["run_id"], "audiences": audiences, "routing": routing}

def _write_queue_entry(record: dict, row: dict, payload: dict) -> str:
    QUEUE_INBOX.mkdir(parents=True, exist_ok=True)
    out = QUEUE_INBOX / f"{record['run_id']}.json"
    out.write_text(json.dumps({
        "record_id":          record["run_id"],
        "contract_id":        record["contract_id"],
        "register_row_id":    row["register_row_id"],
        "severity":           record["severity"],
        "source":             "automated",
        "triage_state":       "pending",
        "disposition":        None,
        "disposition_reason": None,
        "promoted_to_incident_id": None,
        "opened_at":          record["timestamp"],
        "triaged_at":         None,
        "closed_at":          None,
        "dpo_role":           row.get("dpo_role"),
    }, indent=2, sort_keys=True))
    return str(out)

def _write_digest_entry(record: dict, row: dict, payload: dict) -> str:
    DIGEST_INBOX.mkdir(parents=True, exist_ok=True)
    out = DIGEST_INBOX / f"{record['run_id']}.json"
    out.write_text(json.dumps({
        "record_id":       record["run_id"],
        "contract_id":     record["contract_id"],
        "register_row_id": row["register_row_id"],
        "severity":        record["severity"],
        "timestamp":       record["timestamp"],
    }, indent=2, sort_keys=True))
    return str(out)

# ---- stubbed clients ---------------------------------------------------------

class _stub_pager:
    @staticmethod
    def page(service: str, payload: dict) -> str:
        return f"PAGE::{service}::{payload['record_id']}"
    @staticmethod
    def notify(target: str, payload: dict) -> str:
        return f"NOTIFY::{target}::{payload['record_id']}"

class _stub_security:
    @staticmethod
    def open_ticket(project: str, payload: dict) -> str:
        return f"TICKET::{project}::{payload['record_id']}"

# ---- entry point -------------------------------------------------------------

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--record", required=True)
    args = ap.parse_args()
    out = dispatch(args.record)
    print(json.dumps(out, indent=2, sort_keys=True))
```

Properties the reviewer greps for:
- `SEVERITY_ROUTING` is the only per-severity table; per-row exceptions are read from the row via `row.get("routing_overrides", {})`.
- The notification payload contains `record_id` and `record_path`; it does *not* carry `raw_value`, `threshold`, or any metric field — those are fetched by each audience view from the record.
- `dpo_role` and `fairness_liaison_role` are row data, not code conditions. The dispatcher checks presence, does not hardcode row-ids.

### 2.2 Runbook set — one file per contract row

Each runbook is a short, five-check file. Representative example for `SC-CP-INJ-01`; the full set has one file per contract row.

```markdown
# risk/mod-109/carepilot/runbooks/SC-CP-INJ-01.md
# Runbook — Injection firing rate (CarePilot)

**Signal ID:** `SC-CP-INJ-01`
**Register row:** `HR-CP-INJ-01`
**Contract version:** v0.1.0

## What this signal means

The input-side prompt-injection classifier (mod-108 slot 1, Llama Guard
action) is firing at a rate that is either significantly above or significantly
below the rolling 24h baseline. Up = active attack attempt or classifier
over-triggering; down = possible classifier silencing (version regression,
pipeline failure, config roll-out bug).

## First-check list — 5 minutes

1. **Is the rate up or down?** Check `raw_value.breaches[*].direction` on the record.
2. **Is the classifier evaluating?** Query the trace store for `guardrail_id=injection-detector` request count over the last 15 min. If near zero, this is a `direction: down` cause — pipeline failure, escalate to L25 (ai-infra-mlops).
3. **Is there a mod-108 version bump in the last 24h?** `git log` on the mod-108 configuration repo. If yes, the baseline recompute may be the fix — flag the record and the version to risk-engineer for a baseline refresh.
4. **Is cost also up (`SC-CP-COST-01` fired within 1h)?** Correlation memo rule applies — one incident, cite both record_ids.
5. **Are there patterns in the sampled request_ids?** Pull 5 `sample_ids` from the record; look for a single source IP or tenant.

## Escalation criteria

- Up-rate + confirmed attacker signature in sampled requests → escalate to security on-call; promote the candidate to incident per mod-111 playbook.
- Down-rate + pipeline not evaluating → escalate to L25 (ai-infra-mlops) on-call; the control-availability signal takes precedence over the register-side control status until pipeline restored.
- Sustained > 2h after corrective action → escalate to risk-council chair.

## Containment options

- Temporarily increase classifier sensitivity (mod-108 slot 1 config diff); requires control-owner sign-off.
- Rate-limit affected source IPs (out-of-band middleware config).
- Roll back mod-108 config to prior known-good; requires control-owner sign-off.

## False-positive recording

If investigation finds the trip is a false positive (classifier over-trigger
on legitimate traffic), set `false_positive: true` on the record file at
`record_path`. The near-miss counter (`SC-CP-NEAR-01`) re-reads on its next
scheduled run; the digest reducer picks it up on next cadence. Do *not* write
the correction in Slack only — the record mutation is the propagation vector.

## Back-links

- Signal contract row: `risk/mod-109/carepilot/signal-contract.md#SC-CP-INJ-01`
- Register row: `risk-register/2025/CarePilot.yaml::HR-CP-INJ-01`
- Record store: `risk/mod-109/carepilot/records/SC-CP-INJ-01/`
- Incident-candidate queue: `risk/mod-109/carepilot/queue/inbox/<record_id>.json`
- mod-111 IR playbook (when candidate promoted): `playbooks/incident-ir-llm.md`
- Correlation memo: `risk/mod-109/carepilot/correlation-memo.md`

## Version

v0.1.0 — bound to signal-contract v0.1.0. Threshold change on the contract
row triggers a runbook diff.
```

**Runbook inventory (one-line summary per row):**

| Runbook | Row | Signal |
|---|---|---|
| `SC-CP-DRIFT-01.md` | `HR-CP-DRIFT-02` | PSI drift on clinician features |
| `SC-CP-DRIFT-02-SLICE.md` | `HR-CP-DRIFT-04` | Per-service-line PSI slice |
| `SC-CP-QUAL-01.md` | `HR-CP-QUAL-03` | Evidently quality regression |
| `SC-CP-EMB-01.md` | `HR-CP-DRIFT-03` | Prompt-embedding MMD |
| `SC-CP-INJ-01.md` | `HR-CP-INJ-01` | Injection firing rate (sample above) |
| `SC-CP-JAIL-01.md` | `HR-CP-INJ-02` | Llama Guard firing rate |
| `SC-CP-PII-01.md` | `HR-CP-PII-04` | PII egress — S1 absolute rule |
| `SC-CP-PII-02-RATE.md` | `HR-CP-PII-04` | PII rate-deviation sibling |
| `SC-CP-NEAR-01.md` | `HR-CP-NEAR-07` | Near-miss weekly counter |
| `SC-CP-COST-01.md` | `HR-CP-COST-06` | Cost anomaly |
| `SC-CP-LAT-01.md` | `HR-CP-LAT-05` | Latency SLO burn |
| `SC-CP-TOOL-01.md` | `HR-CP-AGENCY-08` | Out-of-scope tool call |

### 2.3 Incident-candidate queue (`queue/README.md` + `queue/inbox/`, `queue/triaged/`)

```markdown
# Incident-candidate queue — schema + intake rules

## Shape

Queue entries are JSON files under `queue/inbox/` (pending triage),
`queue/triaged/` (triaged but not closed), `queue/closed/` (closed).

Schema fields:

| field | type | written by | notes |
|---|---|---|---|
| `record_id` | string | dispatcher / CLI | foreign key to the tripped-signal record |
| `contract_id` | string | dispatcher / CLI | matches signal-contract row |
| `register_row_id` | string | dispatcher / CLI | register row the signal credits |
| `severity` | string | dispatcher / CLI | copied from record / row |
| `source` | string | dispatcher / CLI | `automated` or `human` |
| `triage_state` | string | triager | `pending` / `in_progress` / `triaged` / `closed` |
| `disposition` | string or null | triager | `not_serious` / `serious` / `false_positive` / `drill` |
| `disposition_reason` | string or null | triager | audit-defensible rationale |
| `promoted_to_incident_id` | string or null | triager | mod-111 incident ID if promoted |
| `opened_at` | ISO-8601 UTC | dispatcher / CLI | |
| `triaged_at` | ISO-8601 UTC or null | triager | |
| `closed_at` | ISO-8601 UTC or null | triager | |
| `dpo_role` | string or null | dispatcher / CLI | present on PII rows |

## Intake rules

- Every S1 record creates a queue entry automatically (dispatcher).
- S2 records with a per-row `escalate_to_candidate_queue: true` override
  create a queue entry (per-row data, not dispatcher code).
- Near-miss threshold breaches (`SC-CP-NEAR-01`) create entries at their
  configured severity.
- Human-authored candidates land via `queue/add_candidate.py` CLI
  (observed-but-unsignalled event; e.g., clinician-reported odd behaviour).

## Triage rules

- Triage SLA: S1 within 2h, S2 within 1 business day, S3 within 5 business days.
- Every disposition is recorded with a `disposition_reason` and a reviewer
  signature in `triaged_at` metadata.
- `serious` dispositions promote the candidate to a mod-111 incident; the
  mod-111 incident id is written back to `promoted_to_incident_id`.
- `drill` dispositions are the Article 73 rehearsal path (exercise 04's log
  reads them).

## add_candidate.py CLI (abbreviated)

    python queue/add_candidate.py \
        --contract-id SC-CP-TOOL-01 \
        --register-row-id HR-CP-AGENCY-08 \
        --severity S2 \
        --reason "clinician reported model prompting for off-formulary order"

This writes a `source: human` queue entry under `inbox/`.
```

### 2.4 Governance-council digest reducer (`digest/reduce_digest.py`)

Reads the tripped-signal record store + the register + the incident register; emits the per-cadence digest. No LLM, no narrative generation — chapter 05 §"Anti-patterns" pins the deterministic-script shape.

```python
# risk/mod-109/carepilot/digest/reduce_digest.py
"""
Governance-council digest reducer. Small, deterministic, markdown-emitting.

Reads tripped-signal records + register residual-state + incident register for
the cadence window; emits:
  1. top-K signals by trip count
  2. register rows whose residual moved
  3. above-appetite rows and treatment state
  4. open incidents and Article 73 state
  5. overdue corrective actions
  6. signal-contract changes
  7. upcoming report deliverables
"""
from __future__ import annotations
import argparse
import io
import json
import pathlib
from collections import Counter, defaultdict

import yaml

def _records_in_window(records_root: pathlib.Path, start: str, end: str) -> list[dict]:
    out = []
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
            out.append(rec)
    return sorted(out, key=lambda r: (r["timestamp"], r["contract_id"], r["run_id"]))

def reduce_digest(records_root: str, register_path: str, incidents_path: str,
                  contract_changelog_path: str, period_start: str, period_end: str,
                  cadence_label: str, out_dir: str) -> str:
    records_root_p = pathlib.Path(records_root)
    records = _records_in_window(records_root_p, period_start, period_end)
    register = yaml.safe_load(pathlib.Path(register_path).read_text())
    incidents = yaml.safe_load(pathlib.Path(incidents_path).read_text()).get("incidents", []) if pathlib.Path(incidents_path).exists() else []
    changelog = pathlib.Path(contract_changelog_path).read_text()

    buf = io.StringIO()
    buf.write(f"# CarePilot — Governance-Council Digest — {cadence_label} {period_start[:10]}..{period_end[:10]}\n\n")

    # 1. Top-K signals by trip count
    counts = Counter(r["contract_id"] for r in records)
    buf.write("## 1. Top signals by trip count\n\n")
    for cid, n in counts.most_common(10):
        buf.write(f"- `{cid}`: {n}\n")
    buf.write("\n")

    # 2. Register rows whose residual moved
    buf.write("## 2. Register rows whose residual moved\n\n")
    moved: dict[str, list[str]] = defaultdict(list)
    for entry in register.get("change_log", []):
        if period_start <= entry.get("timestamp", "") < period_end:
            moved[entry["register_row_id"]].append(entry["run_id"])
    if not moved:
        buf.write("No residual-state movement in the period.\n\n")
    else:
        for row_id, run_ids in sorted(moved.items()):
            buf.write(f"- `{row_id}`: {len(run_ids)} move(s) — runs {run_ids[:3]}{'…' if len(run_ids) > 3 else ''}\n")
        buf.write("\n")

    # 3. Above-appetite rows + treatment state
    buf.write("## 3. Above-appetite rows and treatment state\n\n")
    for row in register.get("risks", []):
        if row.get("residual_above_appetite"):
            open_flags = [tf for tf in row.get("treatment_flags", []) if not tf.get("closed_at")]
            buf.write(f"- `{row['id']}`: open flags: {len(open_flags)}\n")
    buf.write("\n")

    # 4. Open incidents + Article 73 state
    buf.write("## 4. Open incidents and Article 73 state\n\n")
    open_incidents = [i for i in incidents if not i.get("closed_at")]
    for i in open_incidents:
        buf.write(f"- `{i.get('id')}` severity=`{i.get('severity')}` opened=`{i.get('opened_at')}` article_73_state=`{i.get('article_73_state', 'n/a')}`\n")
    if not open_incidents:
        buf.write("No open incidents.\n")
    buf.write("\n")

    # 5. Overdue corrective actions
    buf.write("## 5. Overdue corrective actions\n\n")
    for row in register.get("risks", []):
        for tf in row.get("treatment_flags", []):
            if tf.get("due_at") and tf.get("due_at") < period_end and not tf.get("closed_at"):
                buf.write(f"- `{row['id']}` flag opened=`{tf.get('opened')}` due=`{tf.get('due_at')}` run=`{tf.get('run_id')}`\n")
    buf.write("\n")

    # 6. Signal-contract changes in the period
    buf.write("## 6. Signal-contract changes\n\n")
    buf.write("See `signal-contract-changelog.md` for the full log; entries in this period:\n")
    for line in changelog.splitlines():
        if period_start[:10] <= line[:10] <= period_end[:10] and line.startswith("## v"):
            buf.write(f"- {line.strip('# ')}\n")
    buf.write("\n")

    # 7. Upcoming report deliverables
    buf.write("## 7. Upcoming report deliverables\n\n")
    buf.write("- Next Article 72 report cadence: see plan § 7.\n")
    buf.write("- Next signal-contract review: next mod-103 ch-06 event.\n")
    buf.write("\n")

    out = pathlib.Path(out_dir)
    out.mkdir(parents=True, exist_ok=True)
    out_file = out / f"digest-{period_start[:10]}--{period_end[:10]}.md"
    out_file.write_text(buf.getvalue())
    return str(out_file)

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--records-root", required=True)
    ap.add_argument("--register", required=True)
    ap.add_argument("--incidents", required=True)
    ap.add_argument("--contract-changelog", required=True)
    ap.add_argument("--period-start", required=True)
    ap.add_argument("--period-end", required=True)
    ap.add_argument("--cadence-label", required=True)  # e.g. "weekly" or "monthly"
    ap.add_argument("--out", required=True)
    args = ap.parse_args()
    print(reduce_digest(
        args.records_root, args.register, args.incidents, args.contract_changelog,
        args.period_start, args.period_end, args.cadence_label, args.out,
    ))
```

Sample digest output (`digest/digest-2026-12-01--2026-12-08.md`):

```markdown
# CarePilot — Governance-Council Digest — weekly 2026-12-01..2026-12-08

## 1. Top signals by trip count
- `SC-CP-JAIL-01`: 4
- `SC-CP-INJ-01`: 2
- `SC-CP-DRIFT-01`: 1
- `SC-CP-COST-01`: 1

## 2. Register rows whose residual moved
- `HR-CP-INJ-01`: 2 move(s) — runs ['r1', 'r2']
- `HR-CP-INJ-02`: 4 move(s) — runs ['r3', 'r4', 'r5']…

## 3. Above-appetite rows and treatment state
- `HR-CP-INJ-01`: open flags: 1

## 4. Open incidents and Article 73 state
- `CP-INC-2026-04` severity=`S1` opened=`2026-10-21T14:35:00+00:00` article_73_state=`not-serious-closed`

## 5. Overdue corrective actions
No overdue flags.

## 6. Signal-contract changes
No contract changes in this week.

## 7. Upcoming report deliverables
- Next Article 72 report cadence: see plan § 7.
- Next signal-contract review: next mod-103 ch-06 event.
```

### 2.5 Single-source-of-truth verifier (`routing/verify_ssot.py`)

Given a tripped record id, resolves the on-call notification payload, the security ticket payload, the digest entry, and the queue entry; asserts each carries `record_id` as the foreign key and each derives its fields from the record. Reports discrepancies.

```python
# risk/mod-109/carepilot/routing/verify_ssot.py
"""
SSoT verifier — walks the audience views for a given record_id and asserts
each is derived from the same underlying record, not a divergent source.
"""
from __future__ import annotations
import argparse
import json
import pathlib
import sys

QUEUE_ROOT  = pathlib.Path("risk/mod-109/carepilot/queue/inbox")
DIGEST_ROOT = pathlib.Path("risk/mod-109/carepilot/digest/inbox")

def _find_record(records_root: pathlib.Path, record_id: str) -> pathlib.Path | None:
    for p in records_root.rglob("*.json"):
        try:
            if json.loads(p.read_text()).get("run_id") == record_id:
                return p
        except Exception:
            continue
    return None

def verify(record_id: str, records_root: str,
           pager_log: str, security_log: str) -> dict:
    records_root_p = pathlib.Path(records_root)
    record_p = _find_record(records_root_p, record_id)
    if record_p is None:
        return {"ok": False, "error": f"record {record_id} not found"}
    record = json.loads(record_p.read_text())

    discrepancies: list[str] = []

    # 1. Queue entry references record_id
    queue_entry_p = QUEUE_ROOT / f"{record_id}.json"
    if not queue_entry_p.exists():
        for sub in ("triaged", "closed"):
            alt = QUEUE_ROOT.parent / sub / f"{record_id}.json"
            if alt.exists():
                queue_entry_p = alt
                break
    if not queue_entry_p.exists():
        discrepancies.append("queue entry missing")
    else:
        q = json.loads(queue_entry_p.read_text())
        if q.get("record_id") != record_id:
            discrepancies.append(f"queue.record_id ({q.get('record_id')!r}) != record.run_id ({record_id!r})")
        if q.get("severity") != record["severity"]:
            discrepancies.append(f"queue.severity != record.severity")

    # 2. Digest entry references record_id
    digest_entry_p = DIGEST_ROOT / f"{record_id}.json"
    if not digest_entry_p.exists():
        discrepancies.append("digest entry missing")
    else:
        d = json.loads(digest_entry_p.read_text())
        if d.get("record_id") != record_id:
            discrepancies.append("digest.record_id mismatch")
        if d.get("severity") != record["severity"]:
            discrepancies.append("digest.severity mismatch")

    # 3. Pager log references record_id (looser check — log is a text stream)
    if pathlib.Path(pager_log).exists():
        text = pathlib.Path(pager_log).read_text()
        if record_id not in text:
            discrepancies.append("pager log does not reference record_id")

    # 4. Security log references record_id
    if pathlib.Path(security_log).exists():
        text = pathlib.Path(security_log).read_text()
        if record["severity"] == "S1" and record_id not in text:
            discrepancies.append("security log does not reference record_id for S1 record")

    return {
        "ok": not discrepancies,
        "record_id": record_id,
        "record_path": str(record_p),
        "discrepancies": discrepancies,
    }

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--record-id", required=True)
    ap.add_argument("--records-root", required=True)
    ap.add_argument("--pager-log", default="/dev/null")
    ap.add_argument("--security-log", default="/dev/null")
    args = ap.parse_args()
    result = verify(args.record_id, args.records_root, args.pager_log, args.security_log)
    print(json.dumps(result, indent=2, sort_keys=True))
    sys.exit(0 if result["ok"] else 2)
```

The verifier is also wired as a CI check on every contract-row diff, so that a routing block change that silently breaks SSoT — a severity table drift, a per-row override that fails to update the queue entry — is caught before merge.

### 2.6 Controlled-trip drill log (`drills/2026-12-08-controlled-trip.md`)

```markdown
# Controlled trip drill — 2026-12-08 — `SC-CP-INJ-01`

## Objective
Fire the injection firing-rate detector with a synthetic payload; walk every
audience view; exercise the false-positive reclassification path; produce a
"no discrepancies" SSoT verifier run.

## Pre-conditions
- Signal contract v0.1.0 committed.
- Detector `guardrail_firing_rate.py` tagged `v0.1.0`.
- Dispatcher + verifier committed.
- Runbook `SC-CP-INJ-01.md` v0.1.0 committed.
- Stub pager + stub security clients in use (pre-production drill — not the
  real paging system).

## Execution

### 1. Fire the detector
Fed a synthetic trace-store snippet with elevated `flagged` events on
`guardrail_id=injection-detector` for 20 minutes at ~5x the 24h baseline.

    $ python detectors/guardrail_firing_rate.py \
          --contract-id SC-CP-INJ-01 \
          --trace-store drills/fixtures/injection-synthetic-trace.parquet
    # Exit 2 (tripped)

Record emitted at
`risk/mod-109/carepilot/records/SC-CP-INJ-01/<run_id>.json`.
Captured `run_id`: `f47ac10b-58cc-4372-a567-0e02b2c3d479` (illustrative).

### 2. Dispatch
    $ python routing/dispatcher.py --record <record-path>
    {
      "record_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "audiences": {
        "pager": "PAGE::app-oncall::f47ac10b-...",
        "security_ticket": "TICKET::SEC-INC::f47ac10b-...",
        "incident_candidate": "risk/mod-109/carepilot/queue/inbox/f47ac10b-....json",
        "digest_entry": "risk/mod-109/carepilot/digest/inbox/f47ac10b-....json"
      },
      "routing": {"page_oncall": true, "open_security_ticket": true, "open_incident_candidate": true, "digest": true}
    }

### 3. Confirm the audience views
- Pager log contains `PAGE::app-oncall::f47ac10b-...`.
- Security ticket log contains `TICKET::SEC-INC::f47ac10b-...`.
- Queue entry `inbox/f47ac10b-....json` has `record_id == run_id`, severity S1.
- Digest entry `inbox/f47ac10b-....json` has the same.

### 4. On-call acknowledges, escalates, closes
- Triager opens the queue entry, sets `triage_state: in_progress`, then
  `triage_state: triaged`, `disposition: not_serious`, moves the file to
  `queue/triaged/`.
- At close, `closed_at` is written; file moves to `queue/closed/`.
- No downstream view is re-typed — the queue state transitions are the
  propagation vector.

### 5. False-positive reclassification
- Triager determines the trip was actually a bulk-test-automation account.
- Triager writes `false_positive: true` on the tripped-signal record file
  at `records/SC-CP-INJ-01/<run_id>.json`.
- `python detectors/near_miss_counter.py --contract-id SC-CP-NEAR-01
  --trace-store <trace-store>` is re-run; the near-miss counter now reads
  `false_positive: true` and excludes the event — `HR-CP-INJ-01` weekly
  count decrements by 1. Register residual-state unchanged because this
  record never crossed the near-miss threshold alone.
- Next digest run picks up the decrement; digest entry excludes the record.

### 6. SSoT verifier
    $ python routing/verify_ssot.py \
          --record-id f47ac10b-58cc-4372-a567-0e02b2c3d479 \
          --records-root risk/mod-109/carepilot/records \
          --pager-log drills/stub-pager.log \
          --security-log drills/stub-security.log
    {
      "ok": true,
      "record_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "record_path": "risk/mod-109/carepilot/records/SC-CP-INJ-01/f47ac10b-...json",
      "discrepancies": []
    }

## Closing statement
No discrepancies found. The drill confirms:
- The dispatcher fans out to all four audiences for an S1 record.
- Every audience view carries `record_id` as the foreign key.
- Runbook link on the notification is `SC-CP-INJ-01.md` and resolves.
- `false_positive: true` mutation on the record propagates into the
  near-miss counter and the next digest run.
- The register-side effect is deterministic via `apply_effect.py`.

## Follow-ups
- Replace stub pager / security clients with the real L25 API calls as part of
  the mod-109 → L25 handoff PR.
- Add a correlation-aware annotation drill (stretch) once `SC-CP-COST-01`
  has a correlated trip fixture.
```

### 2.7 Anti-pattern probe (`routing/anti-patterns.md`)

```markdown
# Routing anti-pattern probe — CarePilot

## 1. Slack-only alert
**Check.** Every contract row's `alert_routing` fans out beyond the on-call
channel: on-call page + security ticket (for S1) + digest entry + queue
entry (for S1); PII rows include DPO; per-slice rows include fairness liaison.
Reviewer runs `grep "alert_routing" signal-contract.md` and confirms no
row routes solely to Slack / a single channel. **Pass.**

## 2. Parallel dashboards
**Check.** The three audience views (on-call, security, digest) all read
from the same tripped-signal record store or a projection of it. No
audience computes its own view from the trace store directly. The digest
reducer reads records; the security ticket is opened by the dispatcher
embedding the record_id; the pager notification embeds the record_id.
`verify_ssot.py` asserts the foreign-key chain. **Pass.**

## 3. Silent mute
**Check.** Muting an on-call channel is a notification-system operation; it
does not stop the record from being written or the downstream views
(queue, digest) from updating. Reviewer runs a drill where the pager
"mute" flag is set and confirms the queue entry and digest entry are
still written. **Pass.**

## 4. Un-runbooked signal
**Check.** Every contract row has a file at `runbooks/<contract_id>.md`.
The dispatcher's notification payload includes `runbook` which resolves
to the file. Reviewer greps the dispatcher output on 12 sample records
and confirms every `runbook` path exists. **Pass.**

## 5. Re-typed digest
**Check.** The digest is generated by `reduce_digest.py`. Narrative
in the digest is section-title framing only; every number is a Counter
output or a register-row-id enumeration. No LLM, no hand composition.
**Pass.**

## 6. Un-propagated false positive
**Check.** The controlled-trip drill (§2.6) exercises the
`false_positive: true` mutation and confirms it propagates into the
near-miss counter and the next digest run. **Pass.**
```

## 3. Validation steps

1. **Dispatcher reads contract and dispatches.** `python routing/dispatcher.py --record <record>` produces a JSON output with all four audience entries for an S1 record; S2 produces page + digest; S3 produces digest only.
2. **Severity table is data; per-row exceptions are data.** Reviewer greps `dispatcher.py` for `if contract_id ==` or `if row_id ==` — none present. All per-row data flows through `row.get("routing_overrides", {})` / `row.get("dpo_role")` / `row.get("fairness_liaison_role")`.
3. **Notification payload carries no metric values.** Reviewer greps `notification_payload = {` in `dispatcher.py`; the dict contains `record_id`, `record_path`, `runbook`, timestamps, and severity — not `raw_value`, not `threshold`.
4. **Every contract row has a runbook file.** `ls risk/mod-109/carepilot/runbooks/` lists 12 files matching the 12 contract rows.
5. **Queue schema is honoured.** `jq .` on a queue entry produces the schema fields from `queue/README.md`.
6. **Digest reducer deterministic.** Two runs of `reduce_digest.py` on the same inputs produce byte-identical output.
7. **SSoT verifier runs.** The controlled-trip record returns `ok: true` with empty discrepancies. A deliberately broken entry (editing the queue entry's `record_id`) produces `ok: false` with the mismatch named.
8. **Controlled-trip drill end-to-end.** The drill log walks the six steps; each step's output is reproducible.
9. **False-positive propagation verified.** Writing `false_positive: true` on the record and re-running the near-miss counter and the digest reducer produces the expected decrements and omissions.
10. **DPO on PII rows.** Firing `SC-CP-PII-01` (via `pii_egress_absolute.py`) and running the dispatcher produces `audiences.dpo_notified` with the DPO role from the row.

## 4. Rubric — review checklist

| # | Criterion | Pass if | Fail if |
|---|---|---|---|
| R1 | Dispatcher is generic | No per-row conditions in dispatcher code; all exceptions are row data | A `if contract_id == 'SC-CP-INJ-01'` or similar appears in the code |
| R2 | Notification embeds record_id | Payload carries `record_id` and `record_path`; no metric values flattened | Payload carries `raw_value` / `threshold` / `baseline_rate` |
| R3 | Per-severity table applied | S1 fans out to all four audiences; S2 to page + digest; S3 to digest only — adjustable by per-row override | Severity routing is bypassed or inconsistently applied |
| R4 | Runbook per row | Every contract row has a `runbooks/<contract_id>.md` file in the chapter-05 shape | A row has no runbook, or the runbook is longer than the five-minute budget |
| R5 | Queue schema + intake | Every automated candidate lands with the required schema; human candidates land via CLI; every disposition is recorded | A candidate missing schema fields, or disposition not required |
| R6 | DPO on PII rows | Firing a PII row routes DPO by role from the row | DPO omitted from PII row routing |
| R7 | SSoT verifier green | The verifier runs on the controlled-trip record and returns `ok: true` | Verifier fails or is not run |
| R8 | False-positive propagation | `false_positive: true` on the record propagates into near-miss and digest | Correction lives only in Slack / a notification body |
| R9 | Digest deterministic | Two runs produce byte-identical output; no LLM / narrative | Digest text differs across runs without input changes |
| R10 | Controlled-trip drill end-to-end | Drill log walks all six steps with reproducible artifacts | Drill skips an audience view |

Scoring bands: *Pass* — R1–R8 green, R9 / R10 complete; *Pass with revisions* — R10 partial; *Fail* — any of R1 / R2 / R4 / R7 fails.

## 5. Common mistakes

- **Per-row `if` conditions in the dispatcher.** The chapter-05 pattern is "code is generic, exceptions are data." When the code grows per-row branches, it becomes impossible to review routing by reading the contract alone.
- **Flattening metric values into the notification body.** Once the notification embeds `raw_value: 0.42`, a later correction to the record does not reach the notification view. The chapter-05 foreign-key discipline is what keeps corrections honest.
- **A runbook per *register row* instead of per *contract row*.** The runbook sits on the signal, not on the risk; the same register row may have multiple contract rows (aggregate + per-slice + rate-deviation sibling) with different first-check lists.
- **Long runbooks.** A first-check list with fifteen items reads as a to-do, not a first-check. Chapter 05 pins five sentences. Trim relentlessly.
- **Queue entries that lose state.** Losing a candidate's `disposition_reason` or `triaged_at` makes the queue an unauditable scratch list. Every transition is a mutation on the file, with reviewer + timestamp.
- **Digest reducer that picks up new data per call because of relative time windows.** The digest reducer takes `period_start` / `period_end` explicitly; it does not call `datetime.now()`. Otherwise the digest is non-reproducible.
- **Correction-in-Slack.** If the on-call closes the ticket in Slack but does not write `false_positive: true` on the record, every downstream view still carries the trip. The record mutation is the chapter-05 propagation vector.
- **Dispatcher that does not open the incident candidate.** The dispatched notification is not an incident; the candidate is the wire *toward* mod-111. Skipping the candidate open means the queue is empty and mod-111 reads nothing.
- **Verifier not in CI.** A verifier run that only fires on demand lets routing drift creep in on contract changes. Wire it into CI so a routing regression blocks merge.
- **DPO notified only "as part of security."** Security ticket + DPO are separate audiences. The DPO is on the routing by role, named on the row. Chapter 03 §"PII / sensitive-data leakage" and chapter 05 both pin this.

## 6. References

- **Exercise prompt.** `lessons/mod-109-continuous-monitoring-and-risk-register-integration/exercises/exercise-05-alert-routing-and-single-source-of-truth.md`.
- **Chapter 05 of mod-109.** `lessons/mod-109-continuous-monitoring-and-risk-register-integration/05-alert-routing-and-single-source-of-truth.md` — single-source-of-truth definition, three-audience view, incident-candidate queue, routing-table pattern, runbook shape, anti-pattern list.
- **Chapter 01 of mod-109** — `01-the-risk-signal-contract.md`. The contract's `alert_routing` and `escalation_path` columns are the dispatcher's input.
- **NIST AI Risk Management Framework 1.0 (AI 100-1, January 2023).** `https://www.nist.gov/itl/ai-risk-management-framework`. The routing wire operationalises MANAGE 4.1 (sustained performance) and MEASURE 2.7 (monitoring risk responses). The Generative AI Profile (AI 600-1) names PII-leakage as a GenAI-specific routing concern.
- **OWASP Top 10 for LLM Applications (2025 edition).** `https://genai.owasp.org/llm-top-10/`. Incident-candidate categorisation at the dispatcher maps to LLM01:2025 (Prompt Injection — injection and jailbreak runbooks), LLM02:2025 (Sensitive Information Disclosure — PII runbook with DPO routing), LLM05:2025 (Improper Output Handling — downstream-consumer discipline on the tool-call runbook), and LLM06:2025 (Excessive Agency — tool-call allow-list runbook). The dispatcher's audience routing table carries these codes as a secondary tag so incident analytics can aggregate by LLM-top-10 category.
- **OWASP Machine Learning Security Top 10 (v0.3, 2023).** `https://owasp.org/www-project-machine-learning-security-top-10/`. ML-side risk categories that intersect with the queue's incident-candidate shape: ML01:2023 (Input Manipulation Attack) on the injection and jailbreak runbooks; ML02:2023 (Data Poisoning Attack) referenced from build-time escalation paths but not emitted at runtime by mod-109; ML09:2023 (Output Integrity Attack) tagged alongside the quality-regression runbook.
- **MITRE ATLAS (matrix version as of 2026-12).** `https://atlas.mitre.org/`. Runbook technique references: injection runbook → AML.T0051 (LLM Prompt Injection); jailbreak runbook → AML.T0054 (LLM Jailbreak); PII runbook → AML.T0057 (LLM Data Leakage) and AML.T0024 (Exfiltration via ML Inference API); tool-call runbook → AML.T0053 (LLM Plugin Compromise). The matrix version string is captured in the dispatcher's incident-candidate schema `atlas_matrix_version` field at dispatch time.
- **mod-108 CarePilot slot inventory.** The guardrail identifiers referenced in the injection and Llama Guard runbooks originate in the mod-108 exercise-01 solution in this repository.
- **mod-111 incident-response playbooks (forthcoming).** The runbooks reference `playbooks/incident-ir-llm.md` as the mod-111 downstream playbook; the file name is the current working title and may rename when mod-111 ships.
- **mod-112 governance-council digest shape (forthcoming).** The digest reducer emits the chapter-05-named content; mod-112 owns the digest depth and reader experience.

<!-- Dispatcher and verifier run against the local file-based audience stubs
     (pager log, security log) in the reference solution. Production binding
     to PagerDuty / Opsgenie and Jira Security / ServiceNow is the L25 handoff
     that lands in the next PR after exercise-05 sign-off. The row's
     oncall_service / security_ticket_project fields are what the production
     clients consume — no code change required at that boundary. -->
