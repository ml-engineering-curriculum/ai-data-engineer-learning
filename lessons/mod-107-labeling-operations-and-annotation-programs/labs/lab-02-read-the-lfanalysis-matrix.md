# Lab 02 — Read the Snorkel `LFAnalysis` Matrix

**Estimated duration:** 60 minutes
**Chapter dependency:** [Chapter 07 — Weak supervision and data programming (Snorkel)](../07-weak-supervision-and-data-programming-snorkel.md). Chapter 04 §"Per-class breakdown — always report it" supplies the per-LF-vs-gold reading discipline the lab borrows.
**Relationship to the exercises:** [Exercise 05](../exercises/exercise-05-snorkel-weak-supervision-amplifier.md) is the full three-hour pipeline: 10–20 LFs, train the label model, train a discriminative model on soft labels, write `budget_delta.md`. This lab is the *LFAnalysis-reading sub-skill in isolation*: author exactly **five** LFs on a small 500-item synthetic classification slice, apply them, and read Snorkel's coverage / overlap / conflict / empirical-accuracy matrix against the diagnostics list in Chapter 07 §"Diagnostics every weak-supervision program should emit". You stop before any label-model training, any discriminative-model training, and any `budget_delta.md` — those are Exercise 05.

## Objective

By the end of this lab you will have:

1. A `make_slice.py` that synthesises 500 ticket-classification items across three classes (`support`, `complaint`, `feedback`) with class-indicative keywords and controlled noise so that LF coverage and LF accuracy are predictable.
2. A `labelling_functions.py` with exactly **five** LFs: three lexicon LFs (one per class), one regex LF for a class with a distinctive marker, and one deliberately-correlated LF that shares its signal with one of the lexicon LFs. Each LF has a docstring and an `assert` test.
3. An `apply_and_analyse.py` that applies all five LFs on the slice, computes per-LF polarity / coverage / overlap / conflict with `snorkel.labeling.LFAnalysis`, and prints the emp-accuracy column against the (available-for-this-lab) ground truth.
4. A `lf_analysis_summary.yaml` saved to disk with the full analysis table — the same artifact Exercise 05 ships as part of `weak_supervision/`.
5. A `reading.md` that interprets the matrix against Chapter 07 §"Diagnostics every weak-supervision program should emit": name the correlated-LF pair, name which LF is below the 2% "nearly noise" floor (if any), and decide whether this five-LF set is ready for label-model training or needs redesign *before* Exercise 05 begins.

The point: Chapter 07 says LF authoring is a modeled process and that the LFAnalysis matrix — not the label-model loss — is the first quality signal. Exercise 05 runs the full pipeline; this lab trains your eye on the diagnostic that gates the rest.

## Prerequisites

- Python 3.11+ with `snorkel`, `pandas`, `numpy`, `pyyaml`, `pyarrow`. Snorkel pulls in `scikit-learn` and `torch`; expect a few minutes of install on a cold environment.
- Chapter 07 read. You can recite that an LF returns a class label or `ABSTAIN`, that per-LF coverage and emp-accuracy on gold are the two headline numbers, and that overlap + conflict matrices surface correlated LFs.
- No external slice required; `make_slice.py` synthesises a 500-row ticket-classification corpus.

## Step 1 — Scratch directory and dependencies

```bash
mkdir -p lab02-lfanalysis/{code,data,results}
cd lab02-lfanalysis

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install 'snorkel>=0.10' 'pandas>=2.2' 'numpy>=1.26' 'pyyaml>=6.0' 'pyarrow>=16'
pip freeze | grep -iE '^(snorkel|pandas|numpy|pyyaml|pyarrow)=' > results/pip_versions.txt
```

**Checkpoint:** `results/pip_versions.txt` pins concrete versions for all five packages.

## Step 2 — Synthesise a 500-item ticket slice with known class signal

Three classes: `support`, `complaint`, `feedback`. Each item is a short line of English with (a) one class-indicative keyword, (b) some filler, and (c) a per-class error probability so a few items are "label 2 but say a label-1 keyword" — the correlation-trap that makes LFs misfire.

