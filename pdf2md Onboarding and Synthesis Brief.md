---
title: pdf2md Onboarding and Synthesis Brief
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - pdf2md
  - pdf-conversion
  - pipeline
  - recipe
  - evaluation
  - paperqa2
  - elicit
  - methodology
source_file: pdf2md-onboarding-brief.md
source_date: "2026-07-17"
source_status: draft
source_project: tdac-ac
source_references: pdf-llm-sources.bib
---

*This note is a near-verbatim mirror of the root `pdf2md-onboarding-brief.md` (2026-07-17), the canonical programme brief for the [[pdf2md Project]]. It was written for colleagues considering joining the pdf2md group. Source preserved in the repository root; this vault copy normalizes frontmatter and adds wikilinks.*

---

pdf2md owns **Stage 4** of the lit-review pipeline (PDF → text/markdown). Everything downstream — synthesis, zettels, model-in-the-loop inference — reasons over whatever this stage produces, so its fidelity is a hard ceiling on the whole programme.

This brief answers three questions, then adds a synthesis and an outline for a toolkit paper:

1. **What is a PDF** — why do we have it, and what was it optimized for?
2. **What are the primary challenges** in transforming PDFs (especially, but not exclusively, scientific and research papers) into structured markdown we can probe deeply with an LLM — and what is the **state of the art**, in both open-source (free to install) and paid services?
3. **What would a pipeline look like for us to build** — one that converts a directory of PDFs according to a *recipe* (specifying process, techniques, and evaluation metric) and yields a set of `.md` documents with YAML frontmatter that identifies the recipe and reports the evaluation metrics?

## Q1 . What PDF is, why we have it, and what it was optimized for

### Q1.1 . Origins and optimization target

PDF (Adobe, 1993) was optimized for one thing: a **fixed visual rendering that looks identical on any system** — print fidelity, layout preservation, tamper-resistance. It solved a real 1990s pain: send a document to anyone, on any OS, and it displays the same.

### Q1.2 . How it escaped its scope — the lock-in

PDF escaped its intended scope. Because it was already standardized and embedded in a million workflows, PDF became the default transmission format for *everything* crossing organizational boundaries — contracts, regulations, medical records, court filings, and academic papers. The lock-in mechanism: Adobe bundled a free Reader (installed base), then had the format ratified as **ISO 32000 (2008)**, which lent it the veneer of a neutral open standard while Adobe's implementation stayed the reference. Institutions stopped investing in semantic document standards — why build extractable, re-purposable data infrastructure when you can "just PDF it"?

### Q1.3 . Why it matters for us

PDF encodes *visual layout*, not *semantic structure*. There is no tag that says "this is a heading," "this is a table," "read this column first," or "this claim is the novel contribution vs. background." That absence is the root of every problem in the next section. The critique is not new — Jakob Nielsen argued PDFs were unfit for on-screen reading in 1996 and reconfirmed it in 2020 — and the LLM/machine-reading critique that emerged in the 2022–2024 RAG era is rediscovering the same complaint from the other end. The `llms.txt` proposal (authors publish a parallel machine-readable summary) is one response.

**Caveat**: The claim "no semantic structure" describes most common untagged PDFs accurately, but PDF as a specification (ISO 32000) includes tagged PDF, structure trees, outlines, metadata, marked content, and PDF/UA. These features exist in the standard but are rarely used in practice. See [[PDF Document Model]].

## Q2 . The conversion challenge, and the state of the art

### Q2.1 . Extraction challenges (acute for scientific / archive papers)

Tables flatten into garbled text (the semantic grid — which cell belongs to which row/column — is lost). Multi-column layouts interleave into arbitrary reading order. Figures and charts are not extractable data, only images. Footnotes, captions, and body text are undifferentiated. Equations need special handling. Scanned/older PDFs have no text layer at all and require OCR.

See [[PDF Extraction Failure Modes]] for a detailed taxonomy.

### Q2.2 . The interpretive ceiling

