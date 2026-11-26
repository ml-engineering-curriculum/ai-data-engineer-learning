# Lab 02 — Watch the p-Value Collapse at Growing N (Pick the Effect-Size Statistic)

**Estimated duration:** 60 minutes
**Chapter dependency:** [Chapter 05 — Measuring data drift at the input level](../05-data-drift-measurement.md). Chapter 03 §"A minimal TestSuite — the pass/fail shape" supplies the `TestColumnDrift(..., stattest=..., threshold=...)` shape your contract row ends up using.
**Relationship to the exercises:** [Exercise 02](../exercises/exercise-02-whylogs-and-evidently-side-by-side-on-one-dataset.md) puts the full `whylogs` + Evidently side-by-side on one dataset with reviewer-facing reports and multiple contract rows; the threshold calibration is one slice of that larger scope. This lab is the **threshold-and-statistic sub-skill in isolation**: run the **same four drift tests** (KS, Chi-square, PSI, Jensen-Shannon) over **synthetic reference-vs-current data at five sample sizes** (N = 100, 1 k, 10 k, 100 k, 1 M), tabulate statistic + p-value at every (test, N) cell, **watch the p-value collapse** while the effect-size statistic stays roughly constant, and finally pick a **threshold on the effect-size scalar with a bootstrap CI on its lower bound** — the Chapter 05 §"Sample size and why your p-value is misleading" discipline made concrete. You stop before authoring the full Evidently `Report` / `TestSuite` or the preamble work — those belong to Exercise 02.

## Objective

By the end of this lab you will have:

1. A `generators.py` that produces two reproducible samples per column — a **continuous numeric** sample (two Normals whose means differ by a fixed effect) and a **categorical** sample (two multinomials whose probability vectors differ along one cell) — at five sample sizes.
2. A `run_tests.py` that computes four drift tests at each sample size: **KS** (on the continuous column), **Chi-square** and **PSI** (on the categorical column), **JSD** (on the categorical column). Each cell records the statistic, the p-value if the test reports one, and the elapsed wall-clock seconds.
3. A `collapse_table.md` that prints the (test × sample-size) matrix with p-values on the left and effect-size statistics on the right, so you can see the collapse and the stability side by side.
4. A `bootstrap_ci.py` that, for each effect-size statistic at N = 10 k and N = 100 k, runs **B = 1,000** bootstrap resamples and reports the 95% CI; the **lower bound** of that CI is the number the contract row's threshold compares against, per Chapter 05.
5. A `threshold_choice.md` with the picked threshold for the categorical-drift row — anchored to the bootstrap-CI lower bound and framed against a historical band, not the point estimate — plus a one-paragraph defence citing Chapter 05 §"Sample size and why your p-value is misleading" and §"Alerting discipline".

The point: Chapter 05 pins the discipline — monitor the **effect-size** statistic (D, PSI, JSD, Wasserstein) not the p-value; downsample to a fixed N; bootstrap the statistic; alert on the CI's lower bound. This lab turns that discipline into two numbers and a diff: the p-value-at-N table shows why the usual `p < 0.05` recipe fails at corpus scale, and the bootstrap-CI number is the one the contract row cites.

## Prerequisites

- Python 3.11+ with `numpy>=1.26`, `scipy>=1.12`, `pandas>=2.2`.
- Chapter 05 read — you should be able to name the four stattests (KS, Chi-square, PSI, Jensen-Shannon), state the standard PSI thresholds (< 0.1 stable, 0.1–0.25 moderate, > 0.25 significant), and quote the §"Sample size and why your p-value is misleading" three mitigations verbatim (effect size not p-value; downsample to fixed N; bootstrap CI on the lower bound).
- Chapter 03 skimmed — you should know Evidently's `TestColumnDrift(column_name=..., stattest=..., threshold=...)` shape so the final `threshold_choice.md` row is in the same shape a `TestSuite` would consume.
- No external data required; the generators are seeded for byte-identical reruns.

