# Lab 01 — Pick the Right Agreement Coefficient (Cohen / Fleiss / Krippendorff)

**Estimated duration:** 60 minutes
**Chapter dependency:** [Chapter 04 — Inter-annotator agreement: Cohen, Fleiss, Krippendorff](../04-inter-annotator-agreement-kappa-and-krippendorff.md). Chapter 03 §"The calibration set" supplies the gold-labelled framing; this lab builds a *synthetic* substitute so the lab is self-contained.
**Relationship to the exercises:** [Exercise 03](../exercises/exercise-03-iaa-computation-with-kappa-and-krippendorff.md) is the full report emission on a 300+ item real multi-annotator slice with per-class tables, per-annotator tables, and the `iaa_report.yaml` artifact. This lab is the *coefficient-picking sub-skill in isolation*: build four tiny synthetic scenarios, compute all three coefficients on each, and read the decision tree in Chapter 04 §"Pick-the-coefficient decision tree" by seeing which coefficient produces an interpretable number on which scenario. You stop before any `iaa_report.yaml` or per-annotator table — those are Exercise 03.

## Objective

By the end of this lab you will have:

1. A `synth.py` that produces four 50-item synthetic labeling scenarios with a known structure: (a) two fixed annotators on a balanced 3-class task, (b) two fixed annotators on a 2%-positive imbalanced binary task, (c) five annotators per item (same five) on a 4-class task, (d) a floating pool of 8 annotators where each item gets 3 random annotators, with ~10% missing values.
2. A `compute.py` that runs `cohen_kappa_score`, `fleiss_kappa`, and `krippendorff.alpha` on each scenario, catching the failure modes (Fleiss on missing data, Cohen on three annotators, etc.).
3. A `coefficients_table.md` reporting the four scenarios × three coefficients, with the chapter's **right** coefficient per scenario marked, and a one-sentence note explaining why.
4. A `prevalence_paradox.md` showing that scenario (b) produces raw agreement 0.98+ and Cohen's κ well below 0.5, and explaining the result in the Chapter 04 §"When Cohen's kappa misleads — the prevalence paradox" shape.
5. A `bootstrap_ci.py` that bootstraps a 95% CI on the primary statistic for scenario (d) (1,000 resamples) and demonstrates the "wide CI on small samples" Chapter 04 §"Confidence intervals and the bootstrap" warning.

The point: Chapter 04 says the formula is the easy part; **picking the coefficient from the task structure and reporting a CI** is the operational decision. This lab makes that decision concrete on four controlled scenarios.

## Prerequisites

- Python 3.11+ with `scikit-learn`, `statsmodels`, `krippendorff`, `numpy`, `pandas`. No GPU, no API key.
- Chapter 04 read. You can recite that IAA is a chance-corrected statistic and name which coefficient covers which combination of (annotator count, measurement level, missing data).
- No external slice required; this lab synthesises its own four scenarios with deliberately-chosen annotator-error models so the numerical result is predictable.

## Step 1 — Scratch directory and dependencies

```bash
mkdir -p lab01-iaa-picker/{code,data,results}
cd lab01-iaa-picker

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install 'scikit-learn>=1.4' 'statsmodels>=0.14' 'krippendorff>=0.6' 'numpy>=1.26' 'pandas>=2.2'
pip freeze | grep -iE '^(scikit-learn|statsmodels|krippendorff|numpy|pandas)=' > results/pip_versions.txt
```

**Checkpoint:** `results/pip_versions.txt` pins concrete versions for all five packages.

## Step 2 — Synthesise four scenarios

Each scenario produces a long-form parquet of `(annotator_id, item_id, label)` triples (+ a `cohort_id` on scenario d), with 50 items. The ground-truth label is seeded for reproducibility; annotators sample around it with per-annotator-per-class error rates tuned so the resulting agreement coefficient lands in a readable range.

