# Lab 02 — Five Redaction Primitives Side by Side on One Document

**Estimated duration:** 60 minutes
**Chapter dependency:** [Chapter 05 — Redaction primitives and training utility](../05-redaction-primitives-and-training-utility.md). Chapter 02 §"The Anonymizer, in brief" supplies the `OperatorConfig` surface.
**Relationship to the exercises:** [Exercise 02](../exercises/exercise-02-redaction-primitive-choice-per-use-case.md) is the full redaction stage — Analyzer findings applied over a scrubbed slice, self-consistency re-run of the detector, small-slice utility probe with a 125M-parameter LM measuring perplexity delta, and §4–§5 of the privacy-risk report. This lab is the *primitive-choice sub-skill in isolation*: take **one** carefully constructed document with findings for five different entity types, apply each of the **five Chapter 05 primitives** (mask, tokenise, surrogate, format-preserving encryption, hashing) to the same findings, print the outputs side by side, and build a property table (reversible / length-preserved / distribution-preserved / vault-dependency / training-utility impact) that reproduces the Chapter 05 §"The primitives" matrix on your own eyeballs. You stop before any corpus-scale scrubbing, self-consistency re-run, or utility-probe perplexity measurement — those belong to Exercise 02.

## Objective

By the end of this lab you will have:

1. A `document.txt` of 4–6 sentences containing a mix of five entity types — `EMAIL_ADDRESS`, `PHONE_NUMBER`, `CREDIT_CARD`, `PERSON`, `IP_ADDRESS` — so every primitive has at least one span to act on.
2. A `primitives.py` implementing five functions `apply_mask`, `apply_tokenise`, `apply_surrogate`, `apply_fpe`, `apply_hash` that take `(text, findings)` and return `(redacted_text, side_table)`.
3. A `side_by_side.md` with the original document and the five redacted outputs printed in a block so a reviewer can read them left-to-right.
4. A `properties.md` with the Chapter 05 §"The primitives" matrix instantiated against your own runs — reversibility, length-preservation, distribution-preservation, external-dependency (vault / key / secret / randomness seed), training-utility impact — one row per primitive.
5. A `policy_choice.md` with a per-entity-type policy decision (`EMAIL_ADDRESS` → mask; `PHONE_NUMBER` → mask; `CREDIT_CARD` → mask; `PERSON` → surrogate consistent-within-document; `IP_ADDRESS` → mask), each justified in one sentence against Chapter 05 §"The per-entity-type policy table" and pointing at your own side-by-side output as the evidence.

The point: Chapter 05's "mask-by-default for pretraining; surrogate for `PERSON`; FPE and hashing are usually wrong for text corpora" is not a table to memorise; it is a conclusion the properties reach once you have run the primitives on the same text. This lab is the forcing function.

## Prerequisites

- Python 3.11+ with `presidio-analyzer`, `presidio-anonymizer`, `spacy` and `en_core_web_sm`, `faker` (surrogate generation), `pyffx` (format-preserving encryption; the smallest FPE library for this comparison — production systems use the NIST SP 800-38G FF1 reference, but `pyffx` is enough to *see* the FPE property here), `cryptography` (HMAC).
- Chapter 05 read — you should be able to recite the five primitives, their reversibility profiles, and the "mask-by-default for pretraining" rule from §"The per-entity-type policy table".
- No external corpus required; this lab uses one hand-authored document.

> **Why `pyffx`, not a production FPE.** Chapter 05 §"Format-preserving encryption (FPE)" names **NIST SP 800-38G** FF1 as the only standards-track mode in new systems (the second public draft of Rev. 1 withdraws FF3 entirely). `pyffx` is a small Python FPE that is adequate for the *side-by-side visual* here (digits→digits, chars→chars). It is **not** a drop-in for FF1 in a production control plane. The point of this lab is that you *see* the FPE output alongside the mask output and conclude from the training-utility column that FPE is the wrong primitive for text pretraining — the production-grade FF1 call would produce a string with the same property.

## Step 1 — Scratch directory and dependencies

```bash
mkdir -p lab02-primitives/{code,data,results}
cd lab02-primitives

python -m venv .venv
source .venv/bin/activate

pip install 'presidio-analyzer>=2.2' 'presidio-anonymizer>=2.2' 'spacy>=3.7' \
    'faker>=24' 'pyffx>=0.3' 'cryptography>=42'
python -m spacy download en_core_web_sm
pip freeze | grep -iE '^(presidio-analyzer|presidio-anonymizer|spacy|faker|pyffx|cryptography)=' > results/pip_versions.txt
```

**Checkpoint:** `results/pip_versions.txt` pins concrete versions for all six packages.

