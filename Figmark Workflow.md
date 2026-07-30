---
title: Figmark Workflow
created: "2026-07-28T18:30:00.000Z"
modified: "2026-07-28T18:30:00.000Z"
tags:
  - pdf-conversion
  - figure-extraction
  - workflow
  - pdf2md
  - tools
  - methodology
  - dsa-document-management
source_type: project-documentation
source_url: https://github.com/Ztein/figmark
source_date: "2026-07-28"
source_status: unreviewed
---

The **Figmark workflow** is an operational workflow for the [[PDF-to-Markdown Pipeline]] in which [[Figmark]] converts a document (PDF, EPUB, or Office format) into a single Markdown file where every chart, diagram, and figure is replaced by an AI-generated description in reading order. It is the reference implementation of the description-based approach in [[Figure-Aware PDF Extraction]], and the enrichment half of the two-tool split with [[PDF Oxide]] documented in [[Conversion Workflows]].

## Position in the Pipeline

Figmark addresses Stages 2–3 (extraction/conversion) of the [[PDF-to-Markdown Pipeline]]. Two deployment shapes:

1. **Enrichment layer (recommended default).** A deterministic extractor ([[PDF Oxide]] or [[PyMuPDF4LLM]]) produces the base text and tables; Figmark supplies the figure content those tools drop. This pairing answers the central empirical finding of [[Meet Your New Client]]: text survives conversion, charts do not.
2. **Standalone converter.** For born-digital, figure-heavy documents (reports, working papers with matplotlib/ggplot charts), Figmark alone produces one coherent Markdown document — text extraction, structure inference, ruled-table reconstruction, and figure description in a single pass.

Figmark is *not* the right tool for large-scale OCR of scanned archives: its raster OCR is Tesseract-grade, not VLM-grade. Route messy scans per [[Best-Source-First Document Conversion]].

## Prerequisites and Installation

- **Python 3.11+**, then `pip install figmark` (or `git clone` + `pip install -e .` from source).
- **Tesseract** — only needed for scanned PDFs (`sudo apt-get install tesseract-ocr` plus language packs; see [[Tesseract OCR]]).
- **A vision-capable model behind an OpenAI-compatible API** — hosted, or local via vLLM / Ollama. This is the one hard dependency: figure description is a vision-model task.
- Set `FIGMARK_API_KEY` in the environment (or `FIGMARK_API_KEY=none` for keyless local endpoints — the variable name is historical and provider-neutral in practice).

## Configuration

Configuration lives in `config.yaml` (start from `config.example.yaml`). The keys that matter for a [[Recipe-Driven PDF Conversion|recipe]]:

| Key | Role in the workflow |
|---|---|
| `api.model` / `api.base_url` | Which vision model describes the figures. **This is the recipe's model pin** — treat it with the same discipline as the converter version pin. |
| `language.output` | `auto` follows the document's own language (auto-detected); or force one (`English`, `Swedish`). An English PDF gets English captions by default. |
| `description.prompt` / `diagrams.prompt` | The figure and diagram prompts. **Versioned recipe artifacts** — commit them alongside the recipe. |
| `concurrency.max_workers` | Parallel API calls; throughput knob for corpus-scale runs. |
| `context.*` | How much surrounding text is sent with each figure, so a chart is interpreted in the report's context rather than in isolation. |
| `significance.enabled` | The significance gate: the model may skip purely decorative images (logos, dividers, icons) at no extra API cost. |
| `document_summary.*` | Generates a one-line document-type summary and passes it as context to every figure description. |
| `ocr.language` | Tesseract language for scanned pages. |

Technical thresholds (clustering, OCR, retries, render DPI) are documented constants in the source, not config keys.

## Running a Conversion

```bash
figmark path/to/document.pdf
figmark path/to/document.pdf --annotate-pdf   # also emit an accessibility-annotated PDF
```

Output lands in `output/<name>/`:

| Output | Role downstream |
|---|---|
| `<name>.md` | **The primary output**: extracted text with `![...](images/…)` figure references and their descriptions inlined as captions, in column-aware reading order. |
| `figures.json` | **The provenance manifest**: every figure indexed with page and bounding box. This is the audit hook for [[PDF Conversion Evaluation]] — each description is traceable to a page region of the source. |
| `raw_text.txt` | Text only, no descriptions — useful for diffing text-layer quality against the enriched output. |
| `images/`, `diagrams/` | The extracted raster figures and the rendered vector-diagram clusters. |
| `descriptions/`, `diagram_descriptions/` | One `.txt` per figure — **the on-disk description cache**. |
| `document_summary.txt`, `document_language.txt` | Cached document-level context. |