```python
# code/synth.py
import numpy as np
import pandas as pd

RNG = np.random.default_rng(42)

def _flip(label, classes, p_error):
    """With probability p_error, swap `label` for a different class."""
    if RNG.random() < p_error:
        others = [c for c in classes if c != label]
        return RNG.choice(others)
    return label

def scenario_a_balanced_binary():
    """Two fixed annotators, 3 balanced classes. Cohen's natural home."""
    classes = ["pos", "neu", "neg"]
    gold = RNG.choice(classes, size=50)
    rows = []
    for i, g in enumerate(gold):
        rows.append({"item_id": i, "annotator_id": "A", "label": _flip(g, classes, 0.10)})
        rows.append({"item_id": i, "annotator_id": "B", "label": _flip(g, classes, 0.12)})
    return pd.DataFrame(rows), classes

def scenario_b_imbalanced_toxicity():
    """Two fixed annotators, binary {safe, toxic}, 2% toxic prevalence."""
    classes = ["safe", "toxic"]
    gold = np.where(RNG.random(50) < 0.02, "toxic", "safe")
    rows = []
    for i, g in enumerate(gold):
        # Both annotators mostly correct, but each flips at their own rate.
        rows.append({"item_id": i, "annotator_id": "A", "label": _flip(g, classes, 0.01)})
        rows.append({"item_id": i, "annotator_id": "B", "label": _flip(g, classes, 0.01)})
    return pd.DataFrame(rows), classes

def scenario_c_five_annotators_fourclass():
    """Five fixed annotators, 4 nominal classes. Fleiss's natural home."""
    classes = ["intent_a", "intent_b", "intent_c", "intent_d"]
    gold = RNG.choice(classes, size=50)
    rows = []
    for i, g in enumerate(gold):
        for ann in ["A1", "A2", "A3", "A4", "A5"]:
            rows.append({"item_id": i, "annotator_id": ann, "label": _flip(g, classes, 0.18)})
    return pd.DataFrame(rows), classes

def scenario_d_floating_pool_with_gaps():
    """Eight-annotator pool; 3 random annotators per item; ~10% missing values."""
    classes = ["c0", "c1", "c2", "c3"]
    gold = RNG.choice(classes, size=50)
    pool = [f"P{k}" for k in range(8)]
    rows = []
    for i, g in enumerate(gold):
        assigned = RNG.choice(pool, size=3, replace=False)
        for ann in assigned:
            if RNG.random() < 0.10:
                continue  # annotator skipped this item
            rows.append({
                "item_id": i,
                "annotator_id": ann,
                "label": _flip(g, classes, 0.20),
                "cohort_id": "q4-2026",
            })
    return pd.DataFrame(rows), classes

if __name__ == "__main__":
    import os
    os.makedirs("data", exist_ok=True)
    for name, fn in [("a", scenario_a_balanced_binary),
                     ("b", scenario_b_imbalanced_toxicity),
                     ("c", scenario_c_five_annotators_fourclass),
                     ("d", scenario_d_floating_pool_with_gaps)]:
        df, classes = fn()
        path = f"data/scenario_{name}.parquet"
        df.to_parquet(path, index=False)
        print(f"{path:30s}  rows={len(df):4d}  items={df['item_id'].nunique()}  "
              f"annotators={df['annotator_id'].nunique()}  classes={classes}")
```

Run it:

```bash
python code/synth.py
```

Expected output (exact counts stable because the seed is pinned):

```
data/scenario_a.parquet         rows= 100  items=  50  annotators=  2  classes=['pos', 'neu', 'neg']
data/scenario_b.parquet         rows= 100  items=  50  annotators=  2  classes=['safe', 'toxic']
data/scenario_c.parquet         rows= 250  items=  50  annotators=  5  classes=['intent_a', 'intent_b', 'intent_c', 'intent_d']
data/scenario_d.parquet         rows= 13x  items=  50  annotators=  8  classes=['c0', 'c1', 'c2', 'c3']
```

The scenario-d row count is close to `50 × 3 × 0.90 ≈ 135` but varies by a handful because of the 10% skip Bernoulli; `print` shows the actual number.

**Checkpoint:** four parquet files exist; row counts match the shape above; `annotator_id.nunique()` matches the scenario description (2 / 2 / 5 / 8).

## Step 3 — Build a long-to-wide helper and the Fleiss count table

Krippendorff wants `(n_annotators, n_items)` with `np.nan` for missing values; Fleiss wants `(n_items, n_categories)` counts. One helper covers both:

