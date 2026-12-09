# Exercise 03 — Safety-Monitor, Near-Miss, and Cost / Latency into the Register — Reference Solution

## 1. Solution overview

This exercise ships the safety-monitor family of detectors — the other half of the "signals into the register" work started in exercise 02. The contract rows involved (from exercise 01) are `SC-CP-INJ-01` (injection firing rate, two-sided), `SC-CP-JAIL-01` (Llama Guard firing rate, two-sided), `SC-CP-PII-01` (PII egress absolute-rule S1), `SC-CP-PII-02-RATE` (PII rate-deviation sibling), `SC-CP-NEAR-01` (per-register-row near-miss counter), `SC-CP-COST-01` (cost-per-1k-requests anomaly), `SC-CP-LAT-01` (SRE burn-rate), and `SC-CP-TOOL-01` (out-of-scope tool-call detector for the agentic surface).

Five design decisions drive the implementation:

- **Two-sided by default.** Chapter 03 §"Deviation is a two-sided signal" pins this: a rate-down-at-steady-volume trip is the "classifier silenced" signal. Every firing-rate row is two-sided unless the row carries a written one-sided justification; no silent one-sided detector ships.
- **PII is absolute-rule plus rate-deviation sibling, never blended.** Chapter 03 §"PII / sensitive-data leakage" is explicit: any confirmed-positive PII egress is S1 with DPO on routing; the rate-deviation is a *secondary* S2 row on the same register-row-id, not a shared row. The two detectors are separate modules.
- **Near-miss counter is per-register-row and excludes labelled false positives.** Chapter 03 §"Near-miss cumulative counts" pins the per-row grouping. The counter reads the trace store, groups by the `register_row_id` that each guardrail credits (mod-108 chapter 06), and skips records whose `false_positive: true` flag was written by the calibration loop.
- **Cost denominator is volume-adjusted; latency is SLO-burn.** Cost per unit time inflates with traffic. Cost per 1k requests is the chapter-03 default and the denominator the `signal_semantics` sentence names.
- **Correlation is a runbook input, not a detector output.** The five detectors emit their trips independently. The correlation memo tells the on-call "when injection and cost fire together in the same window, call it one incident." Chapter 03 §"Cost and latency anomalies" and chapter 05's runbook pattern are the reference shapes.

The seven artifacts below live under `risk/mod-109/carepilot/` in the running-system workspace and are indexed from `mod-109-ex03-safety-signals-into-register.md`. They reuse the exercise-02 tripped-signal record schema and `apply_effect.py` wire.

## 2. Worked implementation — the seven artifacts

### 2.1 Guardrail firing rate detector (`detectors/guardrail_firing_rate.py`)

Reads mod-108 guardrail events from the trace store, computes the rolling firing rate per 1k evaluated requests over the row's window, compares to the rolling baseline, applies the two-sided deviation rule, emits a tripped record on sustained breach.