Even *perfect* text extraction loses something a parser can never recover: which findings are the paper's novel contribution vs. background, which claims are tentative vs. confident, where the real limitations sit. That interpretive scaffolding lived in the reader's head during active reading — it was never encoded in the PDF. So "de-PDFing" cleanly solves the mechanical layer; it does not solve the interpretive one. Downstream models reason over a flattened representation, and that uncertainty has to be accounted for in what we claim. This is measurable: benchmarking PDF/PPTX → markdown ingestion shows text is reliably extracted but significant information is lost from charts and diagrams specifically [@simmeringMeetYourNew2025], and LLM summaries drawn from papers were found ~5× more likely to overgeneralize conclusions than human summaries (Peters & Chin-Yee) — even "successful" extraction can fail downstream.

### Q2.3 . How you measure it

There is no single metric. The reference benchmark is **OmniDocBench** (CVPR 2025; 1,600+ annotated pages, edit-distance for text, TEDS for tables, explicit reading-order and formula scoring). Accuracy splits three ways — *words right*, *structure preserved*, *intent captured* — and a tool can pass one while failing another. Two design cautions from recent benchmarks: presentation-only variance (line breaks, list segmentation, alternative table renderings) is largely irrelevant downstream and over-penalizes tools, so unit-test-style checks that target concrete failure modes are fairer than raw edit distance [@rigalBenchmarkingVisionLanguageModels2026]; and the most decision-useful measure is **downstream-task parity** (does the markdown answer questions as well as the source?). The strongest evidence we have [@santosPDFRAGReadyEvaluating2026] compared Docling, MinerU, Marker, and DeepSeek OCR across 21 configurations on a domain corpus. Two baselines bounded the results: a naïve PDF loader at **86.2%** QA accuracy and hand-curated markdown at **91.3%**. **The core finding overturns the intuitive ceiling.** Docling with hierarchy-aware splitting and image descriptions reached **94.1%** — beating manual curation. It did so because data-prep dominated: chunking strategy and metadata enrichment contributed more to accuracy than the converter choice. An exploratory GraphRAG variant actually *underperformed* basic RAG (82%). The lesson for our recipe: the converter is necessary, but it is not where most of the accuracy lives — chunking and metadata are.

See [[PDF Conversion Evaluation]] for a structured evaluation framework.

### Q2.4 . State of the art — open source (free to install)

| Tool | Strength | Notes |
|---|---|---|
| **MinerU** (OpenDataLab) | Complex academic papers, CJK, formulas | v2.5 is now a VLM-based parser; outputs MD + JSON; broad hardware support |
| **Docling** (IBM) | Structured output, research docs | First-class LlamaIndex / LangChain integration; self-hostable |
| **Marker** | Fast, JSON schema extraction | Benchmarks competitively vs. paid services; fully open, self-hostable |
| **MarkItDown** (Microsoft), **[[PyMuPDF4LLM]]** | Lightweight, many formats | Good defaults; PyMuPDF4LLM auto-OCRs scans (weaker on handwriting) |
| **Pandoc** | Generalist (40+ formats) | *Not* purpose-built for PDF→MD; strips structure — avoid for this |

See [[PDF Conversion Tools]] for the full tool comparison, and [[PyMuPDF4LLM]] for the detailed API reference.

The clear 2025–2026 trend is **vision-language parsers** that render each page as an image and let a multimodal model read layout, tables, and reading order. Note: [[PyMuPDF Layout]] takes the opposite approach (GNN trained on PDF internals, not rendered images) — an important architectural distinction.

### Q2.5 . State of the art — paid services

| Service | Approach | Best for | Approx. cost |
|---|---|---|---|
| **Mistral OCR 3** | OCR → markdown model | Cheap, high-volume, multilingual | ~$1–2 / 1,000 pages |
| **LlamaParse** (LlamaCloud) | VLM parser | RAG pipelines; layout bboxes | credit-based |
| **Reducto** | Multi-pass CV + OCR + VLM | Complex/dense tables (~99–100%) | from ~$0.015 / page |
| **Unstructured** | Layout-aware + RAG chunking | Broad format coverage | from ~$1 / 1,000 pages |
| **Mathpix** | Math/STEM OCR | Equations, LaTeX-heavy papers | usage-based |
| **AWS Textract · Azure Doc Intelligence · Google Document AI** | Form/table specialists | Forms, receipts, IDs | from ~$1.50 / 1,000 pages |

Effective cost spans roughly free → ~$0.09 / page depending on mode.