```python
# code/shape.py
import numpy as np
import pandas as pd

def to_wide(df: pd.DataFrame, classes: list[str]) -> pd.DataFrame:
    """Long -> (n_annotators, n_items) wide. Missing values are NaN (object dtype)."""
    return df.pivot(index="annotator_id", columns="item_id", values="label")

def to_fleiss_counts(wide: pd.DataFrame, classes: list[str]) -> np.ndarray:
    """(n_annotators, n_items) wide -> (n_items, n_categories) counts.
    Fleiss' formulation requires every item to have the same number of raters
    — if any item is short, the row's total count will differ. This helper
    silently allows that; `statsmodels.stats.inter_rater.fleiss_kappa` will
    raise if the row-sum differs across items."""
    out = np.zeros((wide.shape[1], len(classes)), dtype=int)
    for j, item in enumerate(wide.columns):
        col = wide[item].dropna().values
        for k, c in enumerate(classes):
            out[j, k] = int((col == c).sum())
    return out

def encode_for_krippendorff(wide: pd.DataFrame, classes: list[str]) -> np.ndarray:
    """(n_annotators, n_items) wide -> same shape, integer-encoded with np.nan for missing."""
    code = {c: i for i, c in enumerate(classes)}
    arr = np.full(wide.shape, np.nan, dtype=float)
    for i, ann in enumerate(wide.index):
        for j, item in enumerate(wide.columns):
            v = wide.iloc[i, j]
            if pd.notna(v):
                arr[i, j] = code[v]
    return arr
```

**Checkpoint:** `code/shape.py` imports cleanly. A spot-check at the REPL confirms the shapes:

```python
>>> import pandas as pd
>>> from shape import to_wide, to_fleiss_counts, encode_for_krippendorff
>>> df = pd.read_parquet("data/scenario_c.parquet")
>>> classes = ["intent_a", "intent_b", "intent_c", "intent_d"]
>>> wide = to_wide(df, classes); wide.shape
(5, 50)
>>> to_fleiss_counts(wide, classes).shape
(50, 4)
>>> encode_for_krippendorff(wide, classes).shape
(5, 50)
```

## Step 4 — Compute the three coefficients on each scenario

```python
# code/compute.py
import json
import numpy as np
import pandas as pd
from itertools import combinations
from sklearn.metrics import cohen_kappa_score
from statsmodels.stats.inter_rater import fleiss_kappa
import krippendorff

from shape import to_wide, to_fleiss_counts, encode_for_krippendorff

SCENARIOS = [
    ("a", ["pos", "neu", "neg"]),
    ("b", ["safe", "toxic"]),
    ("c", ["intent_a", "intent_b", "intent_c", "intent_d"]),
    ("d", ["c0", "c1", "c2", "c3"]),
]

def cohen_pairwise_mean(wide: pd.DataFrame) -> float | None:
    """Mean of Cohen's kappa over every annotator pair, computed only on items
    where both annotators labelled (drop columns with NaN in either row)."""
    anns = wide.index.tolist()
    if len(anns) < 2:
        return None
    ks = []
    for a, b in combinations(anns, 2):
        both = wide.loc[[a, b]].dropna(axis=1)
        if both.shape[1] < 2:
            continue
        ks.append(cohen_kappa_score(both.iloc[0], both.iloc[1]))
    return float(np.mean(ks)) if ks else None

def fleiss_safe(wide: pd.DataFrame, classes: list[str]) -> tuple[float | None, str]:
    """Try Fleiss, catch the 'unequal row sums' error that missing data causes."""
    counts = to_fleiss_counts(wide, classes)
    row_sums = counts.sum(axis=1)
    if len(set(row_sums.tolist())) > 1:
        return None, f"unequal row sums {sorted(set(row_sums.tolist()))}"
    try:
        return float(fleiss_kappa(counts, method="fleiss")), "ok"
    except Exception as e:
        return None, f"error: {e!r}"

def krippendorff_nominal(wide: pd.DataFrame, classes: list[str]) -> float:
    arr = encode_for_krippendorff(wide, classes)
    return float(krippendorff.alpha(reliability_data=arr, level_of_measurement="nominal"))

def raw_agreement_two(wide: pd.DataFrame) -> float | None:
    if wide.shape[0] != 2:
        return None
    both = wide.dropna(axis=1)
    return float((both.iloc[0].values == both.iloc[1].values).mean())

if __name__ == "__main__":
    rows = []
    for name, classes in SCENARIOS:
        df = pd.read_parquet(f"data/scenario_{name}.parquet")
        wide = to_wide(df, classes)
        row = {
            "scenario": name,
            "n_annotators": wide.shape[0],
            "n_items": wide.shape[1],
            "raw_agreement_two": raw_agreement_two(wide),
            "cohen_mean_pairwise": cohen_pairwise_mean(wide),
            "krippendorff_alpha_nominal": krippendorff_nominal(wide, classes),
        }
        fk, note = fleiss_safe(wide, classes)
        row["fleiss_kappa"] = fk
        row["fleiss_note"] = note
        rows.append(row)
    out = pd.DataFrame(rows)
    print(out.to_string(index=False))
    out.to_json("results/coefficients_table.json", orient="records", indent=2)
```

