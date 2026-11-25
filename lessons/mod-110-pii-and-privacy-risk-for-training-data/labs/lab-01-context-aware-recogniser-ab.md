# Lab 01 — Context-Aware Recogniser A/B on a Labelled Fixture

**Estimated duration:** 60 minutes
**Chapter dependency:** [Chapter 02 — Detection with Microsoft Presidio](../02-detection-with-microsoft-presidio.md). Chapter 04 §"Per-entity-type metrics" and §"Threshold calibration" supply the scoring method and the recall-prioritised threshold rule.
**Relationship to the exercises:** [Exercise 01](../exercises/exercise-01-presidio-pii-pipeline-at-corpus-scale.md) is the full 100k-document corpus-scale pipeline — versioned Presidio configuration, batched workers, labelled eval set stratified over ≥ 3 sources, per-entity precision / recall / F1 with bootstrap CIs, and §1–§3 of the privacy-risk report. This lab is the *context-aware-enhancer sub-skill in isolation*: author one custom `PatternRecognizer` for an internal-ID entity, run it on a ~60-span hand-labelled fixture **with** and **without** its context-trigger list, and record the precision / recall / F1 delta. You stop before the eval-set stratification, the bootstrap CI, and the §1–§3 report emission — those belong to Exercise 01.

## Objective

By the end of this lab you will have:

1. A `recogniser.py` with a versioned `INTERNAL_CUSTOMER_ID` `PatternRecognizer` (named pattern, conservative score, `\b…\b` boundary anchors, context-trigger list) — the four production disciplines Chapter 02 §"Writing a custom recogniser" names.
2. A `fixture.jsonl` of ~60 labelled spans: ~20 true positives in context, ~20 true positives out of context, and ~20 negative-but-tempting strings (customer-ID-shaped tokens embedded in URLs, SKU codes, timestamps) that a context-blind pattern would false-positive on.
3. An `ab_harness.py` that runs Presidio's `AnalyzerEngine` twice over the fixture — once with the context list attached, once with an empty context list — and emits a per-run precision / recall / F1 table for `INTERNAL_CUSTOMER_ID`, plus exact-span-match counts for each bucket (TP-in-context / TP-out-of-context / FP-shaped-negative).
4. A `delta.md` with the A/B result, one sentence per bucket naming which effect Chapter 02 §"Context-aware analysis — the feature that matters most" predicts, and a chosen threshold value with a one-paragraph justification against Chapter 04 §"Threshold calibration" (recall-prioritised within an acceptable precision floor).

The point: Chapter 02 pins "Do not run pattern recognisers without context in production." This lab turns that claim into two concrete numbers on a slice you can inspect by eye, and makes the threshold calibration a decision the privacy-risk report (§2) can defend later.

## Prerequisites

- Python 3.11+ with `presidio-analyzer`, `spacy` and `en_core_web_sm` (the `sm` model is enough for this fixture — the NER is not the subject of this lab), `pandas`, `pyarrow`.
- Chapter 02 read — you should be able to name the three recogniser families (pattern, dictionary, ML / NER), the role of the `ContextAwareEnhancer`, and the four custom-recogniser disciplines (versioned name, conservative score, context triggers, boundary anchors).
- Chapter 04 §"Per-entity-type metrics" and §"Threshold calibration" skimmed — you should know that privacy calibration is recall-prioritised within an acceptable precision floor (e.g. ≥ 0.90), not maximum-F1.
- No external corpus required; this lab hand-crafts a 60-span fixture so the arithmetic in Step 5 is reproducible without a labelling budget.

## Step 1 — Scratch directory and dependencies

```bash
mkdir -p lab01-context-ab/{code,data,results}
cd lab01-context-ab

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install 'presidio-analyzer>=2.2' 'spacy>=3.7' 'pandas>=2.2' 'pyarrow>=16'
python -m spacy download en_core_web_sm
pip freeze | grep -iE '^(presidio-analyzer|spacy|pandas|pyarrow)=' > results/pip_versions.txt
```

**Checkpoint:** `results/pip_versions.txt` pins concrete versions for all four packages and `python -c "import spacy; spacy.load('en_core_web_sm')"` runs without error.

## Step 2 — Author the custom recogniser