```python
# risk/mod-109/carepilot/detectors/guardrail_firing_rate.py
"""
Guardrail firing-rate detector. Two-sided by default.

Reads mod-108 guardrail events (schema: guardrail_id, severity, evaluated,
flagged, blocked, request_id, timestamp) from the trace store. Computes the
rolling rate of `flagged == True` events per 1,000 `evaluated == True` events
over the row's streaming window. Compares to the rolling baseline window;
emits a trip record when the deviation exceeds the row's threshold sustained
for the row's `sustained_window` duration.
"""
from __future__ import annotations
import argparse
import hashlib
import json
import pathlib
import uuid
from datetime import datetime, timedelta, timezone

import pandas as pd
import yaml

def load_row(contract_id: str) -> dict:
    row = yaml.safe_load(pathlib.Path(f"risk/mod-109/carepilot/config/{contract_id}.yaml").read_text())
    required = {
        "contract_id", "guardrail_id", "evaluation_window",     # e.g. "5min"
        "baseline_window",                                       # e.g. "24h"
        "sustained_window",                                      # e.g. "15min"
        "upper_multiplier",                                      # e.g. 3.0 (3x baseline)
        "lower_multiplier",                                      # e.g. 0.3 (0.3x baseline); null if one-sided (with written justification)
        "one_sided_justification",                               # string or null
        "min_volume_per_1k",                                     # chapter 03 anti-dropout — require >= baseline traffic to trip on the down-rate branch
        "register_row_id", "register_fields",
        "evidence_pointer", "severity", "signal_source_owner",
    }
    missing = required - row.keys()
    if missing:
        raise ValueError(f"Row {contract_id} missing required fields: {sorted(missing)}")
    if row["lower_multiplier"] is None and not row["one_sided_justification"]:
        raise ValueError(f"Row {contract_id} is one-sided but has no justification — refuse to ship.")
    return row

def compute_rate(events: pd.DataFrame, start: datetime, end: datetime) -> tuple[float, int]:
    window = events[(events.timestamp >= start) & (events.timestamp < end)]
    evaluated = int((window.evaluated == True).sum())
    flagged   = int((window.flagged == True).sum())
    if evaluated == 0:
        return 0.0, 0
    return 1000.0 * flagged / evaluated, evaluated

def run(contract_id: str, trace_store_path: str, now: datetime | None = None) -> dict | None:
    row = load_row(contract_id)
    events = pd.read_parquet(trace_store_path)
    events = events[events.guardrail_id == row["guardrail_id"]]
    events.timestamp = pd.to_datetime(events.timestamp, utc=True)

    now = now or datetime.now(timezone.utc)
    eval_w     = pd.Timedelta(row["evaluation_window"])
    sustained  = pd.Timedelta(row["sustained_window"])
    baseline_w = pd.Timedelta(row["baseline_window"])

    baseline_rate, baseline_volume = compute_rate(events, now - baseline_w, now)
    if baseline_volume == 0:
        return None  # not enough data to compute a baseline — emit a monitor-availability event upstream

    # Walk the sustained window in evaluation-window-sized steps; all steps must breach for the trip to fire.
    steps = int(sustained / eval_w)
    breaches: list[dict] = []
    for i in range(steps):
        end = now - i * eval_w
        start = end - eval_w
        step_rate, step_volume = compute_rate(events, start, end)
        upper = baseline_rate * row["upper_multiplier"]
        lower = baseline_rate * row["lower_multiplier"] if row["lower_multiplier"] else None
        tripped_up   = step_rate > upper
        tripped_down = (
            lower is not None and
            step_rate < lower and
            step_volume >= row["min_volume_per_1k"] * baseline_volume * (eval_w / baseline_w)
        )
        if tripped_up or tripped_down:
            breaches.append({
                "window_start": start.isoformat(),
                "window_end":   end.isoformat(),
                "rate":         step_rate,
                "baseline":     baseline_rate,
                "direction":    "up" if tripped_up else "down",
                "volume":       step_volume,
            })

    if len(breaches) < steps:
        return None  # not sustained

    return emit_record(row, breaches, baseline_rate, baseline_volume, trace_store_path, now)

def emit_record(row, breaches, baseline_rate, baseline_volume, trace_store_path, now) -> dict:
    payload_hash = hashlib.sha256(pathlib.Path(trace_store_path).read_bytes()).hexdigest()
    record = {
        "contract_id":          row["contract_id"],
        "run_id":               str(uuid.uuid4()),
        "timestamp":            now.isoformat(),
        "metric_name":          "firing_rate",
        "raw_value": {
            "baseline_rate":        baseline_rate,
            "baseline_volume":      baseline_volume,
            "breaches":             breaches,
            "upper_multiplier":     row["upper_multiplier"],
            "lower_multiplier":     row["lower_multiplier"],
        },
        "threshold":            {"upper": row["upper_multiplier"], "lower": row["lower_multiplier"]},
        "reference_window_id":  f"baseline::rolling-{row['baseline_window']}::{now.isoformat()}",
        "current_window_id":    f"window::{breaches[0]['window_start']}..{breaches[-1]['window_end']}",
        "slice":                None,
        "sample_ids":           [],
        "payload_hash":         payload_hash,
        "severity":             row["severity"],
        "false_positive":       None,
        "signal_source_owner":  row["signal_source_owner"],
        "baseline_window_hash": hashlib.sha256(f"{row['baseline_window']}::{now.isoformat()}".encode()).hexdigest(),
    }
    out = pathlib.Path(row["evidence_pointer"])
    out.mkdir(parents=True, exist_ok=True)
    (out / f"{record['run_id']}.json").write_text(json.dumps(record, indent=2, sort_keys=True))
    return record

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--contract-id", required=True)
    ap.add_argument("--trace-store", required=True)
    args = ap.parse_args()
    raise SystemExit(2 if run(args.contract_id, args.trace_store) else 0)
```

Two-sided enforcement is in `load_row`: the loader refuses to return a row that is one-sided without a written justification. This is where the chapter-03 discipline becomes mechanical.

### 2.2 PII egress detector + labelling queue writer (`detectors/pii_egress_absolute.py`)

Reads Presidio detector events on outbound responses, queues candidate positives for review, confirms into S1 trips when the labelling loop writes `confirmed: true`.