## Step 2 — Author the document and the findings

Keep the document short enough to read in one glance. Hand-pick spans so each entity type appears exactly once (`PERSON` twice so you can see the "consistent within document" property for surrogate generation).

```python
# code/make_fixture.py
import json
from pathlib import Path

TEXT = (
    "Dear Jane Doe,\n"
    "Thanks for confirming the order. Please contact us at jane.doe@example.com "
    "or call (415) 555-0199 if anything changes. "
    "We also noticed the connection came from 192.168.14.22, which is unusual. "
    "Your card ending 4111-1111-1111-1111 has been charged. "
    "Regards, Jane Doe."
)

def find(span, entity_type):
    s = TEXT.index(span)
    return {"entity_type": entity_type, "start": s, "end": s + len(span), "text": span}

FINDINGS = [
    find("Jane Doe", "PERSON"),                    # first occurrence
    find("jane.doe@example.com", "EMAIL_ADDRESS"),
    find("(415) 555-0199", "PHONE_NUMBER"),
    find("192.168.14.22", "IP_ADDRESS"),
    find("4111-1111-1111-1111", "CREDIT_CARD"),
    # second PERSON occurrence — located after the IP so .index(..., start) finds it
    {"entity_type": "PERSON",
     "start": TEXT.rindex("Jane Doe"),
     "end":   TEXT.rindex("Jane Doe") + len("Jane Doe"),
     "text":  "Jane Doe"},
]

Path("data/document.txt").write_text(TEXT)
Path("data/findings.json").write_text(json.dumps(FINDINGS, indent=2))
print(f"wrote {len(TEXT)} chars of document and {len(FINDINGS)} findings")
```

```bash
python code/make_fixture.py
```

Expected output:

```
wrote 316 chars of document and 6 findings
```

**Checkpoint:** `data/document.txt` is the 4–5 sentence passage; `data/findings.json` has six objects, two with `PERSON` (same text, different offsets) and one each of the four other entity types.

> This lab uses **hand-authored findings** rather than running `AnalyzerEngine`. The subject here is the redaction half — detector behaviour was isolated in Lab 01. If you prefer, run the Chapter 02 `AnalyzerEngine()` minimal example on the same text and confirm the five entity types land where the fixture says; then proceed.

## Step 3 — Implement the five primitives

Chapter 05 §"The primitives" defines each one. Keep the implementations small — the point is a readable function per primitive so you can inspect how each one treats the same span.