## Step 1 — Scratch directory and dependencies

```bash
mkdir -p lab02-collapse/{code,data,results}
cd lab02-collapse

python -m venv .venv
source .venv/bin/activate

pip install 'numpy>=1.26' 'scipy>=1.12' 'pandas>=2.2'
pip freeze | grep -iE '^(numpy|scipy|pandas)=' > results/pip_versions.txt
```

**Checkpoint:** `results/pip_versions.txt` pins concrete versions for all three packages.

## Step 2 — Author the synthetic generators

Two columns, two drift shapes. Each generator is deterministic from its seed — rerunning produces byte-identical samples.

```python
# code/generators.py
import numpy as np

# Continuous numeric drift — two Normals whose means differ by 0.10
# (small-but-real effect: a 10% of a standard deviation shift)
def continuous_sample(n, ref=True, seed=0):
    rng = np.random.default_rng(seed)
    mean = 0.0 if ref else 0.10
    return rng.normal(loc=mean, scale=1.0, size=n)

# Categorical drift — 8 categories; en share rises from 93.1% to 94.7%, es drops from 2.57% to 0.41%
# (the shape of the Chapter 07 §"A worked example — the Spanish-cell incident" scenario)
CATEGORIES = ["en", "es", "fr", "de", "ja", "ar", "zh", "other"]
REF_P = np.array([0.9310, 0.0257, 0.0168, 0.0129, 0.0057, 0.0114, 0.0047, 0.0118])
CUR_P = np.array([0.9472, 0.0041, 0.0163, 0.0125, 0.0055, 0.0019, 0.0045, 0.0080])
assert np.isclose(REF_P.sum(), 1.0) and np.isclose(CUR_P.sum(), 1.0)

def categorical_sample(n, ref=True, seed=0):
    rng = np.random.default_rng(seed)
    p = REF_P if ref else CUR_P
    return rng.choice(CATEGORIES, p=p, size=n)
```

**Checkpoint:** `python -c "from code.generators import continuous_sample, categorical_sample; print(len(continuous_sample(100)), len(categorical_sample(100)))"` prints `100 100` without error.

## Step 3 — Implement the four drift tests

Evidently's stattests (`ks`, `chisquare`, `psi`, `jensenshannon`) are built on `scipy.stats` and small amounts of hand code. Re-implement them here so the arithmetic is visible; in production you call Evidently's `TestColumnDrift(..., stattest=...)` and get the same number.

```python
# code/tests_lib.py
import numpy as np
from scipy import stats

def ks_test(ref_values, cur_values):
    """KS on continuous samples. Returns (D-statistic, p-value)."""
    result = stats.ks_2samp(ref_values, cur_values)
    return float(result.statistic), float(result.pvalue)

def _counts_aligned(ref_cat, cur_cat, categories):
    ref_counts = np.array([np.sum(ref_cat == c) for c in categories])
    cur_counts = np.array([np.sum(cur_cat == c) for c in categories])
    return ref_counts, cur_counts

def chisquare_test(ref_cat, cur_cat, categories):
    """Chi-square on two categorical samples with aligned categories. Returns (chi2, p-value)."""
    ref_counts, cur_counts = _counts_aligned(ref_cat, cur_cat, categories)
    # Scale ref to cur's total so both arrays sum to the same N (expected-counts shape)
    expected = ref_counts * (cur_counts.sum() / ref_counts.sum())
    # Guard against zero expected cells (sparse Chi-square) with a tiny floor
    expected = np.where(expected == 0, 1e-9, expected)
    chi2 = float(np.sum((cur_counts - expected) ** 2 / expected))
    pvalue = float(1.0 - stats.chi2.cdf(chi2, df=len(categories) - 1))
    return chi2, pvalue

def _probs(ref_cat, cur_cat, categories, smoothing=1e-6):
    ref_counts, cur_counts = _counts_aligned(ref_cat, cur_cat, categories)
    p = (ref_counts + smoothing) / (ref_counts.sum() + smoothing * len(categories))
    q = (cur_counts + smoothing) / (cur_counts.sum() + smoothing * len(categories))
    return p, q

def psi(ref_cat, cur_cat, categories, smoothing=1e-6):
    """PSI = sum_i (q_i - p_i) * ln(q_i / p_i). Returns (scalar, None)."""
    p, q = _probs(ref_cat, cur_cat, categories, smoothing)
    return float(np.sum((q - p) * np.log(q / p))), None

def jsd(ref_cat, cur_cat, categories, smoothing=1e-6):
    """Jensen-Shannon divergence (log base 2, so JSD ∈ [0, 1]). Returns (scalar, None)."""
    p, q = _probs(ref_cat, cur_cat, categories, smoothing)
    m = 0.5 * (p + q)
    def kl(a, b):
        mask = a > 0
        return float(np.sum(a[mask] * np.log2(a[mask] / b[mask])))
    return float(0.5 * kl(p, m) + 0.5 * kl(q, m)), None
```