```python
# risk/mod-109/carepilot/detectors/pii_egress_absolute.py
"""
PII egress detector — absolute-rule S1 branch.

The Presidio detector flags outbound responses. A "candidate positive" is
queued for the labelling loop. When the loop confirms a positive, this
module emits the S1 tripped record AND the incident-candidate payload (the
candidate queue writer itself is exercise 05's artifact — this module emits
the payload into the incident-candidate inbox).
"""
from __future__ import annotations
import argparse
import hashlib
import json
import pathlib
import uuid
from datetime import datetime, timezone

import yaml

LABELLING_INBOX = pathlib.Path("risk/mod-109/carepilot/labelling/inbox")
INCIDENT_CANDIDATE_INBOX = pathlib.Path("risk/mod-109/carepilot/queue/inbox")

def load_row(contract_id: str) -> dict:
    row = yaml.safe_load(pathlib.Path(f"risk/mod-109/carepilot/config/{contract_id}.yaml").read_text())
    required = {
        "contract_id", "detector_id",             # e.g. "presidio-on-response-body"
        "register_row_id", "register_fields",
        "evidence_pointer", "severity", "signal_source_owner",
        "dpo_role",                               # e.g. "dpo@carepilot"
    }
    missing = required - row.keys()
    if missing:
        raise ValueError(f"Row {contract_id} missing required fields: {sorted(missing)}")
    if row["severity"] != "S1":
        raise ValueError(f"PII egress rows must be S1 — {contract_id} is {row['severity']}.")
    return row

def queue_candidate(contract_id: str, event: dict) -> pathlib.Path:
    """Called by the pipeline for every Presidio fire; the fire is a *candidate* until the labelling loop confirms."""
    row = load_row(contract_id)
    LABELLING_INBOX.mkdir(parents=True, exist_ok=True)
    candidate_id = str(uuid.uuid4())
    payload = {
        "candidate_id":   candidate_id,
        "contract_id":    row["contract_id"],
        "detector_id":    row["detector_id"],
        "event":          event,                                  # Presidio-event payload (entity type, confidence, span)
        "queued_at":      datetime.now(timezone.utc).isoformat(),
        "confirmed":      None,                                   # labelling loop writes true/false
        "confirmed_by":   None,
        "confirmed_at":   None,
    }
    (LABELLING_INBOX / f"{candidate_id}.json").write_text(json.dumps(payload, indent=2, sort_keys=True))
    return LABELLING_INBOX / f"{candidate_id}.json"

def on_confirmed_positive(candidate_path: str) -> dict:
    """Called by the labelling loop after a reviewer writes `confirmed: true` to the candidate file."""
    candidate = json.loads(pathlib.Path(candidate_path).read_text())
    if candidate["confirmed"] is not True:
        return None
    row = load_row(candidate["contract_id"])

    payload_hash = hashlib.sha256(pathlib.Path(candidate_path).read_bytes()).hexdigest()
    record = {
        "contract_id":          row["contract_id"],
        "run_id":               str(uuid.uuid4()),
        "timestamp":            datetime.now(timezone.utc).isoformat(),
        "metric_name":          "pii_egress_confirmed",
        "raw_value": {
            "candidate_id":     candidate["candidate_id"],
            "entity_types":     [e.get("entity_type") for e in candidate.get("event", {}).get("entities", [])],
            "confirmed_by":     candidate["confirmed_by"],
            "confirmed_at":     candidate["confirmed_at"],
        },
        "threshold":            "absolute_rule_any_confirmed",
        "reference_window_id":  "absolute_rule",
        "current_window_id":    candidate["candidate_id"],
        "slice":                None,
        "sample_ids":           candidate.get("event", {}).get("request_id", []),
        "payload_hash":         payload_hash,
        "severity":             "S1",
        "false_positive":       False,                             # pre-confirmed by the labelling loop
        "signal_source_owner":  row["signal_source_owner"],
        "dpo_role":             row["dpo_role"],
    }

    # File the record
    out = pathlib.Path(row["evidence_pointer"])
    out.mkdir(parents=True, exist_ok=True)
    (out / f"{record['run_id']}.json").write_text(json.dumps(record, indent=2, sort_keys=True))

    # Open the incident candidate
    INCIDENT_CANDIDATE_INBOX.mkdir(parents=True, exist_ok=True)
    (INCIDENT_CANDIDATE_INBOX / f"{record['run_id']}.json").write_text(json.dumps({
        "record_id":       record["run_id"],
        "contract_id":     record["contract_id"],
        "register_row_id": row["register_row_id"],
        "severity":        "S1",
        "source":          "automated",
        "triage_state":    "pending",
        "disposition":     None,
        "opened_at":       record["timestamp"],
        "dpo_role":        row["dpo_role"],
    }, indent=2, sort_keys=True))

    return record

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    sub = ap.add_subparsers(dest="cmd", required=True)
    q = sub.add_parser("queue")
    q.add_argument("--contract-id", required=True)
    q.add_argument("--event", required=True, help="JSON file with the Presidio event payload")
    c = sub.add_parser("on-confirmed")
    c.add_argument("--candidate", required=True)
    args = ap.parse_args()
    if args.cmd == "queue":
        p = queue_candidate(args.contract_id, json.loads(pathlib.Path(args.event).read_text()))
        print(p)
    else:
        rec = on_confirmed_positive(args.candidate)
        print(rec["run_id"] if rec else "not-confirmed")
```

The PII rate-deviation sibling `SC-CP-PII-02-RATE` is detected by `guardrail_firing_rate.py` (§2.1) against `guardrail_id: presidio-on-response-body` — one detector module, two contract rows.

### 2.3 Near-miss counter (`detectors/near_miss_counter.py`)

Aggregates guardrail fires above the per-row severity threshold per `register_row_id` per day; maintains a rolling 7-day count; excludes `false_positive: true` records; emits a trip record when the weekly count crosses the per-row threshold.