```bash
python code/compute.py | tee results/coefficients_stdout.txt
```

Expected output pattern (floats will match within rounding since the seed is pinned; the Fleiss note on scenario d must say "unequal row sums"):

```
scenario  n_annotators  n_items  raw_agreement_two  cohen_mean_pairwise  krippendorff_alpha_nominal  fleiss_kappa  fleiss_note
       a             2       50          ~0.80                 ~0.70                      ~0.70          ~0.70            ok
       b             2       50          ~0.98                 ~0.4x                      ~0.4x          ~0.4x            ok
       c             5       50               NaN                   NaN                      ~0.7x          ~0.7x            ok
       d             8       50               NaN                   NaN                      ~0.6x            NaN   unequal row sums ...
```

Read the table row by row:

- **Scenario a — balanced 3-class, two fixed annotators.** All three statistics agree within rounding. **Cohen's kappa is the right pick** per Chapter 04's decision tree (two annotators, nominal, every item by both). Fleiss and Krippendorff produce the same number; the point is which one you *report* and why.
- **Scenario b — imbalanced binary.** Raw agreement is near 0.98 because almost everything is `safe`. Cohen's κ, Fleiss' κ, and Krippendorff's α are **all low** (around 0.4) because the chance-agreement baseline is dominated by the majority class — this is the prevalence paradox, developed further in Step 5.
- **Scenario c — five fixed annotators, nominal 4-class, no missing.** **Fleiss' kappa is the natural pick** per the decision tree (≥ 3 annotators, nominal, equal count per item). Krippendorff's α nominal is numerically close. Cohen is not applicable (more than two annotators).
- **Scenario d — floating 8-annotator pool, 3 random annotators per item, ~10% skipped.** **Only Krippendorff's α computes a number**; Fleiss raises on unequal row sums (the 10% skip makes items receive 2 or 3 annotators, not a constant). Cohen is doubly inapplicable (not two annotators, and not the *same* two across items). The decision tree's bottom branch — "variable number of annotators per item, missing data common → Krippendorff's alpha (always)" — is the one this scenario forces.

**Checkpoint:** `results/coefficients_table.json` has all four rows; `fleiss_note` for scenario d is `unequal row sums ...`; `cohen_mean_pairwise` is `None` for scenarios c and d (more than two annotators).

## Step 5 — Write the coefficients-vs-task-structure table

Open `results/coefficients_table.md` and record the mapping you just confirmed:

```markdown
<!-- results/coefficients_table.md -->
# Agreement coefficients across four synthetic scenarios

| Scenario | Shape | Cohen (mean pairwise) | Fleiss | Krippendorff α nominal | Chapter 04 decision-tree pick |
|---|---|---|---|---|---|
| **a — 3 classes, 2 annotators, balanced** | two fixed annotators, nominal, every item by both | 0.70 | 0.70 | 0.70 | **Cohen's κ** |
| **b — binary, 2% positive prevalence** | two fixed annotators, nominal, imbalanced | 0.4x | 0.4x | 0.4x | Cohen's κ **with per-class breakdown** — see `prevalence_paradox.md` |
| **c — 4 classes, 5 annotators** | ≥ 3 annotators, same 5 across items, nominal, no missing | n/a | 0.7x | 0.7x | **Fleiss' κ** |
| **d — 4 classes, floating 8-annotator pool, ~10% missing** | variable annotators per item, ~10% gaps | n/a | **NaN — Fleiss errors on unequal row sums** | 0.6x | **Krippendorff's α (always)** |

Reading the table against Chapter 04 §"Pick-the-coefficient decision tree":

- The decision tree's top branch (`2 fixed annotators` → Cohen) and middle branch (`3+ annotators, every item gets the same count` → Fleiss) both work fine on scenarios a and c. On scenarios b and d, the pick is not about which coefficient *computes*, it is about which coefficient the task structure *admits*.
- Scenario d is the realistic production shape for an Argilla `TaskDistribution(min_submitted=3)` with a floating vendor pool: Krippendorff's α is the only coefficient that handles it natively.
- Scenario b shows why the number alone is a weak claim: all three coefficients flag the prevalence paradox the same way. The fix in production is the per-class breakdown in the IAA report (Chapter 04 §"Per-class breakdown — always report it"), not a different coefficient.
```

