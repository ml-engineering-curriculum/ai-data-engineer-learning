# Lab 03 — Compute a Training-Mix SHA and Render the Model-Card § 6.1 Fragment

**Estimated duration:** 50 minutes
**Chapter dependency:** [Chapter 08 — The Model-Card Data Slice and the System-Card Dataset Slice](../08-model-card-and-system-card-data-slices.md) (the three SHAs that key a model-card contribution, the § 6.1 Pretraining Data fragment shape, the hand-off pattern and the corrigendum discipline). [Chapter 06 — Meta Data Cards and Llama-Style Disclosure](../06-meta-data-cards-and-llama-style-disclosure.md) (the source-class composition table the fragment inherits from).
**Relationship to the exercises:** [Exercise 04](../exercises/exercise-04-model-card-data-slice-authoring.md) is the full **model-card data slice and system-card dataset slice authoring** — Sections 5 / 6 / 8 of the model card and Section 4 of the system card, every sub-section populated, every cross-reference wired. This lab is the **training-mix-SHA + § 6.1 fragment sub-skill in isolation**: given four per-slice SHAs and token counts, build a manifest, compute the training-mix SHA deterministically, render the model-card § 6.1 Pretraining Data markdown fragment with the SHA pinned in, and simulate the corrigendum discipline when a per-slice SHA changes. You stop before authoring § 5, § 6.2 SFT, § 6.3 RLHF, § 8, the system-card § 4, the operational data flows paragraph, and the change log — those belong to Exercise 04.

## Objective

By the end of this lab you will have:

1. A `training_mix_manifest.yaml` that lists four per-slice contributions to the `foundation-model-v4` training mix — one web-text slice, one licensed slice, one code slice, one synthetic slice — each with `id`, `version`, `sha256`, `tokens_effective`, `licence_posture`, and `cutoff`. The manifest is the authoring input for the mix.
2. A `mix_sha.py` script that reads the manifest, serialises the slices into a stable canonical form (sorted by `id`, with the four fields that key the mix), and computes `training_mix_sha256 = sha256(canonical_bytes)`. Deterministic: the same manifest produces the same SHA every run.
3. A `render_fragment.py` script that consumes the manifest + the mix SHA and renders the model-card § 6.1 Pretraining Data markdown fragment — the exact shape Chapter 08 §"T-4 weeks: the draft contribution" shows, with the source-class table, the preprocessing paragraph, and the snapshot identifier line filled in.
4. A simulation of the corrigendum discipline: bump one per-slice SHA (as if the slice had been patched post-release), re-run both scripts, observe the training-mix SHA change, re-render the fragment, and note that the authoring discipline is to *re-render from the updated manifest*, not to edit the fragment text directly.

The point: Chapter 08 names the training-mix SHA as a **new object** the data engineer assembles at release time — not a sum or an average of per-slice SHAs, and not something that falls out automatically from the dataset cards. The SHA is a deterministic function of the composition manifest; the fragment is a rendering of the manifest + the SHA. This lab walks the composition → SHA → fragment loop once, end to end, and then flips one input to see the corrigendum discipline in miniature.

## Prerequisites

- Python 3.11+ with `pyyaml>=6`. Nothing else.
- Chapter 08 read — you should be able to name the three SHAs that key a model-card contribution (training-mix SHA, snapshot catalog pointer, evaluation-firewall report SHA), the T-6 / T-4 / T-2 / T-0 / T+N hand-off cycle, and the six common contribution mistakes.
- Chapter 06 §"Representation / Source-Class Composition" skimmed — you should recognise the source-class table shape that the § 6.1 fragment inherits.
- No actual slice data is required; the lab works from hex SHAs the author supplies.

## Step 1 — Scratch directory and dependencies

```bash
mkdir -p lab03-training-mix/{code,manifests,results}
cd lab03-training-mix

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install 'pyyaml>=6'
pip freeze | grep -i '^pyyaml=' > results/pip_versions.txt
```

**Checkpoint:** `results/pip_versions.txt` pins a concrete `pyyaml` version.

## Step 2 — Author the training-mix manifest

The manifest is the composition record the data engineer assembles at release time from the per-slice dataset cards. It is *not* itself a dataset card; it is the pre-image of the training-mix SHA and the input to the model-card fragment.

