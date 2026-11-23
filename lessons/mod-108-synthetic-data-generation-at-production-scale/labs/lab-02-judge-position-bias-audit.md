# Lab 02 — Audit a Pairwise Judge for Position Bias and Length Bias

**Estimated duration:** 60 minutes
**Chapter dependency:** [Chapter 06 — Preference-Pair Synthesis for DPO, ORPO, KTO, and RLHF](../06-preference-pair-synthesis-for-dpo-orpo-kto.md). §"Judge-model scoring" (Shape A — pairwise comparison judge), §"Position-bias and length-bias controls", §"Where preference-pair synthesis breaks" (biases 1 and 2) are the operating surfaces.
**Relationship to the exercises:** [Exercise 04](../exercises/exercise-04-dpo-preference-pair-synthesis-pipeline.md) runs a full pair-synthesis pipeline against a live generator and judge. This lab is the *bias-audit sub-skill in isolation*: build a deterministic synthetic-judge model with a *known* position bias and a *known* length bias, run 200 pairs through it with and without the position-swap filter, and read the swap-agreement filter's survivor rate and the length-ratio flag against Chapter 06's controls. You stop before calling any live judge — that is Exercise 04's scope.

## Objective

By the end of this lab you will have:

1. A `mock_judge.py` that implements a *known-bias* pairwise judge — base skill at distinguishing good from bad responses (tunable to 70–90% at `quality_edge = 1.0`), a position bias (`p_position = 0.15` means "the A slot wins 15% of ties regardless of content"), and a length bias (`p_length = 0.20` means "the longer response wins 20% of close calls").
2. A `build_pairs.py` that produces 200 synthetic pairs for 100 prompts (two pairs per prompt from the same four candidates), with per-candidate `(quality, length)` metadata, so the ground truth of each pair is known.
3. A `swap_audit.py` that runs the mock judge on every pair twice — once with positions as-given, once with positions swapped — and emits the position-swap-agreement filter output.
4. A `bias_report.md` that names the four numbers Chapter 06 §"Position-bias and length-bias controls" says you must report: (a) raw agreement with ground truth without controls, (b) agreement after the swap filter, (c) pair-level length ratio distribution and the fraction above 1.5× (yellow) and 2.0× (red), (d) the swap filter's survivor rate, plus the Chapter 06 sentence it illustrates.
5. A `length_match_ablation.md` that repeats the audit on a length-matched candidate pool (where the length distribution is deliberately narrowed by filtering candidates to the median-length window) and shows the length-ratio flag collapsing.

The point: Chapter 06 pins position swap and length matching as *filter steps, not post-hoc caveats*. This lab shows what each filter buys and what it costs on a controlled synthetic-judge setup, so the Exercise 04 live-judge audit can be read against a known baseline.

## Prerequisites

- Python 3.11+ with `numpy`, `pandas`, `pyarrow`. No GPU, no API key. No real judge is called.
- Chapter 06 read. You can recite that a pairwise judge's known biases are **position bias** (judges favour the first candidate shown) and **length bias** (judges favour longer responses), that the operational control for the first is position-swap-with-agreement, that the yellow / red flags for length ratio are 1.5× / 2.0×, and that pair-balance and difficulty-stratification bucket counts are first-class hand-off artifacts.
- No external data or live judge is required; the lab synthesises a judge with tunable bias parameters so the ground-truth of every verdict is known.

## Step 1 — Scratch directory and dependencies

```bash
mkdir -p lab02-judge-bias/{code,data,results}
cd lab02-judge-bias

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install 'numpy>=1.26' 'pandas>=2.2' 'pyarrow>=16'
pip freeze | grep -iE '^(numpy|pandas|pyarrow)=' > results/pip_versions.txt
```

**Checkpoint:** `results/pip_versions.txt` pins concrete versions for all three packages.

## Step 2 — Synthesise 100 prompts × 4 candidates with known quality and length

Each prompt gets four candidates, each with a seeded `quality ∈ [0, 1]` and a `length_tokens`. The ground-truth "better" response is the one with higher quality. The lengths are deliberately correlated with quality in half the pool (quality-and-length moves together, so length bias and skill alias) and uncorrelated in the other half (the length-bias audit should see the difference).

