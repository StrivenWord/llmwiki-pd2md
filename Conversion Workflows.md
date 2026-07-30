---
title: Conversion Workflows
created: "2026-07-28T18:30:00.000Z"
modified: "2026-07-28T18:30:00.000Z"
tags:
  - workflow
  - pdf-conversion
  - pipeline
  - methodology
  - pdf2md
  - dsa-document-management
---

**Conversion Workflows** is the portal to every PDF-to-Markdown workflow researched in this vault. A *workflow* here means an end-to-end, repeatable way of getting from source documents to auditable Markdown: which tools, in what order, with what configuration, validated how. This page compares them; each linked note carries the operational detail. Start here, pick a workflow, drill down.

All workflows serve the [[pdf2md Project]]'s Stage-4 mission (PDF → text/markdown) and are bound by the [[Recipe-Driven PDF Conversion]] reproducibility contract. For the tools themselves rather than the workflows, see [[PDF Conversion Tools]]; for what goes wrong, see [[PDF Extraction Failure Modes]].

## Choosing a Workflow

| Workflow | Best for | Stack | Fully local? | Determinism |
|---|---|---|---|---|
| **Recipe-Driven Conversion** (the contract) | Any corpus that must be defensible | any | depends on tools | pinned toolchain |
| **Best-Source-First Routing** (the triage) | Mixed-source corpora (arXiv, scans) | routing only | yes | deterministic |
| **PyMuPDF4LLM Batch Workflow** | General academic PDFs on CPU, RAG ingestion | Python | yes | high (structural) |
| **Agent-Tuned Workflow** | Difficult layouts needing per-document tuning | C++ | yes | high (given heuristics) |
| **Two-Tool Split — Oxide + Figmark** | Figure-heavy papers needing audit trails | Rust + Python | yes (local vision model) | base: full; figures: cached |
| **Figmark Workflow** (standalone) | Born-digital, chart-heavy reports | Python + vision model | air-gappable | cached (temp-0, pinned model) |

## The Workflows

### Recipe-Driven Conversion

**The meta-workflow.** Not a converter but the contract all converters run under: a pinned, version-locked toolchain plus a YAML recipe specifying techniques and evaluation metrics, validated once against a [[Gold-Standard PDF Conversion Corpus|gold-standard corpus]] and then trusted at scale. Every converted document carries provenance frontmatter (recipe id, converter version, fidelity scores, recorded losses).

- **Use when**: results must be reproducible and auditable — the funded-research case in [[Owned Markdown versus Managed Knowledge]].
- **Detail**: [[Recipe-Driven PDF Conversion]] · [[Gold-Standard PDF Conversion Corpus]] · [[PDF Conversion Evaluation]]

### Best-Source-First Routing

**The triage step before any conversion.** Route each document to the most information-rich source available: LaTeX source → born-digital PDF → born-digital PDF with corrupt text layer → scanned PDF. For an arXiv-heavy corpus, the LaTeX shortcut skips the PDF problem entirely for much of the input.

- **Use when**: the corpus mixes source types, or LaTeX/PPTX originals are obtainable (empirically higher-fidelity than PDF per [[Meet Your New Client]]).
- **Detail**: [[Best-Source-First Document Conversion]] · [[AI-Friendly LaTeX]] (LaTeX→Markdown tooling) · [[Rxiv-Maker]] (the MD→PDF reverse direction)

### PyMuPDF4LLM Batch Workflow

**The primary Python workflow.** One-line conversion (`pymupdf4llm.to_markdown("paper.pdf")`) with GNN-based layout analysis on CPU, hybrid OCR for broken pages, and page chunking for RAG — 10–250× cheaper than vision-LLM extraction.

1. `pip install pymupdf4llm` (pulls in [[PyMuPDF]] + [[PyMuPDF Layout]]).
2. Convert with layout analysis; enable [[RapidOCR]]→[[ONNX Runtime]] or [[Tesseract OCR]] fallback for scanned regions.
3. Extract images alongside (`write_images=True`) for downstream figure analysis.
4. Chunk with metadata for the vector store; record per-document frontmatter per the recipe.