```python
# code/make_slice.py
import random
import pyarrow as pa
import pyarrow.parquet as pq

random.seed(31)

CLASSES = ["support", "complaint", "feedback"]
LABEL_FILLERS = [
    "Hey there,",
    "Hi team,",
    "Hello,",
    "Hope all is well.",
    "Quick note:",
    "Just writing to say",
    "Attaching screenshots.",
    "Cheers.",
    "Thanks in advance.",
]
CLASS_KEYWORDS = {
    "support":   ["password", "login", "reset", "2FA", "account locked", "can't sign in"],
    "complaint": ["refund", "charged twice", "cancel my subscription", "angry", "terrible"],
    "feedback":  ["love this product", "great idea", "thank you for", "suggestion", "feature request"],
}

def make_item(class_label: str, confuse_prob: float = 0.08) -> str:
    parts = []
    parts.append(random.choice(LABEL_FILLERS))
    # 92% include a matching-class keyword; 8% include a wrong-class keyword instead
    # (produces items where a lexicon LF will misfire).
    if random.random() < confuse_prob:
        wrong_class = random.choice([c for c in CLASSES if c != class_label])
        parts.append(random.choice(CLASS_KEYWORDS[wrong_class]))
    else:
        parts.append(random.choice(CLASS_KEYWORDS[class_label]))
    parts.append("Please advise.")
    return " ".join(parts)

rows = []
for i in range(500):
    y = random.choice(CLASSES)
    text = make_item(y)
    rows.append({"item_id": i, "text": text, "y_gold": y})

pq.write_table(pa.Table.from_pylist(rows), "data/tickets.parquet")
print(f"wrote {len(rows)} rows to data/tickets.parquet")
```

```bash
python code/make_slice.py
```

Expected output:

```
wrote 500 rows to data/tickets.parquet
```

**Checkpoint:** `data/tickets.parquet` has 500 rows, three gold classes roughly balanced (±10%; depends on seed-driven coin flips). Verify with:

```python
>>> import pyarrow.parquet as pq
>>> import pandas as pd
>>> pq.read_table("data/tickets.parquet").to_pandas().y_gold.value_counts()
support      ~167
complaint    ~167
feedback     ~166
Name: y_gold, dtype: int64
```

## Step 3 — Author exactly five labeling functions

One LF per class from lexicons, one regex, and a deliberately-correlated LF so you can see what correlated LFs look like on the matrix:

```python
# code/labelling_functions.py
import re
from snorkel.labeling import labeling_function

ABSTAIN = -1
SUPPORT = 0
COMPLAINT = 1
FEEDBACK = 2

@labeling_function()
def lf_login_lexicon(x):
    """Lexicon LF for `support`: login / password / 2FA / account-locked terms."""
    t = x.text.lower()
    return SUPPORT if any(w in t for w in ["password", "login", "reset", "2fa", "account locked", "sign in"]) else ABSTAIN

@labeling_function()
def lf_refund_lexicon(x):
    """Lexicon LF for `complaint`: refund / cancellation / anger terms."""
    t = x.text.lower()
    return COMPLAINT if any(w in t for w in ["refund", "charged twice", "cancel my subscription", "terrible", "angry"]) else ABSTAIN

@labeling_function()
def lf_praise_lexicon(x):
    """Lexicon LF for `feedback`: positive-affect / suggestion terms."""
    t = x.text.lower()
    return FEEDBACK if any(w in t for w in ["love this", "great idea", "thank you", "suggestion", "feature request"]) else ABSTAIN

@labeling_function()
def lf_regex_cancel_subscription(x):
    """Regex LF for `complaint`: 'cancel my subscription' — more precise than the lexicon match.
    Deliberately correlated with lf_refund_lexicon on the 'cancel my subscription' trigger."""
    return COMPLAINT if re.search(r"\bcancel(l?ed)?\s+(my|the)\s+subscription\b", x.text, re.IGNORECASE) else ABSTAIN

@labeling_function()
def lf_login_keyword_or_lexicon(x):
    """Extended lexicon LF for `support`: adds `can't sign in` and variants.
    Deliberately correlated with lf_login_lexicon — same signal, overlapping coverage.
    Chapter 07 §'Where weak supervision wins — and where it loses' is explicit that the
    label model treats correlated LFs as independent evidence and under-corrects when it
    should not — the lab's LFAnalysis matrix must surface this."""
    t = x.text.lower()
    return SUPPORT if any(w in t for w in ["password", "login", "sign in", "can't log", "cannot log"]) else ABSTAIN


