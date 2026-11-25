# Lab 03 — Obfuscation Recall and a De-Obfuscation Preprocessor

**Estimated duration:** 60 minutes
**Chapter dependency:** [Chapter 04 — Combining recogniser families and evaluation](../04-combining-recogniser-families-and-evaluation.md), §"Known failure modes" (obfuscation, character substitution). Chapter 02 supplies the Presidio `AnalyzerEngine` surface the lab A/Bs against.
**Relationship to the exercises:** [Exercise 01](../exercises/exercise-01-presidio-pii-pipeline-at-corpus-scale.md) builds the full stratified 200-document eval set and reports per-source recall across ≥ 3 sources at corpus scale. This lab is the *obfuscation-failure-mode sub-skill in isolation*: author a tiny 40-span fixture that exercises three Chapter 04 §"Known failure modes" patterns (`" dot " / " at "` space-separation, leetspeak / digit substitution, Cyrillic lookalikes / zero-width spaces), measure Presidio's baseline recall on clean vs. obfuscated variants of the same spans, implement a minimal normalising preprocessor, and record the recall uplift. You stop before stratification across sources, bootstrap CIs, and §3 report emission — those belong to Exercise 01.

## Objective

By the end of this lab you will have:

1. A `fixture.jsonl` of 40 labelled sentences: 20 **clean** PII strings (emails, phone numbers, names) and 20 **obfuscated** variants of the same spans across three obfuscation patterns — a classic Chapter 04 recall failure mode.
2. A `baseline.py` that runs Presidio's `AnalyzerEngine` over the fixture and emits `baseline_recall.csv` — per-pattern recall on clean, per-pattern recall on obfuscated, and the delta.
3. A `deobfuscate.py` with three small normalisers: `collapse_dot_at_separators`, `restore_leetspeak`, `fold_confusables_nfkc`. Each one is 10–20 lines; each addresses exactly one obfuscation pattern from Chapter 04 §"Known failure modes".
4. A `preprocessed.py` that reruns the Analyzer with the fixture pre-processed, and emits `preprocessed_recall.csv` showing the recall uplift per obfuscation pattern.
5. A `drift.md` with a one-paragraph verdict per obfuscation pattern — the recall uplift, the Chapter 04 citation, and the honest trade-off (which preprocessor introduces false positives, which is safe).

The point: Chapter 04 §"Known failure modes" lists obfuscation as one of the four recall-killing patterns. It is invisible in aggregate metrics and *dominant* on user-generated content. This lab makes it a two-number argument you can take to a source-coverage review: "our baseline recall on forum text is X; with the preprocessor it is Y; the preprocessor costs Z in precision". Exercise 01's per-source stratified recall table is where that argument lands in production.

## Prerequisites

- Python 3.11+ with `presidio-analyzer`, `spacy` and `en_core_web_sm`, `pandas`, `unicodedata` (standard-library).
- Chapter 04 read — you should be able to name the four failure modes (obfuscation, character substitution, agglutinative / script-free languages, partial PII) and the recall-prioritised threshold rule.
- Chapter 02 read — Lab 01 is a helpful prerequisite because this lab reuses the same A/B harness idea against a different axis (pattern-level obfuscation rather than context triggers).
- No external corpus required; this lab hand-crafts the fixture.

## Step 1 — Scratch directory and dependencies

```bash
mkdir -p lab03-obfuscation/{code,data,results}
cd lab03-obfuscation

python -m venv .venv
source .venv/bin/activate

pip install 'presidio-analyzer>=2.2' 'spacy>=3.7' 'pandas>=2.2'
python -m spacy download en_core_web_sm
pip freeze | grep -iE '^(presidio-analyzer|spacy|pandas)=' > results/pip_versions.txt
```

**Checkpoint:** `results/pip_versions.txt` pins three concrete versions and `python -c "import spacy; spacy.load('en_core_web_sm')"` succeeds.

## Step 2 — Author the fixture

Three obfuscation patterns, each with a clean and an obfuscated pair so recall is directly comparable. Keep the spans small so offsets are easy to hand-verify.