Chapter 02 §"Writing a custom recogniser" names the shape: versioned name, conservative score, context-trigger list, boundary anchors. The entity type is `INTERNAL_CUSTOMER_ID` of shape `CUST-<8 digits>` (the chapter's own example).

```python
# code/recogniser.py
from presidio_analyzer import PatternRecognizer, Pattern

INTERNAL_CUSTOMER_ID_PATTERN = Pattern(
    name="customer_id_v1",
    regex=r"\bCUST-\d{8}\b",
    score=0.5,  # conservative; let context lift it or the harness calibrate
)

CONTEXT_WORDS = ["customer", "cust", "account", "cx", "customer id", "customer number"]

def make_recogniser(with_context: bool) -> PatternRecognizer:
    return PatternRecognizer(
        supported_entity="INTERNAL_CUSTOMER_ID",
        patterns=[INTERNAL_CUSTOMER_ID_PATTERN],
        context=CONTEXT_WORDS if with_context else [],
        supported_language="en",
    )
```

Write the file and commit the exact regex — the `pattern_sha` is what the privacy-risk report (§2 `detection.detectors[].recognisers[].pattern_sha`) references later.

**Checkpoint:** `python -c "from code.recogniser import make_recogniser; print(make_recogniser(True).patterns[0].regex)"` prints `\bCUST-\d{8}\b`.

## Step 3 — Hand-craft the fixture

The fixture is three buckets of 20 sentences each. Keep them short so span offsets are easy to hand-verify.

Bucket 1 — **TP in context** — the ID appears with a context word nearby (within the LemmaContextAwareEnhancer's default window). Expected: both runs find them; the with-context run lifts the score above the raw-pattern baseline.

Bucket 2 — **TP out of context** — the ID appears without a context word. Expected: both runs find them at the raw-pattern score; context cannot lift what has no trigger.

Bucket 3 — **FP-shaped negatives** — strings shaped like customer IDs that are *not* customer IDs (SKU codes `CUST-12345678` inside a URL, timestamps, ID-looking tokens in file paths). Expected: a context-blind pattern false-positives on these in a real corpus; the context list suppresses the lift so the ones that *do* match pattern+regex get the baseline score and can be filtered by threshold. Because the regex is identical in both runs, the pattern itself still *matches*; the discriminating signal is the enhanced score difference.

```python
# code/make_fixture.py
import json

def row(doc_id, text, labels, bucket):
    return {"doc_id": doc_id, "text": text, "labels": labels, "bucket": bucket}

rows = []

# Bucket 1 — TP in context (20 rows)
for i in range(20):
    tid = f"CUST-{10_000_000 + i:08d}"
    prefix = "The customer record for "
    text = f"{prefix}{tid} was updated yesterday."
    start = len(prefix)
    rows.append(row(f"tp_ctx_{i:02d}", text,
                    [{"start": start, "end": start + len(tid), "entity_type": "INTERNAL_CUSTOMER_ID"}],
                    "tp_in_context"))

# Bucket 2 — TP out of context (20 rows)
for i in range(20):
    tid = f"CUST-{20_000_000 + i:08d}"
    prefix = "Please verify the entry "
    text = f"{prefix}{tid} on the ledger."
    start = len(prefix)
    rows.append(row(f"tp_noctx_{i:02d}", text,
                    [{"start": start, "end": start + len(tid), "entity_type": "INTERNAL_CUSTOMER_ID"}],
                    "tp_out_of_context"))

# Bucket 3 — FP-shaped negatives (20 rows)
# The CUST-<8d> *pattern* matches, but the context is clearly non-customer
# (URLs, SKU tables, timestamped filenames). A context-blind pipeline would
# redact these as PII. Ground truth: no INTERNAL_CUSTOMER_ID label.
for i in range(20):
    tid = f"CUST-{90_000_000 + i:08d}"
    # Alternate across a few shapes so the bucket is realistic
    shapes = [
        f"See URL https://example.com/skus/{tid}/details for the SKU record.",
        f"The product SKU {tid} is a part number, not an account identifier.",
        f"Archived file dump_{tid}.parquet exported on 2026-11-04.",
    ]
    text = shapes[i % len(shapes)]
    rows.append(row(f"fp_shape_{i:02d}", text, [], "fp_shaped_negative"))

with open("data/fixture.jsonl", "w") as f:
    for r in rows:
        f.write(json.dumps(r) + "\n")

print(f"wrote {len(rows)} rows to data/fixture.jsonl")
```

```bash
python code/make_fixture.py
```

Expected output:

```
wrote 60 rows to data/fixture.jsonl
```

**Checkpoint:** `wc -l data/fixture.jsonl` prints `60 data/fixture.jsonl`. Open `data/fixture.jsonl` and eyeball three rows per bucket; the `labels` field is populated for buckets 1 and 2 and empty for bucket 3.

> Chapter 02 is explicit that the `CUST-<8d>` pattern still *matches* in bucket 3 — those strings look like customer IDs by shape. The bucket is what the Chapter 02 §"Context-aware analysis" argument is defending against: pattern-only detectors over-flag because they cannot read the surrounding sentence. The with-context run does not suppress the *match*; it leaves the score at the raw-pattern baseline so a threshold at ≥ 0.6 rejects them while admitting the context-elevated TPs. Step 5 is where that calibration gets picked.

## Step 4 — Run the A/B

Instantiate two `AnalyzerEngine`s — one registered with the context-enabled recogniser, one with the context-empty recogniser. Run both over the fixture at a **low** `score_threshold` so you see the full score distribution; thresholding is Step 5's job, not the Analyzer's.

```python
# code/ab_harness.py
import json
from pathlib import Path

from presidio_analyzer import AnalyzerEngine, RecognizerRegistry
from presidio_analyzer.nlp_engine import NlpEngineProvider

from recogniser import make_recogniser

NLP = NlpEngineProvider(nlp_configuration={
    "nlp_engine_name": "spacy",
    "models": [{"lang_code": "en", "model_name": "en_core_web_sm"}],
}).create_engine()

def build_analyzer(with_context: bool) -> AnalyzerEngine:
    registry = RecognizerRegistry()
    registry.add_recognizer(make_recogniser(with_context=with_context))
    return AnalyzerEngine(nlp_engine=NLP, registry=registry, supported_languages=["en"])

def analyse(analyzer, text):
    results = analyzer.analyze(text=text, language="en", score_threshold=0.0,
                               entities=["INTERNAL_CUSTOMER_ID"])
    return [{"entity_type": r.entity_type, "start": r.start, "end": r.end, "score": float(r.score)}
            for r in results]

def run(label, with_context):
    analyzer = build_analyzer(with_context=with_context)
    out = []
    for line in Path("data/fixture.jsonl").read_text().splitlines():
        row = json.loads(line)
        row["predictions"] = analyse(analyzer, row["text"])
        row["run"] = label
        out.append(row)
    Path(f"results/predictions_{label}.jsonl").write_text(
        "\n".join(json.dumps(r) for r in out) + "\n"
    )
    print(f"wrote results/predictions_{label}.jsonl ({len(out)} rows)")

if __name__ == "__main__":
    run("with_context", with_context=True)
    run("no_context",   with_context=False)
```

```bash
python code/ab_harness.py
```

Expected output:

```
wrote results/predictions_with_context.jsonl (60 rows)
wrote results/predictions_no_context.jsonl (60 rows)
```

**Checkpoint:** Both `results/predictions_*.jsonl` files exist and have 60 rows each. Grep one row from each for a bucket-1 `tp_ctx_00` document and compare the `score` field — the `with_context` score should be meaningfully higher than the `no_context` score for the same `(start, end)` span. (If the scores are identical you have accidentally built the recogniser the same way twice; re-read `make_recogniser` in Step 2.)

## Step 5 — Score precision / recall / F1 per bucket

Chapter 04 §"Span-based vs token-based scoring" names **exact span match** as the reporting rule. Count TPs / FPs / FNs per bucket for each run, at a sweep of thresholds (0.3 → 0.95 in 0.05 steps) so you can see where precision crosses the 0.90 floor.

```python
# code/score.py
import json
from pathlib import Path

THRESHOLDS = [round(0.30 + 0.05 * i, 2) for i in range(14)]  # 0.30..0.95

def load(label):
    return [json.loads(l) for l in Path(f"results/predictions_{label}.jsonl").read_text().splitlines()]

def exact_match(pred, gold):
    return pred["start"] == gold["start"] and pred["end"] == gold["end"] \
           and pred["entity_type"] == gold["entity_type"]

def score(preds, threshold):
    # Returns (tp, fp, fn) over the whole run at this threshold
    tp = fp = fn = 0
    for row in preds:
        kept = [p for p in row["predictions"] if p["score"] >= threshold]
        golds = list(row["labels"])
        matched_gold = set()
        for p in kept:
            m = next((i for i, g in enumerate(golds) if i not in matched_gold and exact_match(p, g)), None)
            if m is None:
                fp += 1
            else:
                tp += 1
                matched_gold.add(m)
        fn += len(golds) - len(matched_gold)
    return tp, fp, fn

def prf(tp, fp, fn):
    p = tp / (tp + fp) if (tp + fp) else 0.0
    r = tp / (tp + fn) if (tp + fn) else 0.0
    f = 2 * p * r / (p + r) if (p + r) else 0.0
    return p, r, f

for label in ("with_context", "no_context"):
    preds = load(label)
    print(f"\n== {label} ==")
    print(f"{'thr':<6}{'P':<8}{'R':<8}{'F1':<8}{'TP':<6}{'FP':<6}{'FN':<6}")
    for thr in THRESHOLDS:
        tp, fp, fn = score(preds, thr)
        p, r, f = prf(tp, fp, fn)
        print(f"{thr:<6}{p:<8.3f}{r:<8.3f}{f:<8.3f}{tp:<6}{fp:<6}{fn:<6}")
```

```bash
python code/score.py | tee results/score_table.txt
```

Expected output (shape — exact counts depend on how your 60-row fixture lands against the enhancer's exact window, but the *direction* is what Chapter 02 predicts):

- **Bucket 1 (TP in context):** both runs recall these. The with-context run assigns a higher score. At threshold `0.6`, with-context recall ≈ 1.00 while no-context recall at the same threshold drops because the baseline score `0.5` sits below the threshold.
- **Bucket 2 (TP out of context):** both runs find them at the raw-pattern baseline `0.5`. Neither context list nor its absence lifts them. At threshold `0.6` *both* runs miss them.
- **Bucket 3 (FP-shaped negatives):** both runs *match* the pattern (the regex is the same). The with-context run leaves the score at `0.5`; the no-context run leaves the score at `0.5`. Because neither has a context trigger, both runs assign the pattern baseline. The with-context recogniser's *discriminating value* at these FPs is that it does not lift them — so a threshold at `> 0.5` rejects them. The no-context recogniser has no way to distinguish them from a bucket-2 TP, because both get the same raw-pattern score.

**Checkpoint:** `results/score_table.txt` contains the two labelled blocks with 14 threshold rows each. The with-context block shows meaningfully higher F1 at thresholds above `0.5` than the no-context block for bucket 1.

## Step 6 — Pick a threshold and write up the delta

Open `delta.md` and record:

```markdown
## A/B result — `INTERNAL_CUSTOMER_ID` with vs. without context

| Bucket | with-context (P / R / F1 @ thr=0.6) | no-context (P / R / F1 @ thr=0.6) |
|---|---|---|
| TP in context       | …    | …    |
| TP out of context   | …    | …    |
| FP-shaped negatives | …    | …    |

## What Chapter 02 predicted, matched against each bucket

- Bucket 1 (TP in context): the `ContextAwareEnhancer` lifts the score above the raw-pattern baseline when a trigger word (`customer`, `cust`, `account`, `cx`) appears in the configurable window around the match. The with-context run flags these at thr=0.6; the no-context run drops them at the same threshold because the baseline score of 0.5 is below.
- Bucket 2 (TP out of context): Chapter 02 §"Context words are a safety net, not a replacement for recall" — the pattern alone must still fire, so both runs find the span at the raw 0.5 baseline. The threshold trade-off here is between a low threshold (admit bucket-2 TPs, admit bucket-3 FPs) and a high threshold (reject both).
- Bucket 3 (FP-shaped negatives): Chapter 02 §"Context-aware analysis" argument — pattern-only produces false positives whose *shape* looks like PII. In this fixture the FPs stay at the raw baseline score, which lets a threshold at `> 0.5` reject them while admitting bucket-1 TPs.

## Chosen threshold for `INTERNAL_CUSTOMER_ID`

- Threshold: **0.60**.
- Rationale (Chapter 04 §"Threshold calibration"): the privacy use case is **recall-prioritised within an acceptable precision floor** (≥ 0.90 is a common policy choice). At thr=0.60 the with-context run keeps bucket-1 at near-full recall while rejecting bucket-3 FPs; bucket-2 TPs that the raw-pattern baseline alone would catch are the known trade-off.
- Known gap: bucket-2 (TP out of context) is where this threshold loses recall. The Chapter 02 §"Context words are a safety net" note names the mitigation — include out-of-context TP examples in the production eval set so the per-source recall number reflects the reality, and widen the recogniser's context list (or add a dictionary / gazetteer recogniser) if bucket-2 dominates a real source.

## What this lab did not calibrate (handoff to Exercise 01)

- Stratification across ≥ 3 corpus sources (Wikipedia / forum / news).
- Bootstrap 95% CI on recall — the fixture is 60 rows; the Chapter 04 §"Confidence intervals" rule is that 100 ground-truth spans give ±6pp CI at R=0.90. Treat this lab's numbers as *shape*, not production estimates.
- The §1–§3 privacy-risk report fields and the SHA chain.
```

Fill in the numbers from your `results/score_table.txt`.

**Checkpoint:** `delta.md` contains the A/B table, the three per-bucket predictions, the chosen threshold with a Chapter 04 citation, and the explicit handoff to Exercise 01 for the pieces this lab did not do.

## Step 7 — What you have at the end

```
lab01-context-ab/
├── code/
│   ├── recogniser.py             # versioned INTERNAL_CUSTOMER_ID recogniser
│   ├── make_fixture.py           # 60-row three-bucket fixture
│   ├── ab_harness.py             # with/without context runs
│   └── score.py                  # P/R/F1 at a threshold sweep
├── data/
│   └── fixture.jsonl             # 60 labelled rows
├── results/
│   ├── predictions_with_context.jsonl
│   ├── predictions_no_context.jsonl
│   ├── score_table.txt           # threshold sweep, both runs
│   └── pip_versions.txt
└── delta.md                      # A/B writeup + chosen threshold + handoff
```

## Discussion

- Chapter 02's "Do not run pattern recognisers without context in production" claim is now attached to two concrete numbers: the with-context run meaningfully outperforms the no-context run on bucket 1, and the delta at bucket 3 is what a production pipeline would see as a destructive false-positive rate when a mask operator from Chapter 05 is wired in.
- The threshold calibration policy from Chapter 04 §"Threshold calibration" — "pick the lowest threshold at which precision stays acceptable" — is set here on a 60-row fixture. Exercise 01's 200-row stratified eval set is the production discipline; this lab's number is the *prior*.
- Bucket 2 is the honest reminder from Chapter 02 §"Context words are a safety net, not a replacement for recall": context triggers lift score when they are present, but the raw pattern must still match in isolation. If your corpus mentions customer IDs without the trigger word (log lines, internal references, short messages), bucket 2 is where your recall gets lost.
- The final `delta.md` is the shape of the §2 `detection.detectors[].recognisers[]` row this recogniser produces in Chapter 09's privacy-risk report — name, type, version, threshold, context triggers, pattern SHA. Keep the file as a seed for Exercise 01.

## If you want to go further (optional)

- **Replace the pattern score default**. Chapter 02 §"Writing a custom recogniser" says "If you are unsure, start at `0.5` and let the evaluation harness tell you where to move it." Try `0.4` and `0.6` and re-run Step 5; observe where the bucket-1 vs bucket-3 crossover moves.
- **Widen the context list**. Add trigger words that sit in a `k=5`-window but are semantically weaker (`customer-facing`, `cx-ops`); re-run Step 5 and observe whether precision at the chosen threshold stays above 0.90.
- **Swap the NLP engine** from `en_core_web_sm` to `en_core_web_lg` or (if GPU is available) `en_core_web_trf`. The pattern recogniser's behaviour is unchanged (NER is not what this lab tests), but you internalise the Chapter 02 §"The NLP engine" cost-and-recall knob by seeing the Analyzer's startup latency and memory footprint change.
- **Add a second custom recogniser** for a locale-specific identifier (e.g. Singapore NRIC or Brazil CPF — some are in Presidio defaults, some are not; check the project's supported-entities page at <https://microsoft.github.io/presidio/supported_entities/>). Author the pattern, add a context list, regenerate a 60-row fixture for it, run the same A/B. The reproducibility of the harness is the point.
- **Try the Presidio `AnonymizerEngine`** on the with-context run's predictions at `thr=0.6`, applying `OperatorConfig("replace", {"new_value": "<CUSTOMER_ID>"})`. This is a stepping stone into Lab 02's redaction-primitive comparison and into Exercise 02's full redaction stage.
