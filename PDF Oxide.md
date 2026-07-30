---
title: PDF Oxide
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - pdf-conversion
  - rust
  - pdf-extraction
  - local-mcp
  - pdf2md
  - tools
source_type: web-article
source_url: https://oxide.fyi/
source_archived: https://web.archive.org/web/20260722230938/https://oxide.fyi/
source_date: "2026-07-22"
source_status: unreviewed
project: tdac-ac
relevance: 4/5
---

*This note is a near-verbatim mirror of the root research capture `2026-07-22-pdf-oxide-local-extraction.md` (2026-07-22). Source preserved in the repository root; this vault copy normalizes frontmatter and adds wikilinks.*

---

PDF Oxide's interesting move isn't speed or the MIT license — it's the local MCP server. That collapses the write-script / run / inspect loop into "hand an LLM a PDF mid-session, get Markdown back," with nothing leaving the machine. For a DoD-adjacent corpus that local-only path is a genuine constraint satisfied, not just a convenience.

Conceptually it is the **deterministic base layer**: no model, reproducible, fast. It answers "what does the document *say* and how is it structured," and leaves "what does the chart *mean*" to a figure-aware pass (such as [[Figmark]]). The Rust-core / multi-language-binding design is durability insurance against single-maintainer risk.

## Key ideas

- Local MCP server changes the *workflow*, not just the tool — extraction becomes an in-session capability for coding agents.
- Deterministic, model-free extraction = reproducible base layer under any downstream LLM step.
- MIT / Apache-2.0 vs. [[PyMuPDF4LLM]]'s AGPL matters the moment converter code is distributed. See [[PDF Converter Licensing]].
- Structural extraction (text, styled spans, tables, char positions) is the complement to [[Figmark]]'s semantic figure descriptions.

## Open questions

- "100% pass rate" measures doesn't-crash, not extraction accuracy — how does table fidelity hold on messy academic multi-column PDFs?
- Never-1.0 versioning: how stable is the Python extract API across releases if it becomes load-bearing in the [[Recipe-Driven PDF Conversion|recipe pipeline]]?
- Does its table output beat existing workflows, or only match them faster?

## Connections to the DSA Pipeline

- Pairs with [[Figmark]] as the deterministic base under an enrichment pass.
- The local MCP workflow aligns with [[PyMuPDF4LLM]]'s "no GPU, no cloud" philosophy but via a different technical path (Rust core vs. MuPDF C engine).
- MIT/Apache-2.0 licensing avoids the AGPL and PolyForm Noncommercial constraints of the PyMuPDF stack — important for deployment licensing. See [[PDF Converter Licensing]].

## Related Concepts

- [[Figmark]] — figure-aware enrichment layer
- [[Figure-Aware PDF Extraction]] — general method note
- [[PDF Conversion Tools]] — tool comparison
- [[PDF Converter Licensing]] — licensing comparison
- [[PyMuPDF4LLM]] — primary conversion tool (different architecture, different license)
- [[PDF-to-Markdown Pipeline]] — overall workflow
- [[Recipe-Driven PDF Conversion]] — where deterministic base extraction fits