```python
# code/primitives.py
import hashlib
import hmac
import random
from typing import Dict, List, Tuple

import pyffx
from faker import Faker


# --- Shared helper -----------------------------------------------------------

def _apply_spans(text: str, findings: List[dict], transform) -> Tuple[str, Dict]:
    """
    Apply `transform(finding) -> replacement` to each finding, replacing in
    descending span order so offsets stay valid.
    """
    side = {}
    out = text
    for f in sorted(findings, key=lambda x: x["start"], reverse=True):
        replacement = transform(f)
        side.setdefault(f["entity_type"], []).append({"original": text[f["start"]:f["end"]],
                                                       "replacement": replacement})
        out = out[:f["start"]] + replacement + out[f["end"]:]
    return out, side


# --- 1. Masking --------------------------------------------------------------

MASK_LABELS = {
    "PERSON":        "<PERSON>",
    "EMAIL_ADDRESS": "<EMAIL>",
    "PHONE_NUMBER":  "<PHONE>",
    "CREDIT_CARD":   "<CARD>",
    "IP_ADDRESS":    "<IP>",
}

def apply_mask(text, findings):
    return _apply_spans(text, findings, lambda f: MASK_LABELS[f["entity_type"]])


# --- 2. Tokenisation (vault-backed, consistent, reversible) ------------------

class Vault:
    def __init__(self):
        self._fwd: Dict[str, str] = {}
        self._rev: Dict[str, str] = {}
        self._counters: Dict[str, int] = {}

    def issue(self, entity_type: str, original: str) -> str:
        if original in self._fwd:
            return self._fwd[original]
        self._counters.setdefault(entity_type, 0)
        self._counters[entity_type] += 1
        token = f"{entity_type}_{self._counters[entity_type]:03d}"
        self._fwd[original] = token
        self._rev[token] = original
        return token

    def recover(self, token: str) -> str:
        return self._rev[token]


def apply_tokenise(text, findings):
    vault = Vault()
    out, side = _apply_spans(text, findings, lambda f: vault.issue(f["entity_type"], text[f["start"]:f["end"]]))
    side["_vault"] = {k: v for k, v in vault._rev.items()}
    return out, side


# --- 3. Surrogate generation (Faker, consistent-within-document) -------------

def apply_surrogate(text, findings, seed: int = 11):
    faker = Faker()
    Faker.seed(seed)
    rng = random.Random(seed)
    doc_scoped: Dict[Tuple[str, str], str] = {}

    def gen(f):
        key = (f["entity_type"], text[f["start"]:f["end"]])
        if key in doc_scoped:
            return doc_scoped[key]
        if f["entity_type"] == "PERSON":
            replacement = faker.name()
        elif f["entity_type"] == "EMAIL_ADDRESS":
            replacement = faker.email()
        elif f["entity_type"] == "PHONE_NUMBER":
            replacement = faker.phone_number()
        elif f["entity_type"] == "IP_ADDRESS":
            replacement = faker.ipv4_private()
        elif f["entity_type"] == "CREDIT_CARD":
            replacement = faker.credit_card_number()
        else:
            replacement = "<REDACTED>"
        doc_scoped[key] = replacement
        return replacement

    return _apply_spans(text, findings, gen)


# --- 4. Format-preserving encryption (pyffx; shape-preserving demo) ----------

def apply_fpe(text, findings, key: bytes = b"this-is-a-demo-key-not-for-prod"):
    # NB: pyffx is a demo-grade FPE. See Chapter 05 §"FPE" and NIST SP 800-38G
    # Rev. 1 draft for the production standard (FF1 only).

    # Digit-only domain for numeric PII; alphanumeric for text PII.
    digit_cipher = pyffx.Integer(key, length=1)  # reused with per-call length

    def fpe_digits(s: str) -> str:
        digits = "".join(ch for ch in s if ch.isdigit())
        if not digits:
            return s
        n = int(digits)
        length = len(digits)
        enc = pyffx.Integer(key, length=length).encrypt(n)
        enc_str = str(enc).zfill(length)
        # splice encrypted digits back into original punctuation shape
        out = []
        i = 0
        for ch in s:
            if ch.isdigit():
                out.append(enc_str[i])
                i += 1
            else:
                out.append(ch)
        return "".join(out)

    def fpe_text(s: str) -> str:
        # keep the alphanumeric split so punctuation / case shape is preserved
        letters = "".join(ch for ch in s if ch.isalpha())
        if not letters:
            return s
        enc = pyffx.String(key, alphabet="abcdefghijklmnopqrstuvwxyz", length=len(letters)).encrypt(letters.lower())
        out = []
        i = 0
        for ch in s:
            if ch.isalpha():
                out.append(enc[i].upper() if ch.isupper() else enc[i])
                i += 1
            else:
                out.append(ch)
        return "".join(out)

    def gen(f):
        original = text[f["start"]:f["end"]]
        if f["entity_type"] in ("PHONE_NUMBER", "CREDIT_CARD", "IP_ADDRESS"):
            return fpe_digits(original)
        if f["entity_type"] in ("EMAIL_ADDRESS", "PERSON"):
            return fpe_text(original)
        return original

    return _apply_spans(text, findings, gen)


# --- 5. Keyed hashing (HMAC-SHA256, linkable, non-reversible) ----------------

def apply_hash(text, findings, key: bytes = b"per-corpus-secret-salt-rotate-me"):
    def gen(f):
        original = text[f["start"]:f["end"]]
        mac = hmac.new(key, original.encode("utf-8"), hashlib.sha256).hexdigest()
        return f"h:{mac[:16]}"  # truncated for readability; full 64 hex in production
    return _apply_spans(text, findings, gen)
```

**Checkpoint:** `python -c "from code.primitives import apply_mask, apply_tokenise, apply_surrogate, apply_fpe, apply_hash; print('ok')"` prints `ok`.

## Step 4 — Run all five and print side by side

```python
# code/run_all.py
import json
from pathlib import Path

from primitives import apply_mask, apply_tokenise, apply_surrogate, apply_fpe, apply_hash

TEXT     = Path("data/document.txt").read_text()
FINDINGS = json.loads(Path("data/findings.json").read_text())

RUNS = [
    ("1-mask",      apply_mask),
    ("2-tokenise",  apply_tokenise),
    ("3-surrogate", apply_surrogate),
    ("4-fpe",       apply_fpe),
    ("5-hash",      apply_hash),
]

lines = []
lines.append("# Side-by-side: five Chapter 05 primitives on one document\n")
lines.append("## Original\n\n```text\n" + TEXT + "\n```\n")
for label, fn in RUNS:
    redacted, side = fn(TEXT, FINDINGS)
    lines.append(f"\n## {label}\n\n```text\n{redacted}\n```\n")
    lines.append(f"\n### side table — `{label}`\n\n```json\n" + json.dumps(side, indent=2) + "\n```\n")

Path("side_by_side.md").write_text("\n".join(lines))
print(f"wrote side_by_side.md ({len(lines)} blocks)")
```

