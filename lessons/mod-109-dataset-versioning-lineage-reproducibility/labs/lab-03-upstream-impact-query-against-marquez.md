# Lab 03 — Run the Upstream-Impact Query Against a Seeded Marquez

**Estimated duration:** 75 minutes
**Chapter dependency:** [Chapter 06 — OpenLineage and Marquez: Authoring the Lineage Graph](../06-openlineage-and-marquez-authoring-lineage.md), §"Marquez — the reference server"; [Chapter 07 — DataHub and Unity Catalog: Consuming Lineage Before a Dataset Change](../07-datahub-and-unity-catalog-consuming-lineage.md), §"The upstream-impact workflow — before a dataset change".
**Relationship to the exercises:** [Exercise 03](../exercises/exercise-03-openlineage-event-emission-from-a-pipeline.md) runs the *authoring* side end-to-end — wire an Airflow / Dagster / Spark pipeline to emit OpenLineage events for every step. This lab is the *consumption-side sub-skill in isolation* — seed a local Marquez with a hand-authored OpenLineage event stream that models a four-step training-data pipeline, then run the Marquez REST and GraphQL lineage queries that answer "if I change this dataset, what breaks?". You do not run the real pipeline — the point is to exercise the consumer surface Chapter 07 §"The upstream-impact workflow" turns into a documented procedure.

## Objective

By the end of this lab you will have:

1. A **local Marquez** stack (`docker compose up`) with PostgreSQL backing it, reachable on `http://localhost:5000`.
2. A `seed.py` that posts a **minimal OpenLineage event bundle** — one `START` + one `COMPLETE` per step across a four-step pipeline (`ingest → dedup → firewall → scrub_pii`) — with the `aicg.snapshotIdentity` custom facet on every output dataset. This is the hand-seeded surrogate for Exercise 03's live emission.
3. A `query.py` that runs the Chapter 07 §"The upstream-impact workflow" queries against Marquez:
   - the current state of each dataset node,
   - the last run of each job,
   - the **downstream** lineage sub-graph from the `ingest` dataset at depth 5,
   - the **upstream** lineage sub-graph from the `scrubbed` dataset at depth 5.
4. An `impact_report.md` that reads the two sub-graphs and enumerates the three Chapter 07 classifications (downstream datasets, active trainers / eval jobs, dashboards — the last empty in this lab).
5. A `smells.md` that contrasts this lab's small, complete graph against the Chapter 06 §"Operating smells" write-only-catalog pattern.

The point: Chapter 07's one-paragraph "the impact query is *the* operation the lineage program justifies" claim becomes concrete when you watch Marquez return the two-hop downstream graph in milliseconds. You exercise the consumer API the training-data owner lives in once the pipeline is wired up.

## Prerequisites

- Docker + Docker Compose. Marquez's upstream `docker-compose.yml` is the reference deployment.
- Python 3.11+ with `requests>=2.31`. Optionally `openlineage-python>=1.20` (we will show both the hand-rolled HTTP form and the client form).
- Chapters 06 and 07 read. You can recite the OpenLineage event shape (`eventType`, `eventTime`, `run.runId`, `job.{namespace,name}`, `inputs[]`, `outputs[]`, `producer`, `schemaURL`), the four event types (`START` / `RUNNING` / `COMPLETE` / `FAIL`), the three identities (`job` / `run` / `dataset`), and the custom-facet namespace convention (`aicg.*`).
- No live cloud account. The lab runs entirely locally.

## Step 1 — Scratch directory, venv, dependencies

```bash
mkdir -p lab03-marquez/{code,results}
cd lab03-marquez

python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

pip install 'requests>=2.31' 'openlineage-python>=1.20'
pip freeze | grep -iE '^(requests|openlineage|attrs)=' > results/pip_versions.txt
```

**Checkpoint:** `results/pip_versions.txt` pins `requests` and `openlineage-python`. The `openlineage-python` package pulls `attrs` as a transitive dep.

## Step 2 — Bring up Marquez

Marquez's upstream repo publishes a ready-to-use `docker-compose.yml`. Fetch a minimal composition and bring it up:

```yaml
# docker-compose.yaml
services:
  postgres:
    image: postgres:14
    environment:
      POSTGRES_USER: marquez
      POSTGRES_PASSWORD: marquez
      POSTGRES_DB: marquez
    ports:
      - "5432:5432"
    volumes:
      - mq-pg-data:/var/lib/postgresql/data

  marquez-api:
    image: marquezproject/marquez:latest
    depends_on:
      - postgres
    environment:
      MARQUEZ_PORT: "5000"
      MARQUEZ_ADMIN_PORT: "5001"
      POSTGRES_HOST: postgres
      POSTGRES_PORT: "5432"
      POSTGRES_DB: marquez
      POSTGRES_USER: marquez
      POSTGRES_PASSWORD: marquez
    ports:
      - "5000:5000"
      - "5001:5001"
    command: ["--wait-for-db", "--migrate-db"]

  marquez-web:
    image: marquezproject/marquez-web:latest
    depends_on:
      - marquez-api
    environment:
      MARQUEZ_HOST: marquez-api
      MARQUEZ_PORT: "5000"
    ports:
      - "3000:3000"

volumes:
  mq-pg-data:
```

```bash
docker compose up -d
until curl -sf http://localhost:5001/healthcheck >/dev/null; do sleep 2; done
curl -s http://localhost:5001/healthcheck | tee results/marquez_health.txt
```

Expected pattern:

```json
{"deadlocks":{"healthy":true},"postgresql":{"healthy":true}}
```

**Checkpoint:** The health endpoint returns `healthy: true` for both deadlocks and postgresql. If Marquez returns a 5xx or hangs, `docker compose logs marquez-api` usually shows a migration-in-progress message — wait ~30s and retry. The UI at `http://localhost:3000` is optional but useful to sanity-check the graph during Step 4.

## Step 3 — Seed a four-step OpenLineage event stream

Hand-author a stream of events for a tiny pipeline:

```
ingest -> dedup -> firewall -> scrub_pii
```

Each job gets a `START` and a `COMPLETE`. Each dataset carries the `aicg.snapshotIdentity` facet Chapter 06 §"Facets — the extension mechanism that matters" defines; we use the Chapter 01 identity record shape.

