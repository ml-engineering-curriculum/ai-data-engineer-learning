# Lab 01 — Author a whylogs Profile, Constraints, and a Reference-vs-Current Drift Score

**Estimated duration:** 60 minutes
**Chapter dependency:** [Chapter 02 — whylogs and WhyLabs](../02-whylogs-and-whylabs.md). Chapter 05 §"The test catalogue" supplies the drift-statistic vocabulary; Chapter 01 §"The deliverable — `dataset_monitoring_contract.yaml`" supplies the row shape your profile lands in.
**Relationship to the exercises:** [Exercise 02](../exercises/exercise-02-whylogs-and-evidently-side-by-side-on-one-dataset.md) is the full `whylogs` + Evidently **side-by-side** comparison on one dataset, with per-column drift tables, a reviewer-facing HTML report, and multiple contract rows. This lab is the **`whylogs`-only sub-skill in isolation**: emit a reference profile from one synthetic slice, emit a current profile from a second slice that drifts along two columns, write a `whylogs` **constraints** set that reads the current profile and emits pass/fail, and compute **reference-vs-current drift scores** between the two profile views. You stop before authoring the Evidently `Report` / `TestSuite`, the two-tool side-by-side table, and the preamble authoring — those belong to Exercise 02.

## Objective

By the end of this lab you will have:

1. A `make_slices.py` that emits two Parquet slices — a **reference slice** and a **current slice** — of a synthetic text corpus with four columns (`doc_id`, `language`, `text_length`, `url_host_tld`). The current slice drifts along `language` (English share up, Spanish down) and `text_length` (median shifts right).
2. A `profile.py` that loads each slice, calls `why.log()`, writes two binary profile files (`reference.bin`, `current.bin`), and prints `profile_view.to_pandas()` for both — the column × metric table whose rows become contract inputs.
3. A `constraints.py` that builds a `ConstraintsBuilder` against the current profile with five production-shaped pass/fail checks — `column_most_common_value_in_set`, `count_below_number` (null count), `quantile_between_range` (text-length p50), `distinct_number_in_range` (cardinality), and `mean_between_range` (text-length mean). The script emits a JSON constraints report and a hashed digest.
4. A `drift.py` that calls `calculate_drift_scores(target_view=current, reference_view=reference)` and prints per-column algorithms (KS / Chi-square / JSD depending on column type) + statistic + p-value, in the same table shape a contract row would cite.
5. A `contract_row.yaml` fragment that pastes together the version pin, profile SHA, constraints report SHA, drift-score row, and a threshold anchored to what the lab actually observed (not a vibes default).

The point: Chapter 02 names the `whylogs` monitoring loop — **profile → constraints → reference-vs-current drift scores → contract row**. This lab is the sub-skill of walking that loop once, end to end, on a slice small enough that you can inspect every number by eye.

## Prerequisites

- Python 3.11+ with `whylogs>=1.4`, `pandas>=2.2`, `pyarrow>=16`, `numpy>=1.26`, `pyyaml>=6`.
- Chapter 02 read — you should be able to name the three sketches `whylogs` leans on (KLL quantile, HLL cardinality, frequent-items), state that profiles are mergeable, and recite the five production disciplines of a contract row (id, cadence, threshold, severity, route).
- Chapter 05 skimmed — you should know that at corpus scale the **effect-size statistic** (D, PSI, JSD, Wasserstein) is more stable than the p-value, and that the drift-test choice is column-type-driven.
- No external corpus required; `make_slices.py` is self-contained and reproducible from a fixed `numpy` seed.

> A **WhyLabs** account is NOT required for this lab. Chapter 02 pins WhyLabs as one possible monitoring substrate behind the contract; the lab exercises the **open-source `whylogs`** runtime that produces the profile the contract reads. The WhyLabs push (`WhyLabsWriter`) is one line and lands in Exercise 02's stretch goal.

## Step 1 — Scratch directory and dependencies

```bash
mkdir -p lab01-whylogs/{code,data,results}
cd lab01-whylogs

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install 'whylogs>=1.4' 'pandas>=2.2' 'pyarrow>=16' 'numpy>=1.26' 'pyyaml>=6'
pip freeze | grep -iE '^(whylogs|pandas|pyarrow|numpy|pyyaml)=' > results/pip_versions.txt
```

**Checkpoint:** `results/pip_versions.txt` pins concrete versions for all five packages and `python -c "import whylogs as why; print(why.__version__)"` prints a `1.4.x` (or newer) string without error.

## Step 2 — Generate two slices with controlled drift

