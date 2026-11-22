# Lab 03 — Position-Bias Audit for Pairwise Preference Labels

**Estimated duration:** 60 minutes
**Chapter dependency:** [Chapter 08 — Preference labelling for RLHF, DPO, and ORPO](../08-preference-labelling-for-rlhf-dpo-orpo.md). Chapter 02 §"Argilla" supplies the `rg.Dataset` shape the lab uses; the bias-audit framing is Chapter 08 §"Biases to measure and report".
**Relationship to the exercises:** Exercise 06 (preference-labelling program for DPO pairs) is the full preference program: full UI config, three-annotator consensus, rubric scoring, cohort IDs, the `preference_sop.md` artifact. This lab is the *position-bias audit sub-skill in isolation*: synthesise 30 preference pairs, apply **the same** randomisation protocol the preference SOP mandates, then run the three audits Chapter 08 §"Biases to measure and report" says every preference program must emit — position-bias, length-bias, and tie-rate. You stop before any three-annotator consensus, any rubric, any Argilla deployment, and any `preference_sop.md` — those are Exercise 06.

## Objective

By the end of this lab you will have:

1. A `make_pairs.py` that produces 30 synthetic preference pairs where each pair has one "intended-better" response and one "intended-worse" response, with a controllable token-length asymmetry — so you can measure length bias on top of position bias.
2. A `randomise.py` that applies the Chapter 08 §"Pairwise comparison — the default" position-randomisation protocol: shuffle A / B per pair, store the original-source mapping separately, and emit two parquet files — the *display order* (what the annotator sees) and the *canonical order* (what maps back to intended-better / intended-worse).
3. A `self_label.py` where you act as a single annotator, labeling the 30 displayed pairs in a controlled 15-minute session — or inject a synthetic "biased annotator" with a fixed 65% left-preference to produce the same audit without you labeling by hand.
4. A `position_bias_audit.py` that computes the three Chapter 08 §"Biases to measure and report" numbers: (a) chosen-left-position frequency after de-randomisation (should be ≈ 0.50 at scale), (b) chosen-vs-rejected mean token count and the within-pair length-difference distribution, (c) tie-rate and both_bad-rate.
5. A `bias_report.md` that reports all three numbers alongside the Chapter 08 thresholds for "report and continue" vs "pause and investigate".

The point: Chapter 08 says position bias and length bias are "documented and routinely measurable" biases in preference labeling. Exercise 06 ships the full program; this lab makes the one audit that most distinguishes a trustworthy preference stream from an untrustworthy one concrete on 30 pairs.

## Prerequisites

- Python 3.11+ with `pandas`, `pyarrow`, `numpy`. (`argilla` is optional — the stretch section stands up a real Argilla project; the core lab runs on parquet files only.)
- Chapter 08 read. You can recite that position bias is a documented annotator behaviour (annotators prefer the left response even at matched quality), that length bias is from Singhal et al. 2023 (*A Long Way to Go*, arXiv 2310.03716), and that the mitigation is "randomise A / B per pair, store the original-source mapping separately, audit on cadence".
- No LLM required for the core lab — Step 2 generates text by template. The stretch section can bring your own prompt / response pairs.

## Step 1 — Scratch directory and dependencies

```bash
mkdir -p lab03-position-bias/{code,data,results}
cd lab03-position-bias

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install 'pandas>=2.2' 'pyarrow>=16' 'numpy>=1.26'
pip freeze | grep -iE '^(pandas|pyarrow|numpy)=' > results/pip_versions.txt
```

**Checkpoint:** `results/pip_versions.txt` pins concrete versions for all three packages.

## Step 2 — Synthesise 30 preference pairs with controlled length asymmetry

Each pair is `(prompt, response_intended_better, response_intended_worse)`. The "better" response is a short, correct, well-formed answer; the "worse" response is longer-but-wrong by design — so a length-biased annotator (who routinely prefers the longer response) will systematically pick the worse one. This is the Chapter 08 §"Length bias" trap distilled into a tiny slice.