**Checkpoint:** `python -c "from code.tests_lib import ks_test, psi, jsd, chisquare_test; print('ok')"` prints `ok`.

## Step 4 — Run the four tests at five sample sizes

This is the collapse demo. Walk `N ∈ {100, 1_000, 10_000, 100_000, 1_000_000}` and record statistic + p-value for every (test, N) cell. At the largest N the p-values will collapse to numerical zero; the effect-size scalars will barely move.

```python
# code/run_tests.py
import json
import time
from pathlib import Path

from generators import (
    continuous_sample, categorical_sample, CATEGORIES,
)
from tests_lib import ks_test, chisquare_test, psi, jsd

SAMPLE_SIZES = [100, 1_000, 10_000, 100_000, 1_000_000]
SEED_REF = 1234
SEED_CUR = 5678

rows = []
for n in SAMPLE_SIZES:
    # Continuous
    r = continuous_sample(n, ref=True,  seed=SEED_REF)
    c = continuous_sample(n, ref=False, seed=SEED_CUR)
    t0 = time.perf_counter()
    stat, pv = ks_test(r, c)
    dt = time.perf_counter() - t0
    rows.append({"n": n, "test": "ks",        "column": "continuous", "statistic": stat, "p_value": pv, "elapsed_s": dt})

    # Categorical — same seeds for every size to keep the lineage comparable
    r = categorical_sample(n, ref=True,  seed=SEED_REF)
    c = categorical_sample(n, ref=False, seed=SEED_CUR)

    for name, fn in [("chisquare", chisquare_test), ("psi", psi), ("jsd", jsd)]:
        t0 = time.perf_counter()
        if name == "chisquare":
            stat, pv = fn(r, c, CATEGORIES)
        else:
            stat, pv = fn(r, c, CATEGORIES)
        dt = time.perf_counter() - t0
        rows.append({"n": n, "test": name, "column": "categorical", "statistic": stat, "p_value": pv, "elapsed_s": dt})

Path("results/tests_raw.json").write_text(json.dumps(rows, indent=2))

# Pretty-print the collapse table
import pandas as pd
df = pd.DataFrame(rows)
print("\n== statistic (effect size) ==")
print(df.pivot(index="test", columns="n", values="statistic").to_string(float_format="%.4f"))
print("\n== p-value (NaN == test does not emit a p-value) ==")
print(df.pivot(index="test", columns="n", values="p_value").to_string(float_format="%.4g"))
```

```bash
python code/run_tests.py | tee results/collapse_raw.txt
```

Expected output shape (exact digits depend on the seeds; the **direction** is what matters):