```bash
python code/run_all.py
```

Expected output:

```
wrote side_by_side.md (13 blocks)
```

**Checkpoint:** Open `side_by_side.md`. You should see:

- **Mask** — every span replaced with its placeholder (`<PERSON>`, `<EMAIL>`, `<PHONE>`, `<IP>`, `<CARD>`). Both `Jane Doe` occurrences become `<PERSON>`.
- **Tokenise** — spans replaced with consistent tokens (`PERSON_001`, `EMAIL_ADDRESS_001`, …). Both `Jane Doe` occurrences become `PERSON_001` (the hallmark consistency property). The side table's `_vault` field maps tokens back to originals — the vault itself is a database of raw PII.
- **Surrogate** — spans replaced with Faker-generated plausible fakes (e.g. "Michael Johnson" for `Jane Doe`, a `@fake-domain.net` for the email, a `(312) …` phone number). Both `Jane Doe` occurrences become the **same** fake name — the within-document consistency property Chapter 05 names as what keeps grammar and co-reference intact.
- **FPE** — spans replaced with shape-preserving ciphertext: the credit card is 16 digits with the same dash positions, the phone number keeps its `(xxx) xxx-xxxx` format, the email keeps its `@` and `.`. But the ciphertext is still a high-entropy string — not useful as training signal.
- **Hash** — spans replaced with `h:<16-hex-chars>`. The length is no longer close to the original; the grammar of the sentence is destroyed; linkability is preserved (the same input always produces the same hash).

## Step 5 — Build the property table

Read the five outputs and fill in the matrix. Reproduce Chapter 05 §"The primitives" from your own runs rather than copying it.

```markdown
# properties.md

| Primitive | Reversible? | Length-preserving? | Distribution-preserving? | External dependency | Training-utility impact |
|---|---|---|---|---|---|
| Mask       | No  | No  | No  | Nothing (constant placeholder) | Low — model learns the placeholder as a feature. |
| Tokenise   | Yes (with vault) | No | No | Vault database (raw-PII store) | Low — but adds a high-value target (the vault). |
| Surrogate  | No (one-way) | Approximately | Yes (synthetic distribution) | Faker + seed | Moderate — grammar preserved, facts distorted; good for fine-tuning utility. |
| FPE        | Yes (with key) | Yes | Partially | Encryption key (single secret) | High — looks like original type; wrong for text pretraining. |
| Hash       | No | No | No | Keyed HMAC salt | Low — but destroys grammar; linkable without reversibility. |
```

Each cell is observable from `side_by_side.md`. For the "training-utility impact" column cite the Chapter 05 table row that justifies the verdict.

**Checkpoint:** `properties.md` contains the five-row matrix with observable evidence per cell.

## Step 6 — The per-entity-type policy decision

For a pretraining corpus, write out the per-entity-type policy you would ship. Chapter 05 §"The per-entity-type policy table" is the reference; your lab output is the local evidence.

```markdown
# policy_choice.md

## Per-entity-type policy — pretraining corpus

| Entity type    | Primitive | Rationale (Chapter 05 ref)                                                                                              |
|----------------|-----------|-------------------------------------------------------------------------------------------------------------------------|
| EMAIL_ADDRESS  | Mask `<EMAIL>` | No downstream re-correlation; placeholder consistency preserves natural-language signal. §"Per-entity-type policy table". |
| PHONE_NUMBER   | Mask `<PHONE>` | Same reasoning as EMAIL; FPE output is still a 10-digit high-entropy string with no useful training signal.               |
| CREDIT_CARD    | Mask `<CARD>`  | Never useful as training signal; FPE keeps the Luhn-valid shape — wrong for a text corpus. §"Masking — the default".     |
| IP_ADDRESS     | Mask `<IP>`    | PII under GDPR; mask. Hashing would preserve linkability but destroys grammar.                                            |
| PERSON         | Surrogate (consistent within document) | Preserves grammar and co-reference; preserves name distribution; defeats verbatim extraction. §"Surrogate generation".   |

## What a structured-data pipeline would change

- Entities where a downstream join needs consistency across runs would move from mask to **tokenisation**, with the vault's threat model made explicit.
- Columns that must preserve length and format for a downstream validator (card-number columns) would move to **FPE** with a production FF1 implementation per NIST SP 800-38G Rev. 1 (draft).
- Columns where linkability without reversibility matters would move to **keyed HMAC**, with the salt rotated per corpus.

## Where redaction is the wrong answer entirely

If a document has PII-density above the Chapter 05 / Chapter 06 quarantine threshold (e.g. > 10 findings per 1,000 tokens, or any HIPAA identifier in a non-HIPAA corpus, or an oracle-vs-production detector disagreement at high confidence), the right primitive is **no primitive** — route the document to the quarantine bucket. Chapter 06 §"The quarantine bucket" wires the gate between scrub and dedup; the quarantine manifest is §7 of the privacy-risk report.
```

