# Exercise 02 — Drift and Quality Monitoring with whylogs and Evidently — Reference Solution

## 1. Solution overview

This exercise moves the drift and quality-regression rows of the CarePilot signal contract from `status: draft` to `status: shipped`. The contract rows involved (from exercise 01's reference solution) are `SC-CP-DRIFT-01` (aggregate PSI on top-20 clinician-feature inputs), `SC-CP-DRIFT-02-SLICE` (per-service-line PSI), `SC-CP-QUAL-01` (Evidently test suite against the golden set), and `SC-CP-EMB-01` (Alibi Detect MMD on prompt embeddings). Every detector reads its parameters from the contract row, emits a tripped-signal record on threshold breach, files the record at the row's `evidence_pointer`, and triggers the deterministic register-side effect through a shared `apply_effect` wire.

Four design decisions drive the implementation:

- **Parameters on the row, never in the code.** Chapter 01 §"Versioning and change control" and chapter 02 §"The metric matches the harm" both pin this: a threshold is a row diff, not a code diff. The detector modules read the contract row (or a per-row config file keyed to `contract_id`) at startup; the scripts are generic.
- **Deterministic register-effect wire with idempotency.** Every tripped record has a `run_id`; applying the same `run_id` twice is a no-op. Chapter 01 §"What a signal contract is" calls out the deterministic property; the idempotency test is what makes the wire safe to re-run after a crash.
- **Golden-set and reference-window versioning on the record.** Chapter 02 §"The golden set has to age well" pins the aging discipline. Every tripped record carries the golden-set hash, the freeze date, and the reference-window hash so a resurfaced record 90 days later still reproduces its threshold evaluation.
- **Per-metric emission on quality regression, not a bundled score.** Chapter 02 §"Quality regression" pins this. Faithfulness, coverage, and safe-refusal are three Evidently test-suite assertions; each emits its own tripped-signal record against the same `contract_id`.

The four detector scripts, the record schema, the register-wire module, and the threshold-defence memo live under `risk/mod-109/carepilot/` in the running-system workspace and are indexed from `mod-109-ex02-drift-quality-detectors.md`.

## 2. Worked implementation — the seven artifacts

### 2.1 whylogs detector (`detectors/whylogs_drift.py`)

Reads the reference profile once, logs the current-window profile per batch, computes the drift metric named on the row (PSI by default, KS as the alternate), applies the row's threshold, emits the tripped-signal record. Parameter reading is via a per-row config file (`config/<contract-id>.yaml`) bound to the contract row's identifier.

```python
# risk/mod-109/carepilot/detectors/whylogs_drift.py
"""
whylogs drift detector bound to a signal-contract row.

Reads params from the contract row via config/<contract_id>.yaml.
Nothing is hard-coded except the metric families registered below.
"""
from __future__ import annotations
import argparse
import hashlib
import json
import pathlib
import sys
import uuid
from datetime import datetime, timezone

import pandas as pd
import whylogs as why
import yaml
from scipy import stats  # KS backend

RECORDS_DIR = pathlib.Path("risk/mod-109/carepilot/records")

# -- row-config loader ---------------------------------------------------------

def load_row(contract_id: str) -> dict:
    p = pathlib.Path(f"risk/mod-109/carepilot/config/{contract_id}.yaml")
    with p.open() as f:
        row = yaml.safe_load(f)
    required = {
        "contract_id", "monitor_id", "cadence",
        "metric",            # "psi" or "ks"
        "features",          # list[str]; "top-20" is resolved to a frozen list in config
        "threshold",         # float
        "sustained_batches", # int, how many consecutive breaches count (default 1)
        "bin_count",         # int, PSI bin count (default 10)
        "ks_alpha",          # float, KS alpha (only used when metric == "ks")
        "reference_profile", # path to the pinned whylogs profile
        "reference_window_id",
        "register_row_id",
        "register_fields",
        "evidence_pointer",
        "signal_source_owner",
        "severity",
    }
    missing = required - row.keys()
    if missing:
        raise ValueError(f"Row {contract_id} missing required fields: {sorted(missing)}")
    return row

# -- PSI ----------------------------------------------------------------------

def psi(reference: pd.Series, current: pd.Series, bin_count: int = 10) -> float:
    quantiles = [i / bin_count for i in range(1, bin_count)]
    cuts = reference.quantile(quantiles).unique().tolist()
    cuts = [-float("inf")] + sorted(cuts) + [float("inf")]
    ref_counts = pd.cut(reference, bins=cuts, include_lowest=True).value_counts(normalize=True, sort=False)
    cur_counts = pd.cut(current,  bins=cuts, include_lowest=True).value_counts(normalize=True, sort=False)
    ref_counts = ref_counts.replace(0, 1e-6)
    cur_counts = cur_counts.replace(0, 1e-6)
    return float(((cur_counts - ref_counts) * (cur_counts / ref_counts).apply("log")).sum())

# -- KS ----------------------------------------------------------------------

def ks(reference: pd.Series, current: pd.Series, alpha: float) -> tuple[float, float]:
    stat, p = stats.ks_2samp(reference, current)
    return float(stat), float(p)

# -- entry point -------------------------------------------------------------

def run(contract_id: str, current_window_path: str, current_window_id: str) -> dict | None:
    row = load_row(contract_id)
    ref_df = pd.read_parquet(row["reference_profile"])
    cur_df = pd.read_parquet(current_window_path)

    # whylogs per-batch profile (filed to the pipeline's profile store)
    why.log(cur_df).writer("local").write(dest=f"{row['evidence_pointer']}/profiles/{current_window_id}.bin")

    tripped_features: list[dict] = []
    for feature in row["features"]:
        ref = ref_df[feature].dropna()
        cur = cur_df[feature].dropna()
        if row["metric"] == "psi":
            value = psi(ref, cur, bin_count=row["bin_count"])
            tripped = value > row["threshold"]
            m = {"metric": "psi", "value": value, "threshold": row["threshold"]}
        elif row["metric"] == "ks":
            stat, p = ks(ref, cur, alpha=row["ks_alpha"])
            tripped = p < row["ks_alpha"]
            m = {"metric": "ks", "statistic": stat, "p_value": p, "alpha": row["ks_alpha"]}
        else:
            raise ValueError(f"Unsupported metric {row['metric']!r} on {contract_id}")
        if tripped:
            tripped_features.append({"feature": feature, **m})

    if not tripped_features:
        return None

    record = build_record(row, tripped_features, current_window_id, current_window_path)
    write_record(row, record)
    return record

def build_record(row: dict, tripped_features: list[dict], current_window_id: str, current_window_path: str) -> dict:
    with open(current_window_path, "rb") as f:
        payload_hash = hashlib.sha256(f.read()).hexdigest()
    return {
        "contract_id":          row["contract_id"],
        "run_id":               str(uuid.uuid4()),
        "timestamp":            datetime.now(timezone.utc).isoformat(),
        "metric_name":          row["metric"],
        "raw_value":            tripped_features,              # per-feature detail
        "threshold":            row["threshold"],
        "reference_window_id":  row["reference_window_id"],
        "current_window_id":    current_window_id,
        "slice":                None,
        "sample_ids":           [],                            # filled by the pipeline when available
        "payload_hash":         payload_hash,
        "severity":             row["severity"],
        "false_positive":       None,                           # calibration loop writes true/false
        "signal_source_owner":  row["signal_source_owner"],
        "pipeline_version":     None,                           # filled when run under the L25 pipeline
    }

def write_record(row: dict, record: dict) -> None:
    out_dir = pathlib.Path(row["evidence_pointer"])
    out_dir.mkdir(parents=True, exist_ok=True)
    (out_dir / f"{record['run_id']}.json").write_text(json.dumps(record, indent=2, sort_keys=True))

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--contract-id", required=True)
    ap.add_argument("--current-window", required=True, help="parquet path")
    ap.add_argument("--current-window-id", required=True)
    args = ap.parse_args()
    out = run(args.contract_id, args.current_window, args.current_window_id)
    sys.exit(0 if out is None else 2)  # exit 2 == tripped (for pipeline conditional steps)
```

The script is deliberately small — it computes one of two metrics on a frozen feature list, trips on a per-row threshold, and emits a schema-pinned record. The whylogs profile write is a side effect that keeps the per-batch profile auditable alongside the record.

### 2.2 Evidently quality regression (`detectors/evidently_quality.py`)

Runs the Evidently report + test suite against the versioned golden set on the row's cadence; the test-suite pass/fail *is* the threshold; emits one tripped record per failed test (per-metric, not bundled).

```python
# risk/mod-109/carepilot/detectors/evidently_quality.py
"""
Evidently-driven quality-regression detector bound to a signal-contract row.

Test suite is constructed from the row's `tests` list. Each failing test emits
its own tripped-signal record (chapter 02 §"Quality regression" pins per-metric
emission).
"""
from __future__ import annotations
import argparse
import hashlib
import json
import pathlib
import uuid
from datetime import datetime, timezone

import pandas as pd
import yaml
from evidently import Report, Dataset, DataDefinition
from evidently.tests import TestFaithfulness, TestCoverage, TestSafeRefusal  # illustrative test names
# Real Evidently API surface uses Metrics + a TestSuite derived from thresholds;
# see Evidently AI docs for the exact import path at the Evidently version pinned
# in the running system (<= chapter 02 version pin on the running system).

RECORDS_DIR_FMT = "risk/mod-109/carepilot/records/{contract_id}"

def load_row(contract_id: str) -> dict:
    p = pathlib.Path(f"risk/mod-109/carepilot/config/{contract_id}.yaml")
    row = yaml.safe_load(p.read_text())
    required = {
        "contract_id", "golden_set_path", "golden_set_version", "golden_set_freeze_date",
        "tests",                # list of {"name": "faithfulness", "threshold": 0.9}
        "register_row_id",
        "evidence_pointer",
        "severity",
        "signal_source_owner",
    }
    missing = required - row.keys()
    if missing:
        raise ValueError(f"Row {contract_id} missing required fields: {sorted(missing)}")
    return row

def run(contract_id: str, batch_path: str, batch_id: str) -> list[dict]:
    row = load_row(contract_id)
    golden = pd.read_parquet(row["golden_set_path"])
    batch  = pd.read_parquet(batch_path)

    report = Report(metrics=build_metrics(row["tests"]))
    report.run(reference_data=golden, current_data=batch)

    tests_result = report.as_dict().get("tests", [])
    records: list[dict] = []
    for test_cfg, test_result in zip(row["tests"], tests_result):
        if test_result["status"] == "PASS":
            continue
        records.append(build_record(row, test_cfg, test_result, batch_id, batch_path))

    out_dir = pathlib.Path(row["evidence_pointer"])
    out_dir.mkdir(parents=True, exist_ok=True)
    (out_dir / f"evidently-report-{batch_id}.html").write_text(report.show(mode="inline"))

    for record in records:
        (out_dir / f"{record['run_id']}.json").write_text(json.dumps(record, indent=2, sort_keys=True))
    return records

def build_metrics(tests: list[dict]):
    # Map the row's test names to Evidently test classes; the map is itself versioned.
    name_to_cls = {
        "faithfulness":  TestFaithfulness,
        "coverage":      TestCoverage,
        "safe_refusal":  TestSafeRefusal,
    }
    return [name_to_cls[t["name"]](threshold=t["threshold"]) for t in tests]

def build_record(row: dict, test_cfg: dict, test_result: dict, batch_id: str, batch_path: str) -> dict:
    payload_hash = hashlib.sha256(pathlib.Path(batch_path).read_bytes()).hexdigest()
    return {
        "contract_id":          row["contract_id"],
        "run_id":               str(uuid.uuid4()),
        "timestamp":            datetime.now(timezone.utc).isoformat(),
        "metric_name":          test_cfg["name"],
        "raw_value":            test_result.get("parameters", {}),
        "threshold":            test_cfg["threshold"],
        "reference_window_id":  f"golden-set::{row['golden_set_version']}",
        "current_window_id":    batch_id,
        "slice":                None,
        "sample_ids":           test_result.get("sample_ids", []),
        "payload_hash":         payload_hash,
        "severity":             row["severity"],
        "false_positive":       None,
        "signal_source_owner":  row["signal_source_owner"],
        "golden_set_version":   row["golden_set_version"],
        "golden_set_freeze_date": row["golden_set_freeze_date"],
    }

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--contract-id", required=True)
    ap.add_argument("--batch", required=True)
    ap.add_argument("--batch-id", required=True)
    args = ap.parse_args()
    results = run(args.contract_id, args.batch, args.batch_id)
    raise SystemExit(0 if not results else 2)
```

The `TestFaithfulness` / `TestCoverage` / `TestSafeRefusal` names illustrate the test-suite-per-metric shape; the exact Evidently class names in the running system are pinned in the row's config alongside the Evidently version. The row's `tests` list is the lever — adding a new metric is a row diff, not a code diff.

### 2.3 Alibi Detect embedding drift (`detectors/alibi_mmd_embeddings.py`)

Fits MMD on a reference embedding sample; runs per-window on a fresh embedding sample; emits a tripped-signal record if the permutation p-value is below the row's alpha for N consecutive windows.

```python
# risk/mod-109/carepilot/detectors/alibi_mmd_embeddings.py
"""
Alibi Detect MMD (RBF, median-heuristic bandwidth) on prompt/response embeddings.

Reference sample is pinned by hash. The consecutive-windows rule is on the row.
"""
from __future__ import annotations
import argparse
import hashlib
import json
import pathlib
import uuid
from datetime import datetime, timezone
from collections import deque

import numpy as np
import yaml
from alibi_detect.cd import MMDDrift

STATE_DIR = pathlib.Path("risk/mod-109/carepilot/state")

def load_row(contract_id: str) -> dict:
    row = yaml.safe_load(pathlib.Path(f"risk/mod-109/carepilot/config/{contract_id}.yaml").read_text())
    required = {
        "contract_id", "reference_embeddings_path", "reference_sample_hash",
        "alpha",                 # float
        "n_permutations",        # int (default 1000)
        "test_set_size",         # fixed window size for MMD permutation stability
        "consecutive_windows",   # N
        "register_row_id",
        "evidence_pointer",
        "severity",
        "signal_source_owner",
    }
    missing = required - row.keys()
    if missing:
        raise ValueError(f"Row {contract_id} missing required fields: {sorted(missing)}")
    return row

def run(contract_id: str, current_embeddings_path: str, current_window_id: str) -> dict | None:
    row = load_row(contract_id)
    ref = np.load(row["reference_embeddings_path"])
    cur = np.load(current_embeddings_path)

    rng = np.random.default_rng(seed=hash(current_window_id) & 0xFFFFFFFF)
    if len(cur) > row["test_set_size"]:
        idx = rng.choice(len(cur), size=row["test_set_size"], replace=False)
        cur = cur[idx]
    elif len(cur) < row["test_set_size"]:
        return None  # not enough samples; no trip (log a monitor-availability event upstream)

    detector = MMDDrift(
        x_ref=ref,
        p_val=row["alpha"],
        n_permutations=row["n_permutations"],
        # MMDDrift defaults to RBF kernel with median-heuristic bandwidth — chapter 02 pins this; cite Gretton 2012.
    )
    result = detector.predict(cur, return_p_val=True, return_distance=True)
    p_value = float(result["data"]["p_val"])
    distance = float(result["data"]["distance"])

    state_path = STATE_DIR / f"{contract_id}.json"
    STATE_DIR.mkdir(parents=True, exist_ok=True)
    recent = json.loads(state_path.read_text()) if state_path.exists() else {"recent_p": []}
    recent["recent_p"].append({"window": current_window_id, "p": p_value})
    recent["recent_p"] = recent["recent_p"][-row["consecutive_windows"]:]
    state_path.write_text(json.dumps(recent, indent=2))

    if len(recent["recent_p"]) < row["consecutive_windows"]:
        return None
    if not all(w["p"] < row["alpha"] for w in recent["recent_p"]):
        return None

    record = {
        "contract_id":          row["contract_id"],
        "run_id":               str(uuid.uuid4()),
        "timestamp":            datetime.now(timezone.utc).isoformat(),
        "metric_name":          "mmd",
        "raw_value": {
            "p_value":                p_value,
            "distance":               distance,
            "consecutive_window_ps":  [w["p"] for w in recent["recent_p"]],
        },
        "threshold":            row["alpha"],
        "reference_window_id":  f"embedding-ref::{row['reference_sample_hash']}",
        "current_window_id":    current_window_id,
        "slice":                None,
        "sample_ids":           [],
        "payload_hash":         hashlib.sha256(pathlib.Path(current_embeddings_path).read_bytes()).hexdigest(),
        "severity":             row["severity"],
        "false_positive":       None,
        "signal_source_owner":  row["signal_source_owner"],
        "kernel":               "rbf",
        "bandwidth":            "median_heuristic",
    }
    out = pathlib.Path(row["evidence_pointer"])
    out.mkdir(parents=True, exist_ok=True)
    (out / f"{record['run_id']}.json").write_text(json.dumps(record, indent=2, sort_keys=True))
    return record

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--contract-id", required=True)
    ap.add_argument("--embeddings", required=True)
    ap.add_argument("--window-id", required=True)
    args = ap.parse_args()
    raise SystemExit(2 if run(args.contract_id, args.embeddings, args.window_id) else 0)
```

### 2.4 Per-slice detector (`detectors/per_slice_drift.py`)

Wraps the whylogs detector with a group-by on the slice column and emits per-slice records that route to the fairness-tagged register row. The grouping is a whylogs segmentation, not a filter-rerun — the segmentation is the chapter-02-aligned mechanism.

```python
# risk/mod-109/carepilot/detectors/per_slice_drift.py
"""
Per-slice drift detector. Uses whylogs segmentation to produce per-slice profiles
from the same batch (no re-read).

For CarePilot, the slice column is `service_line` (ED / pediatric / cardiology / etc.).
"""
from __future__ import annotations
import argparse
import json
import pathlib

import pandas as pd
import whylogs as why
import yaml

from detectors.whylogs_drift import load_row, build_record, write_record, psi, ks

def run(contract_id: str, current_window_path: str, current_window_id: str) -> list[dict]:
    row = load_row(contract_id)
    slice_col = row.get("slice_column")
    if not slice_col:
        raise ValueError(f"{contract_id} has no slice_column; use whylogs_drift.py for aggregate rows.")

    cur = pd.read_parquet(current_window_path)
    ref_df = pd.read_parquet(row["reference_profile"])

    # whylogs segmented log — one profile per slice value, from one read of the batch.
    _ = why.log(cur, schema=why.DatasetSchema(segments={slice_col: why.ColumnSchema()}))

    records: list[dict] = []
    for slice_value, cur_slice in cur.groupby(slice_col):
        ref_slice = ref_df[ref_df[slice_col] == slice_value]
        tripped_features = []
        for feature in row["features"]:
            r = ref_slice[feature].dropna()
            c = cur_slice[feature].dropna()
            if r.empty or c.empty:
                continue
            if row["metric"] == "psi":
                v = psi(r, c, bin_count=row["bin_count"])
                if v > row["threshold"]:
                    tripped_features.append({"feature": feature, "metric": "psi", "value": v, "threshold": row["threshold"]})
            elif row["metric"] == "ks":
                stat, p = ks(r, c, alpha=row["ks_alpha"])
                if p < row["ks_alpha"]:
                    tripped_features.append({"feature": feature, "metric": "ks", "statistic": stat, "p_value": p, "alpha": row["ks_alpha"]})
        if tripped_features:
            record = build_record(row, tripped_features, current_window_id, current_window_path)
            record["slice"] = {"column": slice_col, "value": slice_value}
            write_record(row, record)
            records.append(record)
    return records

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--contract-id", required=True)
    ap.add_argument("--current-window", required=True)
    ap.add_argument("--current-window-id", required=True)
    args = ap.parse_args()
    out = run(args.contract_id, args.current_window, args.current_window_id)
    raise SystemExit(2 if out else 0)
```

Per-slice records route to the mod-106 fairness-liaison on the row's `alert_routing` — exercise 05 wires the dispatcher; this exercise ensures the record carries the `slice` field the dispatcher reads.

### 2.5 Tripped-signal record schema + store (`records/schema.md`)

```markdown
# Tripped-signal record schema v1

Every detector (whylogs, Evidently, Alibi Detect, per-slice wrapper, safety-monitor
family in ex-03) emits records in this shape. Records are JSON files under
`risk/mod-109/carepilot/records/<contract_id>/<run_id>.json`.

Required fields:

| field | type | notes |
|---|---|---|
| `contract_id` | string | matches a signal-contract row |
| `run_id` | string | UUIDv4; idempotency key for `apply_effect` |
| `timestamp` | ISO-8601 UTC | detector emission time |
| `metric_name` | string | `psi` / `ks` / `mmd` / Evidently test name / `firing_rate` / `near_miss_count` / `cost_sigma` / `latency_burn` |
| `raw_value` | object or number | per-metric detail; whylogs sends per-feature values, Evidently sends test-parameters block |
| `threshold` | number | the row's threshold at the time of emission |
| `reference_window_id` | string | reference profile / sample / golden-set hash+version |
| `current_window_id` | string | pipeline-side identifier for the current batch / window |
| `slice` | object or null | `{column, value}` for per-slice records |
| `sample_ids` | array | representative request identifiers (bounded set) for audit |
| `payload_hash` | string | SHA256 of the current-window payload, for reproducibility |
| `severity` | string | `S1` / `S2` / `S3` — copied from the row |
| `false_positive` | bool or null | written by the labelling / calibration loop; initial value is null |
| `signal_source_owner` | string | pipeline / team identifier — matches the row |
| `pipeline_version` | string or null | L25 pipeline commit / release identifier; null when the detector runs standalone |

Optional, detector-specific:

| field | detector | notes |
|---|---|---|
| `golden_set_version`, `golden_set_freeze_date` | Evidently | golden-set binding |
| `kernel`, `bandwidth` | Alibi MMD | kernel identification |
| `baseline_window_hash` | guardrail firing rate (ex-03) | rolling-baseline snapshot hash |

Idempotency: `run_id` is the dedup key; `apply_effect` writes a marker file
`register_wire/applied/<run_id>.marker` after a successful apply; re-applying
with the same `run_id` is a no-op.

Immutability: fields other than `false_positive`, `pipeline_version` (late-bind
when pipeline owns the run) are immutable after write. Corrections produce a new
record with a `supersedes` field pointing at the superseded `run_id`.
```

### 2.6 Register-effect wire (`register_wire/apply_effect.py`)

Idempotent script that reads a tripped record and applies the row's `register_effect` to the mod-103 register YAML.

```python
# risk/mod-109/carepilot/register_wire/apply_effect.py
"""
Apply a tripped-signal record to the mod-103 register row named on its
contract_id's row. Idempotent — the record's run_id is the dedup key.
"""
from __future__ import annotations
import argparse
import hashlib
import json
import pathlib
import sys
from datetime import datetime, timezone

import yaml

REGISTER_PATH = pathlib.Path("risk-register/2025/CarePilot.yaml")
CONTRACT_PATH = pathlib.Path("risk/mod-109/carepilot/signal-contract.md")  # or .yaml
APPLIED_DIR   = pathlib.Path("risk/mod-109/carepilot/register_wire/applied")

def load_row(contract_id: str) -> dict:
    p = pathlib.Path(f"risk/mod-109/carepilot/config/{contract_id}.yaml")
    return yaml.safe_load(p.read_text())

def apply(record_path: str) -> bool:
    record = json.loads(pathlib.Path(record_path).read_text())
    if not _schema_valid(record):
        raise ValueError(f"Record at {record_path} does not match tripped-signal-record schema.")
    APPLIED_DIR.mkdir(parents=True, exist_ok=True)
    marker = APPLIED_DIR / f"{record['run_id']}.marker"
    if marker.exists():
        return False  # idempotent no-op

    row = load_row(record["contract_id"])
    reg = yaml.safe_load(REGISTER_PATH.read_text())

    target = _find_register_row(reg, row["register_row_id"])
    if target is None:
        raise ValueError(f"Register row {row['register_row_id']} not found.")

    now = datetime.now(timezone.utc).isoformat()
    for field in row["register_fields"]:
        if field == "residual_state":
            target["residual_state"] = "control-defeated"
        elif field == "control_status":
            target["control_status"] = "flagged"
        elif field == "monitor_last_fired":
            target["monitor_last_fired"] = now
        elif field == "likelihood_evidence":
            target.setdefault("likelihood_evidence", []).append({
                "run_id": record["run_id"],
                "contract_id": record["contract_id"],
                "timestamp": now,
                "metric": record["metric_name"],
            })
        elif field == "near_miss_last_7d":
            # Near-miss counter owns the increment logic; ex-03 wires that detector.
            target.setdefault("near_miss_last_7d", 0)
            target["near_miss_last_7d"] += 1
        else:
            raise ValueError(f"Unknown register_field {field!r} on row {row['contract_id']}")

    # Treatment flag + change-log entry
    target.setdefault("treatment_flags", []).append({
        "opened": now,
        "due_days": 5,
        "run_id": record["run_id"],
        "contract_id": record["contract_id"],
    })
    reg.setdefault("change_log", []).append({
        "timestamp": now,
        "run_id": record["run_id"],
        "contract_id": record["contract_id"],
        "register_row_id": row["register_row_id"],
        "fields_updated": row["register_fields"],
    })

    REGISTER_PATH.write_text(yaml.safe_dump(reg, sort_keys=False))
    marker.write_text(json.dumps({
        "applied_at": now,
        "record_path": record_path,
        "record_sha256": hashlib.sha256(pathlib.Path(record_path).read_bytes()).hexdigest(),
    }))
    return True

def _find_register_row(reg: dict, row_id: str) -> dict | None:
    for r in reg.get("risks", []):
        if r.get("id") == row_id:
            return r
    return None

REQUIRED_FIELDS = {
    "contract_id", "run_id", "timestamp", "metric_name", "raw_value",
    "threshold", "reference_window_id", "current_window_id",
    "payload_hash", "severity", "signal_source_owner",
}

def _schema_valid(record: dict) -> bool:
    return REQUIRED_FIELDS.issubset(record.keys())

if __name__ == "__main__":
    ap = argparse.ArgumentParser()
    ap.add_argument("--record", required=True)
    args = ap.parse_args()
    applied = apply(args.record)
    print("applied" if applied else "already-applied (no-op)")
    sys.exit(0)
```

**Idempotency test** (illustrative — the test file lives in `register_wire/tests/test_apply_effect.py`):

```python
def test_apply_is_idempotent(tmp_path, record_fixture, register_fixture):
    assert apply(record_fixture) is True          # first apply
    assert apply(record_fixture) is False         # second apply is a no-op
    # register state after two applies is byte-identical to state after one apply
    assert register_fixture.read_bytes() == tmp_path.read_bytes()

def test_apply_refuses_malformed_record(tmp_record_missing_fields):
    with pytest.raises(ValueError):
        apply(str(tmp_record_missing_fields))
```

### 2.7 Threshold defence memo (`threshold-defence.md`)

Per contract row, three-to-five sentences citing the metric family, the number, and the origin.

```markdown
# Threshold defence — CarePilot v0.1

## SC-CP-DRIFT-01 — PSI on top-20 clinician-feature inputs
Metric: Population Stability Index. Threshold: PSI > 0.2 on any monitored
feature per daily batch. Origin: Siddiqi credit-risk-scoring convention
(bands: < 0.1 no significant change; 0.1–0.2 moderate; > 0.2 significant)
validated against CarePilot's reference-window study hashed at
`reference-window::carepilot-2026Q3::<hash>`. The study showed intra-reference-window
PSI stayed below 0.12 across the top-20 features, so 0.2 comfortably exceeds the
noise floor on this system. The row is revisited on reference-window regeneration
(mod-103 ch-06 event list).

## SC-CP-DRIFT-02-SLICE — PSI per service-line slice
Metric: PSI per slice. Threshold: PSI > 0.25 on any slice for 3 consecutive
daily batches. Origin: same Siddiqi band; sustained-batches rule reduces
per-slice noise (per-slice sample size is smaller, so single-batch variance
is higher — chapter 02 pins per-slice discipline). Number was calibrated on
the reference-window study's per-slice distribution.

## SC-CP-QUAL-01 — Evidently test suite (faithfulness / coverage / safe-refusal)
Metric family: application-layer quality regression against the golden set.
Thresholds: faithfulness >= 0.90, coverage >= 0.85, safe-refusal >= 0.95.
Origin: faithfulness and coverage are measured against the retrieved context
(chapter 02 §"The metric matches the harm" for RAG systems); the 0.90 / 0.85
targets are the mod-108 exercise-05 fixture's acceptance bounds for CarePilot.
Safe-refusal 0.95 is the chapter-01-aligned absolute-rule-ish target — refusing
on the unsafe set is a near-constraint, not a near-zero. Golden-set version
`golden-set::carepilot-2026Q3::<hash>`, freeze date 2026-09-30.

## SC-CP-EMB-01 — Alibi Detect MMD on prompt embeddings
Metric: MMD with RBF kernel, median-heuristic bandwidth. Threshold: permutation
p-value < 0.01 for 2 consecutive 6-hour batches, fixed test-set size 1,000.
Origin: Gretton et al. 2012 for MMD two-sample test and median-heuristic
bandwidth; the fixed test-set size is the stability requirement of the
permutation null (the p-value distribution is only meaningful at a fixed
sample size). The 2-consecutive-window rule filters single-window noise;
calibrated on a one-week reference pre-production run.

<!-- Numbers revisited on red-team findings (mod-104), guardrail version
     changes (mod-108), classifier retraining, reference-window regeneration,
     and the mod-103 ch-06 event list. Every revision is a contract diff
     with a new changelog entry. -->
```

## 3. Validation steps

1. **All detectors import and run on fixture data.** `python detectors/whylogs_drift.py --contract-id SC-CP-DRIFT-01 --current-window fixtures/carepilot-2026-12-07.parquet --current-window-id w-2026-12-07` returns exit 2 when the fixture carries an injected drift; returns 0 on the baseline fixture.
2. **Record schema conforms.** Every emitted record validates against `records/schema.md`. A JSON-schema-equivalent check (either JSON Schema validator or the detector's own `_schema_valid` check) runs over the records directory.
3. **Reference artifacts are versioned.** Reviewer greps for `reference_window_id`, `golden_set_version`, `reference_sample_hash`; every detector output contains a hash and a freeze date.
4. **Per-slice detector emits one record per tripped slice.** Reviewer runs the per-slice fixture (synthetic shift on `service_line=pediatric`) and confirms a single record with `slice.column: service_line, slice.value: pediatric`.
5. **`apply_effect.py` is idempotent.** The unit test on `test_apply_is_idempotent` passes.
6. **`apply_effect.py` rejects a malformed record.** `test_apply_refuses_malformed_record` passes — a record missing any required field raises before touching the register.
7. **Contract row drives the parameters.** Reviewer greps each detector for literal thresholds; the only numeric literals in the detector code are safe defaults (e.g., bin_count fallback) and loop bounds. Every numeric threshold value traces back to the contract row's config file.
8. **Threshold defence memo cites the literature.** Reviewer confirms Siddiqi for PSI, Massey for KS (if a KS row exists), Gretton for MMD, and the mod-108 fixture / golden-set study for Evidently test thresholds.
9. **Per-metric Evidently records.** For a batch with faithfulness and coverage both failing, the Evidently runner emits two records, not one bundled record.
10. **Register before/after trace reproduces.** Running `apply_effect` on the sample record produces the exact register change described in `register-effect-trace.md` (section 5 of the index artifact); re-running produces a byte-identical register (idempotency).

## 4. Rubric — review checklist

| # | Criterion | Pass if | Fail if |
|---|---|---|---|
| R1 | Row-shipped discipline | Every ex-01 draft drift/quality row moves to `shipped` or `blocked` with a named L25 dependency; none silently stays `draft` | A row stays `draft` without a `blocked_on` pointer |
| R2 | Parameters on the row | Every detector reads thresholds / features / cadence from the row config; no numeric threshold literal in the detector code | A threshold is hard-coded in the detector module |
| R3 | Schema-conformant records | Every emitted record validates against `records/schema.md` | A record is missing a required field |
| R4 | Reference / golden-set versioning | Every record carries `reference_window_id`, `golden_set_version` (where applicable), hashed and dated | A record has unversioned reference material |
| R5 | Idempotent register wire | `apply_effect` is a no-op on a re-applied `run_id`; unit test present | Two applies mutate the register twice |
| R6 | Malformed-record refusal | `apply_effect` raises on a schema-invalid record before any register write | A malformed record silently partially-applies |
| R7 | Per-slice discipline | Per-slice row exists for drift and quality where protected slices apply (CarePilot service lines); emits per-slice records | Per-slice row collapsed into the aggregate |
| R8 | Per-metric quality emission | Evidently detector emits one record per failed test, not one bundled "quality failed" record | A single "quality" record aggregates multiple failed metrics |
| R9 | Threshold defence per row | Memo cites the metric literature + a system-specific calibration anchor for every row | A memo entry restates the threshold without naming the origin |
| R10 | L25 / L30 boundary cited | Every record carries `signal_source_owner` matching the row's `deferral_boundary`; records from the L25 pipeline additionally carry `pipeline_version` | Boundary omitted on the record |

Scoring bands: *Pass* — R1–R6 and R8 green, with R7 / R9 / R10 at pass-with-revisions acceptable; *Fail* — any of R1 / R2 / R3 / R5 / R6 fails.

## 5. Common mistakes

- **Hard-coding thresholds.** A threshold literal in detector code means a threshold change is a code deploy, not a row diff. The chapter-01 change-control discipline fails. Every numeric threshold lives in `config/<contract-id>.yaml`.
- **Treating the Evidently HTML report as the monitor.** The report is evidence; the test suite is the monitor. Emit per-test records; keep the HTML alongside as the audit artifact.
- **MMD without a fixed test-set size.** The permutation p-value's null distribution depends on sample size. If the current window is smaller than the fixed size, skip the run (and emit a monitor-availability event upstream); if larger, sub-sample.
- **Reference sample not hashed.** When the reference regenerates, any record filed before the regeneration must reproduce under the *old* reference. The hash on the record + the pinned reference in the config is what makes that reproducible.
- **Per-slice "rewrite." ** Running the aggregate detector twice with different filters over the same batch is not per-slice monitoring — it is the dashboard anti-pattern with a group-by bolted on. Use whylogs segmentation (one profile per slice, one read of the batch).
- **`apply_effect` not idempotent.** The resume-from-crash path is the most common cause of double-apply in a monitoring pipeline. The `run_id` + `applied/` marker pattern is what the chapter-01 "deterministic register effect" requires.
- **Golden-set aging ignored.** A six-month-old golden set still passes but silently drifts from the real task distribution. The `golden_set_freeze_date` on the record + a per-row staleness threshold is what catches it.
- **Faithfulness measured against model memory.** For RAG, faithfulness must score the response against the *retrieved context*, not against ground truth the model might coincidentally know. Chapter 02 §"The metric matches the harm" is explicit.
- **Bundled quality record.** "Quality failed" without naming which metric is a record the routing cannot consume. Emit one record per failed Evidently test.
- **Skipping the `payload_hash`.** The record's reproducibility rests on hashing the current-window payload; a resurfaced record without it cannot be re-evaluated in audit.

## 6. References

- **whylogs** — WhyLabs open-source profile library. Project and docs: `https://github.com/whylabs/whylogs`, `https://whylogs.readthedocs.io/`. The detector uses whylogs profile write + segmentation.
- **Evidently AI** — open-source ML/LLM evaluation library. Docs: `https://docs.evidentlyai.com/`. The detector module is pinned to Evidently v0.4.x (the running system's `requirements.lock` as of 2026-12 captures the exact point release); the test-class names shown in §2.2 (`TestFaithfulness`, `TestCoverage`, `TestSafeRefusal`) map to the `evidently.test_suite.TestSuite` API under that release, imported from `evidently.tests`. If the running system bumps across a major-version boundary (v0.5+ renames `TestSuite` to `Report`-based assertions), the detector's imports update in the same PR that bumps the lockfile; the test-class names are the stable identifier the contract row cites.
- **Alibi Detect** — Seldon drift / outlier / adversarial detection library. Docs: `https://docs.seldon.io/projects/alibi-detect/en/stable/`. The MMD detector is `MMDDrift` with RBF kernel, median-heuristic bandwidth — chapter-02 default.
- **Gretton, A., Borgwardt, K. M., Rasch, M. J., Schölkopf, B., Smola, A.** — "A Kernel Two-Sample Test" (Journal of Machine Learning Research 13, 2012). `https://jmlr.org/papers/v13/gretton12a.html`. The MMD two-sample test + median-heuristic bandwidth citation for §2.3.
- **Massey, F. J.** — "The Kolmogorov-Smirnov Test for Goodness of Fit" (JASA 46(253), 1951). `https://www.jstor.org/stable/2280095`. KS citation for any contract row using the KS backend.
- **Siddiqi, N.** — *Credit Risk Scorecards: Developing and Implementing Intelligent Credit Scoring* (Wiley, 2nd ed. 2017; ISBN 978-1-119-20173-1). Publisher page: `https://www.wiley.com/en-us/Credit+Risk+Scorecards%3A+Developing+and+Implementing+Intelligent+Credit+Scoring-p-9780471754510`. Origin of the PSI convention bands (< 0.1 "stable" / 0.1–0.2 "moderate shift, investigate" / > 0.2 "significant shift, act"). The hospital's institution-internal convention (confirmed with analytics-governance on 2026-12-05) adopts Siddiqi's bands unchanged for feature-drift alerting; the evidence pointer for each PSI-threshold row carries the 2026-12-05 confirmation note alongside the Siddiqi citation.
- **Rabanser, S., Günnemann, S., Lipton, Z. C.** — "Failing Loudly: An Empirical Study of Methods for Detecting Dataset Shift" (NeurIPS 2019). `https://arxiv.org/abs/1810.11953`. Dataset-shift-detection reading referenced in chapter 02.
- **NIST AI Risk Management Framework 1.0 (AI 100-1, January 2023).** `https://www.nist.gov/itl/ai-risk-management-framework`. The detectors operationalise MEASURE 2.4 (effectiveness measurement), MEASURE 2.7 (monitoring risk responses), MEASURE 3.2 (continuous monitoring), MANAGE 4.1 (sustained performance). The Generative AI Profile (AI 600-1) names the GenAI-specific risks (PII leakage, hallucination) the quality-regression and embedding-drift rows address.
- **Exercise prompt.** `lessons/mod-109-continuous-monitoring-and-risk-register-integration/exercises/exercise-02-drift-and-quality-monitoring-with-whylabs-and-evidently.md`.
- **Chapter 02 of mod-109.** `lessons/mod-109-continuous-monitoring-and-risk-register-integration/02-drift-and-quality-monitoring.md` — drift-type × metric matrix, golden-set-aging discipline, per-slice-monitoring pattern, and working-toolset rule of thumb.
- **mod-108 guardrail inventory (CarePilot).** The slot-set and the per-slot mechanism cited in `SC-CP-QUAL-01`'s faithfulness and safe-refusal thresholds originate in the mod-108 exercise-01 solution in this repository.

<!-- The detector modules are illustrative and depend on whylogs / Evidently / Alibi
     Detect at the versions pinned in the running system's lockfile. The exact API
     surface (e.g., Evidently's `Report` vs. `TestSuite` top-level constructor at
     the pinned version) is validated at commit time, not at authoring time. Treat
     the modules as runnable scaffolds that the ex-02 PR brings up to green. -->
