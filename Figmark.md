---
title: Figmark
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-28T18:30:00.000Z"
tags:
  - pdf-conversion
  - figure-extraction
  - air-gapped-llm
  - pdf2md
  - tools
  - workflow
source_type: web-article
source_url: https://github.com/Ztein/figmark
source_archived: https://web.archive.org/web/20260722230938/https://github.com/Ztein/figmark
source_date: "2026-07-22"
source_status: unreviewed
project: tdac-ac
relevance: 4/5
---

*This note is a near-verbatim mirror of the root research capture `2026-07-22-figmark-figure-aware.md` (2026-07-22). Source preserved in the repository root; this vault copy normalizes frontmatter and adds wikilinks.*

---

Figmark reframes the Stage-4 problem of the [[PDF-to-Markdown Pipeline]]: the failure mode isn't bad text extraction, it's *silent information loss* — charts and vector diagrams vanish before the LLM ever sees them. By replacing each figure with an AI-generated description in reading order, it makes the invisible content addressable. The real significance for us is the `figures.json` provenance manifest: it turns figure interpretation into something auditable (page + bbox per description), which is the property a defensible systematic review actually needs. Enrichment layer, not a replacement for structural extraction.

## Key ideas

- The unit of loss in figure-heavy PDFs is the chart, not the character; naive extractors drop exactly the most information-dense content.
- Vector-diagram reconstruction (clustering drawing ops) catches matplotlib-style charts that standard image extraction (`get_images()`) never sees.
- `figures.json` gives per-figure provenance — the hook for audit trails.
- Air-gappable with a local vision model; temperature-0 makes descriptions reproducible (defensible for review).

## Open questions

- Series-colour attribution errors on dense multi-series charts — how much does this degrade on a *small* local model vs. the hosted one used in the eval?
- Borderless tables still fall through to flat text — how much of the TDAC-AC corpus is borderless vs. ruled?
- Bus-factor-one: are we willing to fork and maintain, or only use disposably?

## Connections to the DSA Pipeline

- Pairs with [[PDF Oxide]] as the enrichment half of a two-tool split: Oxide for deterministic text/tables, Figmark for figures.
- Complements [[PyMuPDF4LLM]]'s image extraction capabilities (`write_images=True`, `image_path`, `image_format`).
- Figure descriptions address the [[PDF Extraction Failure Modes|figure extraction failure mode]] documented in the pipeline.
- Provenance manifest (`figures.json`) enables [[PDF Conversion Evaluation|auditable evaluation]] required by [[Recipe-Driven PDF Conversion]].

## Operational Follow-Up (vault addendum, 2026-07-28)

*This section is a vault addition beyond the mirrored capture.*

The capture above records *why* figmark matters; two newer notes document *how to run it*:

- [[Figmark Workflow]] — the CLI workflow: installation, `config.yaml` keys mapped to recipe concerns, output anatomy (`output/<name>/`, `figures.json`), the description disk-cache as the determinism mitigation for [[Recipe-Driven PDF Conversion]], and the known limitations mapped to the DSA corpus.
- [[Figmark Service Mode]] — the containerized deployment: hardened air-gappable HTTP service, `/v1/convert` inline JSON contract with self-reported `usage`/cost, and the Mistral-OCR-compatible `/v1/ocr` endpoint for LibreChat-style clients.

Both are indexed from the [[Conversion Workflows]] portal alongside the vault's other researched workflows.

## Related Concepts

- [[Figmark Workflow]] — operational CLI workflow (vault addendum)
- [[Figmark Service Mode]] — containerized service deployment (vault addendum)
- [[Conversion Workflows]] — the workflow portal
- [[PDF Oxide]] — deterministic text/table extraction; the base layer
- [[Figure-Aware PDF Extraction]] — general method note
- [[PDF Extraction Failure Modes]] — where figure loss fits in the failure taxonomy
- [[PDF Conversion Evaluation]] — evaluation framework
- [[PyMuPDF4LLM]] — primary conversion tool with image extraction
- [[PDF-to-Markdown Pipeline]] — overall workflow