Then write the prevalence-paradox note:

```markdown
<!-- results/prevalence_paradox.md -->
# Scenario (b) and the prevalence paradox

- Raw agreement: ~0.98 (annotators agree on almost every item)
- Cohen's κ: ~0.4x (far below the "substantial" region on Landis-Koch)
- Krippendorff's α nominal: ~0.4x (same shape)

## Why

Both annotators label the vast majority of items as `safe` because the true prevalence
of `toxic` is 2%. If both annotators randomly picked `safe` 98% of the time, they would
agree ~0.96² + ~0.02² ≈ 0.96 of the time — close to their observed 0.98. The
chance-corrected formula `(P_obs − P_chance) / (1 − P_chance)` divides by a small
denominator (`1 − 0.96 = 0.04`) and produces a kappa that looks low even though actual
disagreement is rare.

## The chapter's remedy

Chapter 04 §"When Cohen's kappa misleads — the prevalence paradox" says:
"Report both κ and the per-class F1 or confusion matrix for imbalanced tasks. A single
kappa number without the per-class breakdown is a sign that the statistic is being
reported, not understood."

See Feinstein and Cicchetti 1990 (*High agreement but low kappa*) for the classical
write-up. The threshold rule in §"Thresholds — what counts as 'good enough' agreement"
is the follow-through: the Landis-Koch qualitative scale is **not** an operational
target. The target is **task-conditioned and pre-measure**; on a high-stakes binary
safety task the target is `κ or α ≥ 0.75`, below which the signal is not strong enough
to train on, and the per-class breakdown is the diagnostic that says *which* class is
driving the gap.
```

**Checkpoint:** both markdown files exist and record the four decision-tree picks + the prevalence-paradox explanation in Chapter 04 §"When Cohen's kappa misleads" shape.

## Step 6 — Bootstrap a 95% CI on scenario d and read the width

Chapter 04 §"Confidence intervals and the bootstrap" is explicit: a single `α = 0.6x` without a CI is a weak claim, and for N < 300 the CI is wide and the point estimate is noisy. Scenario d has 50 items — well under 300 — so the width is exactly the warning in that section.

```python
# code/bootstrap_ci.py
import numpy as np
import pandas as pd
import krippendorff
from shape import to_wide, encode_for_krippendorff

df = pd.read_parquet("data/scenario_d.parquet")
classes = ["c0", "c1", "c2", "c3"]
wide = to_wide(df, classes)
arr = encode_for_krippendorff(wide, classes)

rng = np.random.default_rng(seed=42)
alphas = []
n_items = arr.shape[1]
for _ in range(1000):
    idx = rng.integers(0, n_items, size=n_items)
    alphas.append(krippendorff.alpha(
        reliability_data=arr[:, idx],
        level_of_measurement="nominal",
    ))

point = krippendorff.alpha(reliability_data=arr, level_of_measurement="nominal")
lo, hi = np.percentile(alphas, [2.5, 97.5])
print(f"point estimate: α = {point:.3f}")
print(f"bootstrap 95% CI (1000 resamples): [{lo:.3f}, {hi:.3f}]")
print(f"CI width: {hi - lo:.3f}")

with open("results/bootstrap_scenario_d.txt", "w") as f:
    f.write(f"α={point:.4f}  ci_95=[{lo:.4f}, {hi:.4f}]  width={hi-lo:.4f}\n")
```

```bash
python code/bootstrap_ci.py | tee -a results/coefficients_stdout.txt
```

Expected output pattern (the exact numbers depend on the perturbation seeds in Step 2, but the *width* is the point):

```
point estimate: α = 0.6x
bootstrap 95% CI (1000 resamples): [0.5x, 0.7x]
CI width: 0.15-0.25
```

Read the width against the threshold-picking discussion in Chapter 04. If the pre-committed threshold were `α ≥ 0.60`, a point estimate of `0.62` with a CI of `[0.52, 0.72]` is **not evidence of meeting the threshold** — the lower bound is below. §"Thresholds — what counts as 'good enough' agreement" is explicit that the threshold is a **gate, not a KPI**: below threshold → investigate; above threshold → ship. The gate must be read against the **lower bound of the CI**, not the point estimate, for small samples. On a real slice you would either increase the items-measured count (shrinks the CI) or widen the annotator pool on the measured items (reduces per-annotator variance).