```bash
cat > manifests/training_mix_v4.yaml <<'EOF'
training_mix:
  release: foundation-model-v4
  as_of: 2026-11-20
  slices:
    - id: cc_multi
      version: v1
      sha256: f9e8d7c6b5a4938271605f4e3d2c1b0a9f8e7d6c5b4a39281706f5e4d3c2b1a0
      tokens_effective: 9_300_000_000_000      # ~62% of 15T
      share_approx: 0.62
      source_class: "Common Crawl-derived web text"
      licence_posture: "Public web, robots-TDM + DSM Art 4(3) honoured"
      cutoff: 2026-10-23
    - id: licensed
      version: v3
      sha256: 1a2b3c4d5e6f70819283a4b5c6d7e8f901234567890abcdef1234567890abcdef
      tokens_effective: 2_100_000_000_000      # ~14%
      share_approx: 0.14
      source_class: "Licensed publisher data"
      licence_posture: "Bilateral licence agreements"
      cutoff: 2026-09-30
    - id: code
      version: v2
      sha256: aabbccddeeff00112233445566778899aabbccddeeff00112233445566778899
      tokens_effective: 1_200_000_000_000      # ~8%
      share_approx: 0.08
      source_class: "Code repositories"
      licence_posture: "Permissive OSS (MIT, Apache-2.0, BSD-3, ISC)"
      cutoff: 2026-10-10
    - id: synth
      version: v1
      sha256: deadbeefcafef00dba5eba11fee1deadcafefeedfacebeefc0ffeedecafbad00
      tokens_effective: 750_000_000_000        # ~5%
      share_approx: 0.05
      source_class: "Synthetic data"
      licence_posture: "Generated by Acme models under internal validation"
      cutoff: 2026-10-01
  evaluation_firewall_report_sha256: 1a2b3c4d5e6f70819283a4b5c6d7e8f901a2b3c4d5e6f70819283a4b5c6d7e8f9
  snapshot_catalog_pointer: "openlineage://training_mix/v4/2026-11-15T09:00:00Z"
EOF
```

Three properties to internalise from the manifest:

- **The manifest is the pre-image, not the SHA.** Chapter 08 §"The SHA-keyed contribution discipline" names the training-mix SHA as "a new object the data engineer assembles at release time". The manifest is that composition record; the SHA is a deterministic function of it (Step 3).
- **Per-slice SHAs come from the dataset cards.** Each `sha256:` field in the manifest is already published in its slice's dataset card (Chapter 04's Lineage section for the HF card). The data engineer's job here is to *assemble* them, not to recompute them.
- **Token counts here are `tokens_effective:`, not raw.** Chapter 09 §"4. Staff ML Engineer (L40)" names `tokens_effective:` as the post-cross-slice-dedup count — the number the mixture decision actually uses. The staff engineer reads the slice catalog's `tokens_effective:`; the training-mix manifest inherits the same convention.

**Checkpoint:** `manifests/training_mix_v4.yaml` parses as YAML; `python -c "import yaml; m = yaml.safe_load(open('manifests/training_mix_v4.yaml'))['training_mix']; print(len(m['slices']), 'slices')"` prints `4 slices`.

## Step 3 — Compute the training-mix SHA

The SHA is a deterministic function of a **canonical serialisation** of the slice composition. "Canonical" means: sort by `id`, pick the exact fields that key the mix (`id`, `version`, `sha256`, `tokens_effective`), join with a fixed separator, encode as UTF-8 bytes, hash. Any two runs over the same manifest produce the same SHA; any change to any of the four keyed fields produces a different SHA.

```python
# code/mix_sha.py
import hashlib
from pathlib import Path
import yaml

m = yaml.safe_load(Path("manifests/training_mix_v4.yaml").read_text())["training_mix"]

# Canonical form: one line per slice, sorted by id, pipe-separated keyed fields.
# Trailing newline per line so a missing slice can never produce the same digest
# as a non-missing one.
lines = []
for s in sorted(m["slices"], key=lambda x: x["id"]):
    lines.append(f"{s['id']}|{s['version']}|{s['sha256']}|{s['tokens_effective']}\n")
canonical = "".join(lines).encode("utf-8")

digest = hashlib.sha256(canonical).hexdigest()

Path("results").mkdir(exist_ok=True)
Path("results/training_mix_canonical.txt").write_bytes(canonical)
Path("results/training_mix_sha256.txt").write_text(f"{digest}\n")

print("=== canonical pre-image ===")
print(canonical.decode("utf-8"))
print(f"training_mix_sha256: {digest}")
print(f"evaluation_firewall_report_sha256: {m['evaluation_firewall_report_sha256']}")
print(f"snapshot_catalog_pointer: {m['snapshot_catalog_pointer']}")
```