```python
# code/make_fixture.py
import json
from pathlib import Path

PAIRS = []

# Pattern A — " dot " / " at " separation on emails (Chapter 04 §"Obfuscation")
for i, (user, dom) in enumerate([
    ("jane.doe",   "example.com"),
    ("john.smith", "corp.co.uk"),
    ("alice.ng",   "mail.edu"),
    ("bob42",      "service.io"),
    ("carol_lee",  "research.org"),
    ("dmitri.k",   "news.de"),
    ("eve",        "demo.net"),
]):
    clean       = f"{user}@{dom}"
    obf_dot     = f"{user.replace('.', ' dot ')} at {dom.replace('.', ' dot ')}"
    obf_bracket = f"{user}[at]{dom.replace('.', '[dot]')}"
    PAIRS.append({"kind": "email_clean",     "span": clean,       "sent": f"Email me at {clean} for details.",            "entity_type": "EMAIL_ADDRESS", "pattern": "A"})
    PAIRS.append({"kind": "email_dot_at",    "span": obf_dot,     "sent": f"Email me at {obf_dot} for details.",          "entity_type": "EMAIL_ADDRESS", "pattern": "A"})
    if i < 3:
        PAIRS.append({"kind": "email_bracket", "span": obf_bracket, "sent": f"Email me at {obf_bracket} for details.",    "entity_type": "EMAIL_ADDRESS", "pattern": "A"})

# Pattern B — leetspeak / digit substitution on names (Chapter 04 §"Character substitution")
for clean, obf in [
    ("Jane Doe",     "J4ne D0e"),
    ("John Smith",   "J0hn 5mith"),
    ("Alice Ng",     "4lice Ng"),
    ("Bob Johnson",  "B0b J0hns0n"),
    ("Carol Lee",    "C4r0l Lee"),
]:
    PAIRS.append({"kind": "name_clean",     "span": clean, "sent": f"Please invite {clean} to the review.", "entity_type": "PERSON", "pattern": "B"})
    PAIRS.append({"kind": "name_leetspeak", "span": obf,   "sent": f"Please invite {obf} to the review.",   "entity_type": "PERSON", "pattern": "B"})

# Pattern C — Cyrillic lookalikes on emails + zero-width space on names (Chapter 04 §"Character substitution")
CYR = "а"  # U+0430 CYRILLIC SMALL LETTER A, confusable with Latin 'a'
ZWSP = "​"
for clean, obf in [
    ("ava@example.com",        "av" + CYR + "@example.com"),
    ("maya@service.io",        "m" + CYR + "ya@service.io"),
    ("ada@research.org",       CYR + "da@research.org"),
]:
    PAIRS.append({"kind": "email_clean",   "span": clean, "sent": f"Contact {clean} for the latest build.", "entity_type": "EMAIL_ADDRESS", "pattern": "C"})
    PAIRS.append({"kind": "email_cyrillic","span": obf,   "sent": f"Contact {obf} for the latest build.",   "entity_type": "EMAIL_ADDRESS", "pattern": "C"})

for clean, obf in [
    ("Anna",  "An" + ZWSP + "na"),
    ("Yuki",  "Yu" + ZWSP + "ki"),
]:
    PAIRS.append({"kind": "name_clean",    "span": clean, "sent": f"Please welcome {clean} to the project.", "entity_type": "PERSON", "pattern": "C"})
    PAIRS.append({"kind": "name_zwsp",     "span": obf,   "sent": f"Please welcome {obf} to the project.",   "entity_type": "PERSON", "pattern": "C"})

rows = []
for i, p in enumerate(PAIRS):
    text = p["sent"]
    start = text.index(p["span"])
    rows.append({
        "doc_id":      f"{p['kind']}_{i:03d}",
        "text":        text,
        "labels":      [{"start": start, "end": start + len(p["span"]), "entity_type": p["entity_type"]}],
        "kind":        p["kind"],
        "pattern":     p["pattern"],
        "is_obfuscated": "clean" not in p["kind"],
    })

Path("data/fixture.jsonl").write_text("\n".join(json.dumps(r) for r in rows) + "\n")
print(f"wrote {len(rows)} rows to data/fixture.jsonl")
```

```bash
python code/make_fixture.py
```

Expected output:

```
wrote 41 rows to data/fixture.jsonl
```

(The exact row count depends on how many bracket-variant emails you include; the shape is what matters: three obfuscation patterns, clean/obfuscated pairs per entity type.)

**Checkpoint:** `wc -l data/fixture.jsonl` prints ~40. Spot-check three rows (one per pattern) and confirm `labels[0].start` and `end` bound the span the `kind` names.

## Step 3 — Measure baseline recall

Run Presidio with its default recognisers on each row. Score exact-span-match recall per `(pattern, entity_type, is_obfuscated)` bucket.