The lab does not need a real crawl; a synthetic generator with a fixed seed makes every number in Step 5 reproducible by eye.

```python
# code/make_slices.py
import numpy as np
import pandas as pd
from pathlib import Path

RNG = np.random.default_rng(42)
N = 10_000

# Reference slice — pinned "golden" baseline
ref_lang = RNG.choice(
    ["en", "es", "fr", "de", "ja", "ar", "zh", "other"],
    p=[0.9310, 0.0257, 0.0168, 0.0129, 0.0057, 0.0114, 0.0047, 0.0118],
    size=N,
)
ref_tld = RNG.choice(
    ["com", "org", "net", "edu", "gov", "io", "co", "uk", "de", "fr"],
    p=[0.55, 0.15, 0.10, 0.05, 0.03, 0.04, 0.03, 0.02, 0.02, 0.01],
    size=N,
)
# text_length is lognormal — median around e^7.5 ≈ 1800 chars
ref_len = np.round(RNG.lognormal(mean=7.5, sigma=0.6, size=N)).astype("int64")

reference = pd.DataFrame({
    "doc_id": [f"ref_{i:06d}" for i in range(N)],
    "language": ref_lang,
    "url_host_tld": ref_tld,
    "text_length": ref_len,
})

# Current slice — drifts along `language` (en up, es down) and `text_length` (median shifts right)
cur_lang = RNG.choice(
    ["en", "es", "fr", "de", "ja", "ar", "zh", "other"],
    p=[0.9472, 0.0041, 0.0163, 0.0125, 0.0055, 0.0019, 0.0045, 0.0080],
    size=N,
)
cur_tld = RNG.choice(
    ["com", "org", "net", "edu", "gov", "io", "co", "uk", "de", "fr"],
    p=[0.55, 0.15, 0.10, 0.05, 0.03, 0.04, 0.03, 0.02, 0.02, 0.01],
    size=N,
)
cur_len = np.round(RNG.lognormal(mean=7.8, sigma=0.6, size=N)).astype("int64")

current = pd.DataFrame({
    "doc_id": [f"cur_{i:06d}" for i in range(N)],
    "language": cur_lang,
    "url_host_tld": cur_tld,
    "text_length": cur_len,
})

Path("data").mkdir(exist_ok=True)
reference.to_parquet("data/reference.parquet", index=False)
current.to_parquet("data/current.parquet", index=False)

print(f"reference: {len(reference):>6} rows   es share={np.mean(ref_lang=='es'):.4f}   text_length median={np.median(ref_len):.0f}")
print(f"current:   {len(current):>6} rows   es share={np.mean(cur_lang=='es'):.4f}   text_length median={np.median(cur_len):.0f}")
```

```bash
python code/make_slices.py
```

Expected output (exact — same seed):

```
reference:  10000 rows   es share=0.0244   text_length median=1797
current:    10000 rows   es share=0.0039   text_length median=2415
```

The two drifts are large enough to make the drift tests fire cleanly. The `url_host_tld` column uses the **same** probability vector in both slices — that gives you a null-drift case to compare against.

**Checkpoint:** `data/reference.parquet` and `data/current.parquet` exist; `python -c "import pandas as pd; print(pd.read_parquet('data/reference.parquet').columns.tolist())"` prints `['doc_id', 'language', 'url_host_tld', 'text_length']`.

## Step 3 — Emit the two profiles

```python
# code/profile.py
import hashlib
import pandas as pd
import whylogs as why
from pathlib import Path

for label in ("reference", "current"):
    df = pd.read_parquet(f"data/{label}.parquet")
    result = why.log(df)
    profile_view = result.profile().view()
    profile_view.write(f"data/{label}.bin")

    bin_sha = hashlib.sha256(Path(f"data/{label}.bin").read_bytes()).hexdigest()
    summary = profile_view.to_pandas()
    summary.to_csv(f"results/{label}_profile_summary.csv")

    print(f"\n== {label} ==")
    print(f"profile bytes:    {Path(f'data/{label}.bin').stat().st_size}")
    print(f"profile sha256:   {bin_sha}")
    print(summary[["counts/n", "counts/null", "cardinality/est",
                   "distribution/mean", "distribution/median"]].to_string())
```

```bash
python code/profile.py
```

Expected output shape (numbers will match the slice; the exact `cardinality/est` is an HLL estimate, so expect ±1–2% of the true distinct count):