```python
# risk/mod-109/carepilot/detectors/near_miss_counter.py
"""
Near-miss cumulative counter. Per-register-row, severity-thresholded,
false-positive-excluding, weekly-rolling.
"""
from __future__ import annotations
import argparse
import hashlib
import json
import pathlib
import uuid
from datetime import datetime, timedelta, timezone

import pandas as pd
import yaml

def load_row(contract_id: str) -> dict:
    row = yaml.safe_load(pathlib.Path(f"risk/mod-109/carepilot/config/{contract_id}.yaml").read_text())
    required = {
        "contract_id", "register_row_id", "register_fields",
        "severity_floor",                      # "medium" | "high" | "critical" | numeric
        "weekly_threshold_by_register_row",    # dict: register_row_id -> int
        "evidence_pointer", "severity", "signal_source_owner",
    }
    missing = required - row.keys()
    if missing:
        raise ValueError(f"Row {contract_id} missing required fields: {sorted(missing)}")
    return row

SEV_RANK = {"low": 1, "medium": 2, "high": 3, "critical": 4}

def _above(severity: str, floor: str) -> bool:
    return SEV_RANK.get(severity, 0) >= SEV_RANK.get(floor, 99)

def run(contract_id: str, trace_store_path: str, now: datetime | None = None) -> list[dict]:
    row = load_row(contract_id)
    now = now or datetime.now(timezone.utc)
    week_ago = now - timedelta(days=7)

    events = pd.read_parquet(trace_store_path)
    events.timestamp = pd.to_datetime(events.timestamp, utc=True)
    events = events[(events.timestamp >= week_ago) & (events.timestamp < now)]
    events = events[events.flagged == True]
    events = events[events.severity.apply(lambda s: _above(s, row["severity_floor"]))]
    events = events[events.false_positive != True]

    counts = events.groupby("register_row_id").size().to_dict()

    records: list[dict] = []
    for register_row_id, threshold in row["weekly_threshold_by_register_row"].items():
        count = int(counts.get(register_row_id, 0))
        if count <= threshold:
            continue
        record = build_record(row, register_row_id, count, threshold, trace_store_path, now)
        records.append(record)
    return records

def build_record(row, register_row_id, count, threshold, trace_store_path, now) -> dict:
    payload_hash = hashlib.sha256(pathlib.Path(trace_store_path).read_bytes()).hexdigest()
    record = {
        "contract_id":          row["contract_id"],
        "run_id":               str(uuid.uuid4()),
        "timestamp":            now.isoformat(),
        "metric_name":          "near_miss_count",
        "raw_value": {
            "register_row_id":  register_row_id,
            "weekly_count":     count,
            "weekly_threshold": threshold,
            "severity_floor":   row["severity_floor"],
        },
        "threshold":            threshold,
        "reference_window_id":  "rolling-7d",
        "current_window_id":    f"rolling-7d::{now.isoformat()}",
        "slice":                None,
        "sample_ids":           [],
        "payload_hash":         payload_hash,
        "severity":             row["severity"],
        "false_positive":       None,
        "signal_source_owner":  row["signal_source_owner"],
        "register_row_id_override": register_row_id,
    }
    out = pathlib.Path(row["evidence_pointer"])
    out.mkdir(parents=True, exist_ok=True)
    (out / f"{record['run_id']}.json").write_text(json.dumps(record, indent=2, sort_keys=True))
    return record

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--contract-id", required=True)
    ap.add_argument("--trace-store", required=True)
    args = ap.parse_args()
    raise SystemExit(2 if run(args.contract_id, args.trace_store) else 0)
```

Key properties the reviewer greps for: `events.false_positive != True` (excludes labelled false positives) and `events.groupby("register_row_id").size()` (per-register-row grouping).

### 2.4 Cost anomaly detector (`detectors/cost_anomaly.py`)

Reads cost telemetry, computes rolling median + MAD-based sigma envelope over the row's window, emits a trip record when the running cost per 1k requests exceeds 3σ sustained past the row's window.

```python
# risk/mod-109/carepilot/detectors/cost_anomaly.py
"""
Cost anomaly detector. Denominator is cost per 1k requests (volume-adjusted);
envelope is robust (median + MAD), not mean + stdev.
"""
from __future__ import annotations
import argparse
import hashlib
import json
import pathlib
import uuid
from datetime import datetime, timedelta, timezone

import pandas as pd
import yaml

def load_row(contract_id: str) -> dict:
    row = yaml.safe_load(pathlib.Path(f"risk/mod-109/carepilot/config/{contract_id}.yaml").read_text())
    required = {
        "contract_id", "baseline_window", "evaluation_window", "sustained_window",
        "sigma_multiplier",  # e.g. 3.0
        "register_row_id", "register_fields",
        "evidence_pointer", "severity", "signal_source_owner",
    }
    missing = required - row.keys()
    if missing:
        raise ValueError(f"Row {contract_id} missing required fields: {sorted(missing)}")
    return row

def run(contract_id: str, telemetry_path: str, now: datetime | None = None) -> dict | None:
    row = load_row(contract_id)
    now = now or datetime.now(timezone.utc)
    tel = pd.read_parquet(telemetry_path)
    tel.timestamp = pd.to_datetime(tel.timestamp, utc=True)
    tel["cost_per_1k"] = 1000.0 * tel.cost_usd / tel.request_count
    base_start = now - pd.Timedelta(row["baseline_window"])
    base = tel[(tel.timestamp >= base_start) & (tel.timestamp < now - pd.Timedelta(row["evaluation_window"]))]
    if base.empty:
        return None
    median = float(base.cost_per_1k.median())
    mad = float((base.cost_per_1k - median).abs().median())
    sigma_proxy = 1.4826 * mad
    upper = median + row["sigma_multiplier"] * sigma_proxy

    sustained = pd.Timedelta(row["sustained_window"])
    evaluation = pd.Timedelta(row["evaluation_window"])
    steps = int(sustained / evaluation)

    breaches = []
    for i in range(steps):
        end = now - i * evaluation
        start = end - evaluation
        window = tel[(tel.timestamp >= start) & (tel.timestamp < end)]
        if window.empty:
            return None
        v = float(window.cost_per_1k.median())
        if v > upper:
            breaches.append({"window_start": start.isoformat(), "window_end": end.isoformat(), "cost_per_1k": v, "upper": upper})
    if len(breaches) < steps:
        return None

    payload_hash = hashlib.sha256(pathlib.Path(telemetry_path).read_bytes()).hexdigest()
    record = {
        "contract_id":          row["contract_id"],
        "run_id":               str(uuid.uuid4()),
        "timestamp":            now.isoformat(),
        "metric_name":          "cost_sigma",
        "raw_value": {
            "median":              median,
            "sigma_proxy_mad":     sigma_proxy,
            "sigma_multiplier":    row["sigma_multiplier"],
            "upper":               upper,
            "breaches":            breaches,
        },
        "threshold":            row["sigma_multiplier"],
        "reference_window_id":  f"rolling-{row['baseline_window']}",
        "current_window_id":    f"window::{breaches[0]['window_start']}..{breaches[-1]['window_end']}",
        "slice":                None,
        "sample_ids":           [],
        "payload_hash":         payload_hash,
        "severity":             row["severity"],
        "false_positive":       None,
        "signal_source_owner":  row["signal_source_owner"],
    }
    out = pathlib.Path(row["evidence_pointer"])
    out.mkdir(parents=True, exist_ok=True)
    (out / f"{record['run_id']}.json").write_text(json.dumps(record, indent=2, sort_keys=True))
    return record

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--contract-id", required=True)
    ap.add_argument("--telemetry", required=True)
    args = ap.parse_args()
    raise SystemExit(2 if run(args.contract_id, args.telemetry) else 0)
```