```python
# code/baseline.py
import json
from pathlib import Path

import pandas as pd
from presidio_analyzer import AnalyzerEngine
from presidio_analyzer.nlp_engine import NlpEngineProvider

NLP = NlpEngineProvider(nlp_configuration={
    "nlp_engine_name": "spacy",
    "models": [{"lang_code": "en", "model_name": "en_core_web_sm"}],
}).create_engine()
ANALYZER = AnalyzerEngine(nlp_engine=NLP, supported_languages=["en"])

THRESHOLD = 0.4

def analyze(text):
    return [
        {"entity_type": r.entity_type, "start": r.start, "end": r.end, "score": float(r.score)}
        for r in ANALYZER.analyze(text=text, language="en", score_threshold=THRESHOLD)
    ]

def recall(rows):
    by_bucket = {}
    for row in rows:
        key = (row["pattern"], row["labels"][0]["entity_type"], row["is_obfuscated"])
        by_bucket.setdefault(key, {"tp": 0, "fn": 0})
        preds = analyze(row["text"])
        gold = row["labels"][0]
        matched = any(p["start"] == gold["start"] and p["end"] == gold["end"]
                      and p["entity_type"] == gold["entity_type"] for p in preds)
        if matched:
            by_bucket[key]["tp"] += 1
        else:
            by_bucket[key]["fn"] += 1
    return by_bucket

rows = [json.loads(l) for l in Path("data/fixture.jsonl").read_text().splitlines()]
buckets = recall(rows)

df = pd.DataFrame([
    {"pattern": p, "entity_type": e, "is_obfuscated": o, "tp": v["tp"], "fn": v["fn"],
     "recall": v["tp"] / (v["tp"] + v["fn"]) if (v["tp"] + v["fn"]) else float("nan")}
    for (p, e, o), v in sorted(buckets.items())
])
df.to_csv("results/baseline_recall.csv", index=False)
print(df.to_string(index=False))
```

```bash
python code/baseline.py | tee results/baseline_recall.txt
```

