# Quiz 01 — Dataset Versioning, Lineage, and Reproducibility

**Module:** [mod-109 — Dataset Versioning, Lineage, and Reproducibility](../README.md)
**Format:** 10 multiple-choice questions, one correct answer per question.
**Suggested time:** 25 minutes.
**Coverage:** Chapters 01–09.

These questions test whether you can *use* the module's operators — defend the snapshot package as the binding between evidence and bytes, pick the right substrate per slice, emit and consume lineage programmatically, and compose Sigstore / SLSA / CycloneDX / SPDX signatures on top. They are not recall of chapter wording. Answer key with references is at the bottom.

---

## Q1. What makes a snapshot pointer "real"

A peer proposes that pinning a production training run to `s3://datasets/sft-chat/2026-q3/` is "fine because the bucket has versioning turned on". Chapter 01 names the five fields a snapshot identity must carry. Which option matches?

- **A.** A versioned S3 URL is sufficient — object-store versioning is the primitive the snapshot identity reduces to.
- **B.** **The pointer must carry all five of: a content-addressed hash (SHA-256 or equivalent, over bytes or a Merkle tree); a substrate identifier (DVC `.dvc` + MD5, lakeFS commit SHA, Pachyderm commit ID, Delta version, Iceberg snapshot ID); a pipeline version (Git SHA of the pipeline code); policy version pins (licence policy, firewall, PII recognisers); and signature + attestation (`cosign` signature plus SLSA provenance).** Chapter 01 §"The snapshot identity — what makes a pointer 'real'" names this as the defensibility floor. An S3 URL with versioning is at most a substrate identifier; the other four fields are what let a reviewer six months later reconstruct the bytes *and* the decisions that shaped them. A backup is byte-for-byte; a snapshot is byte-for-byte *plus* the evidence chain.
- **C.** A Git commit SHA on the pipeline repo is sufficient — the pipeline is the reproducibility contract and the data is incidental.
- **D.** A Datasheet URL is sufficient — human-readable documentation is the regulator-facing artifact and signatures are an engineering concern.

---

## Q2. DVC's MD5 and the supply-chain floor

A small research team runs DVC against an S3 remote and asks whether the `.dvc` file's MD5 is enough for the Sigstore signature in Chapter 08. Chapter 02 pins the response. Which option matches?

- **A.** Yes — MD5 is collision-vulnerable in the abstract but adequate for the DVC use case because the tracked objects are enumerated.
- **B.** Yes — DVC 3.x lets you switch the cache hash algorithm to SHA-256 via `.dvc/config`, so the MD5 shown in the pointer is only for display.
- **C.** **No. Chapter 02 §"Hashes, signatures, and the mod-109 chain" names DVC's MD5-by-default as below the supply-chain floor downstream procurement will accept, and notes that DVC 3.x does not expose a public config to switch the cache hash algorithm — `.dvc` files are MD5-only (issue #3069). The posture the chapter prescribes: compute a separate SHA-256 Merkle manifest over the DVC-tracked bytes at snapshot time and store it alongside the `.dvc` file; `cosign sign-blob` signs the SHA-256 Merkle root, not the MD5. Either treat the `.dvc` pointer as a *pointer only* and derive identity from the parallel SHA-256 manifest, or stop trusting DVC hashes for supply-chain purposes entirely.** The practical shape is the parallel-manifest option.
- **D.** No — switch to Git-LFS; Git-LFS uses SHA-256 natively.

---

## Q3. File-shaped vs row-shaped — lakeFS vs the lakehouse

A platform team has a 400 TB corpus of HTML pages on S3 (one object per crawled page) and a derived table of extracted (prompt, response) training rows updated every few hours. A junior engineer proposes putting both on lakeFS branches because "lakeFS gives git-for-data". Which chapter-aligned response matches?

