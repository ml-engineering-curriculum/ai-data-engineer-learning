# Lab 02 — Block a Non-Compliant Merge with a lakeFS Pre-Merge Hook

**Estimated duration:** 75 minutes
**Chapter dependency:** [Chapter 03 — lakeFS: Branch, Merge, Rollback on Object Storage](../03-lakefs-branch-merge-rollback-on-object-storage.md), §"Hooks — pre-commit and pre-merge policy gates".
**Relationship to the exercises:** [Exercise 01](../exercises/exercise-01-dvc-vs-lakefs-vs-pachyderm-on-one-dataset.md) is the three-substrate comparison across DVC, lakeFS, and Pachyderm — it treats lakeFS as one option in a decision. This lab is the *policy-enforcement-hook sub-skill in isolation* — stand up a local lakeFS, create a dev branch, author a pre-merge webhook that rejects commits missing a required `pii_scrub_report` metadata key, and confirm the merge is blocked. You stop before any multi-substrate comparison — that is Exercise 01's scope.

## Objective

By the end of this lab you will have:

1. A **local lakeFS deployment** (`docker compose up`) with a repo on local S3-compatible storage (lakeFS's built-in `local` adapter or the bundled MinIO).
2. A **pre-merge webhook** (a tiny FastAPI / Flask service) that reads the merge payload, inspects the source branch's commit metadata for `pii_scrub_report`, and returns non-200 if the key is missing.
3. A `_lakefs_actions/pre-merge-pii-scrub-proof.yaml` configured on the repo that routes pre-merge events to the webhook.
4. Two merges attempted — one from a commit *without* the `pii_scrub_report` metadata (blocked) and one *with* (allowed) — each with its `lakectl merge` output recorded.
5. A `hook_contract.md` that records the hook's responsibilities exactly as Chapter 03 §"Hooks" prescribes — block the merge if the response is non-200, log the decision, keep policy enforcement out of advisory steps a human might skip.

The point: Chapter 03's one-paragraph "hooks are the policy-enforcement surface" claim becomes concrete when you watch a pre-merge handler reject a commit on your laptop. By the end you can explain to a peer why the mod-110 PII-scrub report belongs *behind* a lakeFS hook, not *in* a CI job a developer can bypass.

## Prerequisites

- Docker + Docker Compose (Docker Desktop on macOS / Windows, or Docker Engine + `docker compose` v2 plugin on Linux).
- `lakectl` CLI available locally. Install from the [lakeFS releases page](https://github.com/treeverse/lakeFS/releases) or via `brew install lakefs` on macOS.
- Python 3.11+ with `fastapi>=0.110` and `uvicorn[standard]>=0.29`, plus `requests>=2.31`. Install into a venv.
- Chapter 03 read. You can recite the four branch patterns (dev + merge-to-main, date-stamped release, disposable experiment, isolated-ingest), the difference between **revert** and **branch reset (rollback)**, and that hook config lives on the repo under the `_lakefs_actions/` prefix.
- No AWS account, no real bucket. The lab runs entirely locally.

## Step 1 — Scratch directory, venv, and dependencies

```bash
mkdir -p lab02-lakefs-hook/{code,results}
cd lab02-lakefs-hook

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install 'fastapi>=0.110' 'uvicorn[standard]>=0.29' 'requests>=2.31'
pip freeze | grep -iE '^(fastapi|uvicorn|requests|starlette)=' > results/pip_versions.txt
```

**Checkpoint:** `results/pip_versions.txt` pins the webhook-service dependencies.

## Step 2 — Bring up lakeFS locally

Write a minimal `docker-compose.yaml` that runs lakeFS against its built-in local-block adapter. No MinIO needed; lakeFS 1.x ships a local-FS backend suitable for development.

```yaml
# docker-compose.yaml
services:
  lakefs:
    image: treeverse/lakefs:latest
    container_name: lakefs
    ports:
      - "8000:8000"
    environment:
      LAKEFS_INSTALLATION_USER_NAME: "lab-admin"
      LAKEFS_INSTALLATION_ACCESS_KEY_ID: "AKIAIOSFOLKFSSAMPLES"
      LAKEFS_INSTALLATION_SECRET_ACCESS_KEY: "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
      LAKEFS_DATABASE_TYPE: "local"
      LAKEFS_BLOCKSTORE_TYPE: "local"
      LAKEFS_BLOCKSTORE_LOCAL_PATH: "/home/lakefs/data"
      LAKEFS_AUTH_ENCRYPT_SECRET_KEY: "lab02-encrypt-secret-not-for-production"
    command: ["run", "--local-settings"]

  hook:
    build:
      context: ./code
      dockerfile: Dockerfile
    container_name: hook
    ports:
      - "8080:8080"
    environment:
      HOOK_LOG_FILE: "/var/log/hook.log"
```

Bring it up (lakeFS only for now — we'll add the hook service in Step 4):

```bash
docker compose up -d lakefs
docker compose logs -f lakefs | grep -m1 'listening on'
```

Expected log line (approximately):

```
listening on "[::]:8000"
```

Configure `lakectl`:

```bash
cat > ~/.lakectl.yaml <<'EOF'
credentials:
  access_key_id: AKIAIOSFOLKFSSAMPLES
  secret_access_key: wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
server:
  endpoint_url: http://localhost:8000
EOF

lakectl config
```

**Checkpoint:** `lakectl config` prints the local server URL and the access key without errors. If `lakectl` returns a "not configured" error, re-verify the YAML indentation under `credentials` and `server`.

## Step 3 — Create a repo, a branch, and seed a commit

```bash
# bootstrap the repo on the local blockstore
lakectl repo create lakefs://sft-chat-lab02 local://lab02-repo --default-branch main

# create a dev branch
lakectl branch create lakefs://sft-chat-lab02/dev-q3 --source lakefs://sft-chat-lab02/main

# seed an object on the dev branch
echo '{"id":"row-001","instruction":"example","response":"example"}' > /tmp/row.jsonl
lakectl fs upload \
  -s /tmp/row.jsonl \
  lakefs://sft-chat-lab02/dev-q3/data/scrubbed/shard-000.jsonl

# commit WITHOUT the pii_scrub_report metadata — this is the one the hook will block
lakectl commit lakefs://sft-chat-lab02/dev-q3 \
  --message "feat(scrubbed): initial shard without PII-scrub proof" \
  --metadata pipeline_git_sha=deadbeefdeadbeefdeadbeefdeadbeefdeadbeef
```

Record the commit output for the write-up:

```bash
lakectl log lakefs://sft-chat-lab02/dev-q3 --amount 1 | tee results/commit_noproof.txt
```

**Checkpoint:** The log entry prints a commit SHA and `metadata` with only `pipeline_git_sha` — **no** `pii_scrub_report`. Save the SHA; you will reference it from the blocked-merge log later.

## Step 4 — Author the pre-merge webhook

The webhook reads the pre-merge event payload lakeFS sends, inspects the source commit's metadata, and returns 200 (allow) or 4xx (block). Chapter 03 §"Hooks" specifies: "the hook contract is 'block the merge if the response is non-200'."

```python
# code/hook.py
"""Pre-merge policy hook: require a `pii_scrub_report` key in commit metadata.

lakeFS POSTs a pre-merge event payload to this service. The payload shape
is documented at
https://docs.lakefs.io/howto/hooks/webhooks.html  (event_type, source_ref,
branch_id, commit_id, commit_message, metadata, ...). We inspect
`metadata.pii_scrub_report`; absent or empty -> 422 with a reason; present
-> 200.
"""

from __future__ import annotations

import json
import logging
import os
from datetime import datetime, timezone

from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse

LOG_FILE = os.environ.get("HOOK_LOG_FILE", "/var/log/hook.log")
logging.basicConfig(level=logging.INFO, format="%(asctime)s %(levelname)s %(message)s")

app = FastAPI()


def _append_log(event: dict, decision: str, reason: str) -> None:
    line = json.dumps({
        "ts": datetime.now(timezone.utc).isoformat(),
        "event_type": event.get("event_type"),
        "repository": event.get("repository_id"),
        "source_ref": event.get("source_ref"),
        "branch_id": event.get("branch_id"),
        "commit_id": event.get("commit_id"),
        "decision": decision,
        "reason": reason,
    }, sort_keys=True)
    try:
        with open(LOG_FILE, "a", encoding="utf-8") as fp:
            fp.write(line + "\n")
    except OSError:
        logging.warning("could not append to %s; continuing", LOG_FILE)


@app.post("/hooks/pii-scrub-proof")
async def pii_scrub_proof(request: Request) -> JSONResponse:
    event = await request.json()
    metadata = (event.get("commit") or {}).get("metadata") or event.get("metadata") or {}
    scrub_ref = metadata.get("pii_scrub_report", "").strip()

    if not scrub_ref:
        _append_log(event, "deny", "pii_scrub_report metadata missing or empty")
        return JSONResponse(
            status_code=422,
            content={
                "decision": "deny",
                "reason": "commit metadata must carry `pii_scrub_report` (mod-110 report URL)",
            },
        )

    _append_log(event, "allow", f"pii_scrub_report present: {scrub_ref[:80]}")
    return JSONResponse(status_code=200, content={"decision": "allow", "pii_scrub_report": scrub_ref})


@app.get("/healthz")
def healthz() -> dict:
    return {"ok": True}
```

```dockerfile
# code/Dockerfile
FROM python:3.11-slim
WORKDIR /srv
COPY hook.py /srv/hook.py
RUN pip install --no-cache-dir 'fastapi>=0.110' 'uvicorn[standard]>=0.29'
EXPOSE 8080
CMD ["uvicorn", "hook:app", "--host", "0.0.0.0", "--port", "8080"]
```

Bring the hook up alongside lakeFS:

```bash
docker compose up -d --build hook
curl -s http://localhost:8080/healthz | tee results/hook_healthz.txt
```

Expected output:

```json
{"ok":true}
```

**Checkpoint:** The hook container responds on `localhost:8080`. If the build fails, confirm that `code/Dockerfile` and `code/hook.py` are both present; Docker Compose uses `./code` as the build context.

## Step 5 — Install the pre-merge action on the repo

Hook actions live under `_lakefs_actions/` on the repo itself. Author the action spec and upload it:

```yaml
# code/pre-merge-pii-scrub-proof.yaml
name: pii-scrub-proof
on:
  pre-merge:
    branches:
      - main
hooks:
  - id: require-pii-scrub-report
    type: webhook
    description: "Require the source commit to carry a pii_scrub_report metadata URL"
    properties:
      url: "http://hook:8080/hooks/pii-scrub-proof"
      timeout: 15s
```

```bash
lakectl fs upload \
  -s code/pre-merge-pii-scrub-proof.yaml \
  lakefs://sft-chat-lab02/main/_lakefs_actions/pre-merge-pii-scrub-proof.yaml

lakectl commit lakefs://sft-chat-lab02/main \
  --message "chore(policy): install pre-merge pii-scrub-proof hook" \
  --metadata hook_version=v0.1.0
```

**Checkpoint:** `lakectl log lakefs://sft-chat-lab02/main --amount 2` shows the new hook-config commit on `main`. The hook URL uses the Docker Compose service name `hook` (not `localhost`) because lakeFS calls out to the webhook from inside the compose network.

## Step 6 — Attempt a merge that should be blocked

```bash
set +e   # we expect a non-zero exit
lakectl merge \
  lakefs://sft-chat-lab02/dev-q3 \
  lakefs://sft-chat-lab02/main \
  --message "release(sft-chat-lab02): first attempt — should be blocked" \
  2>&1 | tee results/merge_blocked.txt
set -e
```

Expected pattern (exact phrasing depends on the lakeFS CLI version):

```
Error running hook action ... pii-scrub-proof hook failed ... HTTP 422 ... pii_scrub_report metadata missing or empty
```

Verify from the hook's log:

```bash
docker compose exec hook cat /var/log/hook.log | tee -a results/merge_blocked.txt
```

The log line should carry `"decision": "deny"` and the reason string from `hook.py`.

**Checkpoint:** The merge did **not** complete; `lakectl log lakefs://sft-chat-lab02/main --amount 2` still shows only the two prior commits (the initial commit + the hook-install commit). If the merge succeeded, re-read §"Hooks" in Chapter 03 — the common cause is the hook YAML's `on.pre-merge.branches` set to the wrong branch (it filters by the **destination** branch, which is `main` here).

## Step 7 — Add the missing metadata and re-attempt

Create a new commit on `dev-q3` with the `pii_scrub_report` metadata set, then retry.

```bash
# touch another shard (any change is fine) to produce something to commit
echo '{"id":"row-002","instruction":"example","response":"example"}' > /tmp/row2.jsonl
lakectl fs upload \
  -s /tmp/row2.jsonl \
  lakefs://sft-chat-lab02/dev-q3/data/scrubbed/shard-001.jsonl

lakectl commit lakefs://sft-chat-lab02/dev-q3 \
  --message "feat(scrubbed): add second shard with PII-scrub proof" \
  --metadata pipeline_git_sha=deadbeefdeadbeefdeadbeefdeadbeefdeadbeef \
  --metadata pii_scrub_report="s3://example-datasets/reports/pii_report-2026-10-15.json"

lakectl log lakefs://sft-chat-lab02/dev-q3 --amount 1 | tee results/commit_withproof.txt

# now the merge should succeed
lakectl merge \
  lakefs://sft-chat-lab02/dev-q3 \
  lakefs://sft-chat-lab02/main \
  --message "release(sft-chat-lab02): second attempt — proof present" \
  2>&1 | tee results/merge_allowed.txt

lakectl log lakefs://sft-chat-lab02/main --amount 4 | tee results/main_log.txt
docker compose exec hook cat /var/log/hook.log | tee -a results/merge_allowed.txt
```

Expected pattern:

```
Merged ... into main
```

And the hook log shows a second entry with `"decision": "allow"` and the `pii_scrub_report` URL.

**Checkpoint:** `main` now shows a merge commit at the tip; the hook's log file records one `deny` followed by one `allow`. If the second merge was also blocked, the usual cause is that lakeFS only inspects the **merge-source commit's** metadata — confirm that `commit_withproof.txt` actually carries `pii_scrub_report`.

## Step 8 — Write `hook_contract.md`

Open `results/hook_contract.md` and record what the hook contract is, why Chapter 03 names hooks as the policy-enforcement surface, and what this lab demonstrated.

```markdown
<!-- results/hook_contract.md -->
# lakeFS pre-merge hook contract

## What the hook does

- Fires on `pre-merge` with destination `main`.
- Reads the source commit's metadata.
- Returns 200 if `pii_scrub_report` is set and non-empty; 422 otherwise.
- lakeFS blocks the merge iff the response is non-200 (Chapter 03 §"Hooks").

## What this lab demonstrated

1. A commit without `pii_scrub_report` metadata on the source branch cannot
   land on `main`. The `lakectl merge` call returns a non-zero exit code and
   the merge does not appear in `main`'s log. (`results/merge_blocked.txt`.)
2. A commit with `pii_scrub_report` metadata on the source branch merges.
   (`results/merge_allowed.txt`, `results/main_log.txt`.)
3. The hook's log file records the decision and reason for every call.

## Why hooks, not CI

Chapter 03 §"Hooks — pre-commit and pre-merge policy gates" is explicit:
"[hooks are] the lakeFS-native way to *enforce* pipeline policies — not run
them as advisory steps a human might skip." A CI step a developer can bypass
with `[skip ci]` or merge-admin override is not enforcement; a pre-merge hook
is. The hook runs **inside the lakeFS server's event loop** on the merge
code path; no amount of client-side workaround bypasses it.

## What this lab did NOT do

- No real mod-110 PII scrub ran. The hook checked only that the metadata
  **key** is present, not that the URL resolves to a signed report. For a
  production hook, extend the body: fetch the URL, verify its `cosign`
  signature (Chapter 08), and confirm the report's own `commit_id` field
  matches the source branch's commit SHA.
- No pre-commit schema check. Chapter 03 §"Hooks" names the four common
  gates: schema, data-quality, licence posture, contamination firewall.
  This lab implemented one; the others follow the same shape.
- No `revert` or `rollback` drill. Chapter 03 §"Merge, revert, rollback —
  the three operations that matter" is explicit that `revert` preserves
  auditability and `branch reset` (rollback) hides it — stick to revert.

## What to carry into Exercise 01

When the exercise compares DVC, lakeFS, and Pachyderm on the same dataset,
the lakeFS side gets this hook as its policy-enforcement surface. DVC has
no server-side hook (every check is client-side and skippable); Pachyderm
enforces policy by making the policy an input repo (Chapter 04 §"Cross vs.
union vs. join inputs"). The three enforcement models are what the
substrate-choice conversation is actually about — not the surface-level
`add` / `commit` / `push` syntax.
```

**Checkpoint:** `results/hook_contract.md` records the four pieces: what the hook does, what the lab demonstrated, why hooks over CI, and what was out of scope.

## Step 9 — Tear down

```bash
docker compose down -v
rm -rf lab02-repo   # local blockstore files
```

## Step 10 — What you have at the end

```
lab02-lakefs-hook/
├── code/
│   ├── Dockerfile
│   ├── hook.py
│   └── pre-merge-pii-scrub-proof.yaml
├── docker-compose.yaml
└── results/
    ├── pip_versions.txt
    ├── hook_healthz.txt
    ├── commit_noproof.txt
    ├── commit_withproof.txt
    ├── merge_blocked.txt
    ├── merge_allowed.txt
    ├── main_log.txt
    └── hook_contract.md
```

## Discussion

- The webhook contract is tiny: non-200 blocks, 200 allows. Chapter 03 §"Hooks" prescribes this because it keeps the server-side contract simple and language-agnostic — the hook can be in Python, Go, Rust, a Lua script embedded inside lakeFS, or a GitHub Actions webhook endpoint. The simpler the contract, the fewer the ways it can accidentally admit a bad commit.
- The hook's log file is deliberate. Chapter 03 §"Hooks" does not prescribe an audit-log shape, but the practical operating rule is: every hook decision must be auditable after the fact. The `/var/log/hook.log` line with `ts`, `decision`, `reason`, and `commit_id` is the minimal audit record.
- `main` is monotonic. Chapter 03 §"Merge, revert, rollback" is explicit that `main` should never rewind — downstream snapshot IDs pin to commit SHAs or tags, and a `main` that rewinds breaks them. The hook enforces this indirectly: a bad commit never gets *on* to `main`, so there is nothing to rewind.
- You did not need a MinIO or a real S3 bucket. lakeFS's local blockstore is suitable for development; Chapter 03 §"Operating notes" calls out versioned-bucket + object-lock as the production-posture extras. For this lab the policy-enforcement surface is what matters, not the underlying storage.
- The hook here checked only metadata presence. A stronger hook fetches the referenced `pii_scrub_report` URL, verifies its `cosign` signature (Chapter 08), parses the report, and checks that the report's own `commit_id` field agrees with the source commit SHA. That is the shape of a *bound* policy enforcement — the proof cannot be lifted from an unrelated snapshot without the mismatch being caught.

## If you want to go further (optional)

- **Add a pre-commit schema hook.** Chapter 03 §"Hooks" lists schema checks as a canonical pre-commit pattern. Author a second webhook that reads the write set of a `pre-commit` event, downloads a sample row from each Parquet file, and validates it against a pinned `pyarrow` schema. Block on drift.
- **Switch the hook to Lua.** lakeFS supports `lua` hooks that run in-process; no external service needed. The tradeoff is less expressive power but one fewer process to operate. Port `hook.py`'s logic to Lua and compare operational posture.
- **Add a pre-merge contamination-firewall check.** The canonical production pattern from Chapter 03 §"Hooks" is pre-merge re-running the mod-106 firewall on the diff. The webhook body fetches the source and destination branch manifests, computes the set of new rows, posts them to a contamination-check service, and blocks if any benchmark string lands in the diff.
- **Chain into Exercise 01.** The lakeFS half of that exercise's three-way substrate comparison gets this hook as its enforcement row in the comparison matrix. The DVC and Pachyderm halves get the equivalent enforcement surfaces (client-side `dvc.lock` review; Pachyderm input-repo versioning). The decision between the three substrates is the enforcement model, not the storage cost.