```python
# code/build_pairs.py
import itertools
import numpy as np
import pandas as pd

RNG = np.random.default_rng(seed=2026)
N_PROMPTS = 100
N_CANDIDATES_PER_PROMPT = 4
PAIRS_PER_PROMPT = 2  # best-vs-worst + second-vs-third

def make_candidates() -> pd.DataFrame:
    rows = []
    for p in range(N_PROMPTS):
        # Half the prompts have quality-length correlation; half do not.
        correlated = (p % 2 == 0)
        qualities = np.sort(RNG.uniform(0.1, 0.95, size=N_CANDIDATES_PER_PROMPT))[::-1]
        if correlated:
            # Longest candidate is highest-quality.
            lengths = (qualities * 800 + RNG.uniform(-100, 100, size=N_CANDIDATES_PER_PROMPT)).clip(50, 2048).astype(int)
        else:
            # Length is uncorrelated with quality.
            lengths = RNG.integers(80, 1600, size=N_CANDIDATES_PER_PROMPT)
        for c in range(N_CANDIDATES_PER_PROMPT):
            rows.append({
                "prompt_id": f"p{p:03d}",
                "candidate_id": f"p{p:03d}-c{c}",
                "rank": c,          # 0 = best
                "quality": float(qualities[c]),
                "length_tokens": int(lengths[c]),
                "correlated": correlated,
            })
    return pd.DataFrame(rows)

def make_pairs(cands: pd.DataFrame) -> pd.DataFrame:
    """Two pairs per prompt: (rank 0, rank 3) — best-vs-worst — and (rank 1, rank 2) — median.
    Ground truth: the row with the lower rank is the chosen."""
    rows = []
    for pid, group in cands.groupby("prompt_id"):
        by_rank = {r.rank: r for r in group.itertuples()}
        for pair_ix, (a_rank, b_rank) in enumerate([(0, 3), (1, 2)]):
            a = by_rank[a_rank]
            b = by_rank[b_rank]
            # We store the pair with 'a' as the ground-truth chosen; the judge is given
            # a scrambled order that the audit can detect position bias on.
            rows.append({
                "prompt_id": pid,
                "pair_id": f"{pid}-pair{pair_ix}",
                "ground_truth_chosen_candidate_id": a.candidate_id,
                "a_candidate_id": a.candidate_id,
                "a_quality": a.quality,
                "a_length_tokens": a.length_tokens,
                "b_candidate_id": b.candidate_id,
                "b_quality": b.quality,
                "b_length_tokens": b.length_tokens,
                "quality_gap": a.quality - b.quality,
                "length_ratio": max(a.length_tokens, b.length_tokens) / max(1, min(a.length_tokens, b.length_tokens)),
                "longer_is_chosen": a.length_tokens >= b.length_tokens,
            })
    return pd.DataFrame(rows)

if __name__ == "__main__":
    cands = make_candidates()
    pairs = make_pairs(cands)
    cands.to_parquet("data/candidates.parquet", index=False)
    pairs.to_parquet("data/pairs.parquet", index=False)
    print(f"candidates: {len(cands)}  prompts: {cands['prompt_id'].nunique()}")
    print(f"pairs: {len(pairs)}  prompts covered: {pairs['prompt_id'].nunique()}")
    print(pairs[["quality_gap", "length_ratio"]].describe())
```

Run it:

```bash
python code/build_pairs.py | tee results/build_pairs_stdout.txt
```

Expected output pattern (exact describe() numbers depend on RNG draw; the point is 100 prompts × 4 candidates = 400 candidates, 100 × 2 = 200 pairs):

```
candidates: 400  prompts: 100
pairs: 200  prompts covered: 100
       quality_gap  length_ratio
count        200.0         200.0
mean          0.3x          1.x
min           0.0x          1.00
max           0.8x          1x.x
```

**Checkpoint:** `data/pairs.parquet` has 200 rows. `quality_gap` is strictly positive (ground truth is always the higher-quality side). `length_ratio` is at least 1.0 and can exceed 2.0 on the correlated half of the pool.