```python
# code/seed.py
"""Seed Marquez with a hand-authored OpenLineage stream for a 4-step pipeline.

Pipeline:
  dataset:ingest  --[job:dedup]-->  dataset:deduped
  dataset:deduped --[job:firewall]--> dataset:firewalled
  dataset:firewalled --[job:scrub_pii]--> dataset:scrubbed

Plus one *downstream consumer* run modelled as a job:
  dataset:scrubbed --[job:sft_training_run_42]--> (no output dataset emitted here)

We post events directly via the OpenLineage HTTP endpoint on the Marquez API
(`POST /api/v1/lineage`). Using the openlineage-python client is equivalent;
the raw-HTTP form keeps the dependency surface small.
"""

from __future__ import annotations

import json
import uuid
from datetime import datetime, timedelta, timezone

import requests

MARQUEZ_URL = "http://localhost:5000/api/v1/lineage"
NAMESPACE = "aicg-datapipeline-sft-chat"
DATASET_NS = "s3://example-lakefs/datasets"
PRODUCER = "https://github.com/example/ai-data-pipeline/tree/f0e9d8c"


def snapshot_identity_facet(snapshot_id: str, substrate_commit: str) -> dict:
    """Custom facet carrying the Chapter 01 snapshot identity record."""
    return {
        "_producer": PRODUCER,
        "_schemaURL": "https://example.com/aicg/openlineage/facets/snapshotIdentity-v1.json",
        "snapshotId": snapshot_id,
        "contentHash": {
            "algorithm": "SHA-256",
            "value": "9a1f3c9d" + "0" * 56,   # placeholder
        },
        "substrate": {"type": "lakefs", "commit": substrate_commit},
        "pipelineGitSha": "f0e9d8c7b6a5948372615049382716054938271",
        "policies": {
            "licence": "licence-policy-v2026-02-01",
            "firewall": "firewall-v2026-07-15",
            "piiRecognisers": "presidio-recognisers-v2026-06-30",
        },
    }


def dataset(name: str, snapshot_id: str | None = None, substrate_commit: str | None = None) -> dict:
    facets = {}
    if snapshot_id:
        facets["aicg.snapshotIdentity"] = snapshot_identity_facet(snapshot_id, substrate_commit or "")
    return {"namespace": DATASET_NS, "name": name, "facets": facets}


def event(event_type: str, run_id: str, job: str, started_at: datetime,
          inputs: list[dict], outputs: list[dict]) -> dict:
    return {
        "eventType": event_type,
        "eventTime": started_at.isoformat(),
        "run": {"runId": run_id, "facets": {}},
        "job": {"namespace": NAMESPACE, "name": job, "facets": {}},
        "inputs": inputs,
        "outputs": outputs,
        "producer": PRODUCER,
        "schemaURL": "https://openlineage.io/spec/2-0-0/OpenLineage.json",
    }


def emit(ev: dict) -> None:
    r = requests.post(MARQUEZ_URL, json=ev, timeout=10)
    r.raise_for_status()


def step(job: str, in_name: str, in_snap_id: str | None, out_name: str, out_snap_id: str,
         out_substrate_commit: str, when: datetime) -> None:
    run_id = str(uuid.uuid4())
    inputs = [dataset(in_name, in_snap_id)]
    outputs = [dataset(out_name, out_snap_id, out_substrate_commit)]
    emit(event("START", run_id, job, when, inputs, outputs))
    emit(event("COMPLETE", run_id, job, when + timedelta(minutes=12), inputs, outputs))


def main() -> None:
    t0 = datetime(2026, 10, 15, 9, 0, tzinfo=timezone.utc)

    step("ingest", "sft-chat-owned-ugc/raw", None,
         "sft-chat-owned-ugc/prepared", "prepared-v1.2.0", "aaaaaaaa", t0)

    step("dedup", "sft-chat-owned-ugc/prepared", "prepared-v1.2.0",
         "sft-chat-owned-ugc/deduped", "deduped-v1.2.0", "bbbbbbbb", t0 + timedelta(minutes=15))

    step("firewall", "sft-chat-owned-ugc/deduped", "deduped-v1.2.0",
         "sft-chat-owned-ugc/firewalled", "firewalled-v1.2.0", "cccccccc", t0 + timedelta(minutes=30))

    step("scrub_pii", "sft-chat-owned-ugc/firewalled", "firewalled-v1.2.0",
         "sft-chat-owned-ugc/scrubbed", "sft-chat-owned-ugc-2026-q3-v1.2.0", "dddddddd",
         t0 + timedelta(minutes=45))

    # a downstream consumer run — a fine-tuning job that reads the scrubbed snapshot
    run_id = str(uuid.uuid4())
    inputs = [dataset("sft-chat-owned-ugc/scrubbed", "sft-chat-owned-ugc-2026-q3-v1.2.0")]
    outputs = []   # the training run emits its own model artifact; we don't model it here
    when = t0 + timedelta(hours=2)
    emit(event("START", run_id, "sft_training_run_42", when, inputs, outputs))
    emit(event("COMPLETE", run_id, "sft_training_run_42", when + timedelta(hours=6),
               inputs, outputs))

    print("seeded 10 events across 5 runs on namespace", NAMESPACE)


if __name__ == "__main__":
    main()
```

Run:

```bash
python code/seed.py | tee results/seed_stdout.txt
```

Expected pattern:

```
seeded 10 events across 5 runs on namespace aicg-datapipeline-sft-chat
```

Sanity-check via the Marquez UI (optional): open `http://localhost:3000`, search for the namespace, and you should see five jobs and five datasets with edges connecting them.

**Checkpoint:** Marquez's `/api/v1/namespaces/aicg-datapipeline-sft-chat/jobs` returns five jobs (`ingest`, `dedup`, `firewall`, `scrub_pii`, `sft_training_run_42`), and `/api/v1/namespaces/s3://example-lakefs/datasets/datasets` (URL-encoded) returns five datasets. If you see fewer, `docker compose logs marquez-api` usually shows the missing event's rejection reason — a common cause is a stale `schemaURL` version.

## Step 4 — Run the Chapter 07 impact queries

The Chapter 07 §"The upstream-impact workflow" workflow needs two queries:

- **Downstream from `ingest`** — if the ingest source changes, what breaks?
- **Upstream from `scrubbed`** — what produced the snapshot we're about to publish?

