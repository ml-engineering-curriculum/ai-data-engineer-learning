# Lab 03 — Author One Regression Fixture End to End Against a Toy Pipeline Stage

**Estimated duration:** 60 minutes
**Chapter dependency:** [Chapter 08 — Regression fixtures: turning incidents into permanent guards](../08-regression-fixtures.md). Chapter 07 §"A worked example — the Spanish-cell incident" is the scenario the fixture guards against; Chapter 09 §"The alert's job" supplies the monitor-id-to-fixture link the assertion cites.
**Relationship to the exercises:** [Exercise 05](../exercises/exercise-05-regression-fixture-authoring-for-one-pipeline.md) authors a fixture against a **real pipeline stage** you build in `mod-104` or `mod-110`, with the full fixture directory, a corpus-scale minimisation pedigree, and an integration into a production CI workflow. This lab is the **one-fixture-end-to-end sub-skill in isolation**: implement a **deliberately-buggy toy `quality_filter` stage**, write the **minimal 100-row fixture** that reproduces the bug, pin the **four required fixture properties** (minimal / reproducible / pass/fail-checked / CI-gating), prove the fixture **fails** on the buggy stage and **passes** on the fixed stage, and wire the pytest invocation into a one-line `ci.yml` snippet. You stop before authoring a corpus-scale minimisation from a 10 M-row slice, integrating with your org's CI system, or adding the fixture to a real `fixtures/` library — those belong to Exercise 05.

## Objective

By the end of this lab you will have:

1. A `code/quality_filter.py` with **two** implementations of a text-quality filter: `quality_filter_buggy` (uses an English-anchored character-ratio heuristic that over-filters Spanish forum text) and `quality_filter_fixed` (uses a per-language threshold). The two share the same signature so the fixture can swap one for the other.
2. A `fixtures/f.es_forum_text_quality_filter.v1/` directory with the exact Chapter 08 layout: `README.md` (incident narrative), `fixture.yaml` (identity card with pinned determinism axes), `input/documents.parquet` + `input/documents.parquet.sha256` (the minimal 100-row slice — 50 English, 50 Spanish — plus its content-addressed SHA), `reference_outputs/expected.yaml` (the pinned expected pass-rate parity per Chapter 08 §"Determinism"), and `assertions/test_quality_filter.py` (the pytest file with one named assertion that cites the monitor id it guards).
3. A **failing** `pytest` run on the buggy filter (`pytest fixtures/ -v` prints the per-language removal-rate delta exceeding the ±5 pp bound) and a **passing** run on the fixed filter, so you see the fixture do its job in both directions.
4. A one-line `.github/workflows/ci.yml` snippet (textual — not a working GitHub Actions file; the working version lives in Exercise 05) that runs `pytest fixtures/ -v --junit-xml=...` on every PR, so the fixture is **CI-gating** per Chapter 08 §"pytest integration".
5. A `four_properties_check.md` that walks the four Chapter 08 properties — **minimal, reproducible, pass/fail-checked, CI-gating** — one by one and points at the artifact in this lab that satisfies each.

The point: Chapter 08 names four required properties, "all four are required; dropping any one makes the fixture less useful than nothing". This lab turns the list into a working artifact on a slice small enough that every row of the Parquet is auditable by eye.

## Prerequisites

- Python 3.11+ with `pandas>=2.2`, `pyarrow>=16`, `pyyaml>=6`, `pytest>=8`.
- Chapter 08 read — you should be able to recite the four required properties, name the five minimality moves (partition-bisect, delta-debug within a partition, per-document trim, mix in a control, anonymise), and name the three determinism axes (input, dependency, runtime).
- Chapter 07 §"A worked example — the Spanish-cell incident" skimmed — you should recognise the scenario the fixture reproduces (quality filter over-filters Spanish forum text because its heuristic is tuned on English-anchored proxies).
- No external data required; the fixture's 100-row input is generated in Step 3 from a fixed seed.

> **CI note.** The `.github/workflows/ci.yml` snippet in Step 7 is **textual** — it is written down to document the CI-gating property, not to be committed anywhere. Wiring the fixture into your org's real CI system is Exercise 05's job. Chapter 08 §"pytest integration" is the operative reference.

## Step 1 — Scratch directory

```bash
mkdir -p lab03-fixture/{code,fixtures,results}
cd lab03-fixture

python -m venv .venv
source .venv/bin/activate

pip install 'pandas>=2.2' 'pyarrow>=16' 'pyyaml>=6' 'pytest>=8'
pip freeze | grep -iE '^(pandas|pyarrow|pyyaml|pytest)=' > results/pip_versions.txt
```