# Chapter 07 §"The three Snorkel artifacts in the program package" asks for a per-LF
# test case or two — a positive and a negative example — so regressions are obvious.

def _row(text):
    class R: pass
    r = R(); r.text = text; return r

def test_lfs():
    assert lf_login_lexicon(_row("I can't login please help")) == SUPPORT
    assert lf_login_lexicon(_row("I love this product")) == ABSTAIN
    assert lf_refund_lexicon(_row("I want a refund now")) == COMPLAINT
    assert lf_refund_lexicon(_row("Great idea thank you")) == ABSTAIN
    assert lf_praise_lexicon(_row("Thank you for this feature")) == FEEDBACK
    assert lf_praise_lexicon(_row("Reset my password")) == ABSTAIN
    assert lf_regex_cancel_subscription(_row("please cancel my subscription")) == COMPLAINT
    assert lf_regex_cancel_subscription(_row("thinking about canceling things")) == ABSTAIN
    assert lf_login_keyword_or_lexicon(_row("I cannot log back in")) == SUPPORT
    assert lf_login_keyword_or_lexicon(_row("refund please")) == ABSTAIN
    print("all LF tests passed")

if __name__ == "__main__":
    test_lfs()
```

```bash
python code/labelling_functions.py
```

Expected output:

```
all LF tests passed
```

**Checkpoint:** every LF has a docstring and a one-line assertion test; `python code/labelling_functions.py` exits with status 0 and prints the confirmation line.

## Step 4 — Apply the LFs and read the `LFAnalysis` matrix

```python
# code/apply_and_analyse.py
import pandas as pd
import yaml
from snorkel.labeling import PandasLFApplier, LFAnalysis

from labelling_functions import (
    lf_login_lexicon,
    lf_refund_lexicon,
    lf_praise_lexicon,
    lf_regex_cancel_subscription,
    lf_login_keyword_or_lexicon,
)

LFS = [
    lf_login_lexicon,
    lf_refund_lexicon,
    lf_praise_lexicon,
    lf_regex_cancel_subscription,
    lf_login_keyword_or_lexicon,
]

Y_MAP = {"support": 0, "complaint": 1, "feedback": 2}

df = pd.read_parquet("data/tickets.parquet")
df["y_gold_int"] = df["y_gold"].map(Y_MAP)

applier = PandasLFApplier(lfs=LFS)
L = applier.apply(df=df)

analysis = LFAnalysis(L=L, lfs=LFS)
summary = analysis.lf_summary(Y=df["y_gold_int"].values)
print(summary)

summary.to_csv("results/lf_analysis_summary.csv")

out = {
    "n_items": int(len(df)),
    "lfs": [
        {
            "name": row.name,
            "polarity": list(row["Polarity"]) if isinstance(row["Polarity"], (list, set)) else row["Polarity"],
            "coverage": float(row["Coverage"]),
            "overlaps": float(row["Overlaps"]),
            "conflicts": float(row["Conflicts"]),
            "correct": int(row["Correct"]),
            "incorrect": int(row["Incorrect"]),
            "emp_acc": float(row["Emp. Acc."]) if "Emp. Acc." in summary.columns else None,
        }
        for _, row in summary.iterrows()
    ],
}
with open("results/lf_analysis_summary.yaml", "w") as f:
    yaml.safe_dump(out, f, sort_keys=False)