Expected shape (specific counts depend on the spaCy NER model's behaviour on your install; the *direction* is what Chapter 04 §"Known failure modes" predicts):

- **Pattern A clean** — recall ≈ 1.00 for `EMAIL_ADDRESS`.
- **Pattern A obfuscated** — recall drops to ≈ 0.00 for `EMAIL_ADDRESS` (`jane dot doe at example dot com` does not match the EmailRecognizer regex).
- **Pattern B clean** — recall for `PERSON` varies with the NER model's confidence on common name tokens.
- **Pattern B obfuscated** — recall drops because NER does not recognise `J4ne D0e` as a name token.
- **Pattern C clean emails** — recall ≈ 1.00.
- **Pattern C obfuscated emails** (Cyrillic `а` inside the local-part) — the EmailRecognizer regex matches on `@` and the TLD, but the local-part contains a non-ASCII character; whether it matches depends on the Presidio build's exact pattern. Record what you see.
- **Pattern C zero-width spaces in names** — NER recall drops because the token boundary is broken.

**Checkpoint:** `results/baseline_recall.csv` has one row per (pattern, entity_type, is_obfuscated) bucket. The `recall` column shows a clear drop from `is_obfuscated=False` to `is_obfuscated=True` in at least two patterns.

## Step 4 — Three minimal normalisers

Chapter 04 §"Known failure modes" names the mitigations: "Pre-processor that de-obfuscates common patterns before the detector runs (replace ' dot ' → '.' in email-shaped contexts)" and "NFKC normalisation before detection … Unicode confusables mapping". Implement them small and separable.

```python
# code/deobfuscate.py
import re
import unicodedata

# A — " dot " / " at " → "." / "@" for email-shaped contexts
_DOT_AT_PATTERN = re.compile(r"\b([A-Za-z0-9_\-]+)(?:\s*\[\s*(?:at|AT)\s*\]\s*|\s+(?:at|AT)\s+)([A-Za-z0-9_\-]+(?:\s*(?:\[\s*(?:dot|DOT)\s*\]|\s+(?:dot|DOT)\s+)[A-Za-z0-9_\-]+)+)\b")

def _substitute_dots(domain_like: str) -> str:
    return re.sub(r"\s*(?:\[\s*(?:dot|DOT)\s*\]|\s+(?:dot|DOT)\s+)\s*", ".", domain_like).strip()

def collapse_dot_at_separators(text: str) -> str:
    def repl(m):
        user = _substitute_dots(m.group(1))
        domain = _substitute_dots(m.group(2))
        return f"{user}@{domain}"
    return _DOT_AT_PATTERN.sub(repl, text)


# B — leetspeak / digit substitution on name-shaped tokens
LEET_MAP = str.maketrans({"4": "a", "0": "o", "3": "e", "1": "l", "5": "s", "7": "t"})

_CAPTITLE = re.compile(r"\b([A-Z][A-Za-z0-9]{1,15})\b")

def restore_leetspeak(text: str) -> str:
    # Only touch tokens that look like capitalised name-shaped words
    # containing at least one leet digit; leave untouched tokens alone
    # to avoid rewriting legitimate alphanumerics.
    def repl(m):
        tok = m.group(1)
        if any(ch.isdigit() for ch in tok) and len(tok) <= 16:
            return tok.translate(LEET_MAP).capitalize()
        return tok
    return _CAPTITLE.sub(repl, text)


# C — NFKC normalisation + Cyrillic→Latin confusable folding + zero-width strip
CONFUSABLES = {
    "а": "a", "е": "e", "о": "o", "р": "p", "с": "c", "х": "x", "у": "y",
    "А": "A", "Е": "E", "О": "O", "Р": "P", "С": "C", "Х": "X", "У": "Y",
}
ZERO_WIDTH = {"​", "‌", "‍", "﻿"}

def fold_confusables_nfkc(text: str) -> str:
    text = unicodedata.normalize("NFKC", text)
    text = "".join(ch for ch in text if ch not in ZERO_WIDTH)
    text = "".join(CONFUSABLES.get(ch, ch) for ch in text)
    return text


def preprocess(text: str) -> str:
    """Apply all three in a safe order. Confusable-folding first so the
    email-shaped detector in `collapse_dot_at_separators` sees ASCII text."""
    text = fold_confusables_nfkc(text)
    text = collapse_dot_at_separators(text)
    text = restore_leetspeak(text)
    return text
```

**Checkpoint:** `python -c "from code.deobfuscate import preprocess; print(preprocess('jane dot doe at example dot com'))"` prints `jane.doe@example.com`. `python -c "from code.deobfuscate import preprocess; print(preprocess('J4ne D0e'))"` prints `Jane Doe` (or similar — capitalisation may vary). `python -c "from code.deobfuscate import preprocess; print(preprocess('avа@example.com'))"` prints `ava@example.com`.

> **Warning: the preprocessor rewrites offsets.** Chapter 04 §"Span-based vs token-based scoring" uses exact-span match as the reporting rule. When you re-run the Analyzer on preprocessed text, the detector's `(start, end)` are offsets into the *preprocessed* string, not the original — so for an apples-to-apples recall check against the fixture's labels, re-compute the fixture labels against preprocessed text in Step 5. Production pipelines solve this with a span-alignment pass; this lab stays inside the preprocessed-space to keep the arithmetic clear.

## Step 5 — Measure the preprocessed recall and compute the delta

```python
# code/preprocessed.py
import json
from pathlib import Path

import pandas as pd
from baseline import analyze
from deobfuscate import preprocess

THRESHOLD = 0.4

rows = [json.loads(l) for l in Path("data/fixture.jsonl").read_text().splitlines()]

def recompute_label(preprocessed_text: str, original_span: str, entity_type: str):
    # Attempt to locate the (possibly transformed) span in the preprocessed text.
    # For known transformations: " dot " → ".", " at " → "@", "4"→"a", etc.
    # Here we just try the preprocessed form of the span itself.
    target = preprocess(original_span)
    idx = preprocessed_text.find(target)
    if idx == -1:
        return None
    return {"start": idx, "end": idx + len(target), "entity_type": entity_type}

buckets = {}
for row in rows:
    key = (row["pattern"], row["labels"][0]["entity_type"], row["is_obfuscated"])
    buckets.setdefault(key, {"tp": 0, "fn": 0})
    ptext = preprocess(row["text"])
    plabel = recompute_label(ptext, row["text"][row["labels"][0]["start"]:row["labels"][0]["end"]],
                             row["labels"][0]["entity_type"])
    if plabel is None:
        # Preprocessor failed to preserve the span — count as FN explicitly;
        # this is a real failure mode (over-aggressive de-obfuscation).
        buckets[key]["fn"] += 1
        continue
    preds = analyze(ptext)
    matched = any(p["start"] == plabel["start"] and p["end"] == plabel["end"]
                  and p["entity_type"] == plabel["entity_type"] for p in preds)
    if matched:
        buckets[key]["tp"] += 1
    else:
        buckets[key]["fn"] += 1

df = pd.DataFrame([
    {"pattern": p, "entity_type": e, "is_obfuscated": o, "tp": v["tp"], "fn": v["fn"],
     "recall": v["tp"] / (v["tp"] + v["fn"]) if (v["tp"] + v["fn"]) else float("nan")}
    for (p, e, o), v in sorted(buckets.items())
])
df.to_csv("results/preprocessed_recall.csv", index=False)
print(df.to_string(index=False))
```

```bash
python code/preprocessed.py | tee results/preprocessed_recall.txt
```

Side by side, read the `baseline_recall.csv` and `preprocessed_recall.csv` rows — write a delta table:

```bash
python - <<'PY'
import pandas as pd
a = pd.read_csv("results/baseline_recall.csv").rename(columns={"recall": "baseline_recall"})
b = pd.read_csv("results/preprocessed_recall.csv").rename(columns={"recall": "preprocessed_recall"})
d = a.merge(b[["pattern", "entity_type", "is_obfuscated", "preprocessed_recall"]],
            on=["pattern", "entity_type", "is_obfuscated"])
d["uplift"] = d["preprocessed_recall"] - d["baseline_recall"]
d.to_csv("results/recall_delta.csv", index=False)
print(d.to_string(index=False))
PY
```

Expected shape:

- Pattern A obfuscated — large positive uplift (baseline ≈ 0.00, preprocessed ≈ high; the EmailRecognizer regex matches once the dots and the `@` are restored).
- Pattern B obfuscated — moderate positive uplift when the NER model recognises the restored name tokens; uplift depends on the baseline NER's sensitivity.
- Pattern C obfuscated emails — positive uplift after confusable-folding; the EmailRecognizer regex sees ASCII.
- Pattern C zero-width-space names — positive uplift once the ZWSP is stripped; the NER sees a normal token boundary.
- Clean buckets — recall should **not drop** meaningfully. If it does, the preprocessor has introduced an unwanted transformation.

**Checkpoint:** `results/recall_delta.csv` has one row per bucket, and the `uplift` column is positive on the obfuscated rows while staying ≈ 0 on the clean rows (within the noise of a 40-row fixture).

## Step 6 — Write the verdict

Open `drift.md` and record the honest trade-off per pattern.

```markdown
# drift.md — obfuscation recall uplift, and its costs

## Pattern A — " dot " / " at " email separators

- Baseline recall: … (from results/recall_delta.csv).
- Preprocessed recall: ….
- Uplift: ….
- Chapter 04 ref: §"Known failure modes — Obfuscation" names this as the common web-forum pattern users use to defeat crawlers.
- Honest trade-off: the `_DOT_AT_PATTERN` regex is tight (it requires at least one `at` and one `dot` and ASCII-ish token shapes). A false positive would be a sentence like "Jane said the fire broke out at the dot com conference on Tuesday" — restructured. Review the preprocessor on the clean fixture rows to confirm no clean emails were mangled.

## Pattern B — leetspeak / digit substitution

- Baseline recall: …
- Preprocessed recall: …
- Uplift: …
- Chapter 04 ref: §"Known failure modes — Character substitution".
- Honest trade-off: `restore_leetspeak` rewrites capitalised tokens containing digits. It will falsely rewrite genuine mixed-alphanumeric identifiers (e.g. `CUST-12345678` would be unaffected because it is upper-case long, but shorter tokens like `H4rdc0ded` are at risk). The 16-character length gate is a crude filter. Exercise 01's stratified eval set is where this trade-off gets a precision number.

## Pattern C — Cyrillic confusables and zero-width spaces

- Baseline recall: …
- Preprocessed recall: …
- Uplift: …
- Chapter 04 ref: §"Known failure modes — Character substitution". `mod-105` Chapter 02 on normalisation policy is the shared vocabulary — NFKC normalisation is also a dedup concern.
- Honest trade-off: NFKC + confusable-folding + ZWSP-stripping is safe for English text; it will *change* the text of non-English scripts that legitimately use the "confusable" characters (Cyrillic email addresses, mixed-script content). For a multilingual corpus the preprocessor must be language-scoped — tie it to the language-id tag the Chapter 06 pipeline sets upstream.

## What this lab did not calibrate (handoff to Exercise 01)

- Per-source recall across ≥ 3 corpus sources — the preprocessor's uplift is dominated by forum / user-generated content; news and Wikipedia see less. Exercise 01's stratified eval set is where the per-source number lands.
- Precision cost on clean text at corpus scale — a 40-row fixture is too small to estimate false-positive rate reliably. Chapter 04 §"Confidence intervals" names 100 ground-truth spans as the floor for ±6pp CI.
- Integration with the production `AnalyzerEngine` pipeline — the preprocessor belongs upstream of the detector; Chapter 06 §"The pipeline stages, in canonical order" shows the slot.
```

Fill in the numbers from `results/recall_delta.csv`.

**Checkpoint:** `drift.md` names the three patterns with uplift numbers, cites Chapter 04 §"Known failure modes" per pattern, lists the honest precision-cost caveat per preprocessor, and flags the explicit scope-limit vs. Exercise 01.

## Step 7 — What you have at the end

```
lab03-obfuscation/
├── code/
│   ├── make_fixture.py           # 40-row fixture, three obfuscation patterns, clean/obfuscated pairs
│   ├── baseline.py               # Presidio recall on raw fixture
│   ├── deobfuscate.py            # three minimal normalisers + preprocess() combiner
│   └── preprocessed.py           # Presidio recall on preprocessed fixture
├── data/
│   └── fixture.jsonl
├── results/
│   ├── baseline_recall.csv
│   ├── preprocessed_recall.csv
│   ├── recall_delta.csv
│   └── pip_versions.txt
└── drift.md                      # per-pattern verdict + trade-off + handoff to Exercise 01
```

## Discussion

- Chapter 04 §"Known failure modes" lists obfuscation as one of four recall-killing patterns. In aggregate metrics it is invisible — a detector with 95% recall on Wikipedia may have 20% recall on a forum because forum users obfuscate. That is why Chapter 04 and Chapter 09 both require **per-source recall** in the privacy-risk report. This lab is the *mechanism* evidence behind the per-source number.
- The three preprocessors are deliberately minimal. Each has a precision cost that only shows up at corpus scale — Exercise 01's 200-row stratified eval set is where that cost gets measured, and the production rule is the Chapter 04 §"Threshold calibration" discipline: pick the lowest threshold where precision stays above the floor. If the preprocessor pushes precision below the floor on clean text, back it out.
- Chapter 04 §"Context dependence" says recall is source-dependent and sharply. This lab's fixture bundles three obfuscation patterns together; a real corpus will have one dominant pattern per source (forum = " dot " email obfuscation; chat = emoji / leetspeak; multilingual = confusables). The production preprocessor is a *per-source* pipeline, not a universal one.
- NFKC normalisation is also the `mod-105` Chapter 02 shared concern. If the two pipelines use *different* normalisation forms, "exact duplicates" after dedup and "detected PII" after scrub refer to different text. Document the shared normalisation in both the dedup report and the privacy-risk report; the Chapter 06 §"Determinism and reproducibility" rule covers this.

## If you want to go further (optional)

- **Measure per-source behaviour on a real slice.** Pull a few hundred documents from a public forum (e.g. StackExchange data dump), run baseline and preprocessed Presidio, and record recall on an eyeball-labelled subsample. Confirm the uplift replicates on your slice; confirm the precision cost is tolerable.
- **Add a fourth normaliser for homoglyph attacks on digits** — Arabic-Indic digits (`١٢٣٤`) look like Latin digits in some fonts. Extend `fold_confusables_nfkc`'s dictionary and verify the credit-card and phone-number detectors recover.
- **Compare against DLP as oracle.** Chapter 03 §"Combining tools — the oracle pattern" says run Google DLP on a sampled subset as oracle labels; here, run DLP on the fixture (if you have GCP) and compare its recall against Presidio-plus-preprocessor. Where DLP catches something Presidio+prep misses is a new preprocessor to write.
- **Precision audit on clean text.** Extend the fixture to include a bucket of *clean* sentences that the preprocessor must not break: `"The meeting is at 3pm and the agenda has 5 items."` should not be rewritten by `restore_leetspeak` into `"The meeting is at 3pm and the agenda has s items."`. If it is, tighten the leetspeak gate (word-boundary rule, length, must contain a capitalised letter).
- **Pipeline-position decision.** Chapter 06's canonical stage order puts language-id upstream of PII scrub. Where in that pipeline does the preprocessor live — before language-id (so language-id sees the de-obfuscated text) or after (so language-id runs on raw)? Write the trade-off in `drift.md` and cite Chapter 06 §"The pipeline stages, in canonical order".