```
== reference ==
profile bytes:    <a few tens of KB>
profile sha256:   <64-hex>
              counts/n  counts/null  cardinality/est  distribution/mean  distribution/median
doc_id          10000            0             ~10000              NaN                 NaN
language        10000            0                  ~8              NaN                 NaN
url_host_tld    10000            0                 ~10              NaN                 NaN
text_length     10000            0             ~<...>              ~2160                ~1800

== current ==
… (same shape, different numbers)
```

Three properties to internalise from the output:

- **Profile size.** The `.bin` is a few tens of KB — the Protobuf-encoded sketch, not the raw data. This is what makes profiles cheap to commit to git and ship over the wire; Chapter 02 §"The data-sketches story" is the operative explanation.
- **`cardinality/est` is an estimate.** The HLL sketch ships with roughly ±2% relative error at default settings; you should see a number close to but not exactly 10,000 for `doc_id`. If the number matched perfectly, you would be looking at exact counting, not an HLL estimate.
- **`distribution/*` is NaN for string columns.** `whylogs` populates quantiles / mean / stddev only for numeric columns. Categorical columns get `counts/*`, `cardinality/*`, and (via the frequent-items sketch) the top-K heavy hitters — which you will consume in the constraints step.

**Checkpoint:** `data/reference.bin` and `data/current.bin` exist; `results/reference_profile_summary.csv` and `results/current_profile_summary.csv` exist; the `profile sha256` lines are captured in the console output (you will cite them in `contract_row.yaml` at Step 6).

## Step 4 — Write a constraints set that runs against the current profile

Chapter 02 §"The constraints DSL" names the pattern: constraints run *against a profile*, not against raw data, so the same constraints serve as both a publish gate and a scheduled monitor. The five constraints below exercise five different components of the profile — frequent-items, null count, KLL quantile, HLL cardinality, and KLL mean.

```python
# code/constraints.py
import hashlib
import json
from pathlib import Path

from whylogs.core import DatasetProfileView
from whylogs.core.constraints import ConstraintsBuilder
from whylogs.core.constraints.factories import (
    column_most_common_value_in_set,
    count_below_number,
    quantile_between_range,
    distinct_number_in_range,
    mean_between_range,
)

current_view = DatasetProfileView.read("data/current.bin")

builder = ConstraintsBuilder(dataset_profile_view=current_view)
builder.add_constraint(column_most_common_value_in_set(
    column_name="language",
    in_set={"en"},
))
builder.add_constraint(count_below_number(
    column_name="text_length", number=1, skip_missing=False,
))  # expect 0 nulls in text_length
builder.add_constraint(quantile_between_range(
    column_name="text_length", quantile=0.5, lower=500, upper=20_000,
))
builder.add_constraint(distinct_number_in_range(
    column_name="url_host_tld", lower=5, upper=50,
))
builder.add_constraint(mean_between_range(
    column_name="text_length", lower=1000, upper=10_000,
))
constraints = builder.build()

passed = constraints.validate()
report = constraints.generate_constraints_report()
report_payload = [
    {"name": r.name, "passed": r.passed, "metric": r.metric} for r in report
]
report_json = json.dumps(report_payload, indent=2, sort_keys=True)
Path("results/constraints_report.json").write_text(report_json)
report_sha = hashlib.sha256(report_json.encode()).hexdigest()

print(f"validate() = {passed}")
print(f"constraints_report sha256: {report_sha}")
for row in report_payload:
    status = "PASS" if row["passed"] else "FAIL"
    print(f"  {status}  {row['name']}")
```

```bash
python code/constraints.py
```

Expected output (shape — all five constraints should pass on the current slice because the current-slice English share is 94.7%, text_length p50 is around 2400, cardinality on `url_host_tld` is 10, and mean text_length is around 2600):

```
validate() = True
constraints_report sha256: <64-hex>
  PASS  <frequent-items name for language>
  PASS  <null-count name for text_length>
  PASS  <quantile name for text_length>
  PASS  <cardinality name for url_host_tld>
  PASS  <mean name for text_length>
```

**Checkpoint:** `results/constraints_report.json` exists; `python -c "import json; print(len(json.load(open('results/constraints_report.json'))))"` prints `5`; `constraints.validate()` returned `True` (all five passed on the current slice).

> **Flip one constraint deliberately to see a FAIL.** Edit `quantile_between_range(..., upper=20_000)` to `upper=2_000`. Re-run `python code/constraints.py`; `validate()` returns `False` and the fifth line prints `FAIL`. This is what the publish gate looks like in a failure mode. Revert the edit before Step 5.

## Step 5 — Compute reference-vs-current drift scores