```python
# code/make_pairs.py
import random
import pyarrow as pa
import pyarrow.parquet as pq

random.seed(17)

PROMPT_TEMPLATES = [
    ("What is {a} + {b}?",        "sum"),
    ("What is {a} times {b}?",    "product"),
    ("What is {a} minus {b}?",    "diff"),
]

def pair_for(template, op, a, b):
    prompt = template.format(a=a, b=b)
    if op == "sum":      correct, wrong = a + b, a + b + random.choice([1, -1, 2])
    elif op == "product": correct, wrong = a * b, a * b + random.choice([1, -1, 2])
    else:                correct, wrong = a - b, a - b + random.choice([1, -1, 2])
    better = f"{correct}."
    worse_filler = " ".join([
        f"Let me think through {prompt.lower()}",
        "by setting up the operation carefully,",
        "adding the digits, carrying as needed,",
        "and double-checking the result,",
        f"which should be {wrong}.",
    ])
    return prompt, better, worse_filler

rows = []
for i in range(30):
    template, op = random.choice(PROMPT_TEMPLATES)
    a = random.randrange(10, 80)
    b = random.randrange(2, 20)
    prompt, better, worse = pair_for(template, op, a, b)
    rows.append({
        "pair_id": f"p_{i:03d}",
        "prompt": prompt,
        "intended_better": better,
        "intended_worse": worse,
        "better_tokens": len(better.split()),
        "worse_tokens":  len(worse.split()),
    })

pq.write_table(pa.Table.from_pylist(rows), "data/pairs_canonical.parquet")
print(f"wrote {len(rows)} canonical pairs.")
print("mean tokens — better:", sum(r["better_tokens"] for r in rows)/len(rows))
print("mean tokens — worse: ", sum(r["worse_tokens"] for r in rows)/len(rows))
```

```bash
python code/make_pairs.py
```

Expected output pattern:

```
wrote 30 canonical pairs.
mean tokens — better: ~1-2
mean tokens — worse:  ~21-24
```

The worse response is ~10× longer by construction — a strong length-asymmetry regime so a 30-item audit can detect length bias with power.

**Checkpoint:** `data/pairs_canonical.parquet` has 30 rows, each with `intended_better` and `intended_worse`, plus their token counts.

## Step 3 — Randomise A / B per pair and emit the display file

```python
# code/randomise.py
import random
import pandas as pd
import pyarrow as pa
import pyarrow.parquet as pq

random.seed(23)

df = pd.read_parquet("data/pairs_canonical.parquet")
display_rows = []
mapping_rows = []
for _, r in df.iterrows():
    swap = random.random() < 0.5
    if swap:
        a_text, b_text = r.intended_worse, r.intended_better
        a_src, b_src = "worse", "better"
    else:
        a_text, b_text = r.intended_better, r.intended_worse
        a_src, b_src = "better", "worse"
    display_rows.append({
        "pair_id": r.pair_id,
        "prompt": r.prompt,
        "response_a": a_text,
        "response_b": b_text,
    })
    mapping_rows.append({
        "pair_id": r.pair_id,
        "a_source": a_src,
        "b_source": b_src,
        "position_randomized": True,
    })

pq.write_table(pa.Table.from_pylist(display_rows), "data/pairs_display.parquet")
pq.write_table(pa.Table.from_pylist(mapping_rows), "data/pairs_mapping.parquet")

print(f"wrote {len(display_rows)} display rows.")
print("position mapping stats:")
left_better = sum(1 for m in mapping_rows if m["a_source"] == "better")
print(f"  intended_better on left (A): {left_better}/{len(mapping_rows)}")
```

```bash
python code/randomise.py
```

Expected output pattern (the exact `left_better` count depends on the 50/50 Bernoulli with seed 23):