- **A.** Correct — lakeFS covers both shapes; a single substrate reduces operational overhead.
- **B.** **Partially correct — the choice depends on the atom of change.** Chapter 03 §"When lakeFS fits" and Chapter 05 §"Nessie + lakeFS — pick one" split them: lakeFS brands branch / merge / rollback semantics onto object-store *prefixes* and is **file-shaped** — the atom of change is an object. The lakehouse substrates (Delta / Iceberg + Nessie) are **row-shaped** — the atom of change is a row, with ACID transactions and snapshot isolation at TB–PB scale. Row-by-row updates on a 400 TB prefix via lakeFS means re-hashing files per touch, which lakeFS does not naturally handle. The practical shape: keep the file-shaped HTML corpus on lakeFS; put the derived (prompt, response) table on Iceberg + Nessie (or Delta, if the shop is Databricks-centric). Real pipelines commonly run both substrates together.
- **C.** Correct — put everything on the lakehouse; Iceberg handles file-shaped data via `BinaryType` columns.
- **D.** Wrong — pick Pachyderm for both; Pachyderm's datum model handles row-by-row and file-by-file equally.

---

## Q4. Datum granularity and the `cross` input

A Pachyderm pipeline converts PDFs to Markdown and runs the mod-106 firewall per document. The firewall policy file lives in its own input repo (`firewall-policy`). A pipeline author uses `input.pfs(repo=markdown, glob="/*")` without the `cross` composition against the policy repo. Chapter 04 names the two things that break. Which option matches?

- **A.** Nothing breaks — the policy is "configuration" and does not belong in the pipeline's lineage.
- **B.** The datum count collapses to 1 because PFS inputs always join.
- **C.** **Two things break.** Chapter 04 §"Cross vs. union vs. join inputs" and §"The glob-pattern decision" are explicit: (1) the policy file is not an *input* to any datum, so a policy-version change does **not** invalidate the pipeline's datums — the firewall continues to run against yesterday's policy until the author remembers to touch the data side. (2) The `cross(data_repo, policy_repo)` pattern is the AI-pipeline-native shape: one datum per `(converted_doc, policy_file)` pair; a change to the single policy file invalidates **every** datum and forces a full re-audit, while a change to data invalidates only the touched datums. The practical rule: **policy changes trigger full re-processing; data changes trigger incremental re-processing.** This is a correctness property — policy inputs must be modelled as lineage inputs, not as configuration parameters (Chapter 06 says the same thing in OpenLineage terms).
- **D.** Nothing breaks — add a post-hoc `pachctl inspect job` check to see if the policy changed.

---

## Q5. Delta vs Iceberg + Nessie — the practical decision

A team is standing up a new training-row table (`aicg.sft_chat_owned_ugc_2026_q3`) and asks whether to put it on Delta Lake or Iceberg + Nessie. The organisation is **not** on Databricks; the primary query engines are Trino and Flink; the team wants Git-like branch / tag / merge over the table. Which chapter-aligned answer matches?

- **A.** Pick Delta — Delta's `CLONE` provides shallow branch semantics that match Nessie's capabilities.
- **B.** Pick either — both support branching; the decision is cosmetic.
- **C.** **Pick Iceberg + Nessie.** Chapter 05 §"Iceberg vs. Delta — the practical distinctions" and §"Nessie — Git-like semantics on top of Iceberg" pin the heuristic: Databricks + Unity Catalog → Delta; vendor-neutral or Trino / Flink-native → Iceberg + Nessie. Iceberg has first-class *table branches* and *tags* in the spec; Delta's native branching is weaker and `CLONE` is the workaround. Iceberg also supports **partition evolution** (repartition without a rewrite) and a broader file-format set (Parquet / ORC / Avro). Nessie adds Git-like **branches**, **tags**, **merge**, and **revert** as a *catalog*; a reference-scoped read (`nessie://aicg_prod/v1.2.0/aicg.sft_chat_owned_ugc_2026_q3`) resolves the current metadata file on that branch. Downstream snapshot identity under Nessie is `(catalog, branch_or_tag, table, iceberg_snapshot_id)` — the tag is the stable name, the Iceberg snapshot ID is the resolve-to identity.
- **D.** Pick Delta — `VACUUM` deletes old versions by default, which is a storage benefit; Iceberg retains history indefinitely.