**Checkpoint:** `results/pip_versions.txt` pins concrete versions for all four packages.

## Step 2 — Write the two `quality_filter` implementations

The buggy filter is a one-line English-anchored heuristic; the fixed filter calibrates per language. Both share the same `(df) -> df` signature so the fixture swaps them transparently.

```python
# code/quality_filter.py
import pandas as pd

def _ascii_ratio(text: str) -> float:
    """Fraction of characters that are 7-bit ASCII. An English-anchored proxy for 'is this clean text?'."""
    if not text:
        return 0.0
    return sum(1 for ch in text if ord(ch) < 128) / len(text)


# Buggy — single global threshold calibrated against English
def quality_filter_buggy(df: pd.DataFrame) -> pd.DataFrame:
    """Keep rows whose ASCII-ratio is >= 0.95.

    This is the English-anchored heuristic from Chapter 07 §"A worked example".
    Mexican-Spanish forum text whose character distribution includes á/é/í/ó/ú/ñ/¿/¡
    drops below 0.95 and is over-filtered.
    """
    return df[df["text"].map(_ascii_ratio) >= 0.95].reset_index(drop=True)


# Fixed — per-language threshold
PER_LANG_THRESHOLDS = {
    "en": 0.95,
    "es": 0.80,  # Spanish text legitimately contains non-ASCII; threshold calibrated against es reference
}

def quality_filter_fixed(df: pd.DataFrame) -> pd.DataFrame:
    """Keep rows whose ASCII-ratio is >= the per-language threshold.

    This is the Chapter 07 fix — a per-language quality threshold calibrated against
    a per-language reference distribution. Spanish text is retained at the same rate
    as English text (within the fixture's ±5 pp parity bound).
    """
    def keep(row):
        threshold = PER_LANG_THRESHOLDS.get(row["language"], 0.95)
        return _ascii_ratio(row["text"]) >= threshold
    return df[df.apply(keep, axis=1)].reset_index(drop=True)
```

**Checkpoint:** `python -c "from code.quality_filter import quality_filter_buggy, quality_filter_fixed; import pandas as pd; df = pd.DataFrame({'language': ['en', 'es'], 'text': ['Hello world', 'Hola mundo con ñ y á']}); print(len(quality_filter_buggy(df)), len(quality_filter_fixed(df)))"` prints `1 2` — the buggy filter keeps English and drops Spanish; the fixed filter keeps both.

## Step 3 — Build the minimal fixture input

The fixture is 100 rows: 50 English, 50 Spanish. The Spanish rows mirror the character distribution a Mexican-Spanish forum feed would produce; the English rows are controls so the assertion has both sides (Chapter 08 §"Minimality" move 4 — mix in a control).

```python
# code/make_fixture_input.py
import hashlib
import pandas as pd
from pathlib import Path

ES_TEMPLATES = [
    "¿Cómo están? Mi día estuvo muy raro, ñoño incluso. Les cuento más tarde.",
    "Hola compañeros, acabo de llegar de la montaña. Hacía un frío increíble.",
    "¡Qué pena contigo! Pensé que iba a lograrlo. Espérame un café y hablamos.",
    "Esta mañana vi al señor López en el mercadillo. Preguntó por ti con cariño.",
    "Último aviso: la reunión se traslada al miércoles. Confirmen porfa.",
]
EN_TEMPLATES = [
    "Hey everyone, just got back from the hike. The weather was pretty brutal.",
    "What a weekend. The show was better than I expected and the food was great.",
    "Final reminder: the meeting is moving to Wednesday. Please confirm.",
    "Saw a coworker at the market this morning. He says hello.",
    "Not sure about this one. I'll sleep on it and let you know tomorrow.",
]

rows = []
for i in range(50):
    rows.append({"doc_id": f"es_{i:03d}", "language": "es", "text": ES_TEMPLATES[i % len(ES_TEMPLATES)]})
    rows.append({"doc_id": f"en_{i:03d}", "language": "en", "text": EN_TEMPLATES[i % len(EN_TEMPLATES)]})

df = pd.DataFrame(rows)
Path("fixtures/f.es_forum_text_quality_filter.v1/input").mkdir(parents=True, exist_ok=True)
pq_path = Path("fixtures/f.es_forum_text_quality_filter.v1/input/documents.parquet")
df.to_parquet(pq_path, index=False)

# Content-address the input per Chapter 08 §"Determinism — the three axes"
sha = hashlib.sha256(pq_path.read_bytes()).hexdigest()
Path(str(pq_path) + ".sha256").write_text(sha + "  documents.parquet\n")

print(f"wrote {len(df)} rows to {pq_path}")
print(f"input sha256: {sha}")
```