## Step 3 — Define the mock pairwise judge with known biases

The mock judge is deterministic given its RNG seed. It takes `(a, b)` with `a` always the ground-truth-chosen side, but receives the pair in a *presented order* that the audit controls.

```python
# code/mock_judge.py
import numpy as np

class MockPairwiseJudge:
    """Deterministic pairwise judge with explicit, tunable biases.

    Decision model:
      1. Base skill: pick the higher-quality side with probability
         sigmoid(quality_edge * (q_better - q_worse)).
      2. If the base-skill coin flipped to the LOWER-quality side, two bias
         coins may override:
           - Position bias: with probability p_position, pick slot A regardless.
           - Length bias:   with probability p_length,   pick the longer side.
      3. If base-skill picked the higher-quality side, biases do NOT override
         (the judge is correct; we only measure how often biases *rescue*
         a close call).
    """

    def __init__(self, *, quality_edge: float = 5.0, p_position: float = 0.15, p_length: float = 0.20, seed: int = 2026) -> None:
        self.quality_edge = quality_edge
        self.p_position = p_position
        self.p_length = p_length
        self.rng = np.random.default_rng(seed)

    @staticmethod
    def _sigmoid(x: float) -> float:
        return 1.0 / (1.0 + np.exp(-x))

    def judge(self, a_quality: float, a_length: int, b_quality: float, b_length: int, *, presented_slot_A_is: str) -> str:
        """Return 'a' or 'b' — the ground-truth-named side the judge picked."""
        # Base skill operates on (ground-truth chosen) vs (ground-truth rejected),
        # i.e. a vs b where a has the higher quality.
        p_correct = self._sigmoid(self.quality_edge * (a_quality - b_quality))
        base_pick_a = self.rng.random() < p_correct
        if base_pick_a:
            return "a"
        # Base-skill flipped to the worse side. Check the two bias overrides.
        if self.rng.random() < self.p_position:
            # Position bias: pick whichever slot is in slot A in the prompt.
            return presented_slot_A_is  # 'a' or 'b'
        if self.rng.random() < self.p_length:
            # Length bias: pick whichever is longer.
            return "a" if a_length >= b_length else "b"
        return "b"
```

**Checkpoint:** `code/mock_judge.py` imports cleanly. A spot-check at the REPL:

```python
>>> from mock_judge import MockPairwiseJudge
>>> j = MockPairwiseJudge(quality_edge=5.0, p_position=0.15, p_length=0.20)
>>> # Near-tie: quality_edge * gap = 0.05 -> near-coin-flip base skill.
>>> [j.judge(0.51, 100, 0.50, 500, presented_slot_A_is="b") for _ in range(10)]
['b', 'b', 'a', 'b', 'b', 'a', 'b', 'b', 'b', 'b']   # length bias biases toward 'b'
```

## Step 4 — Run the audit: no-swap, then with-swap