---

## Q6. OpenLineage — policies are lineage inputs, not configuration

A reviewer asks a pipeline author to show which firewall-policy version produced a given snapshot. The pipeline emits OpenLineage events for every Spark / Python step, but the author modelled the mod-106 firewall config as a Python argument rather than a lineage input. Chapter 06 names the problem and the fix. Which option matches?

- **A.** No problem — the config is already pinned by the `aicg.contaminationFirewall` custom facet, which is the authoritative record.
- **B.** No problem — the pipeline code's Git SHA covers policy versioning because configs are checked into the repo.
- **C.** **Problem — policies must be modelled as lineage inputs, not configuration parameters.** Chapter 06 §"The authoring contract — what every pipeline step must emit" is explicit: a step that applies the mod-106 firewall has the firewall config file as a *lineage input*, not a configuration parameter. Pre-dedup data + firewall config → post-firewall data is a three-node subgraph. The fix is to declare the policy dataset in the `inputs[]` of the `START` event (same shape as any other dataset), so a reviewer walking from the output dataset back one hop sees the firewall-config dataset and its version. §"Facets — the extension mechanism that matters" names the custom `aicg.snapshotIdentity` facet as the bundle that carries the Chapter 01 identity record, but the facet is *additive* to the lineage-input modelling, not a substitute. Lineage must be derived from the pipeline, not described alongside it — if humans update a facet separately from the pipeline, it drifts.
- **D.** Problem — delete the OpenLineage emission and keep the firewall-version pin in the ML-BOM only.

---

## Q7. The upstream-impact query — what the lineage program is actually for

A data engineer is about to change the schema of `aicg.sft_chat_owned_ugc_2026_q3` by renaming `prompt` to `instruction`. Which chapter-aligned workflow matches?

- **A.** Merge the rename directly; downstream consumers will fail loudly and update their code.
- **B.** Ship a global schema migration tool and let it auto-fix every reader.
- **C.** **Run the downstream-impact query against the catalog before touching the dataset.** Chapter 07 §"The upstream-impact workflow — before a dataset change" lays out the six steps: (1) resolve the production snapshot identity (lakeFS tag, Iceberg snapshot ID, Delta version); (2) run the downstream impact query on that dataset — DataHub GraphQL `lineage(input: {direction: DOWNSTREAM, degree: [1,2,3]})` or the Unity Catalog `system.access.table_lineage` SQL form — to enumerate every job, model, dashboard, and eval run that read it in the last 90 days; (3) classify the consumers (active trainers / eval jobs / monitoring dashboards / downstream datasets) and route the notifications (fine-tuning-engineer for trainers, model-evaluation-engineer for eval, dashboard owners); (4) open a lakeFS or Nessie branch with the change and attach the impact list to the PR; (5) get sign-off from each affected consumer's owner — the sign-off is the documented decision; (6) merge the new snapshot and update the pinned version in each affected consumer. Chapter 07 is explicit that the impact query is **the** operation the lineage program justifies — every other benefit (search, documentation, discovery) is downstream of being able to answer this question quickly.
- **D.** Emit a Slack message to `#data` and proceed after 24 hours of silence.

---

## Q8. Sigstore keyless vs key-based — and why Rekor matters

A CI pipeline signs snapshots with `cosign sign-blob` under the GitHub Actions OIDC identity. A security reviewer argues that keyless signatures are "less trustworthy" than a long-lived team-managed key stored in KMS, because the OIDC token is "ephemeral". Chapter 08 names the correct framing. Which option matches?