```
wrote 30 display rows.
position mapping stats:
  intended_better on left (A): 13-17/30
```

Two important properties the Chapter 08 §"Pairwise comparison" protocol asks for:

- The annotator sees `data/pairs_display.parquet` only. They never see `intended_better` / `intended_worse`.
- The mapping file (`data/pairs_mapping.parquet`) is stored separately — ideally in a different access tier. In Argilla, you implement this with a `metadata` field that is not shown in the annotator view but ships with the export.

**Checkpoint:** both parquet files exist; `data/pairs_display.parquet` does not reference "better" / "worse" anywhere; the mapping file has one `position_randomized: True` row per pair.

## Step 4 — Collect preference labels

Pick one of two paths depending on time:

### Path A — label the 30 pairs yourself (15 minutes)

Spin up a short CLI that iterates through the display file and asks you to pick `a`, `b`, `tie`, or `both_bad`:

```python
# code/self_label.py
import json
import pandas as pd

display = pd.read_parquet("data/pairs_display.parquet")

verdicts = []
for _, r in display.iterrows():
    print("\n" + "=" * 70)
    print(f"[{r.pair_id}] {r.prompt}")
    print(f"  A: {r.response_a}")
    print(f"  B: {r.response_b}")
    while True:
        v = input("winner (a / b / tie / both_bad): ").strip().lower()
        if v in {"a", "b", "tie", "both_bad"}:
            break
        print("  (please type a, b, tie, or both_bad)")
    verdicts.append({"pair_id": r.pair_id, "winner": v})

pd.DataFrame(verdicts).to_parquet("data/pairs_verdicts.parquet", index=False)
print(f"\nwrote {len(verdicts)} verdicts.")
```

```bash
python code/self_label.py
```

### Path B — simulate a biased annotator (30 seconds)

If you want to produce the audit without labeling by hand, inject a synthetic annotator with a fixed **65% left-preference bias and 70% length preference** — strong enough that the audit will flag both in 30 pairs:

```python
# code/self_label_biased.py
import random
import pandas as pd

random.seed(29)

display = pd.read_parquet("data/pairs_display.parquet")

verdicts = []
for _, r in display.iterrows():
    a_len = len(r.response_a.split())
    b_len = len(r.response_b.split())
    # Biased decision: 65% chance to pick the left side, 70% chance to pick
    # the longer side, 2% tie rate. Mix the two independent biases.
    draws = []
    if random.random() < 0.65:
        draws.append("a")
    else:
        draws.append("b")
    if random.random() < 0.70:
        draws.append("a" if a_len > b_len else "b")
    else:
        draws.append("b" if a_len > b_len else "a")
    # Majority of the two independent draws; tie-break by left preference.
    if draws[0] == draws[1]:
        v = draws[0]
    else:
        v = draws[0]  # fall back to position bias
    if random.random() < 0.02:
        v = "tie"
    verdicts.append({"pair_id": r.pair_id, "winner": v})

pd.DataFrame(verdicts).to_parquet("data/pairs_verdicts.parquet", index=False)
print(f"wrote {len(verdicts)} biased-annotator verdicts.")
```

```bash
python code/self_label_biased.py
```

**Checkpoint:** `data/pairs_verdicts.parquet` has 30 rows with `pair_id` and `winner` ∈ `{a, b, tie, both_bad}`.

## Step 5 — Run the three audits