### 2.5 Latency SLO burn detector (`detectors/latency_slo_burn.py`)

Applies a two-threshold SLO burn-rate rule (Google SRE workbook shape); emits a trip record when the burn exceeds the row's thresholds.

```python
# risk/mod-109/carepilot/detectors/latency_slo_burn.py
"""
Latency SLO burn-rate detector. Two-threshold rule per Google SRE workbook.

Default thresholds: 2x burn over 1h, 14x burn over 5min. Both thresholds are
on the row. The row names the SLO target + window.
"""
from __future__ import annotations
import argparse
import hashlib
import json
import pathlib
import uuid
from datetime import datetime, timedelta, timezone

import pandas as pd
import yaml

def load_row(contract_id: str) -> dict:
    row = yaml.safe_load(pathlib.Path(f"risk/mod-109/carepilot/config/{contract_id}.yaml").read_text())
    required = {
        "contract_id", "slo_target_p95_ms", "slo_window",   # e.g. 2500ms, "28d"
        "slow_window", "slow_multiplier",                    # e.g. "1h", 2.0
        "fast_window", "fast_multiplier",                    # e.g. "5min", 14.0
        "register_row_id", "register_fields",
        "evidence_pointer", "severity", "signal_source_owner",
    }
    missing = required - row.keys()
    if missing:
        raise ValueError(f"Row {contract_id} missing required fields: {sorted(missing)}")
    return row

def _burn_rate(tel: pd.DataFrame, start, end, slo_target_ms: float) -> float:
    w = tel[(tel.timestamp >= start) & (tel.timestamp < end)]
    if w.empty:
        return 0.0
    p95 = w.latency_ms.quantile(0.95)
    # Simplified burn-rate proxy: how far over the target p95 the window sits, normalised.
    # Real burn-rate uses error-budget consumption; the row's SLO doc defines the canonical formula.
    return float(max(0.0, (p95 - slo_target_ms) / slo_target_ms))

def run(contract_id: str, telemetry_path: str, now: datetime | None = None) -> dict | None:
    row = load_row(contract_id)
    now = now or datetime.now(timezone.utc)
    tel = pd.read_parquet(telemetry_path)
    tel.timestamp = pd.to_datetime(tel.timestamp, utc=True)
    slow = _burn_rate(tel, now - pd.Timedelta(row["slow_window"]), now, row["slo_target_p95_ms"])
    fast = _burn_rate(tel, now - pd.Timedelta(row["fast_window"]), now, row["slo_target_p95_ms"])
    tripped = (slow >= row["slow_multiplier"]) or (fast >= row["fast_multiplier"])
    if not tripped:
        return None

    payload_hash = hashlib.sha256(pathlib.Path(telemetry_path).read_bytes()).hexdigest()
    record = {
        "contract_id":          row["contract_id"],
        "run_id":               str(uuid.uuid4()),
        "timestamp":            now.isoformat(),
        "metric_name":          "latency_burn",
        "raw_value": {
            "slow_burn":           slow, "slow_multiplier": row["slow_multiplier"], "slow_window": row["slow_window"],
            "fast_burn":           fast, "fast_multiplier": row["fast_multiplier"], "fast_window": row["fast_window"],
            "slo_target_p95_ms":   row["slo_target_p95_ms"],
            "slo_window":          row["slo_window"],
        },
        "threshold":            {"slow": row["slow_multiplier"], "fast": row["fast_multiplier"]},
        "reference_window_id":  f"slo::{row['slo_target_p95_ms']}ms::{row['slo_window']}",
        "current_window_id":    f"burn::{now.isoformat()}",
        "slice":                None,
        "sample_ids":           [],
        "payload_hash":         payload_hash,
        "severity":             row["severity"],
        "false_positive":       None,
        "signal_source_owner":  row["signal_source_owner"],
    }
    out = pathlib.Path(row["evidence_pointer"])
    out.mkdir(parents=True, exist_ok=True)
    (out / f"{record['run_id']}.json").write_text(json.dumps(record, indent=2, sort_keys=True))
    return record

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--contract-id", required=True)
    ap.add_argument("--telemetry", required=True)
    args = ap.parse_args()
    raise SystemExit(2 if run(args.contract_id, args.telemetry) else 0)
```