- **Effect-size table.** The KS D-statistic sits in a narrow band across all five N (small variance; the shift of 0.10 standard deviations is real and stable). PSI / JSD on the categorical sit in similar bands. Chi-square rises super-linearly with N — because it is a *count-based* statistic, the raw chi-square value explodes with sample size and is **not** a stable effect-size scalar on its own. The lesson: not every "statistic" column is an effect size — in production, convert chi-square to **Cramér's V** (Chapter 07 §"The measures") for a size-independent effect-size scalar.
- **P-value table.** At N = 100 you see non-trivial p-values (0.01 ... 0.30 range depending on the test and the random draw). By N = 10 k almost every p-value is already `< 1e-4`. By N = 1 M every p-value is `0.0` (or hits `scipy`'s underflow). This is the collapse Chapter 05 §"Sample size and why your p-value is misleading" names.

**Checkpoint:** `results/tests_raw.json` and `results/collapse_raw.txt` exist; opening `collapse_raw.txt` shows the two pivoted tables with the exact shape above.

## Step 5 — Write up the collapse table

Translate the two pivot tables into `results/collapse_table.md`, annotate each row with one sentence naming what the chapter predicts the number should do, and highlight the **Chi-square row** as the one that looks like a stable effect size but **is not** (its growth with N is a sample-size artifact, not a drift signal).

```markdown
## Collapse of the p-value vs. stability of the effect size

| Test        | Signal type    | Statistic @ N=100 → N=1M | p-value @ N=100 → N=1M | What Chapter 05 predicts |
|-------------|----------------|--------------------------|------------------------|---------------------------|
| KS          | continuous     | roughly stable band       | <some> → 0            | D-statistic is an effect size — stable in N; p collapses with power. |
| Chi-square  | categorical    | growing ~linearly in N    | <some> → 0            | Raw χ² is **not** an effect size (growth is a sample-size artifact); report Cramér's V instead (Chapter 07). |
| PSI         | categorical    | roughly stable band       | — (no p-value)        | PSI is a size-independent effect size; treat it on the FICO / Siddiqi heritage bands (< 0.1 stable, 0.1–0.25 moderate, > 0.25 significant). |
| Jensen-Shannon | categorical | roughly stable band       | — (no p-value)        | JSD ∈ [0, 1] is size-independent; chosen when the categorical axis has a long tail. |

**The headline:** at N = 1 M, `p < 0.05` is almost always `True` on any real drift — and the alert is meaningless. The contract row cites the **effect-size statistic**, not the p-value, and the threshold is pinned against a historical band of that statistic (Chapter 05 §"Alerting discipline").
```

Fill in the exact numbers from `results/collapse_raw.txt`.

**Checkpoint:** `results/collapse_table.md` contains the four-row table with lab-local numbers in the "Statistic" and "p-value" columns and the Chapter 05 prediction column already filled.

## Step 6 — Bootstrap a CI on the effect-size statistic

The final discipline — alert on the **lower bound** of a bootstrap CI, not the point estimate. Run B = 1,000 bootstrap resamples at N = 10 k and N = 100 k for PSI and JSD; report mean, 2.5th percentile, 97.5th percentile.

```python
# code/bootstrap_ci.py
import json
import numpy as np
from pathlib import Path

from generators import categorical_sample, CATEGORIES
from tests_lib import psi, jsd

B = 1000
RNG = np.random.default_rng(99)

def one_bootstrap_ci(n, test_name, test_fn, b=B):
    r = categorical_sample(n, ref=True,  seed=1234)
    c = categorical_sample(n, ref=False, seed=5678)
    boots = []
    for i in range(b):
        r_boot = r[RNG.integers(0, len(r), size=len(r))]
        c_boot = c[RNG.integers(0, len(c), size=len(c))]
        stat, _ = test_fn(r_boot, c_boot, CATEGORIES)
        boots.append(stat)
    boots = np.array(boots)
    return {
        "n": n, "test": test_name,
        "point": float(np.mean([test_fn(r, c, CATEGORIES)[0] for _ in range(1)])),
        "mean":  float(boots.mean()),
        "ci_lo": float(np.percentile(boots, 2.5)),
        "ci_hi": float(np.percentile(boots, 97.5)),
    }

results = []
for n in (10_000, 100_000):
    for name, fn in (("psi", psi), ("jsd", jsd)):
        results.append(one_bootstrap_ci(n, name, fn))

Path("results/bootstrap_ci.json").write_text(json.dumps(results, indent=2))
for row in results:
    print(f"n={row['n']:>7}  test={row['test']:<4}  point={row['point']:.4f}  "
          f"mean={row['mean']:.4f}  95% CI [{row['ci_lo']:.4f}, {row['ci_hi']:.4f}]")
```

```bash
python code/bootstrap_ci.py | tee results/bootstrap_ci.txt
```

Expected output shape (lab-local numbers):

- PSI and JSD both narrow as N grows (the CI tightens around a stable mean). The **lower bound** of the 95% CI is what the alert checks. At N = 10 k the lower bound sits somewhat below the point estimate; at N = 100 k they converge. This is the Chapter 05 §"Sample size and why your p-value is misleading" §(3) mitigation made concrete.
- If the lower bound crosses your chosen threshold the monitor fires; if the **point estimate** crosses but the lower bound does not, it is noise in the current slice and the alert *should not* fire.

**Checkpoint:** `results/bootstrap_ci.txt` exists and shows four rows (N × test). The CI widths narrow visibly from N = 10 k to N = 100 k for both statistics.

## Step 7 — Pick the threshold and write it up

Open `results/threshold_choice.md` and record the final choice. The row below is the same shape Exercise 02's full contract row will use.

```markdown
## Threshold choice for `m.drift.language_jsd.v1`

- **Statistic:** Jensen-Shannon divergence (JSD), log₂ base, with Laplace smoothing (α = 1e-6).
- **Sample discipline:** downsample to N = 50 k per side (Chapter 05 §"Sample size and why your p-value is misleading"). If the pipeline's rolling sample is smaller, record the actual N in the alert payload.
- **Bootstrap:** B = 1 000 resamples; alert on the 2.5th-percentile lower bound of the JSD distribution, not the point estimate.
- **Threshold (lab-local anchor):** `lte: 0.02`.
- **Note:** In production the threshold is pinned to **2.5× the 95th-percentile of 30 prior slice pairs' JSD values**. The lab's single two-slice run is a *demo* of the discipline, not a historical band — promoting the lab number to a production threshold without the historical-band work would exactly reproduce the whipsaw failure mode Chapter 05 §"Alerting discipline" warns against.
- **Severity:** `retrain_blocking`. A language-mix shift is a retrain-decision signal; route Slack, not PagerDuty.
- **Why not p-value.** At the pipeline's typical N (≥ 10⁵ docs) the Chi-square and KS p-values collapse to numerical zero on any real-world drift (see `collapse_table.md`). Monitoring p-values generates a near-daily alert that correlates with sample size, not with drift — the on-call rotation learns to ignore it, and the contract becomes dead paper.
- **Why not point estimate.** The 95% CI on JSD at N = 10 k is wide; alerting on the point estimate produces alerts on random draw noise. The lower bound is the stable signal — this is the Chapter 05 §"Sample size and why your p-value is misleading" §(3) mitigation.
- **Why not Chi-square.** Raw χ² grows with N (see `collapse_table.md` row 2). The size-independent effect-size scalar is Cramér's V; use it when a chi-square-flavoured statistic is wanted (Chapter 07 §"The measures"). For a language-mix shift where PSI / JSD are already in the toolbox, JSD is the pick.
```

**Checkpoint:** `results/threshold_choice.md` contains the five-field threshold (statistic, sample discipline, bootstrap, threshold, note) plus the three "why not" rationales (p-value, point estimate, Chi-square), each pointing at the Chapter 05 section that authored the rule.

## Step 8 — What you have at the end

```
lab02-collapse/
├── code/
│   ├── generators.py                # seeded continuous + categorical generators
│   ├── tests_lib.py                 # KS / Chi-square / PSI / JSD
│   ├── run_tests.py                 # four tests × five N cells
│   └── bootstrap_ci.py              # B=1000 CI on PSI and JSD at N=10k, 100k
├── data/                            # no pre-generated data; seeded in memory
└── results/
    ├── pip_versions.txt
    ├── tests_raw.json
    ├── collapse_raw.txt             # two pivot tables (statistic + p-value)
    ├── collapse_table.md            # annotated collapse table
    ├── bootstrap_ci.json
    ├── bootstrap_ci.txt
    └── threshold_choice.md          # the threshold defence, ready to slot into the contract
```

## Discussion

- **The headline.** At production scale the p-value is not a drift signal — it is a sample-size signal. Chapter 05's §"Sample size and why your p-value is misleading" is one of the two most consequential insights in the module (the other being the three-surface boundary of Chapter 01). This lab's collapse table is the concrete evidence for a design-review debate about threshold choice.
- **Not every "statistic" is an effect size.** Chi-square's raw statistic grows with N; alerting on it directly is **worse** than alerting on the p-value, because it hides the sample-size-growth story in a scalar that looks principled. Convert to Cramér's V (Chapter 07 §"The measures") or pick PSI / JSD instead.
- **The CI lower bound is the alert input.** The point estimate flickers on every re-run of a random sample. The CI's lower bound is the number that moves only when the underlying distribution moves. The contract row's threshold reads the lower bound; the alert payload records the point estimate for diagnostic context.
- **Reference-window choice compounds this.** Chapter 05 §"Choosing the reference window" names the two-track reference (pinned golden for slow-drift / retrain decisions; rolling window for sudden-shift / publish gate). Pair the two-track reference with the bootstrap-CI discipline from this lab and you get a signal that does not whipsaw and does not silently miss slow drift.

## If you want to go further (optional)

- **Add Wasserstein / EMD on the continuous column.** Chapter 05 §"Wasserstein / Earth Mover's Distance (EMD)" names it as the continuous-ordinal effect-size pick. `scipy.stats.wasserstein_distance(ref, cur)` is one line; re-run Step 4 and Step 6 for Wasserstein; observe that its scalar is in the **units of the column** and so is directly interpretable (unlike KS's unitless D ∈ [0, 1]).
- **Convert Chi-square to Cramér's V.** `V = sqrt(chi2 / (N * (k - 1)))` where `k = min(rows, cols)` of the contingency table (here `k = 2` for two slice versions). Re-run Step 4 computing V alongside the raw chi2; observe that V is stable across N while chi2 is not — this is the Chapter 07 §"The measures" discipline in one line.
- **Drive drift to zero and see the baseline.** Change `CUR_P` in `generators.py` to equal `REF_P` exactly (copy-paste the array) and re-run Steps 4–6. PSI and JSD should sit at their smoothing-floor baselines (close to but not exactly zero); the KS D on the continuous column should hover near its finite-sample noise floor. This is the **null-drift baseline** — the number your contract's threshold must sit **safely above**.
- **Scale N down.** Re-run Step 4 at N ∈ {10, 50, 100}. Observe that at very small N the p-value does not collapse but the effect-size statistic is itself noisy (wide CI in Step 6). The Chapter 05 discipline is symmetric: at very small N you cannot resolve drift at all; at very large N the p-value cannot resolve anything. Only the mid-range combination of a fixed sample size (50 k is Chapter 05's default suggestion) **and** a bootstrap CI gives a credible alert.
- **Wire the chosen threshold into Evidently.** Take the `threshold_choice.md` value and author one line of Evidently: `TestColumnDrift(column_name="language", stattest="jensenshannon", threshold=0.02)`. The `TestSuite` that wraps it is the alert surface; the lab's bootstrap-CI number is what justified the `threshold=`.