**Checkpoint:** `results/bootstrap_scenario_d.txt` records the point estimate, the CI, and a width ≥ ~0.10 (wide, as the chapter warns).

## Step 7 — What you have at the end

```
lab01-iaa-picker/
├── code/
│   ├── synth.py                # seeded four-scenario synthetic labels
│   ├── shape.py                # long-wide, Fleiss counts, Krippendorff encode
│   ├── compute.py              # Cohen / Fleiss / Krippendorff on each scenario
│   └── bootstrap_ci.py         # 1000-resample bootstrap on scenario d
├── data/
│   ├── scenario_a.parquet
│   ├── scenario_b.parquet
│   ├── scenario_c.parquet
│   └── scenario_d.parquet
└── results/
    ├── pip_versions.txt
    ├── coefficients_stdout.txt
    ├── coefficients_table.json
    ├── coefficients_table.md       # four-row decision-tree table
    ├── prevalence_paradox.md       # scenario-b explanation
    └── bootstrap_scenario_d.txt    # point + CI + width
```

## Discussion

- The decision tree in Chapter 04 §"Pick-the-coefficient decision tree" is a shape to memorise: "2 fixed annotators → Cohen", "3+ annotators, same count per item, nominal → Fleiss", "otherwise → Krippendorff". Scenarios a, c, d each force one branch; scenario b is the branch where the *choice of coefficient* is not the issue — the chance-correction baseline is dominated by the majority class, and the fix is the per-class breakdown on the report.
- The Fleiss "unequal row sums" error in Scenario d is not a bug to work around; it is the signal that **Fleiss is the wrong coefficient for that task structure**. A production labeling program running Argilla's `TaskDistribution(min_submitted=3)` with any annotator attrition or any skipped items already has unequal row sums.
- The bootstrap CI in Step 6 is the single most-often-skipped step in a production IAA report. A point estimate without a CI is a claim without evidence. The wide CI at N=50 is the warning that small samples cannot defend narrow thresholds — grow N before arguing about point estimates.
- Nothing in this lab produced an `iaa_report.yaml` — that artifact (plus per-class and per-annotator tables, plus the committed pre-measure threshold) is the Exercise 03 deliverable. This lab is the coefficient-picking and CI-reading sub-skill you bring into Exercise 03.

## If you want to go further (optional)

- **Add ordinal Krippendorff for a Likert scenario.** Extend `synth.py` with a fifth scenario: five annotators per item on a 1–5 Likert scale with per-annotator ceiling / floor biases (some annotators drift to 3, others to 5). Compute `krippendorff.alpha(..., level_of_measurement="ordinal")` and compare to the nominal number — the ordinal value is higher because near-neighbour disagreements count less than far ones. Chapter 04 §"Krippendorff's alpha — the general case" is the reference.
- **Simulate a spam annotator in scenario d.** Replace annotator `P7`'s labels with uniform random choices. Re-run the bootstrap and the per-annotator agreement-with-consensus table (one-liner: for each annotator, majority-vote the rest and compute κ against the holdout). The per-annotator table is what lets you spot the spam annotator by inspection — Chapter 04 §"Per-class breakdown — always report it" names this as the "one annotator with low agreement against consensus → candidate for re-training or removal from pool" signal.
- **Try MACE on scenario d.** Install `MACE` (<https://github.com/dirkhovy/MACE>) and run it on the per-annotator labels; compare its latent-competence estimates against your per-annotator agreement numbers. MACE is in Chapter 03 §"Consensus — multiple annotators per item" as a consensus method for crowd pools with high worker variance; this is where you see its output shape.
- **Compute κ ceiling from annotator noise.** For scenario a, measure the per-annotator-per-class `p_error` you seeded in Step 2, compute the implied upper bound on κ, and confirm your observed κ sits below it. This closes the loop between annotator-noise estimates and the IAA number — you cannot push the observed κ above the noise-implied ceiling, which is Chapter 04's §"Task is genuinely hard" root cause.
- **Chain into Exercise 03.** Scenario d's parquet is the right shape for the `labels.parquet` input Exercise 03 consumes; `code/shape.py` and `code/bootstrap_ci.py` are drop-in starters for Exercise 03's `code/compute_iaa.py` and `code/bootstrap_ci.py`. Keep the files around.