### Q2.6 . A different category — retrieval / synthesis frameworks (PaperQA2, Elicit)

These are *not* PDF→MD converters; they wrap parsing inside an agentic retrieval + synthesis loop and hand back *answers*, not markdown you own.

- **[[PaperQA2]]** (FutureHouse, open source): point it at a folder of PDFs; fetches metadata (incl. citation counts and a **retraction check**), parses and caches into a full-text index, then answers with an agentic RAG loop. Reports superhuman results on LitQA2-style tasks. Caveats: token-heavy in agentic mode; moved to CalVer in Dec 2025, so **pin versions**; a Zotero-integrated fork exists. Source: https://github.com/Future-House/paper-qa
- **Elicit** (freemium/paid, hosted): indexes ~138M papers via Semantic Scholar, does structured extraction into sortable tables, PRISMA workflows, sentence-level citations, Zotero import. Caveats: academic literature only (no grey literature); independent work (Lau et al., 2025) found screening sensitivity fell from a benchmarked **96.9%** to **37.9%** under realistic search strategies. Validate on *our* corpus, not vendor benchmarks.

See [[Owned Markdown versus Managed Knowledge]] for the trade analysis.

## Q3 . The pipeline we would build

### Q3.1 . Shape

A directory of PDFs **+ a recipe file** in → a set of `.md` files (one per PDF) with YAML frontmatter that records the recipe and the evaluation metrics out. The recipe is the **reproducibility contract**: because PDF→MD is *deterministic once the toolchain and versions are locked*, the same recipe on the same PDF yields identical markdown. We validate the recipe **once** against a hand-built gold-standard set, then trust it at scale.

**Caveat**: Determinism claims require qualification. Pinning the converter and version does not guarantee byte-identical output if the pipeline includes a VLM, LLM judge, image descriptions, or OCR — each of which may be nondeterministic depending on hardware, runtime, or model sampling. See [[Recipe-Driven PDF Conversion]] for the full specification.

```
pdf2md/
├── recipes/
│   └── scientific-v1.yaml        ← process · techniques · eval-metric
├── gold/                         ← 20–30 PDFs + hand-curated reference .md
│   └── <name>.pdf + <name>.ref.md
├── in/                           ← corpus to convert
└── out/                          ← one .md per PDF, YAML-tagged
```

### Q3.2 . The recipe — what the operator specifies

See [[Recipe-Driven PDF Conversion]] for the full recipe specification and [[Gold-Standard PDF Conversion Corpus]] for corpus construction.

### Q3.3 . Output frontmatter — what each `.md` carries

Each converted document carries provenance and fidelity frontmatter:
- `source_pdf`, `recipe_id`, `converter` with version pin
- `converted_at` timestamp
- `eval` block: structural fidelity, table TEDS, downstream QA parity, document class
- `losses`: flagged extraction failures

This frontmatter handles fidelity and provenance. The `.bib`/Zotero export handles bibliographic metadata.

### Q3.4 . Best-source-first routing (the LaTeX shortcut)

For a scientific corpus, one shortcut is worth building in: for arXiv papers, skip the PDF entirely and convert from the **LaTeX source**, which preserves structure, labels, sectioning, macros, and authorial intent that PDF extraction distorts or loses [@verhoeffAIFriendlyLaTeXUsing2026]. The recipe should route by availability: LaTeX source → born-digital PDF → scanned/OCR, best-source-first.

See [[Best-Source-First Document Conversion]] and [[AI-Friendly LaTeX]].

On the efficiency side, the newest academic-PDF converters exploit high n-gram overlap between a PDF and its markdown (copy-from-source decoding, layout-aware editing) to cut conversion latency 40–70% at equal quality [@duanAcceleratingEndtoEndPDF2026; @duanLayoutAwareTextEditing2026].

## Synthesis