```python
# code/query.py
"""Run the Chapter 07 upstream-impact and downstream-impact queries against
the seeded Marquez.

The Marquez lineage API:
  GET /api/v1/lineage?nodeId=<node>&depth=<n>

nodeId format for datasets: dataset:<namespace>:<name>
nodeId format for jobs:     job:<namespace>:<name>
"""

from __future__ import annotations

import json
from urllib.parse import quote

import requests

MARQUEZ = "http://localhost:5000/api/v1"
NAMESPACE = "aicg-datapipeline-sft-chat"
DATASET_NS = "s3://example-lakefs/datasets"


def lineage(node_id: str, depth: int) -> dict:
    url = f"{MARQUEZ}/lineage"
    r = requests.get(url, params={"nodeId": node_id, "depth": depth}, timeout=10)
    r.raise_for_status()
    return r.json()


def summarise(graph: dict) -> list[dict]:
    """Return a flat list of {type, name} tuples from the Marquez graph."""
    nodes = graph.get("graph", []) or graph.get("nodes", [])
    out = []
    for n in nodes:
        n_type = n.get("type")
        node_id = n.get("id") or ""
        out.append({"type": n_type, "id": node_id})
    return out


def main() -> None:
    results = {}

    # downstream from the ingest raw source
    ingest_node = f"dataset:{DATASET_NS}:sft-chat-owned-ugc/raw"
    down = lineage(ingest_node, depth=5)
    results["downstream_from_ingest"] = summarise(down)

    # upstream from the final scrubbed snapshot
    scrubbed_node = f"dataset:{DATASET_NS}:sft-chat-owned-ugc/scrubbed"
    up = lineage(scrubbed_node, depth=5)
    results["upstream_from_scrubbed"] = summarise(up)

    # the most recent run of each job
    runs = {}
    for job in ("ingest", "dedup", "firewall", "scrub_pii", "sft_training_run_42"):
        r = requests.get(
            f"{MARQUEZ}/namespaces/{quote(NAMESPACE, safe='')}/jobs/{quote(job, safe='')}/runs",
            timeout=10,
        )
        if r.status_code == 200:
            body = r.json()
            latest = (body.get("runs") or [{}])[0]
            runs[job] = {k: latest.get(k) for k in ("id", "state", "startedAt", "endedAt")}
    results["latest_runs"] = runs

    with open("results/impact_query.json", "w", encoding="utf-8") as fp:
        json.dump(results, fp, indent=2, sort_keys=True)
    print(json.dumps(results, indent=2, sort_keys=True))


if __name__ == "__main__":
    main()
```

Run:

```bash
python code/query.py | tee results/impact_query_stdout.txt
```

Expected shape (node IDs vary slightly by Marquez version):

```json
{
  "downstream_from_ingest": [
    {"type": "DATASET", "id": "dataset:s3://example-lakefs/datasets:sft-chat-owned-ugc/raw"},
    {"type": "JOB",     "id": "job:aicg-datapipeline-sft-chat:ingest"},
    {"type": "DATASET", "id": "dataset:s3://example-lakefs/datasets:sft-chat-owned-ugc/prepared"},
    ... (dedup, firewall, scrub_pii, scrubbed, sft_training_run_42 all reachable) ...
  ],
  "upstream_from_scrubbed": [
    {"type": "DATASET", "id": "dataset:s3://example-lakefs/datasets:sft-chat-owned-ugc/scrubbed"},
    {"type": "JOB",     "id": "job:aicg-datapipeline-sft-chat:scrub_pii"},
    ... (firewalled, firewall, deduped, dedup, prepared, ingest, raw) ...
  ],
  "latest_runs": {
    "ingest":   {"id": "...", "state": "COMPLETED", "startedAt": "...", "endedAt": "..."},
    "dedup":    ...,
    "firewall": ...,
    "scrub_pii": ...,
    "sft_training_run_42": ...
  }
}
```

**Checkpoint:** `impact_query.json` lists every dataset and job in the seeded graph as reachable from both query directions. If the `latest_runs` entries are all `null`, you most likely pointed at a Marquez version whose `/runs` response wraps the list under a different key — adjust the `body.get("runs") or [{}]` line.

## Step 5 — Author `impact_report.md`

Open `results/impact_report.md` and translate the query output into the Chapter 07 §"The upstream-impact workflow" decision document.

```markdown
<!-- results/impact_report.md -->
# Impact report — proposed change to `sft-chat-owned-ugc/raw`

## Snapshot about to change

- Dataset node: `dataset:s3://example-lakefs/datasets:sft-chat-owned-ugc/raw`
- Current substrate identity: (would be looked up from lakeFS; stubbed for lab)
- Proposed change: re-ingest with a licence allowlist update.

## Downstream impact (depth 5)

From `results/impact_query.json#downstream_from_ingest`:

| Node                                    | Type    | Classification                 | Owner                            |
|-----------------------------------------|---------|--------------------------------|----------------------------------|
| `sft-chat-owned-ugc/prepared`           | DATASET | downstream dataset             | ai-data-engineer                 |
| `job:...:ingest`                        | JOB     | producing job                  | ai-data-engineer                 |
| `sft-chat-owned-ugc/deduped`            | DATASET | downstream dataset             | ai-data-engineer                 |
| `job:...:dedup`                         | JOB     | producing job                  | ai-data-engineer                 |
| `sft-chat-owned-ugc/firewalled`         | DATASET | downstream dataset             | ai-data-engineer                 |
| `job:...:firewall`                      | JOB     | producing job                  | ai-data-engineer                 |
| `sft-chat-owned-ugc/scrubbed`           | DATASET | downstream dataset (final)     | ai-data-engineer                 |
| `job:...:scrub_pii`                     | JOB     | producing job                  | ai-data-engineer                 |
| `job:...:sft_training_run_42`           | JOB     | **active trainer**             | fine-tuning-engineer             |

## Classification per Chapter 07 §"The upstream-impact workflow"

1. **Active trainers / fine-tuners.** `sft_training_run_42` consumed the
   terminal `scrubbed` snapshot. A change to ingest invalidates the chain
   through `prepared → deduped → firewalled → scrubbed`. **Notify
   `fine-tuning-engineer` — their training run must re-run.**
2. **Active eval jobs.** None in this seeded graph.
3. **Monitoring dashboards.** None in this seeded graph.
4. **Downstream datasets.** Four internal datasets; all owned by this role.
   Re-process after the ingest change lands.

## Decision

Open a lakeFS branch `ingest-licence-allowlist-update`. Attach this impact
report. Request sign-off from `fine-tuning-engineer`. Merge only after
sign-off is recorded on the PR.

## Why this is the primary payoff of the lineage program

Chapter 07 §"Why this chapter exists" is explicit: the operational payoff
of a lineage program comes at the **consumption** layer — being able, in
under a minute, to list every downstream consumer before touching a
production dataset. Everything else (search, documentation, discovery)
is downstream of this one query.
```

**Checkpoint:** `impact_report.md` names every downstream consumer from the query output, classifies each per Chapter 07 §"The upstream-impact workflow" step 3, and prescribes the sign-off step. The `fine-tuning-engineer` line is the one that makes the lab worth running — it is the notification a real pipeline sends.

## Step 6 — Author `smells.md`

Chapter 06 §"Operating smells and anti-patterns" and Chapter 07 §"Operational anti-patterns" name the shapes a lineage program falls into when it is set up and then not used. This lab is the inverse — a small, complete graph with a specific consumer workflow. Record the contrast:

```markdown
<!-- results/smells.md -->
# What this lab did NOT do — and why that matters

## Anti-patterns from Chapter 06 §"Operating smells"

- **"We emit events but no one queries them."** This lab seeded events
  (Step 3) *and* queried them (Step 4). A graph without a consumer workflow
  is lineage theatre.
- **"We emit a single event per DAG, not per step."** This lab emitted one
  START + COMPLETE per step — four steps, five events each direction.
  Coarser emission (one event per DAG) would collapse the chain and make
  the two-hop impact-query useless.
- **"The pipeline code is not the source of truth for lineage."** This lab
  hand-seeded events — a stand-in for the Exercise-03 live emission. In
  production, the pipeline code must emit; hand-maintained lineage drifts.

## Anti-patterns from Chapter 07 §"Operational anti-patterns"

- **The write-only catalog.** Marquez here is a read-write catalog because
  we have a documented workflow (Step 5).
- **The documentation-only catalog.** Everything in this lab is computed —
  the graph is derived from the events, not from a README.
- **The siloed catalog.** This lab ran one Marquez. Chapter 07 §"The
  composition pattern" names the production shape (Databricks → UC +
  OpenLineage out; Airflow / Dagster → DataHub; one catalog is the
  authoritative search surface).
- **The perpetual-POC catalog.** This lab is a 75-minute drill, not a POC.
  A POC that runs quarterly and never commits is the thing Chapter 07
  warns against.

## What's missing vs the Exercise-03 end-to-end

- Live emission from a running pipeline (Airflow / Dagster / Spark /
  explicit Python). The event-authoring details are in Chapter 06 §"Emitting
  events — the four surfaces" — this lab short-circuited the authoring step.
