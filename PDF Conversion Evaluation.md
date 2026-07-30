---
title: PDF Conversion Evaluation
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - pdf-conversion
  - evaluation
  - methodology
  - pdf2md
  - dsa-document-management
---

A framework for evaluating PDF-to-Markdown conversion tools. There is no single metric — accuracy splits into multiple dimensions and a tool can pass one while failing another.

## Why "Edit Distance" Is Not Enough

Naive text-level edit distance (Levenshtein, BLEU) over-penalizes differences that are irrelevant downstream:

- **Line breaks**: Whether "the cat sat" is one line or two may not matter.
- **List segmentation**: Ordered vs. unordered and bullet style are formatting choices.
- **Alternative table renderings**: Pipe tables, grid tables, and HTML tables are syntactically different but semantically equivalent.

The benchmark by Rigal et al. (2026) — [[Benchmarking Vision-Language Models for French PDF-to-Markdown Conversion]] — demonstrates that unit-test-style checks targeting concrete failure modes produce fairer, more decision-useful scores than raw edit distance.

## Dimensions of Accuracy

### Structural Fidelity

Measures whether the *organization* of content is preserved:

| Sub-dimension | Metric | What it tests |
|---|---|---|
| Reading order | Sequence alignment | Does text appear in the same logical order? |
| Headings | F1 on heading spans | Are section boundaries preserved? |
| Tables | TEDS (Tree-Edit Distance) | Is the row/column/cell-span structure correct? |
| Lists | Item count and nesting | Are list items and nesting levels preserved? |
| Captions | Pairing accuracy | Are captions attached to the correct figure/table? |

### Content Fidelity

Measures whether the *text itself* is correct:

| Sub-dimension | Metric | What it tests |
|---|---|---|
| Word accuracy | CER/WER (Character/Word Error Rate) | Are characters and words correct? |
| Formula accuracy | LaTeX string equality or math-specific metric | Are equations correctly transcribed? |
| Reference integrity | DOI matching, author-year pairing | Are citations and references extractable? |

### Downstream Task Parity

The most decision-useful measure: does the converted Markdown answer questions as well as the source document?

- **Setup**: A set of factual questions with known answers drawn from the source PDFs.
- **Process**: Feed the same questions to the same LLM using either the converted Markdown or the reference answer.
- **Metric**: Accuracy at matching the reference answers.
- **Baselines**: Naïve loader (floor), hand-curated Markdown (ceiling).

The Santos et al. (2026) benchmark — [[From PDF to RAG-Ready]] — is the most rigorous example: 50 questions, 50 independent runs per configuration, statistical significance via Wilcoxon signed-rank tests with Cohen's d effect sizes.

## Reference Benchmarks

### OmniDocBench (CVPR 2025)

1,600+ annotated pages across multiple document classes. Metrics:
- Text: edit distance
- Tables: TEDS
- Reading order: explicit scoring
- Formulas: dedicated metric

Design caution: benchmarks using raw edit distance can over-penalize harmless formatting variance.

### Key Finding: Data-Prep Dominance

The Santos et al. finding overturns the intuitive ceiling: **Docling with hierarchy-aware splitting and image descriptions reached 94.1% QA accuracy — beating hand-curated Markdown at 91.3%**. The reason: chunking strategy and metadata enrichment contributed more to accuracy than the converter choice. An exploratory GraphRAG variant underperformed basic RAG (82%).

## Evaluation Design Principles

For the [[pdf2md Project]]'s evaluation:

1. **Test on our own corpus**: Vendor benchmarks don't transfer. Document class, language, layout complexity, and domain specificity all affect results.
2. **Document-class-stratified reporting**: "94% structural fidelity on born-digital, 78% on scans" — not a single summary number.
3. **Unit-test-style checks**: Test for concrete failure modes (missing figure, garbled table, wrong reading order) rather than holistic edit distance.
4. **Downstream parity as the primary metric**: Structural metrics are diagnostic; task parity is the decision metric.
5. **Statistical rigour**: Multiple runs, significance testing, effect sizes, per-question-type analysis.

## Related Concepts

- [[PDF Extraction Failure Modes]] — what the evaluation is measuring
- [[Recipe-Driven PDF Conversion]] — where evaluation results are recorded in output frontmatter
- [[Gold-Standard PDF Conversion Corpus]] — the reference corpus for evaluation
- [[From PDF to RAG-Ready]] — the Santos et al. benchmark
- [[Benchmarking Vision-Language Models for French PDF-to-Markdown Conversion]] — presentation-invariant scoring
- [[PDF Conversion Tools]] — the tools under evaluation