```bash
python code/mix_sha.py
```

Expected output (the SHA is fully determined by the manifest; given the same inputs you will see the same hex string):

```
=== canonical pre-image ===
cc_multi|v1|f9e8d7c6b5a4938271605f4e3d2c1b0a9f8e7d6c5b4a39281706f5e4d3c2b1a0|9300000000000
code|v2|aabbccddeeff00112233445566778899aabbccddeeff00112233445566778899|1200000000000
licensed|v3|1a2b3c4d5e6f70819283a4b5c6d7e8f901234567890abcdef1234567890abcdef|2100000000000
synth|v1|deadbeefcafef00dba5eba11fee1deadcafefeedfacebeefc0ffeedecafbad00|750000000000

training_mix_sha256: <64-hex, deterministic>
evaluation_firewall_report_sha256: 1a2b3c4d5e6f70819283a4b5c6d7e8f901a2b3c4d5e6f70819283a4b5c6d7e8f9
snapshot_catalog_pointer: openlineage://training_mix/v4/2026-11-15T09:00:00Z
```

**Checkpoint:** `results/training_mix_sha256.txt` contains a 64-hex string; `results/training_mix_canonical.txt` contains four lines (one per slice, sorted by `id`); running the script a second time produces the **same** SHA (determinism check: `diff <(python code/mix_sha.py | tail -4) <(python code/mix_sha.py | tail -4)` is empty).

> **Why canonical-then-hash, not "concatenate SHAs".** A naive scheme ("concatenate the per-slice hex SHAs in some order and hash") breaks the moment the token-count changes without the per-slice SHA changing (e.g. a cross-slice dedup pass drops 0.4% of one slice's effective tokens but leaves the slice's on-disk SHA unchanged). The canonical pre-image includes `tokens_effective`, so any composition change moves the training-mix SHA — which is what Chapter 08's corrigendum discipline needs.

## Step 4 — Render the model-card § 6.1 fragment

Chapter 08 §"T-4 weeks: the draft contribution" shows the exact fragment shape the model-card author pastes in: a composition table, a preprocessing paragraph, the snapshot identifier, and pointers to the dataset cards and the contamination report. The script below renders that fragment from the manifest + the computed SHA.

```python
# code/render_fragment.py
from pathlib import Path
import yaml

m = yaml.safe_load(Path("manifests/training_mix_v4.yaml").read_text())["training_mix"]
mix_sha = Path("results/training_mix_sha256.txt").read_text().strip()

total_tokens = sum(s["tokens_effective"] for s in m["slices"])
total_tokens_t = total_tokens / 1_000_000_000_000  # trillions

lines = []
lines.append("### 6.1 Pretraining data")
lines.append("")
lines.append(
    f"The model was pretrained on approximately {total_tokens_t:.1f} trillion tokens "
    f"of multilingual text and code combined from {len(m['slices'])} source classes:"
)
lines.append("")
lines.append("| Source class | Approx. share | Licence posture | Cutoff |")
lines.append("|---|---|---|---|")
for s in m["slices"]:
    share = f"~{int(round(s['share_approx'] * 100))}%"
    lines.append(f"| {s['source_class']} | {share} | {s['licence_posture']} | {s['cutoff']} |")
lines.append("")
lines.append(
    "Pretraining data preprocessing included quality filtering (perplexity-based "
    "+ heuristic), language detection (fastText lid-176 threshold 0.65), "
    "deduplication (MinHash near-duplicate + exact), benchmark decontamination "
    "(13-gram overlap + Min-K% Prob against the evaluation suite in § 5), and "
    "PII scrubbing (Microsoft Presidio). Residual-PII rate: 7.2e-6 against the "
    "mod-110 evaluation set (threshold 1e-5)."
)
lines.append("")
lines.append(f"Snapshot identifier: `training_mix_v4.sha256 = {mix_sha}`.")
lines.append("")
lines.append("Per-slice dataset cards:")
for s in m["slices"]:
    lines.append(
        f"- `{s['id']}.{s['version']}` — "
        f"`training-data.acme/{s['id']}/{s['version']}/` "
        f"(sha256 = `{s['sha256']}`)"
    )
lines.append("")
lines.append(
    f"Evaluation-firewall report: "
    f"`contamination_report.training_mix_v4.sha256 = "
    f"{m['evaluation_firewall_report_sha256']}`."
)
lines.append("")
lines.append(f"Snapshot catalog pointer: `{m['snapshot_catalog_pointer']}`.")