print("\nwrote results/lf_analysis_summary.yaml")
```

```bash
python code/apply_and_analyse.py | tee results/apply_stdout.txt
```

Expected output (the Snorkel `LFAnalysis` table shape; the specific column names depend on Snorkel version — `Coverage`, `Overlaps`, `Conflicts`, `Correct`, `Incorrect`, `Emp. Acc.` are standard):

```
                             j Polarity  Coverage  Overlaps  Conflicts  Correct  Incorrect  Emp. Acc.
lf_login_lexicon             0      [0]      ~0.32     ~0.12      ~0.02      ...        ...       ~0.93
lf_refund_lexicon            1      [1]      ~0.30     ~0.02      ~0.02      ...        ...       ~0.93
lf_praise_lexicon            2      [2]      ~0.32     ~0.00      ~0.00      ...        ...       ~0.93
lf_regex_cancel_subscription 3      [1]      ~0.06     ~0.06      ~0.00      ...        ...       ~1.00
lf_login_keyword_or_lexicon  4      [0]      ~0.32     ~0.30      ~0.02      ...        ...       ~0.93
```

The numbers depend on the seed (`make_slice.py` uses `random.seed(31)`), but the *shape* of the matrix is the point:

- **Coverage** is the fraction of items each LF fired on. The three lexicon LFs each hit ~32% (close to the true 1/3 class share × 92% keyword-match rate). `lf_regex_cancel_subscription` is tight — only items whose `complaint` keyword happened to land on the exact phrase "cancel my subscription" hit — hence the much lower ~6% coverage. Chapter 07 §"Diagnostics every weak-supervision program should emit" names the "any LF covering < 2% is nearly noise" floor; 6% is above it but worth flagging.
- **Overlaps** is the fraction of items where this LF fired *and at least one other LF also fired*. `lf_login_lexicon` and `lf_login_keyword_or_lexicon` have a very high mutual overlap (both firing on the same `support`-keyword items). `lf_regex_cancel_subscription` overlaps with `lf_refund_lexicon` on every item it fires (its trigger phrase is a subset). Both patterns are the correlated-LF signature.
- **Conflicts** is the fraction of items where this LF fired *with a non-matching polarity to at least one other firing LF*. In this slice the lexicons rarely conflict — a `support`-keyword item is unlikely to also match a `complaint` keyword. The low conflict count is consistent with "mostly non-overlapping polarity domains plus the two-LF support-side cluster".
- **Emp. Acc.** is each LF's observed accuracy on the items it did fire on (using the gold labels passed via `Y=`). The three lexicon LFs sit around ~0.92 (they misfire on the 8% of items that have a wrong-class keyword — see `confuse_prob=0.08` in Step 2). The regex LF is at or near 1.00 (its match is much more specific).

**Checkpoint:** `results/lf_analysis_summary.yaml` has five LF entries each with a `polarity`, a `coverage`, an `overlaps`, a `conflicts`, and an `emp_acc`. Open the file and confirm that `lf_login_lexicon` and `lf_login_keyword_or_lexicon` both have polarity `[0]` (both vote `SUPPORT`) and that their `overlaps` is substantially higher than the overlaps of the other three LFs — the correlation signature.

## Step 5 — Interpret the matrix against Chapter 07

Open `results/reading.md` and record the four Chapter 07 reading questions:

```markdown
<!-- results/reading.md -->
# `LFAnalysis` reading — five LFs on tickets.parquet (500 items)

## 1. Is any LF below the 2% "nearly noise" floor?

Chapter 07 §"Diagnostics every weak-supervision program should emit" names the floor:
"Any LF covering < 2% is nearly noise." On this slice every LF covers at least ~6%.
No LF is below the floor; no LF is dropped on this grounds.

## 2. Is any LF dominating?

The three lexicon LFs each cover ~32% — roughly equal and matching the per-class
share. No LF is near 100% coverage; no LF is dominating.

## 3. Correlated-LF pair

`lf_login_lexicon` and `lf_login_keyword_or_lexicon` share polarity `[0]` (both vote
SUPPORT) and the second LF's trigger set is a superset of the first's. Their overlaps
value is ~0.30 — ~94% of the items the first LF fires on are also fired on by the
second.