```bash
python code/make_fixture_input.py
```

Expected output (shape — exact SHA depends on `pyarrow` version; pin that version in `fixture.yaml` at Step 4):

```
wrote 100 rows to fixtures/f.es_forum_text_quality_filter.v1/input/documents.parquet
input sha256: <64-hex>
```

**Checkpoint:** `fixtures/f.es_forum_text_quality_filter.v1/input/documents.parquet` and `documents.parquet.sha256` exist; `python -c "import pandas as pd; df = pd.read_parquet('fixtures/f.es_forum_text_quality_filter.v1/input/documents.parquet'); print(df.groupby('language').size().to_dict())"` prints `{'en': 50, 'es': 50}`.

> **Minimality pedigree note.** In a real pipeline, this 100-row fixture would be the *output* of a minimisation pedigree — partition-bisect on a 10 M-row slice, delta-debug within the Spanish partition, per-document trim, finally anonymise before committing. Chapter 08 §"Minimality" lists the five moves. The pedigree would be recorded in `incident.yaml` with the original slice SHA. For this lab, the hand-crafted 100 rows play the role of "the fixture after minimisation"; the real minimisation is Exercise 05's job.

## Step 4 — Author `fixture.yaml` (the identity card)

Chapter 08 §"The fixture directory layout" names every field. Fill in the SHAs from Step 3 and the pinned versions from `results/pip_versions.txt`.

```yaml
# fixtures/f.es_forum_text_quality_filter.v1/fixture.yaml
id: f.es_forum_text_quality_filter.v1
version: 1
authored_at: 2026-11-26
author: ai-data-engineer@acme-lab
incident:
  id: INC-lab-2026-11-26-es-balance
  monitor_that_caught_it: m.population.quality_filter_removal_rate_by_language.v1
  version_pin_rejected: cc_en.v3.lab-slice-2026-11-26
pipeline_stage: quality_filter
input_sha256: <paste from Step 3>
expected_output:
  per_language_pass_rate_parity_abs_delta_lte: 0.05   # en vs es removal-rate parity within 5 pp
determinism:
  rng_seed: n/a                                       # the filter is deterministic; no RNG
  pinned_dependencies:
    - package: pandas
      version: <paste from results/pip_versions.txt>
    - package: pyarrow
      version: <paste from results/pip_versions.txt>
    - package: pytest
      version: <paste from results/pip_versions.txt>
on_failure: block_pr
cadence: every_pr
```

**Checkpoint:** `fixtures/f.es_forum_text_quality_filter.v1/fixture.yaml` exists; `python -c "import yaml; print(yaml.safe_load(open('fixtures/f.es_forum_text_quality_filter.v1/fixture.yaml'))['id'])"` prints `f.es_forum_text_quality_filter.v1`; both `input_sha256:` and the three `pinned_dependencies:` version fields have real values, not placeholders.

## Step 5 — Author the one-page incident `README.md`

Chapter 08 §"The incident narrative — writing `README.md`" names the shape. Keep it short and link-rich; the engineer who reads it after a failed CI run four years from now needs the **why**, not the mechanics.

```markdown
# fixture: f.es_forum_text_quality_filter.v1

## Incident

A lab-shaped reproduction of the Chapter 07 §"A worked example — the Spanish-cell incident"
scenario. The slice's subpopulation-balance monitor (`m.population.lang_psi.v1`) fired at
retrain-blocking severity; the Spanish cell had dropped from 2.57% to 0.41% (relative delta
-84%).

## Root cause

The `quality_filter` stage used an ASCII-ratio ≥ 0.95 heuristic — English-anchored. Mexican-
Spanish forum text whose paragraph structure and character distribution includes
á/é/í/ó/ú/ñ/¿/¡ fell below the threshold and was over-filtered. The per-language filter
removal-rate monitor (`m.population.quality_filter_removal_rate_by_language.v1`) showed `es`
removal rate jumped from 0.41 → 0.61 while `en` stayed at 0.18.

## Fix

Replace the single-threshold ASCII-ratio with a **per-language threshold** calibrated
against a per-language reference distribution (`code/quality_filter.py` ::
`quality_filter_fixed`).

## What this fixture guards

100 documents (50 Spanish-forum + 50 English-forum) go through the quality filter. The
assertion is that the **per-language pass-rate parity** between `en` and `es` is within
±5 percentage points.

A future refactor that returns the quality filter to an English-anchored heuristic (whether
by accident or by well-meaning simplification) fails this fixture.

## Primary monitor
`m.population.quality_filter_removal_rate_by_language.v1`

## Related
- `code/quality_filter.py` — the two implementations side by side
- `fixture.yaml` — identity card with pinned determinism
- Chapter 07 §"A worked example — the Spanish-cell incident" — the scenario this fixture reproduces
- Chapter 08 §"Minimality" — the five moves that would be applied in a real pipeline
```

