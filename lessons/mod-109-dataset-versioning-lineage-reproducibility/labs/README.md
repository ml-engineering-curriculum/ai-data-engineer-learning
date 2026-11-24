# Labs for mod-109-dataset-versioning-lineage-reproducibility (Dataset Versioning, Lineage, and Reproducibility)

Guided, step-by-step hands-on sessions. Each lab exercises one sub-skill from the chapters in isolation and does **not** duplicate the module's [`exercises/`](../exercises/), which cover the end-to-end integrations.

| # | Title | Chapter | Duration |
|---|---|---|---|
| [01](lab-01-sha256-merkle-manifest-over-a-dvc-tree.md) | Build a SHA-256 Merkle manifest over a DVC-tracked snapshot | [Ch 02](../02-dvc-small-team-filesystem-versioning.md) + [Ch 08](../08-sigstore-and-slsa-signing-snapshots.md) | 60 min |
| [02](lab-02-lakefs-pre-merge-policy-hook.md) | Block a non-compliant merge with a lakeFS pre-merge hook | [Ch 03](../03-lakefs-branch-merge-rollback-on-object-storage.md) | 75 min |
| [03](lab-03-upstream-impact-query-against-marquez.md) | Run the upstream-impact query against a seeded Marquez | [Ch 06](../06-openlineage-and-marquez-authoring-lineage.md) + [Ch 07](../07-datahub-and-unity-catalog-consuming-lineage.md) | 75 min |