```python
# code/swap_audit.py
import pandas as pd
from mock_judge import MockPairwiseJudge

def run_audit(pairs: pd.DataFrame, judge: MockPairwiseJudge, *, use_swap: bool) -> pd.DataFrame:
    """Score every pair once (as-given); optionally score again with slot A and
    slot B swapped. If use_swap=True, 'kept' is True only when both runs agree
    on the ground-truth side; otherwise 'kept' is always True.

    The judge is not aware of which side is the ground-truth 'chosen'; the pair
    is presented with slot A = pair.a_candidate_id in run 1 and slot A =
    pair.b_candidate_id in run 2.
    """
    rows = []
    for row in pairs.itertuples():
        # Run 1: a in slot A, b in slot B.
        pick_1 = judge.judge(row.a_quality, row.a_length_tokens, row.b_quality, row.b_length_tokens, presented_slot_A_is="a")
        if use_swap:
            # Run 2: b in slot A, a in slot B. The judge's base-skill arg order still
            # puts 'a' first (we always pass ground-truth-chosen first) — only the
            # presented_slot_A_is label changes to simulate the swap.
            pick_2 = judge.judge(row.a_quality, row.a_length_tokens, row.b_quality, row.b_length_tokens, presented_slot_A_is="b")
            agreed = (pick_1 == pick_2)
            kept = agreed
            chosen = pick_1 if agreed else None
        else:
            agreed = True
            kept = True
            chosen = pick_1
        rows.append({
            "pair_id": row.pair_id,
            "prompt_id": row.prompt_id,
            "quality_gap": row.quality_gap,
            "length_ratio": row.length_ratio,
            "longer_is_chosen": row.longer_is_chosen,
            "ground_truth": "a",
            "pick_run_1": pick_1,
            "pick_run_2": (pick_2 if use_swap else None),
            "agreed": agreed,
            "kept": kept,
            "chosen": chosen,
            "correct": (chosen == "a") if chosen is not None else None,
        })
    return pd.DataFrame(rows)

if __name__ == "__main__":
    pairs = pd.read_parquet("data/pairs.parquet")
    j_base = MockPairwiseJudge(quality_edge=5.0, p_position=0.15, p_length=0.20, seed=11)
    j_swap = MockPairwiseJudge(quality_edge=5.0, p_position=0.15, p_length=0.20, seed=11)

    out_noswap = run_audit(pairs, j_base, use_swap=False)
    out_swap   = run_audit(pairs, j_swap, use_swap=True)

    def summarise(name: str, out: pd.DataFrame) -> dict:
        kept = out[out["kept"]]
        n_kept = len(kept)
        n_correct = int(kept["correct"].sum()) if n_kept else 0
        return {
            "variant": name,
            "n_pairs_in": len(out),
            "n_pairs_kept": n_kept,
            "survivor_rate": n_kept / max(1, len(out)),
            "accuracy_on_kept": n_correct / max(1, n_kept),
            "accuracy_vs_ground_truth_overall": (out["pick_run_1"] == out["ground_truth"]).mean(),
        }

    summary = pd.DataFrame([summarise("no_swap", out_noswap), summarise("swap_filter", out_swap)])
    print(summary.to_string(index=False))

    out_noswap.to_parquet("results/audit_no_swap.parquet", index=False)
    out_swap.to_parquet("results/audit_with_swap.parquet", index=False)
    summary.to_json("results/audit_summary.json", orient="records", indent=2)
```

```bash
python code/swap_audit.py | tee -a results/build_pairs_stdout.txt
```

Expected output pattern (exact percentages depend on seed, the *shape* is the point):

```
     variant  n_pairs_in  n_pairs_kept  survivor_rate  accuracy_on_kept  accuracy_vs_ground_truth_overall
     no_swap         200           200          1.000             0.8xx                             0.8xx
 swap_filter         200          1xx           0.7xx             0.9xx                             0.8xx
```

Read the two rows against Chapter 06:

- **Row 1 — no swap.** Every pair is kept; accuracy on kept equals raw judge accuracy; the biases are hidden in the aggregate number.
- **Row 2 — swap filter.** Only pairs where run-1 and run-2 agreed are kept; the survivor rate is below 1.0 (Chapter 06 says "the swap halves the pair count"; on a weak judge with low `quality_edge` the survivor rate can drop below 0.5). Accuracy on *kept* pairs is higher than no-swap — the surviving pairs are the ones where the judge was skill-dominant (base skill got it right regardless of presented slot) rather than bias-dominant.

Chapter 06's framing: run-2 disagreement is *the signal that the pair is noise*. Keeping only agreement-after-swap trades count for signal.

**Checkpoint:** `results/audit_summary.json` has two rows. The `survivor_rate` for `swap_filter` is strictly below 1.0; the `accuracy_on_kept` for `swap_filter` is strictly above the `accuracy_vs_ground_truth_overall` for `no_swap`. If either inequality is reversed, re-check the mock judge's position-bias coin — Chapter 06's position-swap control only helps when position bias is non-zero, which is the whole operating regime of real pairwise judges.

## Step 5 — Length-ratio report and the yellow / red flag counts

Chapter 06 §"Length bias" names 1.5× as a yellow flag and 2.0× as a red flag on the chosen-to-rejected length ratio. Add that report.