**Checkpoint:** `fixtures/f.es_forum_text_quality_filter.v1/README.md` exists and contains the six Chapter-08-mandated sections (Incident, Root cause, Fix, What this fixture guards, Primary monitor, Related).

## Step 6 — Author the pytest assertion (the pass/fail check)

Chapter 08 §"The assertion" names the discipline: a single named statement about **the observable** the incident was about, with the **monitor id the fixture guards** in the failure message, so the CI log alone is diagnostic.

Create two pytest files. The first targets the **buggy** filter (expected: **fail**); the second targets the **fixed** filter (expected: **pass**). In the real fixture library only the second would live in `assertions/`; the first is in `results/` as a demonstration.

```python
# fixtures/f.es_forum_text_quality_filter.v1/assertions/test_quality_filter.py
import pathlib
import sys

import pandas as pd
import yaml

# Add the lab's code directory to the path so the test can import either implementation.
# In a real repo the pipeline stage is importable as a module; the sys.path mutation here
# is a lab convenience, not a Chapter 08 pattern.
FIXTURE_DIR = pathlib.Path(__file__).resolve().parent.parent
LAB_ROOT = FIXTURE_DIR.parent.parent
sys.path.insert(0, str(LAB_ROOT / "code"))

from quality_filter import quality_filter_fixed  # the fixed implementation

def test_per_language_removal_rate_parity_es_en():
    cfg = yaml.safe_load((FIXTURE_DIR / "fixture.yaml").read_text())
    bound = cfg["expected_output"]["per_language_pass_rate_parity_abs_delta_lte"]

    docs = pd.read_parquet(FIXTURE_DIR / "input" / "documents.parquet")
    filtered = quality_filter_fixed(docs)

    per_lang_in  = docs.groupby("language").size()
    per_lang_out = filtered.groupby("language").size().reindex(per_lang_in.index, fill_value=0)
    per_lang_pass_rate = (per_lang_out / per_lang_in).to_dict()

    en_rate = per_lang_pass_rate["en"]
    es_rate = per_lang_pass_rate["es"]
    delta = abs(en_rate - es_rate)

    assert delta <= bound, (
        f"per-language pass-rate parity broken: "
        f"en={en_rate:.3f} vs es={es_rate:.3f}, delta={delta:.3f} > {bound} "
        f"(monitor m.population.quality_filter_removal_rate_by_language.v1 would fire)"
    )
```

```bash
pytest fixtures/ -v
```

Expected output (pass):

```
collected 1 item

fixtures/f.es_forum_text_quality_filter.v1/assertions/test_quality_filter.py::test_per_language_removal_rate_parity_es_en PASSED  [100%]

============================== 1 passed in 0.NNs ===============================
```

Now **swap to the buggy filter** to prove the fixture catches the regression. Edit the pytest file to `from quality_filter import quality_filter_buggy as quality_filter_fixed` (temporarily; revert after this step) and re-run:

```bash
pytest fixtures/ -v | tee results/pytest_buggy.txt
```

Expected output (fail):

```
collected 1 item

fixtures/f.es_forum_text_quality_filter.v1/assertions/test_quality_filter.py::test_per_language_removal_rate_parity_es_en FAILED  [100%]

===== FAILURES =====
...
AssertionError: per-language pass-rate parity broken: en=1.000 vs es=0.000, delta=1.000 > 0.05
(monitor m.population.quality_filter_removal_rate_by_language.v1 would fire)
```

The exact pass rates may differ slightly (the ASCII templates are short) but the direction is clear: English passes at 100%, Spanish at 0%, delta 1.0, which exceeds the 0.05 bound by two orders of magnitude.

Revert the test file to `from quality_filter import quality_filter_fixed` before Step 7.

