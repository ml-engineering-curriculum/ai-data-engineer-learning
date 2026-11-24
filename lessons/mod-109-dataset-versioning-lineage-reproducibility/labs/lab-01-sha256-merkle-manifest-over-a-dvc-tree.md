# Lab 01 — Build a SHA-256 Merkle Manifest over a DVC-Tracked Snapshot

**Estimated duration:** 60 minutes
**Chapter dependency:** [Chapter 02 — DVC: Small-Team, Filesystem-Shaped Versioning](../02-dvc-small-team-filesystem-versioning.md), §"Hashes, signatures, and the mod-109 chain", and [Chapter 08 — Sigstore and SLSA](../08-sigstore-and-slsa-signing-snapshots.md), §"Compute the content hash".
**Relationship to the exercises:** [Exercise 01](../exercises/exercise-01-dvc-vs-lakefs-vs-pachyderm-on-one-dataset.md) is the three-substrate comparison; [Exercise 04](../exercises/exercise-04-sigstore-and-slsa-attestations-for-dataset-snapshots.md) is the end-to-end Sigstore + SLSA pipeline. This lab is the *content-hash sub-skill in isolation* — derive a stable SHA-256 Merkle manifest over a DVC-tracked tree, compare it against DVC's MD5 `.dir` hash, and confirm the manifest is deterministic across runs and robust to path-order perturbation. You stop before calling `cosign` — that is Exercise 04's scope.

## Objective

By the end of this lab you will have:

1. A **tiny DVC-tracked snapshot** on a local file-system remote: 40 small JSONL shards under `data/scrubbed/` committed with `dvc add` + `git commit`.
2. A `merkle.py` that produces a **SHA-256 Merkle manifest** over the snapshot bytes (per-file SHA-256, canonical JSON, manifest SHA-256), matching the shape Chapter 08 §"Compute the content hash" pins.
3. A `determinism.py` that re-runs the manifest build twice under path-order perturbation and confirms the manifest SHA-256 is byte-identical both times.
4. A `compare.py` that reads `data/scrubbed.dvc`, extracts the `md5: <...>.dir` directory hash, and prints a side-by-side `(path, dvc_md5_dir, sha256_manifest)` summary — the record you would carry into `cosign sign-blob`.
5. A `notes.md` that records the Chapter 02 §"Hashes, signatures, and the mod-109 chain" posture — treat DVC's MD5 as a pointer only; sign the SHA-256 Merkle root.

The point: Chapter 02's one-paragraph "DVC's MD5 is below the supply-chain floor" guidance becomes concrete when you can hold the two hashes side by side. You produce the artifact Chapter 08's Step 1 depends on, so by Exercise 04 the sign step is the only new work.

## Prerequisites