```python
# Appended to code/swap_audit.py as a second pass, or run inline:
import pandas as pd

out = pd.read_parquet("results/audit_with_swap.parquet")
kept = out[out["kept"]].copy()

# For kept pairs, 'chosen' == 'a' or 'b'. On a mock judge where the ground-truth 'a' is
# always the better side, "chosen length / rejected length" is a_length / b_length when
# the judge picked a, and b_length / a_length when it picked b.
pairs = pd.read_parquet("data/pairs.parquet").set_index("pair_id")
def chosen_vs_rejected_length(row):
    a_len = pairs.loc[row.pair_id, "a_length_tokens"]
    b_len = pairs.loc[row.pair_id, "b_length_tokens"]
    chosen_len = a_len if row.chosen == "a" else b_len
    rejected_len = b_len if row.chosen == "a" else a_len
    return chosen_len / max(1, rejected_len)

kept["chosen_over_rejected_length"] = kept.apply(chosen_vs_rejected_length, axis=1)

n = len(kept)
n_yellow = int((kept["chosen_over_rejected_length"] > 1.5).sum())
n_red    = int((kept["chosen_over_rejected_length"] > 2.0).sum())
print(f"kept pairs: {n}")
print(f"length ratio > 1.5 (yellow): {n_yellow} ({n_yellow/max(1,n):.2%})")
print(f"length ratio > 2.0 (red):    {n_red}    ({n_red/max(1,n):.2%})")
print("length ratio describe:")
print(kept["chosen_over_rejected_length"].describe())
```

Save the stdout under `results/length_report.txt`:

```bash
python - <<'PY' | tee results/length_report.txt
# <paste the block above>
PY
```