**Checkpoint:** On the fixed filter `pytest fixtures/ -v` exits 0 with `1 passed`; on the buggy filter `results/pytest_buggy.txt` shows `1 failed` and the failure message names both the pass-rate numbers **and** the monitor id (`m.population.quality_filter_removal_rate_by_language.v1`).

## Step 7 — Document the CI-gating property

Chapter 08 §"pytest integration" names the CI integration as one line. Write the snippet into `results/ci.yml.snippet` — it is a textual artifact, not a working workflow file.

```yaml
# results/ci.yml.snippet — illustrative; not committed to any real workflow
#
# .github/workflows/ci.yml (fragment)
jobs:
  fixtures:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: '3.11'
      - run: pip install -r requirements.txt   # the versions pinned in fixture.yaml::pinned_dependencies
      - name: Run regression fixtures
        run: pytest fixtures/ -v --junit-xml=junit/fixtures.xml
      - name: Upload JUnit
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: junit-fixtures
          path: junit/fixtures.xml
```

Three operational notes (verbatim from Chapter 08 §"pytest integration"):

- **Fail-fast is wrong here.** Run *all* fixtures (`pytest fixtures/ -v`) to collect every failure. A broken refactor often breaks multiple fixtures; the engineer needs the full list.
- **Mark fixtures slow if they are.** Fixtures that touch GPU / large models get `@pytest.mark.slow` and run only on PRs that touch their stage. This fixture is not slow — no marker.
- **Record fixture IDs in the test output.** JUnit XML emitted by pytest carries the test id; the CI job can route a failing fixture to the responsible area (quality filter, dedup, PII).

**Checkpoint:** `results/ci.yml.snippet` exists; it names the three Chapter 08 operational concerns (no fail-fast, slow marker, JUnit XML).

## Step 8 — Walk the four properties and record where each one lives

Chapter 08 §"What a regression fixture is (and isn't)" names the four properties. Write `results/four_properties_check.md`, one row per property, pointing at the artifact in this lab that satisfies it.

```markdown
## Chapter 08 four-property check — f.es_forum_text_quality_filter.v1

| # | Property       | Satisfied by | Evidence |
|---|---------------|--------------|----------|
| 1 | Minimal        | `fixtures/.../input/documents.parquet` is 100 rows (50 en + 50 es). | `python -c "import pandas as pd; print(len(pd.read_parquet('fixtures/f.es_forum_text_quality_filter.v1/input/documents.parquet')))"` prints `100`. In a real pipeline the 100 rows would be the *output* of the five Chapter 08 §"Minimality" moves on a 10 M-row slice (partition-bisect → delta-debug → per-document trim → mix in a control → anonymise). The 50/50 split is the "mix in a control" move. |
| 2 | Reproducible   | `fixture.yaml::input_sha256` content-addresses the input; `fixture.yaml::pinned_dependencies` names exact pandas / pyarrow / pytest versions. | `sha256sum fixtures/.../input/documents.parquet` matches the YAML's `input_sha256` field. Changing the input is a version bump; changing a dependency is a version bump. |
| 3 | Pass/fail-checked | `assertions/test_quality_filter.py` asserts `delta <= bound` where `bound` reads from `fixture.yaml::expected_output::per_language_pass_rate_parity_abs_delta_lte`. | On the fixed filter: `pytest fixtures/ -v` exits 0, `1 passed`. On the buggy filter: `pytest fixtures/ -v` exits non-zero, `1 failed`, with the monitor id named in the failure message. |
| 4 | CI-gating      | `results/ci.yml.snippet` wires `pytest fixtures/ -v --junit-xml=...` to run on every PR. | A failing fixture **blocks merge** (not "shows a warning"). This is the Chapter 08 §"pytest integration" shape. The lab's snippet is textual; Exercise 05 wires it into the real workflow. |

### What this lab stops before

- **Corpus-scale minimisation.** The 100-row input is hand-crafted; the real minimisation pedigree (five moves on a 10 M-row slice, with the pedigree recorded in `incident.yaml`) is Exercise 05's job.
- **Integration with the org's real CI system.** `results/ci.yml.snippet` is illustrative; it does not run anywhere.
- **Adding this fixture to a real `fixtures/` library.** The fixture lives in the lab scratch directory; promoting it to a project's `fixtures/` directory (with the SHA chain back to a real version-pin from Chapter 09) is Exercise 05's acceptance criterion.

### What this lab does prove

- A fixture that satisfies all four Chapter 08 properties **catches a reintroduction of the bug on every PR**. Running the lab against the buggy filter emits a failure message that names the monitor id, the pass rates, and the parity bound — enough for a reviewer to triage from the CI log alone, four years from now.
```