- **Use when**: general-purpose academic conversion on CPU-only, no-cloud hardware; the default base layer.
- **Detail**: [[PyMuPDF4LLM]] (full API spec) · [[PyMuPDF Layout]] · [[RapidOCR]] · [[ONNX Runtime]] · [[PyMuPDF]]

### Agent-Tuned Workflow

**The iterative workflow for difficult documents.** An agent (human or LLM) converts, inspects the output, adjusts runtime JSON heuristics or per-page geometry overrides, and re-runs — no recompilation. The converged heuristic state becomes a document-specific provenance record, extending the recipe from starting point to final answer.

```
convert → inspect → adjust heuristics → re-run → verify
```

- **Use when**: a subset of documents resists one-pass conversion (misordered columns, misattributed headings), or paragraph/word order must be tuned for stochastic text analysis.
- **Implementation**: [[Agentpdf]] (C++20; [[Poppler]] + [[Tesseract OCR]] + [[Leptonica]]).
- **Detail**: [[Agent-Tuned PDF Conversion]] · [[Agentpdf Architecture]] · [[Agentpdf Limitations]]

### Two-Tool Split — Oxide + Figmark

**The audit-trail workflow.** Split the problem at the deterministic/interpretive boundary: [[PDF Oxide]] extracts text, tables, and structure deterministically (Rust core, MIT/Apache-2.0, local MCP server); the [[Figmark Workflow]] enriches with AI-generated figure descriptions and a `figures.json` provenance manifest (page + bbox per figure).

- **Use when**: figure content matters (it is the most information-dense and most-often-lost content — see [[Meet Your New Client]]) *and* descriptions must be auditable for a defensible systematic review.
- **Detail**: [[PDF Oxide]] · [[Figmark Workflow]] · [[Figmark]] · [[Figure-Aware PDF Extraction]]

### Figmark Workflow

**The standalone figure-aware workflow.** For born-digital, chart-heavy documents, [[Figmark]] alone produces one coherent Markdown file: text extraction, structure inference, ruled-table reconstruction, and vision-model figure descriptions woven in at reading order — with a description disk-cache that makes reruns API-call-free. Also deployable as an air-gapped HTTP service with a Mistral-OCR-compatible endpoint.

- **Use when**: reports and working papers dense in matplotlib/ggplot charts; as the enrichment half of the two-tool split; or as the OCR backend of a local RAG stack.
- **Detail**: [[Figmark Workflow]] (CLI, config, outputs, caching, limitations) · [[Figmark Service Mode]] (container, `/v1/convert`, `/v1/ocr`)

## Validation

Whatever the workflow, output is measured against the same framework: structural fidelity (tables TEDS, reading order, headings F1), content fidelity, and downstream-task parity — see [[PDF Conversion Evaluation]]. Hand-curated reference Markdown lives in the [[Gold-Standard PDF Conversion Corpus]]; the literature benchmarks are catalogued in [[pdf2md Sources]] ([[From PDF to RAG-Ready]] is the reference study: data-prep dominates converter choice).

## Reading Paths

- **New to the project?** [[pdf2md Project]] → [[pdf2md Onboarding and Synthesis Brief]] → this page → pick a workflow above.
- **Choosing tools?** [[PDF Conversion Tools]] → [[PDF Converter Licensing]] → [[Owned Markdown versus Managed Knowledge]].
- **Figures are your problem?** [[Meet Your New Client]] → [[Figure-Aware PDF Extraction]] → [[Figmark Workflow]].
- **Setting up a reproducible run?** [[Recipe-Driven PDF Conversion]] → [[Gold-Standard PDF Conversion Corpus]] → your workflow's detail note.

## Related Concepts

- [[PDF-to-Markdown Pipeline]] — the abstract five-stage pipeline these workflows instantiate
- [[DSA Document Management]] — the organizational strategy the converted output feeds
- [[Index]] — the full vault catalogue

---

**Workflows:** [[Conversion Workflows]] · [[PDF-to-Markdown Pipeline]] · [[Recipe-Driven PDF Conversion]] · [[Best-Source-First Document Conversion]] · [[Agent-Tuned PDF Conversion]] · [[Figmark Workflow]] · [[Figmark Service Mode]]
