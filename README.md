---
license: cc-by-4.0
language:
- cs
tags:
- czech-politics
- fact-checking
- parliament
- claims
- open-government
pretty_name: Paměť politiky — Czech Parliamentary Record & Fact-Checks
size_categories:
- 1K<n<10K
configs:
- config_name: politicians
  default: true
  data_files:
  - split: train
    path: politicians.jsonl
- config_name: contradictions
  data_files:
  - split: train
    path: contradictions.jsonl
- config_name: promises
  data_files:
  - split: train
    path: promises.jsonl
- config_name: bills
  data_files:
  - split: train
    path: bills.jsonl
- config_name: media_factchecks
  data_files:
  - split: train
    path: media_factchecks.jsonl
---

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25758350.svg)](https://doi.org/10.5281/zenodo.25758350)

# Paměť politiky — Open Dataset (2026-12-29)

Independent, non-partisan Czech public record archive linking politicians' statements, parliamentary roll-call votes (psp.cz), bills, promises, and TV/radio fact-checks directly to primary official sources.

- **Website:** https://pametpolitiky.cz
- **Hugging Face Dataset:** https://huggingface.co/datasets/pametpolitiky/czech-parliament-record
- **GitHub Mirror:** https://github.com/PavelCernyErokoTech/pamet-politiky-open-data
- **Open Data & MCP API:** https://pametpolitiky.cz/otevrena-data
- **OpenAPI 3.1:** https://pametpolitiky.cz/openapi.json
- **Remote MCP:** https://pametpolitiky.cz/api/mcp
- **Official MCP Registry:** `cz.pametpolitiky/mcp` (`https://registry.modelcontextprotocol.io/v0.1/servers?search=pametpolitiky`)
- **AI Catalog (Well-Known):** https://pametpolitiky.cz/.well-known/ai-catalog.json
- **MCP Server Card (SEP-2127):** https://pametpolitiky.cz/.well-known/mcp-server-card.json
- **DCAT-AP-CZ Catalog (NKOD/LKOD):** https://pametpolitiky.cz/lkod/katalog.jsonld
- **Zenodo DOI (latest):** https://doi.org/10.5281/zenodo.25758350 (`v2026.12.29`: https://doi.org/10.5281/zenodo.25758351)
- **License:** CC BY 4.0

## Included files
- `politicians.jsonl` (414 rows)
- `contradictions.jsonl` (42 rows)
- `promises.jsonl` (155 rows)
- `bills.jsonl` (730 rows)
- `media_factchecks.jsonl` (192 rows)
- `datapackage.json` (Frictionless Data metadata / NKOD ready)
- `CITATION.cff` (Zenodo / academic citation metadata)