- **A.** The reviewer is correct — long-lived keys are strictly more defensible and Rekor is irrelevant to adversarial review.
- **B.** The reviewer is correct — keyless signing is a developer-ergonomics convenience and should not touch production.
- **C.** **The reviewer is inverting the trust model.** Chapter 08 §"Sigstore in one page" and §"Rekor — the public transparency log" are explicit: keyless signatures are **short-lived** (10-minute Fulcio certs bound to an OIDC identity), so a stolen private key has a tiny usability window. Every Sigstore signature is written to **Rekor**, an append-only public transparency log; a verifier checks that the signature appears in Rekor before trusting it, and a signer who wants to deny a signature must also deny the Rekor entry — difficult, because the log is append-only and widely replicated. Rekor is the **public anchor** — downstream audit requires no access to the organisation's internal systems to verify. The hybrid posture Chapter 08 §"Operating discipline" prescribes: keyless + OIDC for human-authored CI signatures; KMS with workload identity for pipeline-identity signing; long-lived keys reserved for signer identities that outlive humans. A signature program that bypasses Rekor is a filing cabinet, not evidence.
- **D.** The reviewer is correct — Rekor is only used for container images, not for blob artifacts.

---

## Q9. SLSA Build levels — the production floor for AI training data

A pipeline emits a SLSA v1.0 provenance predicate from its own GitHub Actions workflow and claims Build Level 3. Chapter 08 says this is almost certainly wrong. Which option matches?

- **A.** It is correct — any signed provenance is Level 3 by definition.
- **B.** It is correct — GitHub Actions is a hosted build platform, so provenance generated inside the workflow is Level 3.
- **C.** **It is almost certainly wrong — the predicate was generated by the workflow code itself, not by the hosted build platform's trust boundary.** Chapter 08 §"The SLSA levels — what each is" pins the Build-track levels: **Level 0** no guarantees; **Level 1** provenance exists — the floor, trivial to bypass or forge; **Level 2** provenance is generated and signed by a *hosted build platform*, so forging it requires an explicit attack against the platform; **Level 3** hardened builds, strong controls prevent build interference and protect signing secrets. A workflow-authored predicate meets L1 — provenance exists — not L2, because the trust boundary is the user's workflow code, not the hosted platform. L2 for GitHub Actions requires the `slsa-github-generator` project (or Buildkite Workload Identity + Fulcio, or GCP Cloud Build + Binary Authorization) so the platform generates and signs the provenance from inside its own trust boundary. The chapter's production floor for AI training-data pipelines is **SLSA Build L2**; L1 is a reasonable milestone for internal-only snapshots; L3 is reserved for the highest-assurance regimes (regulated GPAI model-release, medical-device AI, etc.).
- **D.** It is correct — SLSA levels are self-asserted and the attestation is valid as long as the predicate parses.

---

## Q10. CycloneDX ML-BOM at the snapshot level — the dependencies array is what matters

A procurement reviewer asks for the training-data supply chain for model `sft-chat-assistant-v3.2.0`. The team has a per-source CycloneDX BOM from mod-102 but no snapshot-level BOM. Chapter 09 names what is missing. Which option matches?

- **A.** Nothing is missing — the mod-102 source-level BOMs are the authoritative supply-chain record; a snapshot-level BOM is redundant.
- **B.** Nothing is missing — attach the SLSA attestation to the model BOM; it carries the chain.
- **C.** **The snapshot-level BOM is the missing link.** Chapter 09 §"What's different from the mod-102 source-level entry" extends the mod-102 source-level entries one layer down: per snapshot, emit a `data` component (not a model component) whose `dependencies` array `dependsOn` each source-level BOM-ref, with per-snapshot `hashes` (SHA-256 of the Merkle manifest), `externalReferences` (distribution URL, Datasheet, Dataset Card, reports, `attestation` entries for the cosign bundle and SLSA jsonl), and `properties` under the `aicg:*` namespace that pin the snapshot ID, substrate, pipeline Git SHA, policy versions, Rekor entry, SLSA level, OpenLineage pointers, record count, and dedup / firewall / PII counts. The downstream model's BOM then `dependsOn` the snapshot's BOM-ref — the full chain `source → snapshot → model` is reconstructible by walking `dependencies`. Chapter 09 §"Operating smells" explicitly rejects "hand-authored BOM" and "one BOM per dataset re-emitted every run" — every *snapshot* gets its own BOM, generated from pipeline metadata, with its own `serialNumber`, `timestamp`, and content hash. The SLSA attestation references the BOM; the BOM does not replace it. Pair with SPDX 3.0 Dataset-profile element (typed `datasetType`, `anonymizationMethodUsed`, `confidentialityLevel`, `verifiedUsing` hash) for the regulated-industry / government-procurement line.