## How the Pipeline Works

1. **Classify** the PDF as text-encoded or scanned; extract the text layer, or OCR (Tesseract first, with a vision-model rescue when Tesseract quality is too low).
2. **Infer structure**: headings and lists from typography; ruled tables reconstructed as Markdown; running headers/footers stripped; hyperlinks preserved.
3. **Find figures**: embedded raster images, plus **vector diagrams** (matplotlib-style charts invisible to `get_images()`) recovered by clustering vector drawing operators and rendering them.
4. **Describe** each figure with the vision model — in parallel, with surrounding text and the document summary as context, in the document's language.
5. **Weave** descriptions back into the text at the figure's position in reading order; index everything in `figures.json`.

Strategy switches are **fail-loud**: no silent fallbacks — degraded paths are announced with clear `!!!` banners.

## Reproducibility and Caching

The [[Recipe-Driven PDF Conversion|determinism table]] lists "image descriptions from vision models" as potentially nondeterministic. Figmark provides the concrete mitigation stack:

- **Disk cache**: descriptions are cached in `descriptions/`; a second run makes **zero API calls** and reuses them verbatim.
- **Pinned model**: `api.model` in a committed `config.yaml` fixes the describer.
- **Temperature 0**: recommended in the [[Figmark]] research capture for defensible, reproducible descriptions.

A recipe run is therefore: first pass pays the API cost and populates the cache; the cache directory becomes a version-controlled build artifact; subsequent runs are replay-stable.

## Known Limitations (mapped to the DSA corpus)

- **Borderless tables flatten.** Ruled tables become Markdown; whitespace-aligned tables deliberately fall through to flat text (honest flat text over a wrongly-asserted grid). The preserved `<!-- page N -->` markers let a downstream model or reader return to the source page. For number-critical lookups, treat tables as a known gap — the [[Figmark]] note's open question about ruled-vs-borderless prevalence in the TDAC-AC corpus remains live.
- **Broken text layers** (garbled ToUnicode CMaps) are flagged loudly but not auto-OCR'd; pre-OCR such files or re-export from source.
- **Raster OCR is Tesseract-grade** — weaker than a VLM on messy scans and handwriting; see routing in [[Best-Source-First Document Conversion]].
- **Spreadsheets (xlsx)** paginate via LibreOffice and can explode into hundreds of pages of loose numbers (loudly logged; a spreadsheet-native extractor is an upstream roadmap item).
- **Footnotes** are kept in reading order but not yet marked as footnotes.
- **Bus factor one**: single maintainer; see the forking question in [[Figmark]].

## Recipe Integration

A Figmark stage in a recipe (extending the schema in [[Recipe-Driven PDF Conversion]]):

```yaml
recipe_id: figmark-enrichment-v1
process:
  converter: figmark
  converter_version: pinned        # pin the installed version
  model: qwen2.5-vl-72b            # api.model — the describer pin
  temperature: 0
  prompts: config/prompts/         # committed description + diagram prompts
  cache: out/.figmark-cache/       # descriptions/ as a build artifact
techniques:
  extract: [headings, tables_ruled, reading_order, figures, vector_diagrams]
evaluation_metric:
  provenance: {figures_json: true, page_markers: true}
```

Output frontmatter per converted document then records `figures_described`, `figures_skipped` (significance gate), and any `!!!` banners as `losses` entries.

## Service Deployment

Figmark also runs as a hardened, air-gappable HTTP service with a Mistral-OCR-compatible endpoint — see [[Figmark Service Mode]].

## Related Concepts

- [[Figmark]] — the research capture: why figure loss is the Stage-4 problem
- [[Figmark Service Mode]] — container deployment and the `/v1/convert` + `/v1/ocr` APIs
- [[Conversion Workflows]] — the portal comparing all researched workflows
- [[Figure-Aware PDF Extraction]] — the general methodology this workflow implements
- [[PDF Oxide]] — the deterministic base layer in the two-tool split
- [[Recipe-Driven PDF Conversion]] — the reproducibility contract this workflow plugs into
- [[PDF Conversion Evaluation]] — how figure extraction quality is measured
- [[Meet Your New Client]] — the empirical evidence for figure loss
- [[PDF Extraction Failure Modes]] — the failure taxonomy this workflow mitigates

---

**Workflows:** [[Conversion Workflows]] · [[PDF-to-Markdown Pipeline]] · [[Recipe-Driven PDF Conversion]] · [[Best-Source-First Document Conversion]] · [[Agent-Tuned PDF Conversion]] · [[Figmark Workflow]] · [[Figmark Service Mode]]