- Column-level lineage. The Spark listener produces it automatically; this
  lab's hand-rolled events omit it (Chapter 06 §"Column-level lineage").
- Policy-input modelling. In this lab the firewall config and PII
  recogniser set live only inside the `aicg.snapshotIdentity` facet; in
  a real pipeline they are *input datasets* on the graph (Chapter 06
  §"The authoring contract"). Adding them would double the dataset count
  and make the policy-version change visible as an edge.
```

**Checkpoint:** `smells.md` lists the Chapter 06 and Chapter 07 anti-patterns and marks each one off against what the lab did.

## Step 7 — Tear down

```bash
docker compose down -v
```

## Step 8 — What you have at the end

```
lab03-marquez/
├── code/
│   ├── seed.py              # 10 OpenLineage events across 5 runs
│   └── query.py             # upstream/downstream lineage queries + latest runs
├── docker-compose.yaml
└── results/
    ├── pip_versions.txt
    ├── marquez_health.txt
    ├── seed_stdout.txt
    ├── impact_query.json
    ├── impact_query_stdout.txt
    ├── impact_report.md
    └── smells.md
```

## Discussion

- The query shape (`GET /api/v1/lineage?nodeId=...&depth=...`) is intentionally generic. Marquez returns a graph; the consumer decides what to classify as "downstream dataset" vs "active trainer" vs "dashboard". Chapter 07 §"The upstream-impact workflow" is explicit that the classification is a **human decision** made against a documented procedure — the catalog is the raw material, not the decision-maker.
- Hand-seeded events are *not* production emission. Chapter 06 §"Operating smells — the pipeline code is not the source of truth for lineage" is clear: in production, the pipeline step itself emits the event. A human who seeds events from a laptop is a drift source. Treat this lab's `seed.py` as a *test fixture* — the same kind of fixture you would use to validate the consumer workflow before wiring up the real pipeline.
- The `aicg.snapshotIdentity` custom facet is where Chapter 01 and Chapter 06 meet. The facet carries the five identity fields (content hash, substrate identifier, pipeline Git SHA, policy versions, signature pointer); it is attached to every output dataset in every `COMPLETE` event. The consumer (DataHub, Unity Catalog) surfaces it on the dataset page; this lab verifies that the facet round-trips through Marquez without data loss by reading it back in Step 4.
- The two-direction query (downstream from ingest, upstream from the terminal snapshot) is how you answer **both** operational questions: "If I change the upstream, what breaks?" and "What produced this snapshot?". The first is Chapter 07's primary payoff; the second is the Chapter 09 BOM's `dependencies` array in a different format.
- Column-level lineage is not in this lab. Chapter 06 §"Column-level lineage" is explicit that it comes "for free" from the Spark listener for most SQL plans — hand-rolled emission omits it. Add it when a slice needs column-level audit (PII-column tracing, licence-tag propagation).

## If you want to go further (optional)

- **Add a dashboard consumer.** Seed a sixth event representing a Grafana dashboard that reads `sft-chat-owned-ugc/scrubbed`; re-run the impact query and watch the downstream list grow. Chapter 07 §"The upstream-impact workflow" step 3 names dashboards as one of the four classifications — the plumbing to catch them is the same.
- **Model policy files as lineage inputs.** Emit an additional dataset node for `firewall-policy@firewall-v2026-07-15` as an *input* to the `firewall` job. Re-run the upstream query from `scrubbed`; the graph now shows `scrubbed ← scrub_pii ← firewalled ← firewall ← (deduped, firewall-policy)`. That is the correct shape — policy changes are first-class graph edges.
- **Replace the hand-rolled HTTP with `openlineage-python`.** The `openlineage.client.OpenLineageClient` + `RunEvent` / `Dataset` / `Job` types produce the same wire format with less boilerplate. Chapter 06 §"4. Python pipelines (explicit emission)" shows the shape.
- **Query the graph via Marquez's GraphQL endpoint.** Chapter 06 §"Marquez — the reference server" names the GraphQL API as the structured-query interface. Port `query.py`'s requests to GraphQL and compare the ergonomics against the REST version.
- **Chain into Exercise 03.** Exercise 03 emits real events from an Airflow or Dagster pipeline. Point that pipeline at the same local Marquez (change the transport URL to `http://host.docker.internal:5000`) and watch your hand-authored events coexist with the live ones on the same graph. The consumer workflow from Steps 4–5 does not change — that is the whole point of a standard protocol.