Path("results").mkdir(exist_ok=True)
Path("results/model_card_section_6_1.md").write_text("\n".join(lines))
print(Path("results/model_card_section_6_1.md").read_text())
```

```bash
python code/render_fragment.py
```

Expected output: a self-contained markdown fragment that the model-card author drops into Section 6.1 of the HF Model Card, with the composition table, preprocessing paragraph, training-mix SHA, per-slice dataset-card pointers, firewall-report SHA, and snapshot catalog pointer all filled in.

**Checkpoint:** `results/model_card_section_6_1.md` exists; opening it shows the H3 `### 6.1 Pretraining data` heading, the four-row source-class table (rows ordered as they appear in the manifest — `cc_multi`, `licensed`, `code`, `synth`), and the training-mix SHA that matches `results/training_mix_sha256.txt`.

## Step 5 — Simulate the corrigendum discipline

Chapter 08 §"T+N: changes" names the discipline: "If a data-side correction or clarification is needed post-release, a corrigendum issues. The model card is versioned (v1.0.1). The underlying evidence base updates." And §"Common contribution mistakes" names the sixth: "Forgetting to update at corrigendum time. The model card is versioned; your contribution is re-rendered from the updated evidence base. Author's instinct is often to edit the text directly; discipline is to update the base and re-render."

Simulate: bump the `cc_multi.v1` SHA (as if a patch re-release at v1.1 had landed) and re-run the scripts.

```bash
cp manifests/training_mix_v4.yaml manifests/training_mix_v4_corr.yaml

# Bump cc_multi's SHA and version to simulate a corrigendum
sed -i.bak \
  -e 's/version: v1$/version: v1.1/' \
  -e 's/sha256: f9e8d7c6b5a4938271605f4e3d2c1b0a9f8e7d6c5b4a39281706f5e4d3c2b1a0/sha256: f9e8d7c6b5a4938271605f4e3d2c1b0a9f8e7d6c5b4a39281706f5e4d3c2b1a1/' \
  manifests/training_mix_v4_corr.yaml
rm -f manifests/training_mix_v4_corr.yaml.bak

# Re-run against the corrected manifest
python code/mix_sha.py <<< ""  2>/dev/null || true   # no stdin needed; placeholder
```

Point the two scripts at the corrected manifest. The simplest way is to temporarily swap the file:

```bash
mv manifests/training_mix_v4.yaml manifests/training_mix_v4_orig.yaml
mv manifests/training_mix_v4_corr.yaml manifests/training_mix_v4.yaml

python code/mix_sha.py | tee results/training_mix_sha256.after_corrigendum.txt
python code/render_fragment.py > results/model_card_section_6_1.after_corrigendum.md

# Restore the original manifest
mv manifests/training_mix_v4.yaml manifests/training_mix_v4_corr.yaml
mv manifests/training_mix_v4_orig.yaml manifests/training_mix_v4.yaml
```

Diff the two SHAs:

```bash
diff results/training_mix_sha256.txt results/training_mix_sha256.after_corrigendum.txt
```

Expected: the two files differ on the single hex line. Every character after position 0 may have changed (SHA-256 is avalanche). The training-mix SHA moved because one per-slice input changed; the corrigendum fragment carries the new SHA.

Diff the two fragments:

```bash
diff results/model_card_section_6_1.md results/model_card_section_6_1.after_corrigendum.md
```

Expected: the diff shows exactly the two lines that depend on the `cc_multi` row (the `cc_multi.v1 → cc_multi.v1.1` per-slice pointer, with its new per-slice SHA) and the single `Snapshot identifier: training_mix_v4.sha256 = <new>` line. No prose was edited by hand; the fragment is a *rendering*, and re-rendering is the entire corrigendum operation.

**Checkpoint:** `results/training_mix_sha256.after_corrigendum.txt` differs from `results/training_mix_sha256.txt`; `results/model_card_section_6_1.after_corrigendum.md` differs from `results/model_card_section_6_1.md` on exactly the lines that depend on the changed inputs; the original `manifests/training_mix_v4.yaml` is restored (`diff manifests/training_mix_v4.yaml manifests/training_mix_v4_corr.yaml` shows only the version + SHA bump).

## Step 6 — What you have at the end