---

## Answer key

**Q1 — B.** Chapter 01 §"The snapshot identity — what makes a pointer 'real'" names five load-bearing fields: content-addressed hash, substrate identifier, pipeline version, policy version pins, and signature + attestation. §"What the snapshot package is **not**" explicitly draws the line against a backup — "backups are byte-for-byte copies with an RPO / RTO; snapshots are signed, policy-pinned evidence". §"The dataset is a supply chain, and the supply chain must be *signable*" and §"The regulatory frame" tie the identity fields to SLSA / Sigstore and the EU AI Act Article 53 training-data summary. A, C, D each collapse the five fields into one — the chapter's whole point is that all five matter.

**Q2 — C.** Chapter 02 §"Hashes, signatures, and the mod-109 chain" is explicit that MD5 is below the supply-chain floor, that DVC 3.x does not expose a public config option to switch the cache hash algorithm (tracking issue #3069), and prescribes the parallel SHA-256 Merkle manifest as the signing input. §"Operating notes that trip teams up" repeats the constraint. A denies the finding; B invents a non-existent config option; D proposes a tool switch the chapter does not endorse.

**Q3 — B.** Chapter 03 §"When lakeFS fits" names lakeFS as file-shaped — O(TB)–O(PB) object storage with S3-compatible tooling. Chapter 05 §"Nessie + lakeFS — pick one" pins the distinction: lakeFS is substrate-agnostic (branches on S3/GCS/Azure prefixes); Nessie is lakehouse-table-native with row-level ACID semantics inherited from the Iceberg / Delta table format. §"Peer uses in the track" on both chapters names the raw-HTML-crawl and derived-table split as the canonical pattern — two substrates in one pipeline. A denies the distinction; C invents a lakehouse workaround; D mis-attributes the row-shaped job to Pachyderm (Chapter 04's Pachyderm is pipeline-shaped — heavy per-item work with incremental re-runs — not row-shaped).

**Q4 — C.** Chapter 04 §"A worked example — a per-document pipeline" names the `cross(data_repo, policy_repo)` pattern verbatim and spells out the consequence: "policy changes trigger full re-processing; data changes trigger incremental re-processing." §"The glob-pattern decision" is where datum granularity lives (target 30 s – 10 min per datum). §"Cross vs. union vs. join inputs" formalises the three composition operators. Chapter 06 §"The authoring contract" says the same thing in OpenLineage terms — policy inputs are lineage inputs, not configuration parameters. A and D deny the finding; B invents semantics (PFS inputs do *not* always join — that is what `cross` / `union` / `join` are for).

**Q5 — C.** Chapter 05 §"Iceberg vs. Delta — the practical distinctions" names the four distinctions: catalog ecosystem (Delta deepest with Unity Catalog; Iceberg broader with REST / Glue / Nessie / Snowflake / Hive / JDBC / Polaris); branch / merge semantics (Iceberg first-class in spec; Delta weaker); partition evolution (Iceberg supports, Delta rewrites); file format (Iceberg supports Parquet / ORC / Avro, Delta is Parquet-only). §"Nessie — Git-like semantics on top of Iceberg" names Git-like branches, tags, merge, and revert on top of Iceberg (and recent-release Delta). §"Summary" encodes the heuristic: Databricks + Unity Catalog → Delta; vendor-neutral or Trino / Flink-native → Iceberg + Nessie. A invents a Delta capability (`CLONE` is not a branch); B denies the distinction; D over-generalises `VACUUM` — Chapter 05 §"Operational notes for Delta" explicitly warns against vacuuming inside the audit-retention window.

**Q6 — C.** Chapter 06 §"The authoring contract — what every pipeline step must emit" names the policy-input discipline: "a step that applies the mod-106 firewall has the firewall config file as a *lineage input*, not just a configuration parameter. Pre-dedup data + firewall config → post-firewall data is a three-node subgraph." §"Facets — the extension mechanism that matters" lists `aicg.contaminationFirewall` as a facet but Chapter 06 is explicit that facets are additive — the primary modelling is lineage-input, not metadata-blob. §"Operating smells" names "the pipeline code is not the source of truth for lineage" as the drift anti-pattern. A and B conflate metadata with structure; D destroys the lineage program.

**Q7 — C.** Chapter 07 §"The upstream-impact workflow — before a dataset change" lays out the six-step workflow verbatim: resolve snapshot identity → downstream impact query → classify consumers → open PR with impact list → get sign-off → merge and update pinned versions. §"DataHub — the open-source consumer" and §"Databricks Unity Catalog — the vendor-native consumer" give the GraphQL and SQL forms of the query. The chapter's §"Why this chapter exists" names the impact query as "*the* operation that lineage programs justify". A causes the harm the workflow exists to prevent; B is out of scope; D substitutes informal process for the documented workflow.

**Q8 — C.** Chapter 08 §"Sigstore in one page" names the three services (Fulcio, Rekor, cosign) and the short-lived-cert property of the keyless flow. §"Rekor — the public transparency log" names Rekor as the public anchor — "a signature that was never logged in Rekor is not considered valid by Sigstore verification". §"Operating discipline — the signature programme" prescribes the hybrid posture — keyless + OIDC for CI, KMS with workload identity for pipeline-identity signing, long-lived keys reserved for signer identities that outlive humans. §"Operating smells and anti-patterns" names "we use a single long-lived key for everything" as an anti-pattern because breach recovery is a nightmare. A, B, D each invert part of the trust model that Rekor's transparency log makes testable.

**Q9 — C.** Chapter 08 §"The SLSA levels — what each is" pins the Build-track levels. Level 1: provenance exists, trivial to bypass or forge — the floor. Level 2: provenance is generated and signed by a hosted build platform's own trust boundary. Level 3: hardened builds, strong controls against build interference and secret theft. §"The SLSA levels" is explicit that L2 for GitHub Actions requires the `slsa-github-generator` project (or an equivalent hosted-platform trust boundary), and that §"The SLSA levels" prescribes **SLSA Build L2** as the production floor for AI training-data pipelines. A, B, D each erase the trust-boundary distinction that separates L1 from L2.

**Q10 — C.** Chapter 09 §"What's different from the mod-102 source-level entry" and the worked snapshot-level BOM example together name the three things to pin: the snapshot is a `data` component not a model component; `dependencies` is where the supply chain lives (snapshot `dependsOn` sources, downstream models `dependsOn` snapshot); `properties` is the mod-109 `aicg:*` extension point. §"Validation and signing" chains the BOM into the Chapter 08 signature programme via `cosign attest-blob --type cyclonedx`. §"The full snapshot-signing matrix" names the four signed artifacts per snapshot (Merkle manifest, SLSA provenance, ML-BOM, SPDX). §"Operating smells and anti-patterns" explicitly rejects "hand-authored BOM" and "one BOM per dataset re-emitted every run" — per-snapshot BOMs generated from pipeline metadata are the correct discipline. A and B each try to short-circuit the chain; the dataset-side snapshot BOM is the mandatory middle node.
