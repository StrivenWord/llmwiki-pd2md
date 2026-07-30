---
title: Owned Markdown versus Managed Knowledge
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - pdf-conversion
  - methodology
  - pdf2md
  - comparison
  - dsa-document-management
---

The central design trade in the [[pdf2md Project]]: should we **convert PDFs to Markdown we own and audit**, or should we **let an agentic system parse, index, and answer questions without producing an intermediate artifact**?

## Owned Markdown (pdf2md)

Convert PDFs to Markdown. The Markdown artifact is yours — inspectable, version-controlled, re-chunkable, reusable with any downstream model.

### What you gain
- **Auditability**: Every extraction decision is visible in the Markdown output.
- **Version control**: The Markdown is a text file; diffs show exactly what changed.
- **Reusability**: Feed the same Markdown to any embedding model, any chunking strategy, any LLM.
- **Provenance**: The conversion recipe, toolchain version, and evaluation metrics are recorded in YAML frontmatter.
- **Independence**: No recurring API costs tied to a specific vendor's retrieval engine.

### What you pay
- **Conversion engineering**: Tool selection, evaluation, error handling, recipe maintenance.
- **Storage and indexing**: You manage the artifact pipeline and vector stores.
- **One-time conversion cost**: But after conversion, the Markdown is yours to query forever at only your own inference cost.

### When it wins
- When audit trails and provenance are non-negotiable (the funded-research / federal-funder case).
- When the same corpus will be queried many times with different models or strategies.
- When the corpus is a long-term institutional asset.

## Managed Knowledge (pdf2mk)

Point an agentic RAG system at PDFs; it parses, indexes, retrieves, and answers — you never produce, store, or audit a Markdown artifact. See [[PaperQA2]] and Elicit.

### What you gain
- **No Markdown engineering**: No converter selection, no evaluation harness, no artifact pipeline.
- **Built-in retrieval and synthesis**: Search, re-rank, contextual summarize, answer — the system handles it.
- **Citation grounding**: Answers come with source citations (PaperQA2, Elicit).
- **Speed to insight**: Start querying immediately with no pipeline setup.

### What you pay
- **No auditability**: The answer is returned, but the intermediate representation is opaque.
- **Per-question costs**: Parse/embed is a one-time cached step, but LLM inference recurs per query — agentic mode is token-heavy.
- **Vendor lock-in**: Elicit's index is rented, not owned; switching means re-indexing.
- **Trust without inspection**: You trust the system's parsing, retrieval, and synthesis without being able to verify each step.

### When it wins
- Fast, exploratory question-answering over a stable corpus with low audit requirements.
- When the questions are the deliverable, not the documents.
- When corpus scale makes per-document curation impractical.

## Cost Shape Comparison

| Cost | Owned Markdown | Managed Knowledge |
|---|---|---|
| Parse/embed | One-time | One-time (cached) |
| LLM inference | Per query (your own model/tokens) | Per query (agentic = many calls) |
| Storage | You manage | Vendor manages |
| Audit | Full | Limited |
| Switching cost | Low (open standard) | High (proprietary index) |

The key insight: **in both models, parsing/embedding is a one-time cached step**. What recurs is inference per query. The real cost contrast is: convert-to-MD is a one-time cost after which the Markdown is yours; managed knowledge folds parse+retrieve+synthesize together but you keep paying per question (and with hosted services you are renting the index).

## The Parallel-Validation Design

An approach proposed in the [[pdf2md Onboarding and Synthesis Brief]]: run both pipelines in parallel.

- The owned-Markdown pipeline produces the primary, auditable artifact.
- PaperQA2 is run against the same corpus as a *parallel validation*.
- Score PaperQA2's answers against the human-assembled/curated corpus.

This turns the Month-1 literature review into a miniature of the larger research question (AI vs. human analytical output under bounded information), converting a deliverable into a methodological contribution.

## Related Concepts

- [[pdf2md Project]] — the research programme
- [[Agentpdf]] — a fully local C++ owned-Markdown converter
- [[PaperQA2]] — the open-source agentic RAG system
- [[Recipe-Driven PDF Conversion]] — the owned-Markdown approach
- [[PDF Conversion Evaluation]] — how both approaches are measured
- [[PDF-to-Markdown Pipeline]] — the conversion workflow
