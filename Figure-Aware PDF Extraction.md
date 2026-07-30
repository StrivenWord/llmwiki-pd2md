---
title: Figure-Aware PDF Extraction
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-28T18:30:00.000Z"
tags:
  - pdf-conversion
  - figure-extraction
  - methodology
  - pdf2md
  - dsa-document-management
---

A general method note on figure-aware PDF extraction — recovering the information content of figures, charts, and diagrams that naive text extractors silently discard. Distinct from the [[Figmark]] product note (which covers a specific tool).

## The Problem

Figures and charts are the most information-dense content in academic papers, and also the most frequently lost during extraction:

- **Raster images** (JPEG, PNG within PDFs): extractable as files, but their *meaning* — what the chart says, what the axis labels represent, what trend is shown — is lost to downstream text processing.
- **Vector diagrams**: Standard `get_images()` calls miss them entirely because they are composed of drawing operators, not embedded images. Matplotlib, ggplot2, and other programmatic visualization libraries typically produce vector output.
- **Captions**: May be physically distant from the figure on the page; automated pairing via proximity heuristics is fragile.
- **Color and shape coding**: Series colors in multi-line charts, category coding in scatter plots, and other visual encodings can only be recovered by a vision model looking at the rendered figure.

## Approaches

### Description-Based (Figmark Approach)

Replace each figure with an AI-generated description in reading order:

- Renders the figure region as an image.
- Passes the image to a vision model (local or cloud).
- Produces a textual description describing what the chart shows.
- Inserts the description at the figure's position in the output Markdown.
- Records provenance (page + bbox per description) in a manifest for audit.

See [[Figmark]] for the tool, and [[Figmark Workflow]] for the operational workflow (installation, configuration, output anatomy, caching).

### Layout-Anchored (PyMuPDF4LLM Approach)

Extract images as files and anchor references in the Markdown:

- `write_images=True` + `image_path="./images"` + `image_format="png"`.
- Outputs `![alt](path)` references at the figure's position.
- The image file is accessible for downstream vision-model analysis.
- Does not describe the figure content — just anchors the image.

See [[PyMuPDF4LLM]].

### Vision-Language Model (VLM) Parsing

VLM-based converters (Nougat, Marker, MinerU v2.5, Docling) render the entire page as an image and let a multimodal model read layout, tables, and figure content simultaneously. This is the most holistic approach but requires GPU and is much slower than structural extraction.

## Design Considerations

- **Auditability**: Description-based approaches that record provenance (page + bbox per description) are auditable; VLM approaches that produce flat output without per-element provenance are not.
- **Reproducibility**: Temperature-0 vision model descriptions are reproducible; non-zero temperature adds variance.
- **Local vs. cloud**: Air-gapped/local vision models satisfy data-residency constraints but may have lower accuracy on complex charts than larger cloud-hosted models.
- **Integration**: Figure descriptions should be inserted into the Markdown in reading order, not appended as a separate section, so that context (the text before and after the figure) is preserved for downstream retrieval.

## Evaluation

See [[PDF Conversion Evaluation]] and [[Meet Your New Client]] for empirical evidence on chart/diagram information loss during extraction.

## Related Concepts

- [[Figmark]] — specific tool implementing the description-based approach
- [[Figmark Workflow]] — the operational workflow for that tool
- [[Conversion Workflows]] — the workflow portal
- [[PDF Extraction Failure Modes]] — where figure loss fits in the failure taxonomy
- [[PDF Conversion Evaluation]] — how figure extraction is evaluated
- [[PyMuPDF4LLM]] — image extraction capabilities
- [[PDF Oxide]] — deterministic base extraction (complement)
- [[Meet Your New Client]] — empirical validation of chart loss
