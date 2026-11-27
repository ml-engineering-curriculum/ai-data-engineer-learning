# Lab 01 — Author a Decision Log and Generate the Monthly Pre-Read's "Decisions Logged" Table

**Estimated duration:** 45 minutes
**Chapter dependency:** [Chapter 01 — Running the Training-Data Program at Team Scope](../01-running-the-training-data-program.md) (the five artifacts, the decision-log YAML shape). [Chapter 02 — Briefing the AI Governance Council and the Data Council](../02-briefing-the-councils.md) (the pre-read's fixed shape and the "Decisions logged" table).
**Relationship to the exercises:** [Exercise 01](../exercises/exercise-01-data-program-charter-for-one-team.md) is the full **data-program charter** for a team (scope, councils, RACI, sign-off routing, on-call commitment — a one-page charter document). This lab is the **decision-log-and-pre-read sub-skill in isolation**: author three decision YAML files that cover three different `kind:` values, generate `INDEX.yaml` from them, and render the pre-read's "Decisions logged" markdown table from the same files via a short Python script. You stop before authoring the full charter, the RACI table, the four-release-class sign-off routing, and the four-page pre-read in its entirety — those belong to Exercise 01.

## Objective

By the end of this lab you will have:

1. Three per-decision YAML files under `decisions/` using the Chapter 01 §"The decision log" shape — one `source_admission`, one `filter_change`, one `slice_release` — each with the stable `kind:` vocabulary, `signatories:`, `conditions:`, `next_review:`, and `links:` fields.
2. A `build_index.py` script that walks the `decisions/` directory, loads each YAML, and emits `decisions/INDEX.yaml` in chronological order with the four fields (`id`, `kind`, `date`, `summary`) the index requires.
3. A `render_preread_table.py` script that takes a date-range (from / to) filter and emits the pre-read's "Decisions logged" markdown table — the exact shape shown in Chapter 02 §"Authoring the monthly pre-read" with columns `ID | Summary | Decision | Signatories`.
4. A one-screen `preread_decisions.md` fragment that could paste directly into a monthly AI governance council pre-read.

The point: Chapter 02 names the wiring rule — the pre-read's "Decisions logged" table is **generated** from the decision log, filtered by date range. If you are hand-typing that table, the wiring is wrong. This lab walks the generation loop once, end to end, on a decision set small enough to inspect by eye.

## Prerequisites

- Python 3.11+ with `pyyaml>=6`. Nothing else.
- Chapters 01 and 02 read — you should be able to state the five artifacts that outlive the meetings (program charter, decision log, monthly pre-read, release one-pager, retrainability-status flag), the three design principles of the log (one decision per file, append-only, machine-readable key fields), and the fixed shape of the monthly pre-read (executive summary → slices shipped → decisions logged → open risk items → incidents → regulatory calendar → asks).
- No pipeline or slice is required; the lab is pure authoring + a trivial render script.

## Step 1 — Scratch directory and dependencies

```bash
mkdir -p lab01-decision-log/{decisions,code,results}
cd lab01-decision-log

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install 'pyyaml>=6'
pip freeze | grep -i '^pyyaml=' > results/pip_versions.txt
```

**Checkpoint:** `results/pip_versions.txt` pins a concrete `pyyaml` version; `python -c "import yaml; print(yaml.__version__)"` prints a `6.x` (or newer) string.

## Step 2 — Author three decision files

The `kind:` vocabulary Chapter 02 names is stable so audits are tractable: `source_admission`, `source_retirement`, `licence_change`, `filter_change`, `slice_release`, `slice_retirement`, `incident_resolution`, `risk_acceptance`, `policy_change`, `synth_generator_admission`. Pick three distinct kinds so the pre-read's table shows real variety.

`decisions/2026-10-09-admit-cc-fr.yaml`:

```yaml
decision:
  id: dec.2026-10-09.admit.cc_fr
  date: 2026-10-09
  kind: source_admission
  summary: Admit Common Crawl French subset to the cc_multi.v2 pipeline.
  context: >
    cc_multi.v2 needs FR coverage for the multilingual eval mix. The
    CC-MAIN-2026-40 snapshot's language-detector tags 41M documents as
    fr with score >= 0.65.
  inputs:
    - source_manifest: sources/cc_fr.yaml
    - licence_assessment: legal/cc_fr-20261005.pdf
    - representativeness_audit: audits/cc_fr-20261008.md
    - privacy_risk_report: privacy/cc_fr-20261008.yaml
  decision: admit
  conditions:
    - "Honour CC-by-SA attribution per section 3(b) of the source manifest."
    - "Opt-out / robots-reserved-for-TDM (DSM Art 4) list honoured per mod-102."
    - "Residual-PII rate must stay <= 1e-5 (mod-110)."
  signatories:
    - ai-data-engineer: alice@acme
    - ai-governance-analyst: bob@acme
    - legal-counsel: carol@acme
  next_review: 2027-04-09
  links:
    rmf_subcategory: "GOVERN 1.4, MAP 4.1"
    inventory_entry: INV-AI-114
```

`decisions/2026-10-16-filter-min-doc-len.yaml`:

```yaml
decision:
  id: dec.2026-10-16.filter.min_doc_len
  date: 2026-10-16
  kind: filter_change
  summary: Raise minimum document length from 128 to 192 tokens on cc_multi.v2.
  context: >
    Quality audit on cc_multi.v1 showed that the 128–191 token band is dominated
    by boilerplate snippets that survive trafilatura. Raising the floor drops
    0.4% of documents but removes 73% of the boilerplate-dominated band.
  inputs:
    - per_slice_quality_report: quality/cc_multi.v1-20261014.yaml
  decision: approve
  conditions:
    - "Change applies from cc_multi.v2 onward; v1 slices are not re-filtered."
    - "Within-band for the perplexity filter — recorded as advisory, not retrain_blocking."
  signatories:
    - ai-data-engineer: alice@acme
  next_review: 2027-01-16
  links:
    rmf_subcategory: "MEASURE 2.3"
```

`decisions/2026-10-18-release-cc-multi-v1.yaml`:

```yaml
decision:
  id: dec.2026-10-18.release.cc_multi_v1
  date: 2026-10-18
  kind: slice_release
  summary: Release cc_multi.v1 for foundation-model-v4 training.
  context: >
    Major release (new source class: non-English Common Crawl). First
    cc_multi pipeline release; 28 languages; 1.4T tokens post-dedup.
  inputs:
    - dataset_card_hf: cards/cc_multi.v1/hf/README.md
    - dataset_card_google: cards/cc_multi.v1/google/data_card.md
    - dataset_card_meta: cards/cc_multi.v1/meta/data_card.md
    - contamination_report: contamination/cc_multi.v1.yaml
    - privacy_risk_report: privacy/cc_multi.v1.yaml
    - bias_audit: bias/cc_multi.v1.md
    - openlineage_run: openlineage/cc_multi.v1.json
  decision: release
  conditions:
    - "Retrainability status: retrain_ready_with_caveat (Swahili cell below band)."
    - "Residual-PII rate 7.2e-6 tracked as rr.cc_multi.pii_watch."
  signatories:
    - ai-data-engineer: alice@acme
    - ai-governance-analyst: bob@acme
    - legal-counsel: carol@acme
    - model-team: dan@acme
  next_review: 2027-04-18
  links:
    rmf_subcategory: "MAP 4.1, MEASURE 2.6, MEASURE 2.7"
    ai_act_article: "53(1)(d), 10(2)(f)"
    inventory_entry: INV-AI-115
```

Three properties to internalise from the files:

- **One decision per file.** Chapter 02 §"The decision log as an artifact" states this verbatim — enables grep, enables auditor review, enables cross-referencing by id. A fused multi-decision file breaks all three.
- **Append-only, not edit-in-place.** If decision 2 is later rescinded, you write a new `dec.2027-02-14.rescind.…` referencing the previous; you do not edit `2026-10-16-filter-min-doc-len.yaml`. Chapter 02's three design principles make this explicit.
- **`next_review:` has a date.** Chapter 02's sixth antipattern is "a 'temporary exception' with no expiry"; every decision carries a review date so exceptions do not become permanent policy by neglect.

**Checkpoint:** `ls decisions/*.yaml` lists three files; `python -c "import yaml; [yaml.safe_load(open(f)) for f in ['decisions/2026-10-09-admit-cc-fr.yaml','decisions/2026-10-16-filter-min-doc-len.yaml','decisions/2026-10-18-release-cc-multi-v1.yaml']]"` runs without error (all three parse as YAML).

## Step 3 — Build the index

Chapter 02 §"The index" names the wiring: a pre-commit hook regenerates the index from the files so drift is not possible. The script below is that hook's body.

```python
# code/build_index.py
from pathlib import Path
import yaml

DECISIONS_DIR = Path("decisions")

entries = []
for path in sorted(DECISIONS_DIR.glob("*.yaml")):
    if path.name == "INDEX.yaml":
        continue
    data = yaml.safe_load(path.read_text())
    d = data["decision"]
    entries.append({
        "id": d["id"],
        "kind": d["kind"],
        "date": d["date"],
        "summary": d["summary"].strip(),
    })

# Chronological order (ascending by date)
entries.sort(key=lambda e: (e["date"], e["id"]))

index = {"decisions": entries}
out = DECISIONS_DIR / "INDEX.yaml"
out.write_text(yaml.safe_dump(index, sort_keys=False))
print(f"wrote {out} with {len(entries)} entries")
for e in entries:
    print(f"  {e['date']}  {e['kind']:<20s}  {e['id']}")
```

```bash
python code/build_index.py
```

Expected output:

```
wrote decisions/INDEX.yaml with 3 entries
  2026-10-09  source_admission      dec.2026-10-09.admit.cc_fr
  2026-10-16  filter_change         dec.2026-10-16.filter.min_doc_len
  2026-10-18  slice_release         dec.2026-10-18.release.cc_multi_v1
```

**Checkpoint:** `decisions/INDEX.yaml` exists and parses; `python -c "import yaml; print(len(yaml.safe_load(open('decisions/INDEX.yaml'))['decisions']))"` prints `3`.

## Step 4 — Render the pre-read's "Decisions logged" table

Chapter 02 §"Authoring the monthly pre-read" shows the fixed shape of the table (`ID | Summary | Decision | Signatories`). The script below takes a date range and emits the markdown table — the same shape the pre-read's § 3 ships.

```python
# code/render_preread_table.py
from pathlib import Path
from datetime import date
import argparse
import yaml

DECISIONS_DIR = Path("decisions")

parser = argparse.ArgumentParser()
parser.add_argument("--from", dest="date_from", required=True, help="YYYY-MM-DD")
parser.add_argument("--to", dest="date_to", required=True, help="YYYY-MM-DD")
parser.add_argument("--out", default="results/preread_decisions.md")
args = parser.parse_args()

date_from = date.fromisoformat(args.date_from)
date_to = date.fromisoformat(args.date_to)

rows = []
for path in sorted(DECISIONS_DIR.glob("*.yaml")):
    if path.name == "INDEX.yaml":
        continue
    d = yaml.safe_load(path.read_text())["decision"]
    decision_date = d["date"] if isinstance(d["date"], date) else date.fromisoformat(str(d["date"]))
    if not (date_from <= decision_date <= date_to):
        continue
    signatories = ", ".join(
        list(entry.values())[0].split("@")[0]
        for entry in d.get("signatories", [])
    ) or "—"
    rows.append({
        "id": d["id"],
        "summary": d["summary"].strip().rstrip("."),
        "decision": d["decision"],
        "signatories": signatories,
    })

rows.sort(key=lambda r: r["id"])

lines = [
    f"## Decisions logged ({args.date_from} — {args.date_to})",
    "",
    "| ID | Summary | Decision | Signatories |",
    "|---|---|---|---|",
]
for r in rows:
    lines.append(f"| {r['id']} | {r['summary']} | {r['decision']} | {r['signatories']} |")
lines.append("")

out = Path(args.out)
out.parent.mkdir(parents=True, exist_ok=True)
out.write_text("\n".join(lines))
print(out.read_text())
```

```bash
python code/render_preread_table.py --from 2026-10-01 --to 2026-10-31
```

Expected output (the fragment that paste-drops into the October 2026 pre-read):

```markdown
## Decisions logged (2026-10-01 — 2026-10-31)

| ID | Summary | Decision | Signatories |
|---|---|---|---|
| dec.2026-10-09.admit.cc_fr | Admit Common Crawl French subset to the cc_multi.v2 pipeline | admit | alice, bob, carol |
| dec.2026-10-16.filter.min_doc_len | Raise minimum document length from 128 to 192 tokens on cc_multi.v2 | approve | alice |
| dec.2026-10-18.release.cc_multi_v1 | Release cc_multi.v1 for foundation-model-v4 training | release | alice, bob, carol, dan |
```

**Checkpoint:** `results/preread_decisions.md` exists; the table has three rows matching the three YAML files; running with `--from 2026-10-15 --to 2026-10-31` drops the first row (the date filter works).

> **Flip one field to see the wiring.** Add a fourth decision YAML with a date of `2026-11-04` (e.g., a `source_retirement` for `books_v2`) and re-run `build_index.py`; `INDEX.yaml` now has four entries in chronological order. Re-run `render_preread_table.py --from 2026-10-01 --to 2026-10-31` and the new decision is **not** in the October table — the date filter respects the pre-read's monthly window. This is why the pre-read's § 3 is a *generated* artifact, not a hand-typed table: the log is the ground truth.

## Step 5 — What you have at the end

```
lab01-decision-log/
├── decisions/
│   ├── 2026-10-09-admit-cc-fr.yaml
│   ├── 2026-10-16-filter-min-doc-len.yaml
│   ├── 2026-10-18-release-cc-multi-v1.yaml
│   └── INDEX.yaml
├── code/
│   ├── build_index.py
│   └── render_preread_table.py
└── results/
    ├── pip_versions.txt
    └── preread_decisions.md    # paste-ready pre-read § 3 fragment
```

## Discussion

- **The log is the ground truth; the pre-read is a rendering.** Chapter 02 §"Wiring the log to the pre-read" states it directly — if the pre-read's "Decisions logged" table is hand-typed, the wiring is wrong. This lab makes the wiring explicit: one Python script, three decision files, one markdown fragment.
- **The `kind:` vocabulary is finite on purpose.** Chapter 02 §"Common decision kinds" names ten and warns that ad-hoc kinds proliferate and audits suffer. The three kinds used in this lab (`source_admission`, `filter_change`, `slice_release`) are the most frequent ones on a pretraining-corpus pipeline.
- **`signatories:` is a list, not a free-text field.** The render script in Step 4 assumes each entry is a role-keyed dict (`ai-data-engineer: alice@acme`). This structure is what lets the governance analyst at L15 roll up by role across a quarter without re-reading prose. If `signatories:` were free-form text, every roll-up would need regex surgery.
- **Append-only was invisible but load-bearing.** The lab ran once, forward. In the real program you will eventually rescind a decision — the discipline is to write a new `dec.…rescind.…` YAML pointing at the superseded one, not to edit the original file. The index then shows both rows, chronologically. This is what makes the log auditable nine months later when the EU AI Office asks why you admitted `cc_fr`.

## If you want to go further (optional)

- **Add the `kind:` filter to the render script.** `--kind source_admission` shows only source admissions, which is the shape the quarterly data-council report consumes (Chapter 02 §"To the data council (quarterly)"). Add the flag and re-run on a quarter-long window.
- **Wire the `links.inventory_entry:` CI hook sketch.** Chapter 02 §"To the governance analyst (L15)" names the discipline: a decision file with `links.inventory_entry:` fires a CI hook into the analyst's queue. Write the body as a 10-line shell / Python script that reads any new/modified decision YAML, extracts `.links.inventory_entry`, and prints "would notify analyst for INV-AI-114". You are not building the real CI integration; you are stubbing the hook so a reviewer can see the wiring.
- **Author the `rescind.` superseding decision.** Add `decisions/2026-11-01-rescind-filter-min-doc-len.yaml` that rescinds the Step 2 filter change (`kind: policy_change`, `supersedes: dec.2026-10-16.filter.min_doc_len`, a `rationale:` field, and signatories). Re-run `build_index.py`. Both rows appear in the index, chronologically. This is how Chapter 02's append-only discipline shows up in practice — the history is preserved; a reader reconstructs the current state by walking the chain.
- **Slot the fragment into a four-page pre-read skeleton.** Keep the other six sections empty (executive summary, slices shipped, open risk items, incidents, regulatory calendar, asks) and verify the one-screen rule: with your § 3 and a short § 1 executive summary, can a reviewer who reads only those two sections vote on the asks? If not, the executive summary is too long or the asks are not self-contained. Chapter 02 §"What good looks like" is the operative discipline.