```
lab03-training-mix/
├── manifests/
│   ├── training_mix_v4.yaml          # the composition record (pre-image of the mix SHA)
│   └── training_mix_v4_corr.yaml     # the simulated-corrigendum variant
├── code/
│   ├── mix_sha.py                    # canonical serialisation → SHA-256
│   └── render_fragment.py            # manifest + mix SHA → § 6.1 markdown
└── results/
    ├── pip_versions.txt
    ├── training_mix_canonical.txt
    ├── training_mix_sha256.txt
    ├── training_mix_sha256.after_corrigendum.txt
    ├── model_card_section_6_1.md               # paste-ready fragment, pre-corrigendum
    └── model_card_section_6_1.after_corrigendum.md  # paste-ready fragment, post-corrigendum
```

## Discussion

- **The training-mix SHA is a new object, not a sum.** Chapter 08 §"The SHA-keyed contribution discipline" states this directly: the per-slice SHAs live on the per-slice dataset cards; the combined training-mix SHA is assembled at release time. The canonical-pre-image-then-hash pattern in Step 3 is the simplest shape that satisfies the discipline — any composition change (slice added/removed/retrained/bumped, or token count changed after cross-slice dedup) moves the SHA.
- **The fragment is a rendering, not a document.** Step 5 is the entire point of the lab: the discipline on corrigendum is to update the manifest and re-render, not to edit the fragment text. Chapter 08's sixth common contribution mistake is "Forgetting to update at corrigendum time" — the author's instinct is to edit text; the discipline is to update the evidence base.
- **Three SHAs anchor the contribution.** The script in Step 3 prints all three: the training-mix SHA (computed), the evaluation-firewall report SHA (copied from the manifest; produced by mod-106), and the snapshot catalog pointer (OpenLineage; produced by mod-109). A model-card contribution missing any of the three is an audit flag — the card is not point-in-time auditable.
- **Chapter 06 and Chapter 08 render from the same evidence.** The source-class composition table in the § 6.1 fragment is the same table shape as Chapter 06's § 3 Representation. The two formats target different audiences (model card for the model-team-authored release; Meta/Llama Data Card as the public companion to the release), but they are projections of the same training-mix manifest. Exercise 02 formalises this as the multi-format rendering pattern; this lab is the one-manifest-one-rendering sub-skill.

## If you want to go further (optional)

- **Add a determinism test.** Write a one-liner that runs `mix_sha.py` five times and asserts all five hex strings are identical: `test -z "$(for _ in 1 2 3 4 5; do python code/mix_sha.py | grep training_mix_sha256 | awk '{print $2}'; done | sort -u | tail -n +2)"`. If the command exits 0, your canonical form is stable; if it exits non-zero, a non-deterministic ordering sneaked in somewhere.
- **Add the § 6.2 SFT and § 6.3 RLHF sub-sections (preview of Exercise 04).** Author a second manifest (`sft_mix_v4.yaml`) with SFT slice entries — number of conversations, annotator-pool composition, inter-annotator agreement band, PII posture — and a third (`rlhf_prefs_v4.yaml`) for preference pairs. Extend `render_fragment.py` to emit § 6.2 and § 6.3 from those manifests. You are not writing § 5, § 8, or the system-card contribution (those belong to Exercise 04), but the three pretraining / SFT / RLHF fragments together are the shape the model-card author receives at T-4 weeks.
- **Sign the canonical pre-image.** Chapter 09's handoff artifacts are "signed" via Sigstore in the real pipeline. For the lab, use `openssl dgst -sha256 -sign <key> results/training_mix_canonical.txt > results/training_mix_canonical.txt.sig` with any local key you have, or a `gpg --detach-sign`. The point is not the cryptographic rigour — it is seeing that the *canonical form* is the thing you sign, so a signature later verifies against the same pre-image the SHA was computed from. Chapter 09's release-assurance data package names `SIGNATURES` as the final directory in the bundle; this is where those signatures come from.
- **Wire the sidecar + corrigendum log.** When Step 5's SHA moves, Chapter 08's discipline is to issue a corrigendum and version the card. Write a 10-line script that appends to `corrigenda.yaml` an entry with `date:`, `old_sha:`, `new_sha:`, `cause: "cc_multi.v1 patched to v1.1 (see rr.cc_multi.sw_quality closure)"`, and `model_card_version_bump: v1.0.1`. This is the audit trail that lets a reviewer nine months later reconstruct why the public model card reads `v1.0.1` instead of `v1.0.0`.
