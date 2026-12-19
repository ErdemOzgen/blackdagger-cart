<p align="center">
  <img src="./assets/images/blackdagger.png" width="146" alt="BlackDagger">
</p>

# BlackDagger · Cart Workflows

The [portable index](portable/index.json) provides **5 reviewed, offline examples** for **BlackDagger v3** (3 cross-edition `jq` calculation templates and 2 multi-action portable templates).

## What's New in v3

- Added **Release manifest report** (`data.pick`, `template.render`, `artifact.write`, `artifact.read`, custom wrapper `manifest.log`) and **State migration check** (`state.set`, `state.get`, `state.diff`, `state.list`, `outputs.write`).
- Completed static Classic and Portable compatibility analysis for all **40 historical YAML files** in [ARCHIVE.md](ARCHIVE.md) without executing or modifying any legacy file (`40/40` Classic static parse valid, `0/40` Portable valid).

## Portable templates

| Example | Mode | What it demonstrates |
| --- | --- | --- |
| [Inventory totals](portable/inventory-totals.yaml) | Cross-edition (`jq`) | Calculate available units across local package groups. |
| [Package sizes](portable/package-sizes.yaml) | Cross-edition (`jq`) | Summarize package sizes in megabytes before distribution. |
| [Artifact versions](portable/artifact-versions.yaml) | Cross-edition (`jq`) | Count distinct revisions in an offline inventory. |
| [Release manifest report](portable/release-checksum-report.yaml) | Portable actions | Render, archive, read back, and log an offline release bundle manifest. |
| [State migration check](portable/state-migration-check.yaml) | Portable actions | Exercise workflow state `set`/`get`/`diff`/`list` checks and emit a migration summary. |

## Try a copy

Open **Library** in BlackDagger, select an example, and choose **Use template**. Validate the graph in the **Editor** and select **Start**. Compare **Masked output** with the [expected results](../../blackdagger/docs/source/components/workflow-collections.rst). Each copied workflow receives its own ID and version history independent of future library updates.

## Maintain the collection

Keep the template ID, filename, version 1 `portable/index.json`, and SHA-256 digest synchronized. From the shared workspace root, run `python3 -B blackdagger/acceptance/library.py` to verify all 15 templates against BlackDagger's embedded library. Review the [authoring guide](../../blackdagger/docs/source/components/blackdagger-yamls.rst) before contributing changes.

The [historical inventory](ARCHIVE.md) catalogs all 40 untouched top-level legacy files with SHA-256 digests and static compatibility findings. Keep legacy files separate from active Portable workflow directories.