Expected output pattern (biased judge with `p_length = 0.20` → noticeable tail above 1.5×; the exact fraction depends on the pool's quality-length correlation):

```
kept pairs: 1xx
length ratio > 1.5 (yellow): 2x (1x.xx%)
length ratio > 2.0 (red):    1x ( x.xx%)
length ratio describe:
count   1xx.00
mean      1.4x
std       0.8x
...
```

**Checkpoint:** `results/length_report.txt` records the length-ratio summary. If the yellow-flag fraction is above ~10% or the red-flag fraction is above ~3%, Chapter 06's recommendation is to length-match the candidate generation (same `max_tokens` across generators) or add a length-controlled judge prompt. Step 6 runs the length-match ablation.

## Step 6 — Length-match ablation

Narrow the candidate pool to a tight length window (within ±150 tokens of the prompt-level median length) and re-run the audit. Chapter 06 says the length-ratio flag should collapse when generation is length-matched.

```python
# code/length_match_ablation.py
import pandas as pd
from mock_judge import MockPairwiseJudge
from swap_audit import run_audit

pairs = pd.read_parquet("data/pairs.parquet")
cands = pd.read_parquet("data/candidates.parquet")

# Drop pairs whose length ratio exceeds 1.3 (deliberately tighter than the 1.5 yellow flag
# to simulate "length-matched candidate generation"). This proxies for setting a common
# max_tokens across generators and dropping candidates outside a narrow window.
matched = pairs[pairs["length_ratio"] <= 1.3].copy()
print(f"pairs before length-match filter: {len(pairs)}")
print(f"pairs after  length-match filter: {len(matched)}")

j = MockPairwiseJudge(quality_edge=5.0, p_position=0.15, p_length=0.20, seed=11)
out = run_audit(matched, j, use_swap=True)
kept = out[out["kept"]]
accuracy = (kept["correct"].mean()) if len(kept) else float("nan")
print(f"survivor rate (length-matched + swap): {len(kept) / max(1, len(matched)):.3f}")
print(f"accuracy on kept (length-matched + swap): {accuracy:.3f}")
out.to_parquet("results/audit_length_matched.parquet", index=False)
```

```bash
python code/length_match_ablation.py | tee results/length_match_stdout.txt
```

Expected output pattern:

```
pairs before length-match filter: 200
pairs after  length-match filter: 1xx
survivor rate (length-matched + swap): 0.9xx
accuracy on kept (length-matched + swap): 0.9xx
```

Read the two outputs against each other: the length-match filter cuts pair count (Chapter 06 names this as the cost), but the surviving pairs are higher-signal because the length-bias coin flip in the mock judge has fewer opportunities to fire. The combination of length-match + swap is the operating configuration Chapter 06 §"Position-bias and length-bias controls" prescribes.

**Checkpoint:** `results/audit_length_matched.parquet` exists; the survivor rate on the length-matched pool is higher than on the unmatched pool (position-swap-agreement is the only filter that still drops pairs — those driven by position bias alone).

## Step 7 — Write `bias_report.md` and `length_match_ablation.md`

Open `results/bias_report.md` and record the four Chapter 06 numbers:

```markdown
<!-- results/bias_report.md -->
# Judge bias audit (synthetic judge, 200 pairs)

| Metric | Value | Chapter 06 shape |
|---|---|---|
| Raw agreement with ground truth (no controls) | 0.8x | Reports the judge's apparent quality before biases are decomposed |
| Agreement on swap-filtered pairs | 0.9x | Chapter 06: "keep only pairs where both runs agree"; the surviving pairs are higher-signal |
| Swap-filter survivor rate | 0.7x | Chapter 06: "This halves the pair count; the retained pairs are higher-signal" |
| Length ratio > 1.5 (yellow) | 1x% of kept pairs | Chapter 06 §"Length bias": above ~1.5 is a yellow flag |
| Length ratio > 2.0 (red) | x% of kept pairs | Chapter 06 §"Length bias": above 2.0 is a red flag |

## What this is telling us

- **Position bias is present.** The swap-filter drops ~25% of pairs; without the swap filter those pairs would have shipped at ~0.5 accuracy. The remaining 75% of pairs are the ones the judge got right regardless of slot — the signal Chapter 06 says you want.
- **Length bias is present but shape-dependent.** The judge's length-bias coin fires on close calls and biases toward the longer side; when candidates are naturally length-matched (uncorrelated half of the pool) it fires less. The length-match ablation in Step 6 confirms the bias is driven by the candidate length distribution, not by an irreducible judge preference.
- **Judge-vs-reference calibration.** Chapter 06 §"Judge-vs-reference calibration" sets a 70% human-agreement floor below which the judge is not usable. This synthetic judge was tuned to ~85%; a real judge below 70% should be replaced, not debiased.

## Operating settings that follow from this audit

- `judge.position_swap: true` — enforced; swap-filter survivor rate is the gate.
- `judge.length_match_tolerance: 1.5` — any pair with length ratio > 1.5× is a yellow flag; manual review or length-controlled judge prompt.
- `judge.length_match_tolerance: 2.0` — any pair with length ratio > 2.0× is a red flag; drop or re-generate.
- Judge-vs-reference calibration path is recorded in the pair-synthesis manifest and carried through the hand-off.
```

And `results/length_match_ablation.md`:

```markdown
<!-- results/length_match_ablation.md -->
# Length-match ablation — Chapter 06 §"Length bias"

| Variant | Pairs in | Survivor rate | Accuracy on kept | Yellow (>1.5) | Red (>2.0) |
|---|---|---|---|---|---|
| Raw judge, no controls | 200 | 1.00 | 0.8x | 2x% | 1x% |
| + position swap | 200 | 0.7x | 0.9x | 2x% | 1x% |
| + position swap + length-match ≤ 1.3 | 1xx | 0.9x | 0.9x | 0 | 0 |

## Reading

- Chapter 06 names both controls as filter *steps*, not post-hoc caveats. The ablation confirms the ordering: length-match restricts the pool to pairs the length bias cannot fire on; swap then drops the remaining position-bias-driven disagreements.
- Chapter 06's warning that the "bias is stubborn; expect residual effect" is visible in row 2 — the yellow and red flag fractions do not drop under swap alone; only the length-match filter makes them collapse.
- Cost: length-matching reduces the pair count by ~30% on this pool. The remaining pairs are the ones `fine-tuning-engineer` wants — difficulty-stratified by quality gap, length-matched, swap-agreement-filtered.
```

**Checkpoint:** both markdown files exist and record the Chapter 06 numbers. The length-match ablation table shows the yellow/red fractions collapsing to 0 under combined length-match + swap controls.

## Step 8 — What you have at the end

```
lab02-judge-bias/
├── code/
│   ├── build_pairs.py             # 100 prompts × 4 candidates, 200 pairs, quality + length metadata
│   ├── mock_judge.py              # deterministic pairwise judge with tunable biases
│   ├── swap_audit.py              # run judge twice with slot-swap, keep on agreement
│   └── length_match_ablation.py   # repeat audit on a length-matched pool
├── data/
│   ├── candidates.parquet
│   └── pairs.parquet
└── results/
    ├── pip_versions.txt
    ├── build_pairs_stdout.txt
    ├── audit_no_swap.parquet
    ├── audit_with_swap.parquet
    ├── audit_length_matched.parquet
    ├── audit_summary.json
    ├── length_report.txt
    ├── length_match_stdout.txt
    ├── bias_report.md
    └── length_match_ablation.md
```

## Discussion

- The swap-agreement filter is Chapter 06's single most load-bearing judge control. It is also the one most teams skip because it halves the pair count. The lab shows the *reason* to run it: the dropped pairs are the ones where the judge was bias-dominant, not skill-dominant — exactly the pairs you do not want in the DPO training signal.
- Length bias is a known, stubborn bias on real pairwise judges. Chapter 06 explicitly warns "the bias is stubborn; expect residual effect" — so the mitigation is to *remove the length-bias opportunity* at candidate-generation time (same `max_tokens` across generators, same system-prompt verbosity) rather than to "fix the judge".
- Judge-generator overlap is a failure mode Chapter 06 §"Where preference-pair synthesis breaks" names separately — the judge and one of the candidate generators are the same model, so the judge rates its own candidates higher. This lab does not test overlap directly (the mock judge is independent of the candidate generator by construction); when you move to Exercise 04's live judge, record both model identities in the manifest and run judge-vs-human calibration on a sample.
- The bucket-collapse failure mode (Chapter 06 §"Difficulty bucket collapse") is the companion failure mode to the biases this lab exercises. Keep the bucket count report alive in Exercise 04 alongside the position-swap and length-match filters — if 80% of your pairs land in one bucket after all the controls, the fix is upstream (more candidate diversity), not in the judge configuration.

## If you want to go further (optional)

- **Add a rubric-judge variant (Shape C).** Extend `MockPairwiseJudge` to emit a structured verdict (per-criterion pass/fail) instead of a single pick. Chapter 06 §"Shape C — Rubric judge" names it as the most informative and most rubric-sensitive judge shape; see what the bias profile looks like when the biases apply per-criterion rather than per-pair.
- **Sweep `quality_edge`.** At `quality_edge = 2.0` the judge is a weaker skill; at `quality_edge = 10.0` it is a near-oracle. Re-run the audit at each setting. Chapter 06 §"Judge-vs-reference calibration" names 70% human-agreement as the usable floor — find the `quality_edge` setting that lands at that floor and read the swap-filter survivor rate at that point.
- **Add a judge-generator-overlap signal.** Give half the candidates a "stylistic marker" (a short phrase) that the mock judge weakly prefers. Measure whether the overlap bias is caught by the swap filter alone. Chapter 06 §"Judge-generator overlap" names rotating judges or blending multiple judges as the mitigation; try a multi-judge configuration and measure the bias reduction.
- **Compute the difficulty-stratification bucket report on the kept pairs.** Bucket the kept pairs by `quality_gap` into Chapter 06's five buckets (0.0–0.2, …, 0.8–1.0) and emit the counts. Verify that the length-match + swap pipeline does not collapse the buckets to one or two — the bucket-count report is a first-class hand-off artifact.
- **Chain into Exercise 04.** When you move to a live judge in Exercise 04, record the same four numbers from `bias_report.md` on a live-judge audit sample. Exercise 04's manifest `judge.position_swap: true` is the setting this lab validated; `judge.length_match_tolerance` is the yellow / red flag value it anchored.