PDF→MD is, at the mechanical level, an **increasingly solved problem** — pick a purpose-built converter, lock the version, and outputs are reproducible within the tool's deterministic scope. So the group's real deliverables are not "a converter" but: (1) a **validated converter + recipe** chosen by benchmarking two or three candidates on *our own* corpus (vendor benchmarks don't transfer); (2) an honest **error profile per document class** ("94% structural fidelity on born-digital, 78% on scans"); and (3) explicit acknowledgment that the **interpretive ceiling** is not a parsing bug to fix but a constraint to declare. Frameworks like PaperQA2 and Elicit are attractive because they fold parsing, retrieval, and synthesis together — but they hand back answers we must trust, whereas a converter hands back markdown we own and can audit. That trade — control and auditability vs. convenience and speed — is the central design decision.

**Open questions for the group:**

1. **Positioning of PaperQA2 & Elicit** — downstream consumers of our markdown, the retrieval engine we wrap, or baselines we benchmark against?
2. **Mandate** — select-and-validate an off-the-shelf converter, build a custom orchestrated pipeline, or both?
3. **What the recipe's eval-metric optimizes** — structural fidelity, downstream-task parity, provenance/audit fields, or all three weighted.

## Outline — technical / toolkit paper

### Part 1 — pdf2md: convert the PDF, own the markdown

1. **Problem & motivation.** PDF as a fixed-layout format with no semantic structure; the interpretive ceiling; why this blocks a literature-grounded programme.
2. **Background.** The two critique lineages; deterministic vs. probabilistic pipeline stages; why that split defines the trust boundary.
3. **Landscape & evaluation.** Open-source vs. paid vs. frameworks; OmniDocBench and downstream-parity metrics; the 86.2% / 91.3% / 94.1% bounds.
4. **The recipe-driven pipeline.** Architecture, recipe and frontmatter schemas, gold-standard set, validate-once-then-lock.
5. **Evaluation results & recommendation.** Converter benchmark on our corpus by document class; error profiles.

### Part 2 — pdf2mk (managed knowledge): extract knowledge without the markdown

6. **The alternative model.** PaperQA2 and Elicit as a parallel path. See [[Owned Markdown versus Managed Knowledge]].
7. **Cost & control tradeoff.** Parse/embed is a one-time cached step; what recurs is LLM inference per query — agentic mode is token-heavy per question. Convert-to-MD is a one-time cost; managed knowledge folds parse+retrieve+synthesize but per-question costs recur.
8. **When pdf2mk beats pdf2md, and vice versa.** pdf2mk wins for fast exploratory QA with low audit requirements; pdf2md wins for inspectable, versioned, reusable artifacts with full provenance.

## Key sources

All sources are catalogued in [[pdf2md Sources]] with DOIs and arXiv links. Key papers:

- [[From PDF to RAG-Ready]] (Santos et al., 2026) — Primary evaluation evidence
- [[Benchmarking Vision-Language Models for French PDF-to-Markdown Conversion]] (Rigal et al., 2026) — Presentation-invariant scoring
- [[Meet Your New Client]] (Simmering et al., 2025) — Chart/diagram information loss
- [[AI-Friendly LaTeX]] (Verhoeff, 2026) — LaTeX-source-first routing
- [[Accelerating End-to-End PDF to Markdown Conversion Through Assisted Generation]] (Duan, 2026) — Copy Lookup Decoding
- [[Layout-Aware Text Editing for Efficient Transformation of Academic PDFs to Markdown]] (Duan, 2026) — EditTrans
- [[Rxiv-Maker]] (Saraiva et al., 2026) — Reproducible MD→PDF authoring
- [[PaperQA2]] (FutureHouse) — Agentic RAG framework

## Related Concepts

- [[pdf2md Project]] — the research programme overview
- [[pdf2md Repository Map]] — where this document lives
- [[PDF Document Model]] — what PDF actually encodes
- [[PDF Extraction Failure Modes]] — taxonomy of extraction problems
- [[PDF Conversion Evaluation]] — structured evaluation framework
- [[Recipe-Driven PDF Conversion]] — pipeline specification
- [[Gold-Standard PDF Conversion Corpus]] — evaluation corpus
- [[Best-Source-First Document Conversion]] — routing strategy
- [[Owned Markdown versus Managed Knowledge]] — core design trade
- [[PDF Converter Licensing]] — licensing comparison
- [[PDF Conversion Tools]] — tool comparison
- [[PyMuPDF4LLM]] — primary conversion tool
- [[Figmark]] — figure-aware extraction
- [[PDF Oxide]] — deterministic base extraction
- [[PaperQA2]] — agentic RAG
- [[pdf2md Sources]] — bibliography hub