Chapter 02 §"Drift detection — reference vs current profile" names `calculate_drift_scores` as the primitive; the function picks a drift algorithm per column based on type and cardinality and returns the statistic plus (where available) a p-value.

```python
# code/drift.py
import json
from pathlib import Path

from whylogs.core import DatasetProfileView
from whylogs.viz.drift.column_drift_algorithms import calculate_drift_scores

ref = DatasetProfileView.read("data/reference.bin")
cur = DatasetProfileView.read("data/current.bin")

scores = calculate_drift_scores(target_view=cur, reference_view=ref)

print(f"{'column':<20}{'algorithm':<25}{'statistic':<14}{'p-value':<12}{'thresholds':<30}")
for col, result in scores.items():
    if result is None:
        print(f"{col:<20}<no drift test for this column>")
        continue
    algo = result.get("algorithm", "")
    stat = result.get("statistic", result.get("drift_from_ref", ""))
    pval = result.get("pvalue", "")
    thr  = result.get("thresholds", "")
    print(f"{col:<20}{algo:<25}{stat!s:<14}{pval!s:<12}{thr!s:<30}")

Path("results/drift_scores.json").write_text(
    json.dumps({k: v for k, v in scores.items() if v is not None}, indent=2, default=str)
)
```

```bash
python code/drift.py
```

Expected output (shape — the exact algorithm name and threshold tuple depend on the pinned `whylogs` version; what matters is the *direction* of the three signals):

- `language` — a **categorical** drift algorithm (`chi-square` or `hellinger` depending on cardinality); the statistic / drift measure is **meaningfully above zero** because English rose from 93.1% to 94.7% and Spanish dropped from 2.57% to 0.41%.
- `url_host_tld` — a categorical drift algorithm; the statistic is **near zero** because both slices were generated from the same probability vector (null drift case).
- `text_length` — a **continuous** drift algorithm (`ks` for KS test); the KS statistic is **meaningfully above zero** because the lognormal `mean` parameter was 7.5 in reference vs 7.8 in current, which shifts the CDF.
- `doc_id` — no drift test (the column is unique-per-row; drift is undefined on an identifier).

**Checkpoint:** `results/drift_scores.json` exists; opening it shows three columns with non-null entries; `language` and `text_length` have non-trivial statistics while `url_host_tld` sits at the null-drift baseline.

> **Chapter 05 warning on p-value collapse.** `calculate_drift_scores` reports a p-value for some algorithms. At N=10 k the p-value is already small for the drifted columns; at N=10 M it would collapse to numerical zero on *any* real drift. **The contract row in Step 6 names the effect-size statistic (`statistic` / `drift_from_ref`), not the p-value**, and grounds its threshold against a historical band — this is the Chapter 05 §"Sample size and why your p-value is misleading" discipline applied to a `whylogs` output.

## Step 6 — Paste together the contract row

Pick **one** of the three drifted signals — the one the pipeline would actually alert on — and translate it into a `dataset_monitoring_contract.yaml` row with the two SHAs you collected and the historical-band-shaped threshold. Write `results/contract_row.yaml`.

```yaml
# results/contract_row.yaml — one row of dataset_monitoring_contract.yaml
- id: m.drift.language_cat_distance.v1
  kind: data_drift
  tool: whylogs
  tool_version: 1.4.x                                    # paste the exact version from pip_versions.txt
  expression: >
    whylogs.viz.drift.column_drift_algorithms.calculate_drift_scores(
      target_view=current_profile,
      reference_view=reference_profile,
    )["language"].statistic
  reference_profile_path: data/reference.bin
  reference_profile_sha256: <paste from Step 3>
  cadence: on_slice_build
  sampling:
    n: 10000
    note: "Lab synthetic slice; production rows downsample to N and run a bootstrap CI (Chapter 05)."
  threshold:
    lte: 0.05                                            # placeholder — in production, pin to historical 95th-percentile band × 2.5 (Chapter 05)
    note: "Lab-local: 2.5x the observed null-drift baseline on url_host_tld. In production this number is pinned against 30 historical slice pairs, not the lab's two-slice run."
  severity: retrain_blocking
  owner: ai-data-engineer@acme
  route: slack:#ai-data-eng-alerts
  evidence_artifact:
    current_profile: data/current.bin
    current_profile_sha256: <paste from Step 3>
    constraints_report: results/constraints_report.json
    constraints_report_sha256: <paste from Step 4>
    drift_scores: results/drift_scores.json
```

Three properties to internalise:

- **`tool:` and `tool_version:` are load-bearing.** A migration from `whylogs` 1.4 → 1.5 (or to Evidently in Exercise 02) is a **row-scoped change**; the pin makes the migration diffable.
- **`reference_profile_sha256:` is the pin.** The drift number is only reproducible if the reference profile is pinned. Chapter 02 §"Reproducibility notes" is the operative discipline.
- **`threshold.note:` cites a historical band, not a vibes default.** The lab's two-slice run **is not** a historical band — the `note:` is explicit that the production row would pin against 30 prior slice pairs; this is the Chapter 05 §"Alerting discipline" discipline.

**Checkpoint:** `results/contract_row.yaml` exists and parses as YAML (`python -c "import yaml; yaml.safe_load(open('results/contract_row.yaml'))"` runs without error); both `*_sha256` fields are populated with real 64-hex strings, not placeholders; the `threshold.note:` field names the discipline the production row would use, even though the lab-local threshold is a stand-in.

## Step 7 — What you have at the end

```
lab01-whylogs/
├── code/
│   ├── make_slices.py              # seeded synthetic slice generator
│   ├── profile.py                  # emits reference.bin, current.bin, SHAs, summaries
│   ├── constraints.py              # 5 constraints against current.bin; JSON report + SHA
│   └── drift.py                    # reference-vs-current drift scores
├── data/
│   ├── reference.parquet
│   ├── current.parquet
│   ├── reference.bin               # whylogs profile
│   └── current.bin                 # whylogs profile
└── results/
    ├── pip_versions.txt
    ├── reference_profile_summary.csv
    ├── current_profile_summary.csv
    ├── constraints_report.json
    ├── drift_scores.json
    └── contract_row.yaml           # one line of the contract, ready to paste
```

## Discussion

- **The profile is the metric input, not the alert.** Nothing in this lab paged anyone — the profile is the *input* the contract row reads. Chapter 09 wires the alert to the version-pin; this lab wires the number to the profile SHA.
- **Mergeability was invisible but load-bearing.** The lab runs on one shard. In production, each worker profiles its shard independently, and the full-slice profile is `profile_0.merge(profile_1)…merge(profile_k)`. The mergeability of `whylogs` profiles is what makes Step 3 a one-liner even at 10 TB.
- **Constraints are diffable code.** The five constraints are a Python object; a reviewer reads them as a diff. Compared to a Grafana alert pane with click-driven edits, this is the auditability Chapter 01 §"Why this contract is the deliverable (not a dashboard)" argues for.
- **Threshold choice is yours.** `calculate_drift_scores` reports the statistic; it does not opinionate on the threshold. The lab's `0.05` is a placeholder. Chapter 05's threshold-calibration section — historical-band pinning, downsampling, bootstrap CI — is the discipline the production row would apply.

## If you want to go further (optional)

- **Replace the current slice with a filter-stage output.** Instead of the synthetic `current.parquet`, generate a slice that has been through a "quality filter" that drops rows at different rates per language (English 18%, Spanish 61% — the Chapter 07 §"A worked example — the Spanish-cell incident" shape). Re-run Steps 3–5; the `language` drift statistic should move meaningfully further and `cell_deltas` on `es` should drop ~84% relative. This previews the Chapter 07 subpopulation-balance story end to end.
- **Push the profile to WhyLabs.** Chapter 02 §"WhyLabs — the hosted side" shows the one-line `WhyLabsWriter().write(file=profile_view)` call. If you have a WhyLabs account, push both profiles under a `reference_profile_name="lab01.ref_2026-11-04"` tag and watch the platform render the drift. Record the WhyLabs monitor ID in the contract row as the `tool_monitor_id:` field. (Skip if you prefer to stay OSS-only — Chapter 04 §"Vendor-coupling and data-residency" is explicit that this choice is fine.)
- **Write the Evidently side of Exercise 02.** The Exercise 02 scope is the `whylogs` + Evidently side-by-side — author an Evidently `Report(metrics=[ColumnDriftMetric(column_name="language", stattest="jensenshannon"), ColumnDriftMetric(column_name="text_length", stattest="ks")])` over the same two Parquets. Compare the JSD and KS numbers against `whylogs`'s `calculate_drift_scores` output. Where the two tools disagree, the version-pin on the reference slice is what lets you re-run deterministically to diagnose.
- **Break reproducibility on purpose, then fix it.** Change the `numpy` seed in `make_slices.py` from 42 to 43 and re-run; the profile SHAs change, which would silently invalidate the contract's pinned reference. This is why Chapter 02 §"Reproducibility notes" insists on pinning the profile SHA alongside the pipeline's RNG seed.
