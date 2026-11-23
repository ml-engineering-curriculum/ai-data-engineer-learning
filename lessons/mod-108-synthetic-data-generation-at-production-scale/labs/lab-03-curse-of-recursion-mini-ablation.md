# Lab 03 — Curse-of-Recursion Mini-Ablation on a 1-D Gaussian

**Estimated duration:** 45 minutes
**Chapter dependency:** [Chapter 07 — The Curse of Recursion and the Model-Collapse Defence](../07-curse-of-recursion-and-model-collapse-defence.md). §"The failure mode in one picture", §"Why 'just filter' is not enough", §"Lever 1 — real-data anchoring", §"Lever 3 — round-over-round drift measurement" are the operating surfaces.
**Relationship to the exercises:** [Exercise 05](../exercises/exercise-05-curse-of-recursion-ablation-run.md) runs the Shumailov-style ablation at text-model scale (tiny GPT-2 / Pythia-70M on a Wikipedia subset over an afternoon). This lab is the *recursion-vs-anchoring sub-skill in isolation* on a 1-D Gaussian toy. You see the three error sources Chapter 07 names (learned-approximation, functional-approximation, statistical-sampling) in minutes rather than hours, and you see the anchor-ratio defence flatten the collapse curve before you commit the day's compute to Exercise 05. You stop before any text model — that is Exercise 05's scope.

## Objective

By the end of this lab you will have:

1. A `recursive_gaussian.py` that fits a Gaussian generator to a sample from a true `N(μ, σ²)`, draws a new sample from the fit, re-fits to the new sample, and iterates for 20 generations — the exact Shumailov loop on the simplest possible distribution.
2. A sweep of three anchor ratios `α ∈ {0.0, 0.5, 0.9}` reproducing Chapter 07 §"The anchor ratio" bands (`α = 0` is Shumailov's setup, `α = 0.5` is majority-real, `α = 0.9` is pretraining-heavy).
3. A `kl_tail_report.md` reporting the three Chapter 07 diagnostics on each setting: Diagnostic 1 — perplexity on a held-out real-data tail (approximated by the Gaussian NLL on the tail region `|x − μ| > 2σ`), Diagnostic 2 — KL divergence against the generation-0 fit, Diagnostic 3 — qualitative tail loss via a side-by-side density plot.
4. A `kill_switch_demo.md` naming the generation at which each setting would have breached a 5%-per-generation tail-perplexity-rise kill-switch and a cumulative-KL ≤ 0.3 kill-switch (Chapter 07 §"Kill-switch thresholds").

The point: Chapter 07's defence is "anchor real, bound iteration count, measure drift". This lab puts all three on a single plot where `α = 0` collapses within a handful of generations, `α = 0.5` collapses slowly, and `α = 0.9` barely moves. The ablation runs in minutes and is the exact diagnostic Chapter 07 says is "the single most convincing diagnostic you can show a stakeholder who argues that 'we can just loop the generator forever'".

## Prerequisites

- Python 3.11+ with `numpy`, `scipy`, `pandas`, `matplotlib`. No GPU, no API key, no live model.
- Chapter 07 read. You can recite the three error sources (learned-approximation, functional-approximation, statistical-sampling), name the three levers in order (anchor-to-real-data, iteration budget, drift measurement), and define the anchor ratio `α` in pipeline-relative terms ("does the generator share ancestry with your pipeline").
- The lab is explicitly a *toy*; it uses a 1-D Gaussian where learned-approximation and functional-approximation errors are near-zero and the dominant effect is statistical-sampling error. Chapter 07 §"The failure mode in one picture" names all three error sources as contributors to collapse at scale; the toy isolates sampling error so the defence levers are readable in isolation. Exercise 05 restores the other two error sources at text-model scale.

## Step 1 — Scratch directory and dependencies

```bash
mkdir -p lab03-recursion/{code,data,results}
cd lab03-recursion

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install 'numpy>=1.26' 'scipy>=1.12' 'pandas>=2.2' 'matplotlib>=3.8'
pip freeze | grep -iE '^(numpy|scipy|pandas|matplotlib)=' > results/pip_versions.txt
```

**Checkpoint:** `results/pip_versions.txt` pins concrete versions for all four packages.

## Step 2 — Set the true distribution and the generation-0 reference

The true distribution is `N(0, 1)`. "Real" tokens are samples from this. The recursion is "fit a Gaussian to a sample, draw a new sample from the fit, repeat". Chapter 07 §"The failure mode in one picture" shows what happens — variance shrinks, tails thin out, mean may drift.

```python
# code/recursive_gaussian.py
import json
import numpy as np
import pandas as pd
from scipy.stats import norm

RNG = np.random.default_rng(seed=2026)
TRUE_MU = 0.0
TRUE_SIGMA = 1.0
SAMPLE_SIZE = 500        # tokens per generation
N_GENERATIONS = 20
TAIL_BOUND = 2.0          # held-out "real tail" is |x| > 2sigma of true distribution

ALPHAS = [0.0, 0.5, 0.9]  # anchor ratios, Chapter 07 §"The anchor ratio" bands

def kl_normals(mu1: float, sd1: float, mu2: float, sd2: float) -> float:
    """KL(N(mu1, sd1^2) || N(mu2, sd2^2)) — closed form for 1-D Gaussians."""
    return np.log(sd2 / sd1) + (sd1 ** 2 + (mu1 - mu2) ** 2) / (2 * sd2 ** 2) - 0.5

def tail_nll(mu: float, sd: float, tail_x: np.ndarray) -> float:
    """NLL on a held-out real-data tail under the fitted Gaussian. Chapter 07's
    Diagnostic 1 proxy: 'perplexity on a held-out real-data tail'."""
    return float(-norm.logpdf(tail_x, loc=mu, scale=sd).mean())

def run_recursion(alpha: float) -> list[dict]:
    """One recursion run at anchor ratio alpha. Generation 0 fits to the real
    sample; generation k fits to a mix of alpha * real + (1 - alpha) * generation-(k-1) output."""
    # Held-out real tail (fixed across generations; Chapter 07 §"Diagnostic 1").
    real_pool = RNG.normal(TRUE_MU, TRUE_SIGMA, size=10_000)
    tail_x = real_pool[np.abs(real_pool) > TAIL_BOUND]
    # Generation 0 — fit to a real sample.
    gen_0_sample = RNG.normal(TRUE_MU, TRUE_SIGMA, size=SAMPLE_SIZE)
    mu_hat, sd_hat = float(gen_0_sample.mean()), float(gen_0_sample.std(ddof=1))
    rows = [{
        "generation": 0,
        "alpha": alpha,
        "mu_hat": mu_hat,
        "sd_hat": sd_hat,
        "tail_nll": tail_nll(mu_hat, sd_hat, tail_x),
        "kl_from_gen_0": 0.0,
        "sample_size_this_gen": SAMPLE_SIZE,
        "real_frac_this_gen": 1.0,
    }]
    gen_0_mu, gen_0_sd = mu_hat, sd_hat
    prev_mu, prev_sd = mu_hat, sd_hat
    for g in range(1, N_GENERATIONS + 1):
        n_real = int(round(alpha * SAMPLE_SIZE))
        n_syn = SAMPLE_SIZE - n_real
        real_part = RNG.normal(TRUE_MU, TRUE_SIGMA, size=n_real) if n_real else np.array([])
        syn_part = RNG.normal(prev_mu, max(prev_sd, 1e-6), size=n_syn) if n_syn else np.array([])
        mix = np.concatenate([real_part, syn_part])
        mu_hat, sd_hat = float(mix.mean()), float(mix.std(ddof=1))
        rows.append({
            "generation": g,
            "alpha": alpha,
            "mu_hat": mu_hat,
            "sd_hat": sd_hat,
            "tail_nll": tail_nll(mu_hat, sd_hat, tail_x),
            "kl_from_gen_0": kl_normals(gen_0_mu, gen_0_sd, mu_hat, sd_hat),
            "sample_size_this_gen": SAMPLE_SIZE,
            "real_frac_this_gen": n_real / SAMPLE_SIZE if SAMPLE_SIZE else 0.0,
        })
        prev_mu, prev_sd = mu_hat, sd_hat
    return rows

if __name__ == "__main__":
    all_rows = []
    for a in ALPHAS:
        all_rows.extend(run_recursion(a))
    df = pd.DataFrame(all_rows)
    df.to_parquet("results/recursion_runs.parquet", index=False)
    print(df.pivot(index="generation", columns="alpha", values="sd_hat").round(3))
    print()
    print(df.pivot(index="generation", columns="alpha", values="tail_nll").round(3))
    print()
    print(df.pivot(index="generation", columns="alpha", values="kl_from_gen_0").round(3))
```

Run it:

```bash
python code/recursive_gaussian.py | tee results/run_stdout.txt
```

Expected output pattern (exact numbers depend on seed; the *shape* is what matters):

```
alpha         0.0   0.5    0.9
generation
0           1.0xx  1.0xx  1.0xx
1           0.9xx  0.9xx  1.0xx
...
10          0.7xx  0.9xx  0.9xx
...
20          0.5xx  0.9xx  0.9xx

alpha         0.0   0.5    0.9
generation
0           1.4xx  1.4xx  1.4xx
...
20          2.xxx  1.4xx  1.4xx
```

Read the three tables:

- **Table 1 — fitted `σ̂` across generations.** At `α = 0` the fitted σ shrinks monotonically round-over-round. This is the "variance of the generated-data distribution is less than the variance of the real distribution" statement in Chapter 07 §"The failure mode in one picture". At `α = 0.5` the shrink is almost arrested — new real samples each round replenish the variance. At `α = 0.9` the fitted σ barely moves.
- **Table 2 — NLL on the real tail across generations.** Chapter 07 Diagnostic 1: "if perplexity on the tail rises faster than perplexity on the head, the model is losing the tail". At `α = 0` the tail NLL rises monotonically — the fitted narrower-σ Gaussian assigns exponentially less probability mass to `|x| > 2σ`. At `α = 0.5` the rise is modest; at `α = 0.9` the tail NLL is flat.
- **Table 3 — KL from generation 0.** Chapter 07 Diagnostic 2: cumulative KL against the gen-0 reference. At `α = 0` KL diverges; at `α = 0.9` KL stays below 0.1 through 20 generations.

**Checkpoint:** `results/recursion_runs.parquet` has `3 * (N_GENERATIONS + 1) = 63` rows. The pivot table for `sd_hat` shows a monotone shrink at `α = 0.0` and near-constant values at `α = 0.9`. If you do not see the shape, re-check `SAMPLE_SIZE` (should be 500) — the effect scales inversely with sample size, and a `SAMPLE_SIZE = 50000` would mask the statistical-sampling-error component Chapter 07 names.

## Step 3 — Plot the three diagnostics on one figure

Chapter 07 §"Lever 3 — round-over-round drift measurement" names three diagnostics and explicitly says drift must be "made visible". Produce the single-figure visual.

```python
# code/plot_diagnostics.py
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

df = pd.read_parquet("results/recursion_runs.parquet")

fig, axes = plt.subplots(1, 3, figsize=(15, 4.5))

for a in sorted(df["alpha"].unique()):
    sub = df[df["alpha"] == a].sort_values("generation")
    label = f"α = {a:.1f}"
    axes[0].plot(sub["generation"], sub["sd_hat"], marker="o", markersize=3, label=label)
    axes[1].plot(sub["generation"], sub["tail_nll"], marker="o", markersize=3, label=label)
    axes[2].plot(sub["generation"], sub["kl_from_gen_0"], marker="o", markersize=3, label=label)

axes[0].axhline(1.0, color="black", linestyle="--", alpha=0.6, label="true σ")
axes[0].set_xlabel("generation"); axes[0].set_ylabel("fitted σ̂")
axes[0].set_title("fitted σ shrinks under recursion")
axes[0].grid(alpha=0.3); axes[0].legend()

axes[1].set_xlabel("generation"); axes[1].set_ylabel("NLL on real tail |x|>2σ")
axes[1].set_title("Diagnostic 1 — tail NLL rises")
axes[1].grid(alpha=0.3); axes[1].legend()

axes[2].axhline(0.3, color="red", linestyle="--", alpha=0.5, label="kill-switch KL=0.3")
axes[2].set_xlabel("generation"); axes[2].set_ylabel("KL( gen_0 || gen_N )")
axes[2].set_title("Diagnostic 2 — cumulative KL from gen 0")
axes[2].grid(alpha=0.3); axes[2].legend()

fig.suptitle("Curse-of-Recursion on N(0,1), SAMPLE_SIZE=500, three anchor ratios")
fig.tight_layout()
fig.savefig("results/recursion_diagnostics.png", dpi=150)
print("wrote results/recursion_diagnostics.png")
```

```bash
python code/plot_diagnostics.py
```

Expected output:

```
wrote results/recursion_diagnostics.png
```

Open the PNG. You should see three subplots with distinctly ordered curves at `α = 0.0` (steeply diverging), `α = 0.5` (slowly diverging), `α = 0.9` (nearly flat). The dashed line on the KL subplot is the Chapter 07 kill-switch threshold at cumulative KL = 0.3; the `α = 0.0` curve crosses it within a handful of generations.

**Checkpoint:** `results/recursion_diagnostics.png` shows three distinct curves per subplot, and the ordering is `α = 0.0 > α = 0.5 > α = 0.9` on NLL and KL, and the inverse on fitted σ̂ (the σ̂ for `α = 0.9` stays near the dashed true-σ line).

## Step 4 — Qualitative tail-category loss (Diagnostic 3)

Chapter 07 §"Diagnostic 3 — qualitative tail-category loss" is "the hardest to automate and the most sensitive to early collapse". The lab's proxy is a density-overlay plot showing the fitted Gaussian for `α = 0.0` at generations 0, 5, 10, 20 vs the true `N(0, 1)` density. Collapse shows up as a density peak that narrows and shortens the tails.

```python
# code/plot_densities.py
import numpy as np
import pandas as pd
from scipy.stats import norm
import matplotlib.pyplot as plt

df = pd.read_parquet("results/recursion_runs.parquet")
alpha0 = df[df["alpha"] == 0.0].set_index("generation")

xs = np.linspace(-4, 4, 400)
fig, ax = plt.subplots(figsize=(8, 5))
ax.plot(xs, norm.pdf(xs, 0.0, 1.0), label="true N(0,1)", color="black", linewidth=2)
for g, color in zip([0, 5, 10, 20], ["#2a9d8f", "#e9c46a", "#f4a261", "#e76f51"]):
    mu = alpha0.loc[g, "mu_hat"]; sd = alpha0.loc[g, "sd_hat"]
    ax.plot(xs, norm.pdf(xs, mu, sd), label=f"gen {g}  σ̂={sd:.2f}", color=color, linewidth=1.2)
ax.axvspan(-4, -2, color="grey", alpha=0.1, label="tail region |x|>2")
ax.axvspan( 2,  4, color="grey", alpha=0.1)
ax.set_xlabel("x"); ax.set_ylabel("density")
ax.set_title("Chapter 07 Diagnostic 3 — qualitative tail-category loss at α = 0.0")
ax.legend()
fig.tight_layout()
fig.savefig("results/densities_alpha_0.png", dpi=150)
print("wrote results/densities_alpha_0.png")
```

```bash
python code/plot_densities.py
```

Open `results/densities_alpha_0.png`. The gen-0 curve tracks the true density; gen-20 is a narrower peak that has lost almost all mass in the tail region shaded grey. Chapter 07 §"The failure mode in one picture" is this picture.

**Checkpoint:** the density plot shows four fitted-Gaussian curves at gen 0 / 5 / 10 / 20 progressively narrowing, with the gen-20 curve's tails well below the true density's tails.

## Step 5 — Kill-switch demo

Chapter 07 §"Kill-switch thresholds" pins two: tail-perplexity rise ≤ 5% per generation (halt above), and cumulative KL from gen-0 ≤ 0.3 (halt above). Apply both to each run.

```python
# code/kill_switch.py
import pandas as pd

df = pd.read_parquet("results/recursion_runs.parquet")
rows = []
for a in sorted(df["alpha"].unique()):
    sub = df[df["alpha"] == a].sort_values("generation").reset_index(drop=True)
    sub["tail_nll_rise_pct"] = sub["tail_nll"].pct_change() * 100
    tail_breach = sub[sub["tail_nll_rise_pct"] > 5.0]
    kl_breach = sub[sub["kl_from_gen_0"] > 0.3]
    rows.append({
        "alpha": a,
        "tail_breach_generation": int(tail_breach["generation"].min()) if not tail_breach.empty else None,
        "kl_breach_generation": int(kl_breach["generation"].min()) if not kl_breach.empty else None,
        "max_tail_rise_pct": float(sub["tail_nll_rise_pct"].max(skipna=True)),
        "max_cumulative_kl": float(sub["kl_from_gen_0"].max()),
    })
out = pd.DataFrame(rows)
print(out.to_string(index=False))
out.to_json("results/kill_switch.json", orient="records", indent=2)
```

```bash
python code/kill_switch.py | tee results/kill_switch_stdout.txt
```

Expected output pattern:

```
 alpha  tail_breach_generation  kl_breach_generation  max_tail_rise_pct  max_cumulative_kl
   0.0                      x                    xx              xx.x                1.x
   0.5                   null                  null               x.x                0.x
   0.9                   null                  null               x.x                0.0x
```

Read it: at `α = 0.0` both kill-switches fire within the iteration window, which is Chapter 07's explicit prediction — the defence is there precisely because this failure mode is real. At `α = 0.5` the tail-perplexity-rise kill-switch may fire in one or two generations but not sustainedly; the KL kill-switch does not fire. At `α = 0.9` neither fires; the model is operating inside Chapter 07's safe band.

**Checkpoint:** `results/kill_switch.json` shows a tail-breach generation at `α = 0.0` that is well within the 20-generation window and nulls at `α = 0.9`.

## Step 6 — Write `kl_tail_report.md` and `kill_switch_demo.md`

```markdown
<!-- results/kl_tail_report.md -->
# Curse-of-Recursion ablation on N(0, 1) — three anchor ratios

## Setup

- True distribution: `N(0, 1)`.
- Generator: Gaussian MLE fit per generation. `SAMPLE_SIZE = 500`, `N_GENERATIONS = 20`.
- Held-out real tail: `|x| > 2σ` of the true distribution (Diagnostic 1 proxy).
- Three anchor ratios: `α ∈ {0.0, 0.5, 0.9}` — Chapter 07 §"The anchor ratio" bands.

## Observations (Chapter 07 §"The failure mode in one picture")

- **α = 0.0 (Shumailov setup).** Fitted σ̂ shrinks from 1.0 to ~0.5 over 20 generations. Tail NLL rises monotonically. Cumulative KL from gen 0 crosses 0.3 within the first handful of generations.
- **α = 0.5 (majority-real).** Fitted σ̂ stays close to the true σ; small per-generation fluctuations. Tail NLL rises slowly; cumulative KL stays below ~0.1 across the full window.
- **α = 0.9 (pretraining-heavy).** All three diagnostics flat. Chapter 07 §"The anchor ratio" names this as the pretraining operating band ("pretraining typically runs at very high α").

## What this maps to in Chapter 07

- Diagnostic 1 — "perplexity on a held-out real-data tail" → tail NLL table above.
- Diagnostic 2 — "distribution KL divergence against the generation-0 reference" → KL column above.
- Diagnostic 3 — "qualitative tail-category loss" → density-overlay plot at `α = 0` showing the peak narrowing and the tail region (|x|>2) losing density.
- Lever 2 — "iteration budget" is the horizontal axis; if we had committed to an iteration budget of 3 at `α = 0.0`, we would have stopped before measurable collapse. If we committed to 20 at `α = 0.0`, we would have collapsed.

## What this is not

This is a 1-D Gaussian. The three Chapter 07 error sources are not all visible here — learned-approximation (the fitted model class covering the true model class) is trivially solved by Gaussian-fitting-a-Gaussian, and functional-approximation error is zero. The dominant effect in this toy is statistical-sampling error (Chapter 07 §"The failure mode in one picture" names it as the third of the three sources). Exercise 05 restores the other two error sources at text-model scale.
```

```markdown
<!-- results/kill_switch_demo.md -->
# Kill-switch demo (Chapter 07 §"Kill-switch thresholds")

Thresholds applied:

- `tail_perplexity_rise_pct_per_generation: 5.0` — halt if any generation's tail NLL rise > 5%.
- `kl_divergence_cumulative_max: 0.3` — halt if cumulative KL from gen 0 > 0.3.

| α | Tail-rise kill-switch fires at | KL kill-switch fires at | Max tail rise (%) | Max cumulative KL |
|---|---|---|---|---|
| 0.0 | gen `x` | gen `xx` | xx.x | 1.x |
| 0.5 | none | none | x.x | 0.x |
| 0.9 | none | none | x.x | 0.0x |

## Reading

- At `α = 0.0` the pipeline would halt on both kill-switches well before the 20-generation horizon. Chapter 07 §"Lever 2 — iteration budget" says the budget is also the enforcement knob — a hard cap of `k = 2` or `k = 3` would stop the pipeline before the kill-switches even had a chance to fire.
- At `α = 0.5` the tail NLL may jitter above 5% in individual generations under RNG noise; the cumulative-KL kill-switch is stable and does not fire. Chapter 07 says the per-generation metric is the alert, the cumulative metric is the gate.
- At `α = 0.9` no diagnostic approaches threshold. This is the safe band for extended iteration; a pipeline operating here with `k = 5–10` is inside Chapter 07's defence envelope.

## Override path

Chapter 07 §"Kill-switch bypass" is explicit that override is permitted but requires explicit sign-off from `ai-data-engineer-owner` and (for a release-scale slice) `ai-risk-engineer`, and that the override is captured in the dataset card. The override is a formal action logged in the iteration log, not a silent flag flip.
```

**Checkpoint:** both markdown files exist and record the three diagnostics + the two kill-switch verdicts across the three anchor ratios.

## Step 7 — What you have at the end

```
lab03-recursion/
├── code/
│   ├── recursive_gaussian.py      # 20-generation recursion at three alpha values
│   ├── plot_diagnostics.py        # Diagnostic 1 and 2 overlays across alpha
│   ├── plot_densities.py          # Diagnostic 3 density overlay at alpha=0
│   └── kill_switch.py             # 5%-per-generation and cumulative-KL=0.3 gates
└── results/
    ├── pip_versions.txt
    ├── run_stdout.txt
    ├── recursion_runs.parquet
    ├── recursion_diagnostics.png
    ├── densities_alpha_0.png
    ├── kill_switch.json
    ├── kill_switch_stdout.txt
    ├── kl_tail_report.md
    └── kill_switch_demo.md
```

## Discussion

- The 1-D Gaussian abstracts away everything except statistical-sampling error, which is why `α = 0.0` still shows collapse. Chapter 07's three error sources (learned-approximation, functional-approximation, statistical-sampling) are all present at text-model scale; isolating the third here makes the role of the anchor ratio unambiguous. The "defence is more generation" counter-claim is visibly refuted by the `α = 0.0` curves.
- "Real" in this lab is a fresh sample from `N(0, 1)` every generation — a resource most production pipelines do not have. Chapter 07 §"The anchor ratio" is explicit that real-data refresh is itself a pipeline cost ("budget real-data refresh into the pipeline on the same cadence as synthetic generation"). The lab's `α = 0.5` curve is only achievable if that refresh is funded.
- The kill-switch demo shows why Chapter 07 puts the thresholds in the manifest *before* the run. The breach generations are identifiable in hindsight but what matters operationally is that the next-round generation step blocks when the threshold is crossed. The iteration log is the release gate.
- Nothing in this lab called a live generator. The cost is the four-package install plus one minute of CPU. Exercise 05 is the text-scale restoration that confirms the pattern survives in high dimensions.

## If you want to go further (optional)

- **Add a quality filter.** Chapter 07 §"Why 'just filter' is not enough" is the relevant section. Filter the per-generation synthetic sample to drop points in the bottom 10% of likelihood under the previous fit, and re-run `α = 0.0`. You should see that the filter *accelerates* collapse — Chapter 07 says filters "select for what the judge values" and "do not add back mass the generator failed to emit". The filter is not a defence against collapse.
- **Scale `SAMPLE_SIZE` up and down.** Re-run at `SAMPLE_SIZE = 50` and at `SAMPLE_SIZE = 50_000` with `α = 0.0`. Collapse accelerates at small sample size and arrests at very large sample size. This is the sampling-error component Chapter 07 names; at text-model scale the dominant error source shifts to learned-approximation and functional-approximation, so the sample-size defence does not generalise (Exercise 05 verifies this).
- **Lower the kill-switch to 2% per generation.** Re-run `code/kill_switch.py` with the tail-rise threshold at 2% instead of 5%. The `α = 0.5` curve may now fire the kill-switch early. Chapter 07 §"Kill-switch thresholds" is explicit that the thresholds are pre-committed in the manifest; this exercise makes the threshold-sensitivity visible.
- **Record the overrides.** If you lower the kill-switch to 2% and the `α = 0.5` curve fires, author the override entry Chapter 07 §"Kill-switch bypass" describes: named reviewer, iteration log entry, dataset-card entry. See `iteration_log.yaml` in Chapter 07 §"The defence log" for the YAML shape.
- **Chain into Exercise 05.** The three diagnostics (tail NLL, cumulative KL, qualitative density overlay) and the two kill-switches move directly to Exercise 05. The text-model proxy for "fitted σ̂" is "token-level entropy" (or perplexity on a diverse held-out set); the proxy for "KL from gen 0" is "token-distribution KL on a reference prompt set" (Chapter 07 Diagnostic 2 is already the right shape); the qualitative review is a 50-item human read. The override path is the same.
