# Global Museums, Zoos & Attractions Family Ticket Pricing Dataset (41 Countries)

> Structured family-ticket rules and admission tariff pages across 476 global zoos, aquariums, and attractions — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-1,241-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`1,241` total rows, `0.3 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/global-attractions-family-ticket-pricing/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `global_attractions_family_ticket_pricing.parquet` | 1,241 | 0.33 MB | [Download Parquet](https://github.com/everyinfra/global-attractions-family-ticket-pricing/ |

## Dataset Files & Schema Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `global_attractions_family_ticket_pricing.parquet` | 1,241 | 0.33 MB | institution, country, website, page_url, kind |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/global-attractions-family-ticket-pricing/releases/download/v2026.12/global_attractions_family_ticket_pricing.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("global_attractions_family_ticket_pricing.parquet")
```

## Schema Preview (`global_attractions_family_ticket_pricing.parquet`)

| Column | Parquet Type |
| --- | --- |
| `institution` | `VARCHAR` |
| `country` | `VARCHAR` |
| `website` | `VARCHAR` |
| `page_url` | `VARCHAR` |
| `kind` | `VARCHAR` |
| `record_type` | `VARCHAR` |
| `quote` | `VARCHAR` |
| `column07` | `VARCHAR` |
| `column08` | `VARCHAR` |
| `column09` | `VARCHAR` |
| `column10` | `VARCHAR` |
| `pattern` | `VARCHAR` |
| `adults` | `VARCHAR` |
| `children` | `VARCHAR` |
| `price_text` | `VARCHAR` |
| `column11` | `VARCHAR` |
| `column12` | `VARCHAR` |
| `column13` | `VARCHAR` |

## Need Live / Today's Fresh Data?

This repository ships historical cleaned snapshots in Parquet for free. Fetch live travel, attraction reviews, and hotel/ticket pricing across 156 platforms (1,595 APIs) via EveryInfra.

```bash
export EVERYINFRA_API_KEY="your_key"   # Free starter tier: https://everyinfra.com/?ref=g3-gh-tickets-a&utm_source=github&utm_medium=dataset&utm_campaign=global-attractions-family-ticket-pricing
python3 scripts/fetch_latest.py
```


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including xiaoyangyyy/family-tickets and original public open records) and enriched with reproducible refresh tooling._