Chapter 07 §"Where weak supervision wins — and where it loses" is explicit: the
standard `LabelModel` assumes conditional independence of LFs given the true label,
so a correlated LF pair is treated as two independent SUPPORT votes when it is
really one. The label model's inferred accuracies will be biased (both will look
more accurate than they are), and the soft labels on SUPPORT-class items will be
over-concentrated.

**Action before Exercise 05:** either (a) drop `lf_login_keyword_or_lexicon` and
keep `lf_login_lexicon`, or (b) merge them into one LF that fires on the union of
the two trigger sets, or (c) author the Snorkel dependency structure (see
`DependencyLabelModel` in `snorkel.labeling.model`) to model the correlation
explicitly. Option (a) is the cheapest; option (c) is the right one if removing an
LF would drop coverage for an important class.

## 4. Per-LF empirical accuracy on gold

All three lexicon LFs sit around 0.92, consistent with the 8% confuse-probability
in the synthetic slice. `lf_regex_cancel_subscription` is at ~1.00 — its trigger
is phrase-specific. If the label model later infers accuracies that disagree with
these empirical numbers by more than ~0.05, Chapter 07 §"Diagnostics" says that is
a signal "that LFs are correlated in a way the label model does not model" — which
is exactly the correlated-LF pair flagged in question 3.

## 5. Is this five-LF set ready for label-model training?

Not yet. Collapse the correlated pair first (preferred option (a) above) and re-run
`LFAnalysis` to confirm the overlap number drops. Then — and only then — proceed to
the Chapter 07 §"The three Snorkel artifacts in the program package" `LabelModel`
training and the downstream discriminative-model comparison in Exercise 05.
```

**Checkpoint:** `results/reading.md` exists and names the correlated pair, flags no-LF-below-the-floor, and commits to the pre-training action (drop or merge the correlated LF before `LabelModel.fit`).

## Step 6 — (optional) Confirm by collapsing the correlated pair

If you want to see the matrix after the fix, author a sixth LF file with only the four non-correlated LFs and re-run:

```bash
cat <<'PY' > code/apply_and_analyse_fixed.py
import pandas as pd
from snorkel.labeling import PandasLFApplier, LFAnalysis
from labelling_functions import lf_login_lexicon, lf_refund_lexicon, lf_praise_lexicon, lf_regex_cancel_subscription

Y_MAP = {"support": 0, "complaint": 1, "feedback": 2}
df = pd.read_parquet("data/tickets.parquet")
L = PandasLFApplier(lfs=[lf_login_lexicon, lf_refund_lexicon, lf_praise_lexicon, lf_regex_cancel_subscription]).apply(df=df)
print(LFAnalysis(L=L, lfs=[lf_login_lexicon, lf_refund_lexicon, lf_praise_lexicon, lf_regex_cancel_subscription]).lf_summary(Y=df["y_gold"].map(Y_MAP).values))
PY
python code/apply_and_analyse_fixed.py | tee results/apply_fixed_stdout.txt
```

Expected: `lf_login_lexicon`'s `Overlaps` drops from ~0.30 to ~0.02 (only the regex overlap survives — on `complaint` items with a `support`-keyword confuse — which is sparse). This is the matrix shape the next step of a real program ships into label-model training.

**Checkpoint:** `results/apply_fixed_stdout.txt` shows `lf_login_lexicon`'s `Overlaps` substantially below ~0.30 after the correlated LF is removed.

## Step 7 — What you have at the end

```
lab02-lfanalysis/
├── code/
│   ├── make_slice.py                   # 500-item synthetic ticket slice
│   ├── labelling_functions.py          # 5 LFs + per-LF assertion tests
│   ├── apply_and_analyse.py            # applies LFs, prints + saves LFAnalysis
│   └── apply_and_analyse_fixed.py      # (optional) after dropping the correlated LF
├── data/
│   └── tickets.parquet                 # 500-row synthetic ticket slice
└── results/
    ├── pip_versions.txt
    ├── apply_stdout.txt
    ├── apply_fixed_stdout.txt          # (optional)
    ├── lf_analysis_summary.csv
    ├── lf_analysis_summary.yaml        # the artifact the program package ships
    └── reading.md                      # five Chapter-07 reading questions, answered