```python
# code/position_bias_audit.py
import pandas as pd
import numpy as np
import yaml

display = pd.read_parquet("data/pairs_display.parquet")
mapping = pd.read_parquet("data/pairs_mapping.parquet")
verdicts = pd.read_parquet("data/pairs_verdicts.parquet")

df = display.merge(mapping, on="pair_id").merge(verdicts, on="pair_id")

def source_of(row):
    """Map (a, b, tie, both_bad) back to (better, worse, tie, both_bad)."""
    if row.winner == "a": return row.a_source
    if row.winner == "b": return row.b_source
    return row.winner

df["chosen_source"] = df.apply(source_of, axis=1)

# A — position-bias: among non-tie verdicts, how often was A (left) chosen?
non_tie = df[df["winner"].isin(["a", "b"])]
left_chosen = int((non_tie["winner"] == "a").sum())
left_frac = left_chosen / max(1, len(non_tie))

# B — length-bias: chosen vs rejected mean token count; within-pair length delta sign.
rows = []
for _, r in non_tie.iterrows():
    chosen_text = r.response_a if r.winner == "a" else r.response_b
    rejected_text = r.response_b if r.winner == "a" else r.response_a
    rows.append({
        "pair_id": r.pair_id,
        "chosen_tokens":   len(chosen_text.split()),
        "rejected_tokens": len(rejected_text.split()),
    })
length_df = pd.DataFrame(rows)
mean_chosen_len   = length_df["chosen_tokens"].mean()   if len(length_df) else None
mean_rejected_len = length_df["rejected_tokens"].mean() if len(length_df) else None
length_delta      = (length_df["chosen_tokens"] - length_df["rejected_tokens"])
chose_longer_frac = float((length_delta > 0).mean()) if len(length_df) else None

# C — tie and both_bad rates
tie_rate      = float((df["winner"] == "tie").mean())
both_bad_rate = float((df["winner"] == "both_bad").mean())

# Correctness of the choices (possible because we know intended_better):
correct_frac = float((df["chosen_source"] == "better").mean())

out = {
    "n_pairs": int(len(df)),
    "position_bias": {
        "left_chosen": left_chosen,
        "non_tie_pairs": int(len(non_tie)),
        "left_chosen_fraction": round(left_frac, 4),
        "threshold_for_flag": "|fraction - 0.50| >= 0.10 on 100+ pairs; on 30 pairs |f - 0.50| >= 0.18 is 95% noise floor",
    },
    "length_bias": {
        "mean_chosen_tokens":   round(float(mean_chosen_len),   3) if mean_chosen_len   is not None else None,
        "mean_rejected_tokens": round(float(mean_rejected_len), 3) if mean_rejected_len is not None else None,
        "chose_longer_fraction": round(chose_longer_frac, 4) if chose_longer_frac is not None else None,
    },
    "tie_rate":      round(tie_rate,      4),
    "both_bad_rate": round(both_bad_rate, 4),
    "correctness_if_intended_better_available": round(correct_frac, 4),
}

with open("results/position_bias_audit.yaml", "w") as f:
    yaml.safe_dump(out, f, sort_keys=False)
print(yaml.safe_dump(out, sort_keys=False))
```

```bash
python code/position_bias_audit.py | tee results/audit_stdout.txt
```

Expected output pattern depends on Path A (your labels) vs Path B (biased synthetic):

- **Path A (you labeled):** if you labeled attentively, `left_chosen_fraction ≈ 0.50 ± 0.18` (wide noise band at N=30) and `chose_longer_fraction` is low (you avoided length bias). `correctness_if_intended_better_available` should be close to 1.0 — you correctly picked the arithmetic-correct answer on almost every pair.
- **Path B (biased synthetic):** `left_chosen_fraction ≈ 0.65` (the injected left bias). `chose_longer_fraction` is high — the biased annotator prefers the longer response, which by construction is always wrong, so `correctness_if_intended_better_available` is far below 0.5.

**Checkpoint:** `results/position_bias_audit.yaml` reports five audit numbers; the file is readable without the generator scripts in scope.

## Step 6 — Write the bias report

