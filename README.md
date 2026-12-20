<p align="center">
  <img src="./assets/images/blackdagger.png" width="140" alt="BlackDagger">
</p>

<h1 align="center">BlackDagger · Cart Workflows</h1>

<p align="center">
  Five verified, offline-ready package and migration templates bundled directly into <strong>BlackDagger v3</strong> (<code>3.0.0-local</code>), plus a tamper-evident audit archive of 40 legacy YAML definitions.
</p>

---

## Included Templates ([portable/index.json](portable/index.json))

| Template | Engine | What it demonstrates |
| --- | --- | --- |
| [Inventory totals](portable/inventory-totals.yaml) | Cross-edition (`jq`) | Count groups, sum available units, and find peak inventory. |
| [Package sizes](portable/package-sizes.yaml) | Cross-edition (`jq`) | Summarize minimum, maximum, and total package sizes in megabytes. |
| [Artifact versions](portable/artifact-versions.yaml) | Cross-edition (`jq`) | Count total entries and distinct revisions in an offline bundle. |
| [Release manifest report](portable/release-checksum-report.yaml) | Portable actions | Render, store, read back, and log a verified release manifest artifact. |
| [State migration check](portable/state-migration-check.yaml) | Portable actions | Exercise `state.set`, `state.get`, `state.diff`, and `state.list` before emitting a migration summary. |

## Try Any Template in Seconds

1. Start BlackDagger with `./bin/blackdagger start-all`.
2. Open **Library**, pick a template, and click **Use template**.
3. Validate the graph in **Editor**, click **Start**, and compare **Masked output** against the [documented expected results](../../blackdagger/docs/source/components/workflow-collections.rst).

Every copied workflow gets its own stable ID and 20-revision version history, independent of future library updates.

## Maintaining This Collection

Keep each template's ID, filename, `portable/index.json`, and SHA-256 digest in sync, then verify all 15 workspace templates from the shared parent directory:

```sh
python3 -B blackdagger/acceptance/library.py
```

Read the [workflow authoring guide](../../blackdagger/docs/source/components/blackdagger-yamls.rst) before adding or modifying templates.

## Legacy Archive ([ARCHIVE.md](ARCHIVE.md))

All **40 historical top-level YAML files** remain untouched and excluded from Portable execution. Each file is indexed with its SHA-256 digest and static compatibility check (`40/40` Classic static parse valid, `0/40` Portable valid).