```

## Discussion

- Chapter 07 §"Diagnostics every weak-supervision program should emit" names five diagnostics the program must emit before trusting the output: per-LF coverage, per-LF accuracy on gold, overlap and conflict matrices, label-model-vs-majority-vote baseline, and discriminative-model-vs-gold-only. This lab produces the first three; Exercise 05 produces the fourth and fifth. The point is that the first three *gate* the second two — if the overlap matrix already shows a correlated-LF pair, the label-model baseline-comparison numbers are already untrustworthy. Fix the matrix first.
- The correlation-trap is the single most common weak-supervision failure in practice. Chapter 07 §"Where weak supervision wins — and where it loses" says it verbatim: "LFs are **strongly correlated** (all three rely on the same lexicon). The label model treats them as independent evidence and under-corrects." A practical production LF set has 15–50 functions; the chance of unintentionally introducing a correlated pair grows roughly with the square of the LF count. The LFAnalysis matrix is the operational check.
- The 2% "nearly noise" floor and the ~85% "something is wrong" ceiling in Chapter 07 §"What a labeling function looks like" bracket the coverage range a healthy LF sits in. This lab's LFs sit comfortably inside; Exercise 05's mix of 10–20 LFs will have outliers at both ends, and the Chapter 07 §"Diagnostics" reading of the matrix is how you find them.
- Nothing in this lab produced soft labels — that is `LabelModel.fit(L).predict_proba(L)`. The reason is that reading the matrix *correctly* is the step most frequently skipped on the way to training the label model, and the label-model output is much harder to debug once a correlated-LF pair has already poisoned the inferred accuracies.

## If you want to go further (optional)

- **Add an LLM-as-labeler LF.** Call a small local LLM (via `ollama` or `vllm`) with the prompt "Classify this message as support, complaint, or feedback: {text}. Answer only the single word." and treat the LLM's output as a sixth LF. Compute its coverage and empirical accuracy against gold; compare its overlaps with the three lexicon LFs. Chapter 07 §"Alternatives in the weak-supervision landscape" is explicit that the LLM is *one* LF, not the stack — this is where you confirm it has non-trivial correlation with the handwritten LFs.
- **Hand-specify the LF dependency structure.** Snorkel's `DependencyLabelModel` (or the `extended` label model) lets you declare `[(0, 4)]` as a known correlation. Compare the inferred accuracies against the default `LabelModel`; the correlated pair's accuracies should shrink toward the true ~0.92 on the extended model. Chapter 07 §"Where weak supervision wins — and where it loses" names this as the fix for strong correlation.
- **Simulate class-imbalance.** Edit `make_slice.py` to generate 5% `feedback` + 47.5% each of `support` and `complaint`. Re-run the lab. Observe: `lf_praise_lexicon`'s coverage drops to ~5%, close to the "nearly noise" floor, and `Emp. Acc.` on it becomes noisier (fewer items). Chapter 07 §"Where weak supervision wins — and where it loses" names "one class has no cheap heuristic → under-covered" as a failure mode; this is where you see it on the matrix.
- **Build the `budget_delta.md`-shaped header.** Even without training the label model, author a `budget_delta.md` with just the "gold_labels_used / weak_labels_candidate" header and leave the "baseline" / "weak_supervision" rows blank. Keep it beside this lab's output. When you run Exercise 05, this header tells you whether the five-LF set produces enough candidate items at reasonable per-LF accuracy to justify the training round.
- **Chain into Exercise 05.** `code/labelling_functions.py` and `code/apply_and_analyse.py` are drop-in starters for Exercise 05's `labelling_functions.py` and `apply_lfs.py`. Keep them around; grow from five LFs to the 10–20 Exercise 05 asks for.