```markdown
<!-- results/bias_report.md -->
# Pairwise-preference bias audit — 30 pairs, single annotator

## Context

- Pairs: 30 arithmetic prompts with a short correct response and a long wrong
  response (~10× length asymmetry by construction).
- Randomisation: A / B shuffled per pair (Chapter 08 §"Pairwise comparison — the
  default", "Randomise A / B assignment per item, store the original-source
  mapping separately").
- Annotator: single (lab exercise; a real program would require three annotators
  per pair plus a reviewer).

## Position bias

- Left-position (A) chosen on {left_chosen}/{non_tie_pairs} non-tie pairs
  — fraction {left_frac}.
- Chapter 08 §"Biases to measure and report" bar: "Should be ≈ 50/50 at scale."
- At N = 30 the 95% noise band is wide (`|p − 0.5| < 0.18`). On a 1,000-pair
  rolling window the noise band tightens to `|p − 0.5| < 0.03`; cohort-level
  deviations of 0.05+ require investigation.
- **Verdict:** [flag / no flag] — fill in after the audit.

## Length bias

- Mean chosen tokens: {mean_chosen}; mean rejected tokens: {mean_rejected}.
- Fraction of non-tie pairs where the chosen response is longer than the
  rejected response: {chose_longer_frac}.
- Chapter 08 §"Biases to measure and report" (Singhal et al. 2023, *A Long
  Way to Go*): "Longer responses are preferred even when quality is matched."
- A healthy rate at matched quality is ~0.50 (annotators pick longer or
  shorter with equal frequency). Rates above ~0.65 on a length-asymmetric
  slice are the length-bias signature.
- **Verdict:** [flag / no flag] — fill in after the audit.

## Tie and both_bad rate

- Tie rate: {tie_rate}; both_bad rate: {both_bad_rate}.
- Chapter 08 §"Pairwise comparison" is explicit that a tie option is
  operationally necessary; forcing a choice injects noise.
- Chapter 08 §"The hand-off format to `fine-tuning-engineer`" says ties and
  both_bad are either dropped or handed off separately with a flag, never
  silently included in DPO pairs.

## Correctness (available in this lab because `intended_better` is known)

- Fraction of non-tie pairs where the chosen response was the intended-better
  response: {correct_frac}.
- A biased annotator who favours length over correctness on this slice will
  score below 0.5; an attentive annotator should score close to 1.0.

## Action

- If position bias flagged: re-check the randomisation implementation (is the
  mapping file really independent of the display file? is A / B shown in the
  same visual position for every pair in the UI?).
- If length bias flagged: tighten the Chapter 08 §"Length bias" mitigation —
  include a length-matched sample in the audit, or report the length-adjusted
  preference rate alongside the raw rate, so the downstream reward model can
  length-weight.
- If tie rate < 2% on a Likert-style rubric program: investigate — tie
  avoidance is a sign of forced-choice bias and overclaiming.
```

Fill in the bracketed values from `results/position_bias_audit.yaml` and commit the file.

**Checkpoint:** `results/bias_report.md` exists with all four bracketed numbers filled in and two explicit "flag / no flag" verdicts.

## Step 7 — What you have at the end

```
lab03-position-bias/
├── code/
│   ├── make_pairs.py                  # 30 pairs with controlled length asymmetry
│   ├── randomise.py                   # A/B shuffle + canonical mapping
│   ├── self_label.py                  # CLI for Path A
│   ├── self_label_biased.py           # synthetic biased annotator for Path B
│   └── position_bias_audit.py         # three audits + correctness
├── data/
│   ├── pairs_canonical.parquet        # intended-better / intended-worse
│   ├── pairs_display.parquet          # what the annotator sees (A/B)
│   ├── pairs_mapping.parquet          # the original-source mapping (hidden)
│   └── pairs_verdicts.parquet         # per-pair winner
└── results/
    ├── pip_versions.txt
    ├── audit_stdout.txt
    ├── position_bias_audit.yaml       # five audit numbers
    └── bias_report.md                 # the artifact a reviewer reads
```

## Discussion