**Checkpoint:** `results/four_properties_check.md` exists, has one row per property, and the "Evidence" column points at a real artifact in the lab (`fixture.yaml`, `input/documents.parquet`, `assertions/test_quality_filter.py`, `results/ci.yml.snippet`).

## Step 9 — What you have at the end

```
lab03-fixture/
├── code/
│   ├── quality_filter.py            # buggy + fixed implementations
│   └── make_fixture_input.py        # seeded 100-row fixture generator
├── fixtures/
│   └── f.es_forum_text_quality_filter.v1/
│       ├── README.md                # one-page incident narrative
│       ├── fixture.yaml             # identity card + pinned determinism
│       ├── input/
│       │   ├── documents.parquet    # 50 en + 50 es
│       │   └── documents.parquet.sha256
│       └── assertions/
│           └── test_quality_filter.py
└── results/
    ├── pip_versions.txt
    ├── pytest_buggy.txt             # the failure demo
    ├── ci.yml.snippet               # textual CI wiring
    └── four_properties_check.md     # per-property evidence table
```

## Discussion

- **The assertion is the point.** The temptation is to assert "the pipeline runs without error". Chapter 08 §"The assertion" is explicit: not `assert pipeline()`; a *named observable* with the monitor id it guards in the failure message. The assertion in this lab is one line; the failure message is three lines. The ratio is correct.
- **Determinism is enforced on three axes.** Chapter 08 §"Determinism — the three axes" names input / dependency / runtime pinning. This lab pins input (SHA in `fixture.yaml`), dependencies (versions in `fixture.yaml`), and runtime (the filter is deterministic — no RNG). A stage that uses a model artefact would also pin the model SHA in `fixture.yaml`; this lab does not have one.
- **Fixtures do not expire.** When the `quality_filter` stage is deleted (say, replaced by a learned classifier in a future refactor), the fixture is **annotated `retired:`**, not deleted. The incident narrative is institutional memory; the engineer four refactors later should still be able to read why this bug was non-obvious the first time.
- **The fixture library is the cumulative asset.** One fixture guards one observable. The second you write guards another. The library grows one incident at a time and, by Chapter 08 §"The fixture library as a cumulative asset", becomes the pipeline's historical failure surface in executable form. This lab is the first fixture; the library is what the pipeline owner carries across their tenure.

## If you want to go further (optional)

- **Add a second fixture against the same stage.** Write `f.quality_filter_newline_regression.v1` — a fixture that catches a different hypothetical bug (e.g. the filter fails on documents whose paragraphs are separated by `\r\n` instead of `\n`). Observe that fixtures compose: `pytest fixtures/ -v` now runs both and the CI log tells you which stage regressed.
- **Add a `reference_outputs/` directory.** Chapter 08 §"The fixture directory layout" includes `reference_outputs/expected.parquet` + its SHA. For deterministic filters this is strict — the filter's output must be **byte-identical** to the pinned expected output. The gentler-assertion pattern this lab uses is an alternative when byte-identity is brittle; add the strict pattern as a second test and observe the trade-off.
- **Add the `incident.yaml` machine-readable record.** Chapter 08 §"Minimality — how to shrink a slice" names `incident.yaml` as the place the minimisation pedigree lives (original slice SHA, partition path, minimisation seed). Author it as a sibling to `fixture.yaml`; populate it with a hand-authored pedigree even though the input here was hand-crafted — this is the discipline a real minimisation would follow.
- **Measure the "it fails cleanly" property.** A fixture that fails intermittently is worse than nothing (Chapter 08 §"Determinism" opens with this). Re-run `pytest fixtures/ -v` 20 times in a row (`for i in {1..20}; do pytest fixtures/ -v; done`) and confirm every run has the same outcome. If one run flakes, the fixture is non-deterministic and must be fixed before CI-gating.
- **Author the §9 "alert payload" the monitor would emit.** Chapter 09 §"The alert's job" names the shape. Hand-author the YAML alert payload the production monitor would emit if it fired against this fixture's input — `monitor_id`, `slice_version_pin`, `measured_value`, `threshold`, `severity`, `evidence_artifacts`, `recommended_actions`. Observe that the fixture's assertion message already contains most of the diagnostic payload the alert would carry; the §9 shape is the production envelope.
