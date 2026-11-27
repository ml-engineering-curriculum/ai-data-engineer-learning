# Lab 02 — Author and Validate Hugging Face Dataset Card YAML Frontmatter

**Estimated duration:** 60 minutes
**Chapter dependency:** [Chapter 04 — The Hugging Face Dataset Card End-to-End](../04-hugging-face-dataset-card.md) (YAML frontmatter shape, the three AI-era sections to promote, the retrainability-status one-liner, the re-release discipline). [Chapter 03 — The Dataset-Card Format Landscape](../03-dataset-card-format-landscape.md) (single-source-multiple-renderings pattern).
**Relationship to the exercises:** [Exercise 02](../exercises/exercise-02-dataset-card-across-three-formats.md) is the full **dataset card across three formats, rendered from one evidence base** — it authors the HF card *and* the Google Data Card *and* the Meta/Llama-style card from a shared `dataset_evidence.yaml`. This lab is the **HF-card-frontmatter sub-skill in isolation**: author a minimal valid HF Dataset Card with a correct YAML frontmatter block, parse it with `huggingface_hub` and PyYAML, run a simple required-field check, compute the card SHA, and simulate the re-release discipline when the retrainability-status field flips. You stop before authoring the Google card, the Meta/Llama card, and the shared evidence base — those belong to Exercise 02.

## Objective

By the end of this lab you will have:

1. A `README.md` for a fictional `cc_multi.v1` slice with a YAML frontmatter block carrying the HF-faceted fields (Chapter 04 §"YAML frontmatter — the machine-readable layer") and a markdown body that includes the **retrainability-status** one-liner in the Dataset Description block and the three AI-era sections (Chapter 04's three promoted sections: Contamination Log, Personal and Sensitive Information, Lineage).
2. A `parse_frontmatter.py` script that loads the card via `huggingface_hub.DatasetCard.load`, extracts the frontmatter dict from `card.data.to_dict()`, and prints the parsed structure.
3. A `check_required_fields.py` script that runs a small required-field check against the frontmatter — the fields Chapter 04 §"YAML frontmatter — the machine-readable layer" names as load-bearing for Hub faceted search (`pretty_name`, `license`, `language`, `task_categories`, `size_categories`) — and exits non-zero on any missing field.
4. A `card_sha.py` script that computes the `dataset_card_sha256` of the current card (Chapter 04 §"Shipping the card"), prints it, and simulates the re-release discipline: flip the `retrainability-status` line, recompute, observe the SHA change.

The point: Chapter 04 pins the HF card as the engineer-audience default and names two separate mechanical disciplines — a parseable YAML frontmatter block that the Hub's faceted search reads, and a card-level SHA that drives the re-release / sidecar-update loop. This lab walks both disciplines once, end to end, on a card small enough to inspect by eye.

## Prerequisites

- Python 3.11+ with `huggingface_hub>=0.23`, `pyyaml>=6`.
- Chapter 04 read — you should be able to state the three sections the stock HF template under-emphasises (contamination log, PII / sensitive-information breakdown, lineage + SHA pin), the retrainability-status three-state vocabulary (`retrain_ready`, `retrain_ready_with_caveat`, `not_retrain_ready`), and the six common authoring mistakes.
- No Hub account or publish access is required; everything in this lab runs against local files.

## Step 1 — Scratch directory and dependencies

```bash
mkdir -p lab02-hf-card/{card,code,results}
cd lab02-hf-card

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install 'huggingface_hub>=0.23' 'pyyaml>=6'
pip freeze | grep -iE '^(huggingface_hub|pyyaml)=' > results/pip_versions.txt
```

**Checkpoint:** `results/pip_versions.txt` pins concrete versions for both packages; `python -c "from huggingface_hub import DatasetCard; print('ok')"` prints `ok` without error.

## Step 2 — Author the card

Chapter 04 §"The structure, section by section" names the two layers — YAML frontmatter + markdown body — and warns that both are required for a card to be considered complete by the Hub's validator. The card below is minimal but correct along every axis Chapter 04 names: the frontmatter carries the Hub-faceted fields; the body carries the retrainability-status one-liner and the three promoted sections.

```bash
cat > card/README.md <<'EOF'
---
pretty_name: cc_multi — 28-language web pretraining slice (lab fixture)
license: cc-by-sa-4.0
language:
  - en
  - fr
  - de
  - es
  - ja
task_categories:
  - text-generation
  - fill-mask
task_ids:
  - language-modeling
tags:
  - pretraining
  - multilingual
  - common-crawl
size_categories:
  - n>1T
source_datasets:
  - extended|common_crawl
annotations_creators:
  - no-annotation
language_creators:
  - found
paperswithcode_id: null
---

<!-- hf_template_version: 2026-10 lab-fixture; pin against upstream template SHA in production -->

# Dataset Card for cc_multi (lab fixture)

## Dataset Description

- **Homepage:** https://training-data.acme/cc_multi
- **Repository:** https://repo.acme/data/cc_multi
- **Point of Contact:** ai-data-engineer@acme
- **SHA:** `f9e8d7c6…`  (pin-signed via Sigstore, Rekor index `<idx>`)
- **Retrainability status:** retrain_ready_with_caveat — see § Other Known Limitations

### Dataset Summary

A 28-language web-pretraining slice derived from Common Crawl snapshots
CC-MAIN-2026-40 through CC-MAIN-2026-42. 1.4T tokens post-dedup. Honours
the EU DSM Article 4(3) TDM opt-out and `robots.txt` TDM reservations.

### Languages

28 languages; see `language` in the YAML header. Language detection via
fastText lid-176 (threshold 0.65).

## Dataset Structure

### Data Fields

| Field | Type | Description |
|---|---|---|
| text | string | Trafilatura-extracted body text |
| source_url | string | WARC `WARC-Target-URI` |
| timestamp | timestamp | WARC `WARC-Date` |
| language | string | fastText lid-176 top-1, threshold 0.65 |

## Dataset Creation

### Source Data

Common Crawl snapshots CC-MAIN-2026-40 / 41 / 42 (collection window
2026-09-28 — 2026-10-23). WARC files downloaded from the official S3
mirror.

### Personal and Sensitive Information

PII scrub via Microsoft Presidio with the detectors enumerated in
`privacy/presidio_config.yaml`. Residual-PII rate at 7.2e-6 against the
mod-110 evaluation set (threshold 1e-5). Known false-negative patterns
tracked as `rr.cc_multi.pii_watch`. Full privacy-risk report in
`privacy_risk_report.yaml`.

## Considerations for Using the Data

### Other Known Limitations

- Cut-off date: 2026-10-23. Content produced after this date is not present.
- Residual-PII rate 7.2e-6 is within band but elevated; see `rr.cc_multi.pii_watch`.
- Retrainability caveat: Swahili cell below band; see `rr.cc_multi.sw_quality`.

## Additional Information

### Contamination Log

| Eval set | n-gram overlap (13-gram) | Firewall action |
|---|---|---|
| MMLU 5-shot | 0.03% | admit |
| Flores-200 | 0.00% | admit |
| XCOPA | 0.00% | admit |
| GSM8K | 0.01% | admit |

Full report: `contamination_report.yaml`.

### Lineage

OpenLineage run `openlineage://cc_multi.v1/2026-10-18T14:32:00Z`. Snapshot
SHA `f9e8d7c6…` signed via Sigstore; Rekor entry `<idx>`. ML-BOM /
SPDX-AI manifest at `sbom/cc_multi.v1.spdx.json`.
EOF
```

Three properties to internalise from this file:

- **The frontmatter is machine-readable AND Hub-faceted.** Chapter 04 §"YAML frontmatter — the machine-readable layer" names the facets — `language`, `task_categories`, `task_ids`, `license`, `size_categories` — that a Hub user filters by. A missing or imprecise value makes the dataset unfindable.
- **`license:` prefers the SPDX identifier.** `cc-by-sa-4.0` is the SPDX string; a custom licence would use `license: other` with the body's Licensing Information section authoritative.
- **The retrainability-status line lives in the Dataset Description block, not deeper.** Chapter 04's rationale: the staff ML engineer at L40 reads the card to make a mixture decision and needs the line at a glance; the mod-111 monitoring sidecar drives the field; regulators auditing the GPAI package look for it there. Burying it under "Known Limitations" is a common mistake.

**Checkpoint:** `card/README.md` exists; `wc -l card/README.md` shows a non-trivial number of lines; the file starts with `---` and contains a second `---` closing the frontmatter.

## Step 3 — Parse the frontmatter

Chapter 04 §"Shipping the card" names `huggingface_hub`'s card-loading utilities as the CI validation layer. `DatasetCard.load` reads the file, splits the frontmatter from the body, and parses the YAML into a structured `card.data` object.

```python
# code/parse_frontmatter.py
from pathlib import Path
from huggingface_hub import DatasetCard
import json

card = DatasetCard.load("card/README.md")
frontmatter = card.data.to_dict()

print("=== parsed frontmatter ===")
print(json.dumps(frontmatter, indent=2, default=str))
print()
print(f"languages declared:     {len(frontmatter.get('language', []))}")
print(f"task_categories:        {frontmatter.get('task_categories')}")
print(f"license:                {frontmatter.get('license')}")
print(f"size_categories:        {frontmatter.get('size_categories')}")

Path("results").mkdir(exist_ok=True)
Path("results/frontmatter_parsed.json").write_text(
    json.dumps(frontmatter, indent=2, default=str)
)
```

```bash
python code/parse_frontmatter.py
```

Expected output shape (the exact dict ordering depends on the `huggingface_hub` version):

```
=== parsed frontmatter ===
{
  "pretty_name": "cc_multi — 28-language web pretraining slice (lab fixture)",
  "license": "cc-by-sa-4.0",
  "language": ["en", "fr", "de", "es", "ja"],
  "task_categories": ["text-generation", "fill-mask"],
  "task_ids": ["language-modeling"],
  "tags": ["pretraining", "multilingual", "common-crawl"],
  "size_categories": ["n>1T"],
  "source_datasets": ["extended|common_crawl"],
  "annotations_creators": ["no-annotation"],
  "language_creators": ["found"],
  "paperswithcode_id": null
}

languages declared:     5
task_categories:        ['text-generation', 'fill-mask']
license:                cc-by-sa-4.0
size_categories:        ['n>1T']
```

**Checkpoint:** `results/frontmatter_parsed.json` exists and parses as JSON; the five faceted fields (`language`, `task_categories`, `license`, `size_categories`, `pretty_name`) are all present and non-empty.

## Step 4 — Run a required-field check

A minimal CI-style check: assert that each Hub-faceted field from Chapter 04 is present and non-empty. Exit non-zero on any missing field so the pipeline can gate the publish on it.

```python
# code/check_required_fields.py
import sys
from huggingface_hub import DatasetCard

REQUIRED_FIELDS = [
    "pretty_name",
    "license",
    "language",
    "task_categories",
    "size_categories",
]

card = DatasetCard.load("card/README.md")
data = card.data.to_dict()

failures = []
for field in REQUIRED_FIELDS:
    value = data.get(field)
    if value is None or (isinstance(value, list) and len(value) == 0) or value == "":
        failures.append(field)

if failures:
    print("FAIL — missing or empty required fields:")
    for f in failures:
        print(f"  - {f}")
    sys.exit(1)

print("PASS — all required Hub-faceted fields present and non-empty:")
for f in REQUIRED_FIELDS:
    print(f"  - {f}: {data[f]!r}")
```

```bash
python code/check_required_fields.py
```

Expected output:

```
PASS — all required Hub-faceted fields present and non-empty:
  - pretty_name: 'cc_multi — 28-language web pretraining slice (lab fixture)'
  - license: 'cc-by-sa-4.0'
  - language: ['en', 'fr', 'de', 'es', 'ja']
  - task_categories: ['text-generation', 'fill-mask']
  - size_categories: ['n>1T']
```

**Checkpoint:** the script exits 0 (`echo $?` prints `0`).

> **Flip one field to see a FAIL.** Comment out the `size_categories:` block in `card/README.md` and re-run the check; the script exits non-zero with `- size_categories` listed under failures. This is what the publish gate looks like when a required facet is missing. Restore the field before Step 5.

## Step 5 — Compute the card SHA and simulate the re-release discipline

Chapter 04 §"Shipping the card" names the discipline: "Changing it changes the slice's `dataset_card_sha256`, which should trigger a sidecar update in mod-111's monitoring contract. Every card change is a re-release of the card, not an edit-in-place." The `card_sha.py` script computes the SHA, prints it, and then — for the simulation — the author edits one line (the retrainability-status) and re-runs the script to observe the SHA change.

```python
# code/card_sha.py
import hashlib
from pathlib import Path

card_bytes = Path("card/README.md").read_bytes()
digest = hashlib.sha256(card_bytes).hexdigest()
size = len(card_bytes)
print(f"card size:           {size} bytes")
print(f"dataset_card_sha256: {digest}")

Path("results").mkdir(exist_ok=True)
Path("results/card_sha.txt").write_text(f"{digest}  card/README.md\n")
```

Run it once, record the first SHA:

```bash
python code/card_sha.py | tee results/card_sha.before.txt
```

Now simulate the re-release: edit one line of `card/README.md` to flip the retrainability-status.

```bash
# Flip retrain_ready_with_caveat → not_retrain_ready to simulate a monitor-firing re-release
sed -i.bak 's/retrainability status:\*\* retrain_ready_with_caveat/retrainability status:\*\* not_retrain_ready/' card/README.md
```

Re-run the SHA script:

```bash
python code/card_sha.py | tee results/card_sha.after.txt
```

Expected: the second SHA is **different** from the first. The `results/card_sha.after.txt` file carries the post-flip digest; `results/card_sha.before.txt` carries the pre-flip digest.

Diff them to confirm:

```bash
diff results/card_sha.before.txt results/card_sha.after.txt
```

Expected output: a one-line SHA diff — the card bytes changed, so the digest changed.

Revert the edit before moving on:

```bash
mv card/README.md.bak card/README.md
python code/card_sha.py    # should match results/card_sha.before.txt
```

**Checkpoint:** `results/card_sha.before.txt` and `results/card_sha.after.txt` both exist; their SHAs differ by every character beyond position 0 (SHA-256 is avalanche); the final `card_sha.py` run after the revert matches the "before" SHA exactly.

## Step 6 — What you have at the end

```
lab02-hf-card/
├── card/
│   └── README.md              # HF Dataset Card with frontmatter + body + 3 promoted sections
├── code/
│   ├── parse_frontmatter.py   # DatasetCard.load → frontmatter dict
│   ├── check_required_fields.py  # exits non-zero on missing facets
│   └── card_sha.py            # SHA of card/README.md
└── results/
    ├── pip_versions.txt
    ├── frontmatter_parsed.json
    ├── card_sha.before.txt    # pre-flip SHA
    └── card_sha.after.txt     # post-flip SHA (the re-release discipline in miniature)
```

## Discussion

- **The YAML frontmatter is the Hub's search index.** Chapter 04 §"YAML frontmatter" is explicit: a missing or imprecise facet makes the dataset unfindable. The `check_required_fields.py` gate catches the common authoring mistake (shipping a card where `language:` or `size_categories:` was omitted) *before* publish — the same place `python -m huggingface_hub.cli validate .` would catch it in a real pipeline.
- **The retrainability-status line is a one-line field with a big consequence.** The lab's Step 5 flip is a two-second edit on paper; in production it is a monitor-driven state change (mod-111 sidecar), and the SHA diff is what drives the sidecar update + the re-release of the card. Chapter 04 §"The retrainability-status field — one line, big consequence" is the operative discipline.
- **The three promoted sections are not optional.** The card in Step 2 carries Contamination Log, Personal and Sensitive Information, and Lineage as named sections — not as footnotes under "Other Known Limitations". Chapter 04 §"Three sections the template under-emphasises that regulators need" names all three; omitting any of them is a straightforward Annex XI / Code of Practice signatory-review gap.
- **`DatasetCard.load` is the parser you reach for.** `huggingface_hub.DatasetCard` handles the frontmatter/body split, parses the YAML, and gives you a `card.data` object that round-trips to a dict via `.to_dict()`. The alternative — splitting on `---` by hand and feeding the middle chunk to `yaml.safe_load` — works but reinvents behaviour the library already provides.

## If you want to go further (optional)

- **Add SPDX-identifier validation.** Chapter 04 §"YAML frontmatter" names SPDX identifiers as the preferred `license:` value. Write a small check that asserts `license:` is one of a known set (e.g. `cc-by-sa-4.0`, `cc-by-4.0`, `cc0-1.0`, `apache-2.0`, `mit`, `other`). This is the kind of check a real Hub-targeted CI job runs. Confirm the current canonical list at the HF docs (<https://huggingface.co/docs/hub/datasets-cards>) before pinning it.
- **Promote the cut-off date into the YAML header as a `tags:` entry.** Chapter 04 §"Common authoring mistakes" names "Omitting the cut-off date" as the fourth mistake and calls it "the single most-grepped line in a card". Add a `cutoff-2026-10-23` tag (or similar) and re-run the required-field check with the extra assertion. The card body already names the cut-off date; the YAML tag makes it searchable.
- **Add the sidecar-triggering stub.** Chapter 04 §"Shipping the card" names the wiring: a card SHA change triggers a sidecar update in mod-111's monitoring contract. Write a 10-line script that, given a pre-flip SHA and a post-flip SHA, prints "would append sidecar entry for `cc_multi.v1`: dataset_card_sha256 changed from `<before>` to `<after>` at `<timestamp>`". You are not building the real sidecar; you are stubbing the hook so a reviewer can see the wiring.
- **Author the second format inside the same card directory (preview of Exercise 02).** Alongside `card/README.md`, add `card/google_data_card.md` with a one-paragraph placeholder for each of the Google Data Cards Playbook's 13 sections (Chapter 05). You are not writing the Google card end-to-end — that is Exercise 02's scope — but the directory now previews the single-source-multiple-renderings pattern from Chapter 03: one slice, two format outputs, same evidence.