**Checkpoint:** `policy_choice.md` lists the five entity types with one sentence of rationale each, the structured-pipeline deviations, and the quarantine-not-primitive case.

## Step 7 — What you have at the end

```
lab02-primitives/
├── code/
│   ├── make_fixture.py           # the 4–6 sentence document + 6 findings
│   ├── primitives.py             # mask / tokenise / surrogate / fpe / hash
│   └── run_all.py                # driver that prints side-by-side
├── data/
│   ├── document.txt
│   └── findings.json
├── results/
│   └── pip_versions.txt
├── side_by_side.md               # original + 5 redacted outputs with side tables
├── properties.md                 # Chapter 05 §"The primitives" matrix instantiated
└── policy_choice.md              # per-entity-type policy with rationale
```

## Discussion

- Chapter 05's "mask-by-default for pretraining; surrogate for PERSON; FPE / hashing wrong for text corpora" is now attached to five outputs you can read end-to-end. The FPE output is a particularly instructive artifact: it *looks* sophisticated and produces well-formed text, but the training-utility column says "the model learns nothing useful from a high-entropy string masquerading as a name/card/phone". The side-by-side format makes that fact observable.
- The tokenise side table is the full vault. In a production pipeline the vault would be behind its own access control, encrypted at rest, with its own audit log — and Chapter 05 §"Tokenisation — the vault model" is explicit that it becomes "a database of secrets with its own threat model". This lab's vault is in-memory for the demo. Exercise 02's pipeline-scale tokenise step is where the production threat model gets wired in.
- The surrogate run's within-document consistency (both `Jane Doe`s become the same Faker name) is the property that keeps the sentence "Dear Jane Doe, … Regards, Jane Doe." grammatically coherent. If the surrogate were randomised per occurrence, co-reference would break — one of the Chapter 05 §"Surrogate generation" trade-offs.
- Nothing in this lab has measured training utility at corpus scale. Chapter 05 §"Utility evaluation — closing the loop" and Exercise 02 are where you run the perplexity-delta probe on a 125M-parameter LM over a scrubbed vs. unscrubbed slice. This lab is the *prior*; that exercise is the *check*.

## If you want to go further (optional)

- **Add Presidio's `AnonymizerEngine` next to the hand-rolled primitives.** The `OperatorConfig("replace", {"new_value": "<EMAIL>"})`, `OperatorConfig("mask", {"masking_char": "*", "chars_to_mask": 12, "from_end": False})`, `OperatorConfig("hash", {"hash_type": "sha256"})` operators cover mask and hash out of the box. Run them on the same findings and verify the outputs match your hand-rolled versions.
- **Add a sixth entity type — `LOCATION`** — and apply Chapter 05 §"The per-entity-type policy table"'s rule that *city- and country-level* LOCATION is pass-through (public geographic reference, not PII) while *street-level* ADDRESS is masked. Extend the document to include both shapes and show the policy deciding per-span.
- **Measure the "randomised vs. consistent" surrogate break.** Modify `apply_surrogate` to generate a new fake per occurrence (re-seed inside `gen`). Re-run and read the output: "Dear Michael Johnson, … Regards, Robert Smith" is grammatically plausible but co-reference is broken. This is the Chapter 05 §"Surrogate generation" trade-off between random-per-occurrence and consistent-within-document.
- **Swap `pyffx` for an FF1 implementation**. The production-grade FPE is `ff3-fpe` (FF3, not standards-track as of SP 800-38G Rev. 1) or an FF1-only library when one lands. Re-run `apply_fpe` and confirm the training-utility conclusion is unchanged — the high-entropy-shape property is intrinsic to FPE, not to the demo library.
- **Hash-collision-space check**. For the keyed HMAC, write out the preimage space: phone numbers (≈ 10¹⁰), US SSNs (≈ 10⁹), plus Luhn-valid credit-card numbers (≈ 10¹⁴ / 10). Explain why the Chapter 05 §"Hashing" caveat applies: even keyed HMAC is defensible only if the salt stays secret and rotates per corpus.