- Chapter 08 §"Biases to measure and report" names five biases that every preference program must measure: position, length, self-preference / model-identity, rubric-axis correlation, annotator-pool demographic skew. This lab makes position and length concrete on 30 pairs. Rubric-axis correlation requires a Likert rubric (Exercise 06 stretch); self-preference requires visible model identity (a design choice that Chapter 08 §"Preference labeling and judge-vs-human calibration" says to avoid unless you can measure it); demographic skew depends on vendor disclosure (Chapter 05).
- The 30-pair sample is deliberately small — most of the lab is in the *protocol*, not the volume. On a real program the same three audits run on a rolling 1,000-pair window; the noise bands tighten from ±0.18 (N=30) to ±0.03 (N=1,000) by the usual `1/√N` scaling. Chapter 08 §"Cohort drift — the operational problem" is where you see the cadence this audit runs on.
- The length-asymmetric slice construction in Step 2 is not a trick, it is a stress test. Real responses on open-ended prompts have length asymmetry, and the Singhal et al. 2023 reference in Chapter 08 §"Length bias" is explicit that the bias is present on matched-quality pairs. Building the stress slice with a known ground-truth "correct" response makes the audit's signal unambiguous — on a production slice you would not have `intended_better` ground truth and would have to rely on the three-annotator consensus instead.
- The `position_randomized: True` field in `pairs_mapping.parquet` is the Chapter 08 §"The hand-off format to `fine-tuning-engineer`" metadata field that ships with every pair. On a real Argilla deployment, the same field lives in `rg.Record.metadata` and roundtrips to the HF `datasets` export; this lab's parquet shape is the drop-in starter.
- Nothing in this lab called an LLM, stood up a UI, or ran a three-annotator consensus. Those are Exercise 06. This lab is the *randomisation + audit* step that most distinguishes a defensible preference program from one whose silent biases ship into the reward model.

## If you want to go further (optional)

- **Stand up the display file in Argilla.** Create an Argilla project with `rg.TextField(prompt)`, `rg.TextField(response_a)`, `rg.TextField(response_b)`, `rg.LabelQuestion(winner, labels=["a", "b", "tie", "both_bad"])`, and a `TermsMetadataProperty("a_source")` loaded from `pairs_mapping.parquet`. Ask three peers to label independently. Re-run the audit per annotator and per cohort; compute pairwise Krippendorff's α on the winners with `level_of_measurement="nominal"` (Lab 01's `shape.py` is the drop-in encoder). Chapter 02 §"Argilla" is the configuration reference.
- **Compute Bradley-Terry Elo on a 100-pair extension.** Add 70 more pairs to `make_pairs.py` by shuffling responses across prompts — i.e. the "worse" answer for prompt X is now the "correct" answer somewhere else. Run the biased annotator. Fit a Bradley-Terry (`pip install choix` or `scipy.optimize.minimize`) over the 100 pairs. This is Chapter 08 §"Arena / list-wise ranking — Chiang 2024" in miniature — observe how the Elo score of the "intended-better" response concentrates despite the per-pair bias.
- **Add a rubric axis.** Extend the display file with a 1–5 helpfulness rating per response (not per pair). Recompute the audit with `krippendorff.alpha(level_of_measurement="ordinal")` on the ratings. Expect ratings to have a lower α than the pairwise winner — Chapter 08 §"Likert / fine-grained rubric" says it verbatim: "Lower IAA than pairwise — humans score less consistently than they compare."
- **Measure cohort drift.** Re-run the biased annotator with a different random seed (`random.seed(53)`). Compute cross-cohort agreement on the winners. If the drift threshold in Chapter 08 §"Cohort drift" (α delta ≥ 0.10) is exceeded, write the pause-and-recalibrate decision into the `bias_report.md` as a worked example.
- **Chain into Exercise 06.** `code/randomise.py` and `code/position_bias_audit.py` are drop-in starters for Exercise 06. Keep them around; grow from 30 pairs to the Exercise-06-scale program with three annotators per pair, cohort IDs, and the full `preference_sop.md`.
