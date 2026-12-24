# ARTEX Dataset Investigation

Investigation of the **ARTeX** dataset and the sources it is published from. The dataset is
reported to be fabricated / malicious, so this repo documents the analysis trail: what the
data contains, where it came from, and what marks it out.

## Sources under investigation

| Source | Location |
|--------|----------|
| Hugging Face dataset | [`r3nzsec/air-ds-2026-001-artex-mizan-chain`](https://huggingface.co/datasets/r3nzsec/air-ds-2026-001-artex-mizan-chain) |
| Azure Data Explorer | `ARTX` database on cluster `kvc-yw8yk8v588yp26jxxm.northeurope` — [Data Explorer](https://dataexplorer.azure.com/clusters/kvc-yw8yk8v588yp26jxxm.northeurope/databases/ARTX) |

## Repository structure

| Path | Purpose |
|------|---------|
| [`data/`](data/README.md) | Raw and processed dataset artifacts |
| [`analysis/`](analysis/README.md) | KQL queries and notebooks used in the investigation |
| [`iocs/`](iocs/README.md) | Indicators — network IOCs and tells of fabrication |
| [`scripts/`](scripts/README.md) | Helper scripts (download, parse, normalise) |
| [`reports/`](reports/README.md) | Write-ups and findings |
| [`notes/`](notes/README.md) | Working notes and open questions |

See [`DATA_SOURCES.md`](DATA_SOURCES.md) for the source links and access details.

## Status

Scaffolding only — folders and documentation stubs. Findings to follow.
