<p align="center">
  <img src="./assets/images/blackdagger.png" width="140" alt="BlackDagger">
</p>

<h1 align="center">BlackDagger · Cart Workflows</h1>

<p align="center">
  Ten verified, offline-ready package, SBOM, drift, and rollback templates bundled directly into <strong>BlackDagger v3</strong> (<code>3.0.0-local</code>), plus 40 archived legacy Classic YAML definitions under <code>legacy-archive/</code>.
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
| [SBOM component check](portable/sbom-component-check.yaml) | Portable actions | Count SBOM components, verify spec metadata, render a brief, and archive the check artifact. |
| [Package signature gate](portable/package-signature-gate.yaml) | Portable actions | Normalize Ed25519 signature metadata, pause for human staging sign-off, and archive the approval ticket. |
| [Config drift audit](portable/config-drift-audit.yaml) | Portable actions | Compare baseline and observed workspace state keys offline and emit a drift verdict. |
| [Remediation plan triage](portable/remediation-plan-triage.yaml) | Portable actions | Summarize offline remediation counts, render a priority brief, pause for sign-off, and store the batch ticket. |
| [Bundle rollback drill](portable/bundle-rollback-drill.yaml) | Portable actions | Verify a prior bundle snapshot artifact with round-trip readback and a custom wrapper log. |

## Try Any Template in Seconds

1. Start BlackDagger with `./bin/blackdagger start-all`.
2. Open **Library → Cart**, pick any template, and click **Use template**.
3. Validate the graph in **Editor**, click **Start**, and compare **Masked output** against the [documented expected results](../../blackdagger/docs/source/components/workflow-collections.rst).

Every copied workflow receives its own stable ID and 20-revision version history, independent of future library updates.

## Maintaining This Collection

Keep each template's ID, filename, `portable/index.json`, and SHA-256 digest in sync, then verify all 30 workspace templates from the shared parent directory:

```sh
python3 -B blackdagger/acceptance/library.py
```

Read the [workflow authoring guide](../../blackdagger/docs/source/components/blackdagger-yamls.rst) before adding or modifying templates.

## Legacy Archive ([ARCHIVE.md](ARCHIVE.md))

All **40 historical Classic YAML files** are archived untouched under `legacy-archive/` with SHA-256 digests and static compatibility checks (`40/40` Classic static parse valid, `0/40` Portable valid) and remain strictly excluded from Portable execution.
