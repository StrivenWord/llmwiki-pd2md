---
title: PDF Extraction Failure Modes
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - pdf-conversion
  - methodology
  - pdf2md
  - evaluation
  - dsa-document-management
---

A taxonomy of failure modes encountered when converting PDF documents to Markdown. These failures are rooted in the [[PDF Document Model]]: PDF encodes visual layout, not semantic structure.

## Text-Level Failures

### Reading Order
Multi-column layouts interleave into arbitrary reading order — the correct column sequence and the point at which a column "ends" on one page and "continues" on the next is lost without a layout model.

### Hidden or Encoded Text
- Custom encodings, non-standard fonts, or CID fonts produce garbled or missing characters.
- Text can be positioned off-page, transparent, or behind images.
- Glyph-level extraction can reconstruct some of these, but may produce spurious characters.

### Character-Level Errors
- Unicode replacement characters (``) indicate encoding failures.
- Ligatures may be split or fused incorrectly.
- Mathematical and special characters may map to unrelated glyphs.

## Structural Failures

### Tables
- Grid lines are just drawn rectangles; table structure (rows, columns, cell spans) must be inferred from visual alignment.
- Borderless tables collapse entirely into flat text.
- Merged cells, multi-line headers, and nested tables are particularly fragile.
- See also: [[PDF Conversion Evaluation]] — TEDS (Tree-Edit Distance) metric.

### Headings
- Font size heuristics can confuse titles, section headings, and figure captions.
- Bold/italic styling without size differences may not register as headings.
- Numbered sections (§2.1, §2.1.1) provide textual hints but not structural tags.

### Footnotes and Endnotes
- No explicit footnote/body-text link in untagged PDFs.
- Visual proximity is the only clue; cross-page footnotes are frequently misattributed.

## Content Failures

### Figures and Charts
- Vector diagrams are not images and standard `get_images()` calls miss them entirely.
- Even when images are extracted, their *meaning* (what the chart says) is lost to downstream text processing.
- Captions may be misattributed to nearby body text.
- See [[Figmark]] for figure-aware extraction and [[Meet Your New Client]] for empirical information-loss data.

### Mathematical Equations
- Display equations may be images, vector graphics, or Unicode approximations.
- Inline equations (e.g., $E = mc^2$) may be partially extracted with character mix-ups.
- LaTeX reconstruction from rendered output is inherently lossy and ambiguous.

### References and Citations
- Reference sections are structurally ambiguous in visual-only extraction.
- Citation links (Author, Year) in text body must be paired with reference entries — cross-page matching is fragile.
- DOIs and URLs provide explicit anchors but are inconsistently present.

## OCR-Specific Failures

### Scanned Documents
- Pages with no text layer at all require OCR, which adds:
  - Character recognition errors (especially on symbols, subscripts, superscripts).
  - Layout distortion when text regions are misdetected.
  - Language/script mismatches for multilingual documents.

### Mixed Digital/Scanned
- Documents with both digital text and embedded scanned pages (common in older archives) create inconsistent extraction quality across pages.

### Garbled Text Layers
- Some PDFs embed a corrupt or misencoded text layer over a scanned image — the text is technically extractable but wrong. OCR must override the broken layer.

## The Interpretive Ceiling

Even *perfect* text extraction loses something a parser can never recover:

- Which findings are the paper's **novel contribution** vs. background.
- Which claims are **tentative** vs. confident.
- Where the **real limitations** sit (often embedded in hedging language, not in a labelled section).
- The **rhetorical structure** — argument, counter-argument, synthesis.

This interpretive scaffolding lives in the reader's head during active reading and was never encoded in the PDF. No extraction pipeline can fully recover it. See [[Owned Markdown versus Managed Knowledge]] for how this ceiling influences the convert-vs-query design trade.

## Related Concepts

- [[PDF Document Model]] — why these failures occur
- [[PDF Conversion Evaluation]] — how failures are measured
- [[Recipe-Driven PDF Conversion]] — where error profiles are documented per document class
- [[PyMuPDF4LLM]] — how the hybrid OCR strategy mitigates OCR failures
- [[Figmark]] — figure-aware extraction to address the chart loss failure mode
- [[Best-Source-First Document Conversion]] — avoiding PDF entirely when possible