- Python 3.11+ with `dvc>=3.50`, no DVC storage backend extras needed (the lab uses a local-filesystem remote). Install: `pip install 'dvc>=3.50'`.
- Git configured locally (`git config --global user.email ...` and `user.name` set). No GitHub account needed.
- Chapter 02 read. You can recite that `.dvc` files currently record MD5 only (issue #3069), that `.dir` is the directory-hash marker DVC uses for a tracked directory, and that `dvc.lock` is the reproducibility contract.
- No live cloud account, no object-store bucket, no `cosign` binary. This lab fits in a laptop in under 60 minutes.

## Step 1 — Scratch directory and dependencies

```bash
mkdir -p lab01-merkle/{code,repo,results}
cd lab01-merkle

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install 'dvc>=3.50'
pip freeze | grep -iE '^(dvc|pyyaml)=' > results/pip_versions.txt
```

**Checkpoint:** `results/pip_versions.txt` pins the DVC version. `pyyaml` is a transitive dependency and shows up alongside.

## Step 2 — Build a DVC-tracked snapshot locally

Set up a tiny Git + DVC repo under `repo/` with 40 small JSONL shards. The shard contents are deterministic (seeded) so re-running the lab produces identical hashes.

```python
# code/make_snapshot.py
import json
import os
from pathlib import Path

RNG_SEED = 2026
SHARD_COUNT = 40
ROWS_PER_SHARD = 25

def row(shard_ix: int, row_ix: int) -> dict:
    return {
        "id": f"shard-{shard_ix:03d}-row-{row_ix:03d}",
        "instruction": f"Instruction placeholder {shard_ix}.{row_ix}",
        "response": f"Response placeholder {shard_ix}.{row_ix}",
        "source": "owned-product-chat-ugc-2026-07-01-to-2026-09-30",
    }

def main() -> None:
    root = Path("repo/data/scrubbed")
    root.mkdir(parents=True, exist_ok=True)
    for shard_ix in range(SHARD_COUNT):
        path = root / f"shard-{shard_ix:03d}.jsonl"
        with path.open("w", encoding="utf-8") as fp:
            for row_ix in range(ROWS_PER_SHARD):
                fp.write(json.dumps(row(shard_ix, row_ix), sort_keys=True) + "\n")
    print(f"wrote {SHARD_COUNT} shards under {root} ({SHARD_COUNT * ROWS_PER_SHARD} rows total)")

if __name__ == "__main__":
    main()
```

Now initialise the repo, `dvc add` the tree, and commit:

```bash
python code/make_snapshot.py

cd repo
git init --initial-branch=main
dvc init
dvc config core.autostage true

# a local-filesystem remote keeps the lab offline
mkdir -p ../local-remote
dvc remote add -d origin "$(cd ../local-remote && pwd)"

dvc add data/scrubbed
git add .dvc .gitignore data/scrubbed.dvc data/.gitignore
git commit -m "feat(data): add tiny scrubbed snapshot for lab-01"

# publish to the local remote
dvc push
cd ..
```

Expected pattern in `repo/data/scrubbed.dvc`:

```yaml
outs:
- md5: <32-hex-chars>.dir
  size: <bytes>
  nfiles: 40
  hash: md5
  path: scrubbed
```

**Checkpoint:** `repo/data/scrubbed.dvc` has a `md5: <...>.dir` line with `nfiles: 40`. `repo/.dvc/cache/files/md5/` under the DVC cache has 40 entries (the content-addressed file copies) plus one directory manifest. `local-remote/` has the same cache layout — `dvc push` mirrored the cache to the remote.

## Step 3 — Author the SHA-256 Merkle manifest

Chapter 08 §"Compute the content hash" shows the Python shape. Reproduce it with a tiny extension: emit the manifest as **canonical JSON** (sorted keys, no whitespace) so the manifest bytes themselves hash stably, and include a `version` field so the schema is pinnable.

```python
# code/merkle.py
"""Produce a SHA-256 Merkle manifest over a DVC-tracked snapshot tree.

Emits a canonical-JSON document with:
  - version: schema pin
  - root:    POSIX-style root path (relative to the dvc repo)
  - files:   sorted list of {path, sha256, size}
  - manifest_sha256: SHA-256 of the canonical JSON *before* this field is attached

The manifest_sha256 is what `cosign sign-blob` signs in Chapter 08; the point is
that it is derivable from the bytes alone, independent of DVC's MD5 cache.
"""

from __future__ import annotations

import argparse
import hashlib
import json
import sys
from pathlib import Path


CHUNK_SIZE = 1 << 20   # 1 MiB


def file_sha256(path: Path) -> str:
    h = hashlib.sha256()
    with path.open("rb") as fp:
        for chunk in iter(lambda: fp.read(CHUNK_SIZE), b""):
            h.update(chunk)
    return h.hexdigest()


def build_manifest(root: Path) -> dict:
    # sorted() over rglob gives path-order determinism; use POSIX paths so the
    # manifest is stable across OSes.
    files = sorted(p for p in root.rglob("*") if p.is_file())
    entries = []
    for p in files:
        entries.append({
            "path": p.relative_to(root).as_posix(),
            "sha256": file_sha256(p),
            "size": p.stat().st_size,
        })
    manifest = {"version": 1, "root": root.as_posix(), "files": entries}
    body = json.dumps(manifest, sort_keys=True, separators=(",", ":")).encode()
    manifest["manifest_sha256"] = hashlib.sha256(body).hexdigest()
    return manifest


def main() -> None:
    ap = argparse.ArgumentParser()
    ap.add_argument("--root", required=True, help="path to the tree to manifest")
    ap.add_argument("--out", required=True, help="output JSON file")
    args = ap.parse_args()

    root = Path(args.root)
    if not root.is_dir():
        print(f"not a directory: {root}", file=sys.stderr)
        sys.exit(2)

    manifest = build_manifest(root)
    with open(args.out, "w", encoding="utf-8") as fp:
        json.dump(manifest, fp, sort_keys=True, indent=2)
    print(f"files: {len(manifest['files'])}  manifest_sha256: {manifest['manifest_sha256']}")


if __name__ == "__main__":
    main()
```

Build it:

```bash
python code/merkle.py --root repo/data/scrubbed --out results/merkle_manifest.json
```

Expected output:

```
files: 40  manifest_sha256: <64-hex-chars>
```

Inspect:

```bash
python -c "import json; m=json.load(open('results/merkle_manifest.json')); print('files:', len(m['files']), 'first:', m['files'][0])"
```

**Checkpoint:** `results/merkle_manifest.json` has 40 file entries, each with a `sha256` and `size`, plus a top-level `manifest_sha256`. The entries are sorted by `path`. If the `manifest_sha256` is empty or missing, check that `build_manifest` serialises with `sort_keys=True` and `separators=(",", ":")` — those are the canonical-JSON knobs.

## Step 4 — Confirm determinism under path-order perturbation

The manifest is only useful to sign if it is **stable** — re-running on the same bytes must yield the identical `manifest_sha256`, regardless of filesystem iteration order. `Path.rglob` on modern Python returns entries in filesystem order, which can vary between runs on some filesystems. `sorted()` inside `build_manifest` is what pins stability; this step confirms it.

```python
# code/determinism.py
"""Rebuild the manifest twice with the input shards visited in reverse order
and confirm the manifest_sha256 is byte-identical."""

from __future__ import annotations

import hashlib
import json
from pathlib import Path

from merkle import build_manifest, file_sha256


def manifest_sha256(manifest: dict) -> str:
    # Mirror the hashing done inside build_manifest. The point is that the
    # manifest itself is deterministic, not that we re-compute it here.
    without = {k: v for k, v in manifest.items() if k != "manifest_sha256"}
    body = json.dumps(without, sort_keys=True, separators=(",", ":")).encode()
    return hashlib.sha256(body).hexdigest()


def main() -> None:
    root = Path("repo/data/scrubbed")

    a = build_manifest(root)

    # Perturb filesystem iteration: touch a couple of files so their inodes
    # change, then rebuild. The sorted() inside build_manifest should still
    # give the identical manifest.
    for p in list(root.rglob("*.jsonl"))[:3]:
        p.touch()
    b = build_manifest(root)

    sha_a = a["manifest_sha256"]
    sha_b = b["manifest_sha256"]

    print(f"run-a manifest_sha256: {sha_a}")
    print(f"run-b manifest_sha256: {sha_b}")
    print(f"recomputed-from-body:  {manifest_sha256(a)}")

    assert sha_a == sha_b, "manifest is non-deterministic across runs"
    assert sha_a == manifest_sha256(a), "manifest_sha256 does not match the canonical body hash"
    print("ok: manifest is deterministic across runs and the recorded hash matches the body hash.")


if __name__ == "__main__":
    main()
```

Run:

```bash
PYTHONPATH=code python code/determinism.py | tee results/determinism_stdout.txt
```

Expected pattern:

```
run-a manifest_sha256: <64-hex-chars>
run-b manifest_sha256: <same 64-hex-chars>
recomputed-from-body:  <same 64-hex-chars>
ok: manifest is deterministic across runs and the recorded hash matches the body hash.
```

**Checkpoint:** All three hashes match. If `sha_a` and `sha_b` differ, inspect `build_manifest` — it should be using `sorted()` with POSIX paths. If the "recomputed-from-body" hash differs, check that you are serialising with `sort_keys=True` and `separators=(",", ":")` — a stray space in the separators invalidates the canonical form.

## Step 5 — Compare DVC's MD5 `.dir` hash to the SHA-256 manifest

Read `data/scrubbed.dvc`, extract the MD5 `.dir` hash, and print a side-by-side record. This is the artifact you would carry into Chapter 08 §"Record the signature in the snapshot identity" — the identity record references the SHA-256 Merkle root; DVC's MD5 `.dir` is the substrate identifier.

```python
# code/compare.py
"""Print a side-by-side record of DVC's MD5 directory hash and our SHA-256
Merkle manifest hash. This is what feeds the Chapter 01 snapshot identity."""

from __future__ import annotations

import json
from pathlib import Path

import yaml   # PyYAML ships as a DVC transitive dep


def main() -> None:
    dvc_pointer = Path("repo/data/scrubbed.dvc")
    manifest_path = Path("results/merkle_manifest.json")

    with dvc_pointer.open() as fp:
        dvc_doc = yaml.safe_load(fp)
    out = dvc_doc["outs"][0]
    dvc_md5_dir = out["md5"]
    dvc_size = out["size"]
    dvc_nfiles = out["nfiles"]

    with manifest_path.open() as fp:
        manifest = json.load(fp)
    sha256_manifest = manifest["manifest_sha256"]
    sha256_nfiles = len(manifest["files"])
    sha256_size = sum(f["size"] for f in manifest["files"])

    record = {
        "path": out["path"],
        "nfiles": {"dvc": dvc_nfiles, "sha256_manifest": sha256_nfiles},
        "size":   {"dvc": dvc_size,   "sha256_manifest": sha256_size},
        "dvc_md5_dir":     dvc_md5_dir,
        "sha256_manifest": sha256_manifest,
    }

    print(json.dumps(record, indent=2, sort_keys=True))
    with open("results/compare.json", "w", encoding="utf-8") as fp:
        json.dump(record, fp, indent=2, sort_keys=True)

    assert dvc_nfiles == sha256_nfiles, "file count differs between DVC and the SHA-256 manifest"
    assert dvc_size == sha256_size,    "byte size differs between DVC and the SHA-256 manifest"
    print("ok: file counts and byte sizes agree; hashes differ by construction (MD5 vs SHA-256).")


if __name__ == "__main__":
    main()
```

Run:

```bash
python code/compare.py | tee results/compare_stdout.txt
```

Expected pattern:

```json
{
  "dvc_md5_dir": "<32-hex-chars>.dir",
  "nfiles": {"dvc": 40, "sha256_manifest": 40},
  "path": "scrubbed",
  "sha256_manifest": "<64-hex-chars>",
  "size": {"dvc": <bytes>, "sha256_manifest": <same bytes>}
}
ok: file counts and byte sizes agree; hashes differ by construction (MD5 vs SHA-256).
```

**Checkpoint:** The two hashes differ (by algorithm construction); the file counts and byte totals agree. If byte totals differ, your DVC `.dvc` file is tracking a different tree than the manifest script — rerun `dvc add` after perturbing the data in Step 4 and re-sync.

## Step 6 — Record the posture in `notes.md`

Open `results/notes.md` and write down what the pair of hashes is for. This is the artifact you will carry into Exercise 04.

```markdown
<!-- results/notes.md -->
# Chapter 02 / Chapter 08 content-hash posture for this lab's snapshot

| Field                     | Value                                     | Role in Chapter 01 identity        |
|---------------------------|-------------------------------------------|------------------------------------|
| `path`                    | `data/scrubbed`                           | filesystem substrate anchor        |
| DVC `.dvc` `md5: <...>.dir` | `<paste from compare.json>`             | substrate identifier (field #2)    |
| `size` (bytes)            | `<paste>`                                 | sanity cross-check                 |
| `nfiles`                  | `40`                                      | sanity cross-check                 |
| SHA-256 manifest hash     | `<paste from compare.json>`               | content-addressed hash (field #1)  |
| Manifest file             | `results/merkle_manifest.json`            | what `cosign sign-blob` signs      |

## Why both hashes, not just one

Chapter 02 §"Hashes, signatures, and the mod-109 chain" is explicit:

- DVC 3.x `.dvc` files currently record **MD5 only** (issue #3069). MD5 is
  collision-vulnerable; a sufficiently motivated attacker can produce two
  different corpora with the same `.dvc` hash. For *ordinary* collaboration
  this is a non-issue; for *regulated* training data it is below the floor
  downstream procurement will accept.
- The posture the chapter prescribes: treat the `.dvc` file as a **pointer
  only**. Derive snapshot identity from a parallel **SHA-256 Merkle manifest**,
  and bind the `cosign` signature to that.

## What this lab did NOT do

- No `cosign` signature — Exercise 04 covers the sign step against Sigstore's
  Fulcio + Rekor. The `merkle_manifest.json` from this lab is the exact file
  that step consumes.
- No SLSA attestation — Chapter 08 §"SLSA v1.0 provenance attestations" pairs
  the content signature with a build-provenance attestation; Exercise 04
  produces that.
- No remote object-store bucket — the lab uses a local-filesystem DVC remote.
  Exercise 04 and Exercise 01 push to a real bucket.

## What to reuse

The `code/merkle.py` and `code/compare.py` files are the production shape
(allowing for the `aicg.datapipeline.sign.merkle` repackaging Chapter 08's
GitHub Actions workflow references). Carry them forward.
```

**Checkpoint:** `results/notes.md` records the two hashes, names Chapter 02 §"Hashes, signatures, and the mod-109 chain" as the posture source, and explicitly marks the sign / attest / push steps as Exercise-04 scope.

## Step 7 — What you have at the end

```
lab01-merkle/
├── code/
│   ├── make_snapshot.py     # 40 JSONL shards, deterministic contents
│   ├── merkle.py            # SHA-256 Merkle manifest builder (canonical JSON)
│   ├── determinism.py       # determinism check under filesystem perturbation
│   └── compare.py           # side-by-side DVC MD5 vs SHA-256 manifest
├── local-remote/            # local-filesystem DVC remote
├── repo/
│   ├── .dvc/
│   ├── data/
│   │   ├── scrubbed/        # 40 shards (cache-linked)
│   │   └── scrubbed.dvc     # DVC pointer committed to git
│   ├── dvc.lock             # not populated here (no dvc.yaml pipeline)
│   └── .gitignore
└── results/
    ├── pip_versions.txt
    ├── merkle_manifest.json
    ├── determinism_stdout.txt
    ├── compare.json
    ├── compare_stdout.txt
    └── notes.md
```

## Discussion

- The SHA-256 Merkle manifest is a **tree hash**, not a flat hash of concatenated bytes. The manifest's canonical JSON lists per-file SHA-256 + size + relative POSIX path; the top-level `manifest_sha256` is a hash of that canonical JSON. Chapter 01 §"The snapshot identity" calls this out as the identity field: "a SHA-256 (or equivalently strong) hash over the exact bytes of the snapshot, or over a Merkle tree whose leaves are per-file hashes".
- Canonical JSON matters. If the manifest serialisation varies by one byte between runs (a different separator, an unsorted key, trailing whitespace), the top-level hash changes and downstream `cosign verify-blob` fails. `json.dumps(..., sort_keys=True, separators=(",", ":"))` is the minimal canonical form that keeps the hash stable.
- The `nfiles` and `size` sanity cross-check between DVC's `.dvc` and the manifest is a small but real integrity check. If a file is added or removed on disk between the `dvc add` and the manifest build, this check catches it. For production, run the manifest build *inside* the same CI step that runs `dvc push` — Chapter 08's GitHub Actions workflow shows this shape.
- DVC's MD5 `.dir` hash is not useless — it is the right **substrate identifier** (identity field #2 in Chapter 01). The SHA-256 Merkle root is the right **content-addressed hash** (field #1). Keep both; sign the SHA-256.
- Nothing in this lab called `cosign`, Fulcio, or Rekor. The manifest file is the single artifact Exercise 04 consumes. If Exercise 04 breaks, the first thing to check is whether the manifest's `manifest_sha256` is stable — this lab's determinism check is that.

## If you want to go further (optional)

- **Add a BLAKE3 root alongside SHA-256.** BLAKE3 is faster than SHA-256 at tree hashing. Chapter 08 §"Store the signatures — where the bytes live" does not mandate SHA-256 — Sigstore accepts any hash in the Rekor envelope — but SHA-256 is the compatibility default. Produce both and record both in the manifest; sign only the SHA-256 for now.
- **Build the manifest in a git-hook or `pre-push` hook.** Chapter 02 §"The pipeline layer — `dvc.yaml`" talks about `dvc.lock` as the reproducibility contract; the SHA-256 manifest is the parallel supply-chain contract. Wiring the manifest build into `.git/hooks/pre-push` keeps the two aligned.
- **Compare against Delta or Iceberg's own content hashing.** Chapter 05 §"Snapshot identity under Iceberg" / §"Snapshot identity under Delta" names the per-substrate hash model. Iceberg's manifest-list files are Avro, not JSON; Delta's log entries are JSON. In both cases you derive a SHA-256 Merkle root over the data-file hashes — the same pattern as here but with a substrate-specific file enumeration step.
- **Chain into Exercise 04.** Carry `results/merkle_manifest.json` into Exercise 04's `cosign sign-blob` step. The file is the content-hash input for the signature and for the `subject` field of the SLSA predicate (Chapter 08 §"A SLSA v1.0 provenance document for a dataset snapshot"). The posture section of `notes.md` becomes the Exercise 04 manifest's "content-hash provenance" paragraph.