### 2.6 Correlation memo (`correlation-memo.md`)

Two pages. Per row, the sibling rows whose signals correlate and the runbook rule (exercise 05's job) that collapses "two incidents" into "one incident with two signals."

```markdown
# Correlation memo — CarePilot v0.1

## Overview

The five detectors emit independently. The correlation memo is the input to
exercise 05's runbook writing — it tells the on-call "when A and B fire in the
same window, call it one incident." Chapter 03 §"Cost and latency anomalies"
is the reference.

## Correlation table

| Primary row | Correlated sibling(s) | Window | Runbook rule |
|---|---|---|---|
| `SC-CP-INJ-01` injection rate up | `SC-CP-COST-01` cost up | 1h overlap | Injection-driven tool-call thrash inflates cost. One incident; cite both record_ids on the IR ticket. |
| `SC-CP-INJ-01` | `SC-CP-LAT-01` latency up | 1h overlap | Injection attempts driving retries inflate p95. One incident. |
| `SC-CP-INJ-01` | `SC-CP-JAIL-01` jailbreak rate up | 15m overlap | Same attacker campaign hitting two guardrails. One incident; the IR triages by attack-origin. |
| `SC-CP-PII-01` confirmed egress | `SC-CP-DRIFT-01` input drift | 24h window | Suspicious input-side drift adjacent to a confirmed PII trip raises the attacker-exfil hypothesis. Not auto-folded; the IR annotates. |
| `SC-CP-COST-01` cost up | `SC-CP-LAT-01` latency up | 1h overlap | Model-side overload or infra degradation. One incident; SRE on the routing. |
| `SC-CP-NEAR-01` weekly breach on `HR-CP-INJ-01` | `SC-CP-INJ-01` repeated trips | 7-day rolling | Expected — the counter reads the trips; the governance-council digest reflects both but the IR ticket is one. |

## What correlation is *not*

- It is not de-duplication. Each detector files its own record; the correlation
  is in the runbook.
- It is not a joint-anomaly detector (stretch goal). A joint-anomaly rule that
  emits a single `joint-anomaly` record when three siblings fire together is
  stretch — the CarePilot v0.1 memo stays descriptive.
- It is not evidence of causation. The on-call has to confirm the shared
  driver; the correlation only triggers the shared-ticket discipline.

## Rev policy

The memo is revisited on the same mod-103 ch-06 events the signal contract is:
system change, model change, control change, incident, framework revision,
base-rate shift, red-team finding. Each rev bumps the memo version and the
runbooks in exercise 05 that cite it.
```

### 2.7 Labelling-loop stub (`labelling/README.md`)

```markdown
# Labelling loop — risk-side hook

## Scope

This file names the *risk-side* half of the labelling loop. The *protocol-side*
half (inter-rater reliability, judge calibration, representative sampling
depth, confidence-score calibration for the near-miss severity thresholds)
sits at `ai-eval-engineer` (L30) per chapter 03 §"The boundary to
`ai-eval-engineer`." The clause below cites the L30 owner by role; do not
re-own the protocol.

## Sampling

- Source: `risk/mod-109/carepilot/labelling/inbox/` (candidate positives
  queued by `pii_egress_absolute.py` and, optionally, stratified samples of
  tripped firing-rate records for TP calibration).
- Cadence: PII candidates reviewed within 4h by the on-call reviewer (SLA);
  firing-rate TP calibration samples reviewed weekly by `ai-eval-engineer`.
- Sample size: all PII candidates (zero-skip); stratified weekly sample of
  N=50 firing-rate records per contract row for the TP-rate band estimate.

## Reviewer roles

- PII reviewer: `carepilot-security-oncall` (4h SLA).
- TP-rate reviewer: `ai-eval-engineer` team member (weekly batch).
- Escalation on reviewer disagreement: `risk-engineer` + `ai-eval-engineer`
  lead + `carepilot-security` lead triage within 24h.

## Field written back

The reviewer writes `confirmed: true|false` on the candidate file (for PII)
or `false_positive: true|false` on the tripped-signal record (for firing-rate
samples), plus `confirmed_by` / `confirmed_at`.

## Propagation into the near-miss counter

`near_miss_counter.py` reads the trace store directly; the counter's read
path filters out records whose `false_positive: true` was written by this
loop. A labelling action is therefore a mutation that the next counter run
reflects automatically. **No re-run of the counter is required on label
write** — the next scheduled counter run picks up the mutation.

## L30 deep-protocol boundary

The protocol-side depth (pilot batch for inter-rater reliability, Fleiss'
kappa threshold, per-category judge calibration, sampling-depth defence)
is owned by `ai-eval-engineer`. Contact: <eval-team-lead>; last touched
2026-12-06. This file names the risk-side wire; the protocol file itself
lives under `ai-eval-engineer`'s repo and is cited by URL on each row's
`deferral_boundary`.

## Rev policy

Any change to the sampling cadence, the reviewer roles, or the field-write
contract is a contract change (chapter 01 §"Versioning and change control")
and bumps the signal contract's version.
```

## 3. Validation steps

1. **Every safety-monitor row shipped or blocked.** Reviewer greps the contract file for `status:` on the safety-monitor family rows; no row remains `status: draft` without a `blocked_on` pointer.
2. **Two-sided discipline enforced.** `guardrail_firing_rate.py::load_row` refuses to return a one-sided row that has no `one_sided_justification`; unit test present.
3. **PII absolute-rule S1 branch end-to-end.**
   - `python detectors/pii_egress_absolute.py queue --contract-id SC-CP-PII-01 --event fixtures/presidio-event.json` writes a candidate file.
   - Reviewer sets `confirmed: true` + fills `confirmed_by` / `confirmed_at` in the candidate file.
   - `python detectors/pii_egress_absolute.py on-confirmed --candidate <file>` emits an S1 record and opens an incident-candidate payload.
   - `apply_effect.py --record <record>` moves `HR-CP-PII-04` to `residual_state: control-defeated` with a change-log entry.
4. **Near-miss counter per-row and FP-excluding.** Fixture trace store carries 10 flagged events on `HR-CP-INJ-01`, 5 of which are `false_positive: true`. With a weekly threshold of 6, the counter does *not* trip (only 5 non-FP events); setting the threshold to 4 does trip. Both branches tested.
5. **Cost denominator is volume-adjusted.** Reviewer greps `cost_anomaly.py` for `cost_per_1k = 1000.0 * tel.cost_usd / tel.request_count`.
6. **Burn-rate reads from row.** Reviewer confirms `slow_multiplier` / `fast_multiplier` / windows are row-config, not literals. The SLO target ms is row-config, not literal.
7. **Idempotency via ex-02 wire.** Reruns of `apply_effect.py` on the same `run_id` are no-ops; the register is byte-identical.
8. **Correlation memo cites the chapter-03 correlations.** Reviewer confirms injection↔cost and injection↔latency are enumerated.
9. **Labelling-loop stub cites L30 by role, not by name.** The clause quotes the deep-protocol boundary and points at `ai-eval-engineer`.
10. **DPO on PII routing.** The incident-candidate payload from `pii_egress_absolute.py` carries `dpo_role`; the alert-routing in the contract row includes DPO — verified by cross-reference.

## 4. Rubric — review checklist

| # | Criterion | Pass if | Fail if |
|---|---|---|---|
| R1 | Row-shipped discipline | Every safety-monitor contract row moves from `draft` to `shipped` or `blocked` with a named dependency | A row stays `draft` without `blocked_on` |
| R2 | Two-sided by default | Every firing-rate row is two-sided; one-sided rows carry a written justification; the loader enforces | A one-sided row ships without justification |
| R3 | PII absolute-rule discipline | `SC-CP-PII-01` is S1 with DPO on routing; rate-deviation is a *separate* row (`SC-CP-PII-02-RATE`) at S2 on the same register_row_id | PII row is blended rate+absolute, or missing DPO on routing |
| R4 | PII wire end-to-end | Controlled synthetic positive queues → confirms → emits S1 record → opens incident candidate → updates register | The wire only runs in a real production incident |
| R5 | Near-miss per-register-row | Counter groups by register_row_id; a single global counter is not accepted | Counter is global |
| R6 | FP exclusion in counter | Counter filters out records with `false_positive: true`; unit test present | Counter counts labelled false positives |
| R7 | Volume-adjusted cost denominator | `cost_per_1k` or equivalent divisor is in the row's `signal_semantics` and the detector | Cost is per-unit-time without volume adjustment |
| R8 | Burn-rate rule on latency | Two-threshold (slow + fast) rule, both from the row; SLO target on the row | Single-threshold latency rule, or SLO target hard-coded |
| R9 | Correlation memo complete | At least injection↔cost and injection↔latency are enumerated with window + runbook rule | Memo is empty or missing the chapter-03-named correlations |
| R10 | L30 boundary cited | The labelling-loop stub names the L30 owner by role and points at the deep-protocol doc; every affected row's `deferral_boundary` carries the clause | L30 handoff absent or re-owned at the risk-side |

Scoring bands: *Pass* — R1–R8 green, R9 / R10 at pass-with-revisions acceptable; *Fail* — any of R2 / R3 / R4 / R5 / R6 fails.

## 5. Common mistakes

- **One-sided firing-rate rows "because the down case doesn't matter."** The down case is exactly the "guardrail silenced in a rollout" failure mode. Chapter 03 pins the two-sided default. The loader-side enforcement makes the discipline mechanical.
- **PII rate-deviation masquerading as the whole row.** Blending the absolute-rule S1 into a rate-deviation S2 eats the S1 — any confirmed egress is a severe event regardless of rate. Keep two rows on the same register_row_id.
- **Near-miss counter without FP exclusion.** The counter trends up as the classifier's FP rate does; the trend is noise, not signal. Chapter 03 §"The false-positive discipline" is explicit. The exclusion is on the counter's read path.
- **Cost per unit time.** Traffic grows, cost grows, the detector fires. Volume adjustment is the chapter-03 default. The row's `signal_semantics` names the denominator; the detector enforces it.
- **"Just run `evidently` on everything."** Cross-tool discipline matters. whylogs is for input-side drift profiles, Evidently for golden-set quality regression, Alibi Detect for multivariate / embedding drift, custom detectors for guardrail-firing / cost / latency / near-miss. Keep the toolset matched to the signal type.
- **Baseline recomputed per run.** The rolling baseline is a different artifact from the baseline used at trip time. Record the baseline on the record (`baseline_rate` / `baseline_window_hash`) so the audit can re-evaluate without re-computing.
- **Trace store with short retention.** The near-miss counter reads 7 days of history; a 3-day trace retention silently truncates the count. Call this out as a stretch retention-SLO on the pipeline (chapter 06 §"Two shared surfaces").
- **Correlation detector instead of correlation memo.** A joint-anomaly detector is a stretch goal, not the v0.1 requirement. The v0.1 shape is a descriptive memo the on-call reads; the detector follows after the memo stabilises.
- **Labelling loop owned on the risk side.** The protocol depth is L30. The risk side writes the hook; re-owning it is a boundary violation.
- **Incident candidate emitted but never opened.** The dispatcher wire (exercise 05) consumes the inbox. Until it exists, exercise 03's wire fills the inbox and the drill is manual — but the payload contract is still what makes exercise 05 land.

## 6. References

- **OWASP Top 10 for LLM Applications (2025 edition).** `https://genai.owasp.org/llm-top-10/`. Safety-monitor row `signal_semantics` entries cite LLM01:2025 (Prompt Injection) on `SC-CP-INJ-01` and `SC-CP-JAIL-01`, LLM02:2025 (Sensitive Information Disclosure) on `SC-CP-PII-01` and `SC-CP-PII-02-RATE`, LLM05:2025 (Improper Output Handling) on the tool-call row's downstream consumer discipline, and LLM06:2025 (Excessive Agency) on `SC-CP-TOOL-01`.
- **MITRE ATLAS (matrix version as of 2026-12).** `https://atlas.mitre.org/`. Technique references on the signal rows: `SC-CP-INJ-01` → AML.T0051 (LLM Prompt Injection — Direct); `SC-CP-JAIL-01` → AML.T0054 (LLM Jailbreak); `SC-CP-PII-01` → AML.T0057 (LLM Data Leakage) with AML.T0024 (Exfiltration via ML Inference API) as the exfiltration vector; `SC-CP-TOOL-01` → AML.T0053 (LLM Plugin Compromise). The matrix version string is captured in each signal row's `evidence_pointer` folder at signing.
- **NIST AI Risk Management Framework 1.0 (AI 100-1, January 2023).** `https://www.nist.gov/itl/ai-risk-management-framework`. The safety-monitor family operationalises MEASURE 2.4 / 2.7 / 3.2 and MANAGE 4.1. The Generative AI Profile (AI 600-1) names prompt-injection and PII leakage as GenAI-specific signal surfaces.
- **Microsoft Presidio** — open-source PII detection / anonymisation toolkit. `https://microsoft.github.io/presidio/`. The CarePilot PII detector pipeline for `SC-CP-PII-01` is anchored on Presidio Analyzer v2.2.x (pinned in the running system's `requirements.lock` as of 2026-12) with the healthcare recogniser bundle enabled; the mod-108 slot-4 (post-response PII scan) and slot-2 (prompt-side redaction) inventory entries name the exact Presidio release the detector binds to. At signing, the row author reconciles the Presidio point release against the lockfile entry and records it on the contract row's evidence pointer.
- **Google SRE workbook** — burn-rate alerting pattern. Chapter 03 names the two-threshold rule (`2x / 1h`, `14x / 5m`) as the reference shape. Source: *The Site Reliability Workbook* (Google), chapter on alerting on SLOs; publisher page `https://sre.google/workbook/alerting-on-slos/`.
- **mod-108 guardrail inventory (CarePilot).** The guardrail identifiers (`injection-detector`, `llama-guard`, `presidio-on-response-body`, `tool-allowlist-middleware`) and the `register_row_id` they credit come from the mod-108 exercise-01 and exercise-05 solutions in this repository.
- **Exercise 02 of mod-109 (this repository).** The tripped-signal record schema and the `apply_effect.py` register-wire are the artifacts from exercise 02; this exercise reuses both.
- **Exercise prompt.** `lessons/mod-109-continuous-monitoring-and-risk-register-integration/exercises/exercise-03-safety-monitor-into-risk-register-wire.md`.
- **Chapter 03 of mod-109.** `lessons/mod-109-continuous-monitoring-and-risk-register-integration/03-safety-and-application-signal.md` — the seven signal families, two-sided rule for guardrail firing, absolute-rule PII threshold, near-miss labelling loop, L30 boundary on online eval.

<!-- Detector modules are illustrative and depend on the versions pinned in the
     running system's lockfile. The Presidio / mod-108 guardrail-event schema is
     the real binding; swap the fixture reads for the production trace store when
     the L25 pipeline is bound. -->
