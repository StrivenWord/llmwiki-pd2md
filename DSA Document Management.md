---
title: DSA Document Management
created: "2026-07-27T18:00:00.000Z"
modified: "2026-07-28T18:30:00.000Z"
tags:
  - dsa-document-management
  - methodology
  - research-organization
---

DSA Document Management encompasses the strategies and practices for organizing, annotating, and retrieving academic documents in the context of postgraduate Data Science and Analytics research.

## Purpose

Postgraduate DSA work requires engagement with a large and growing body of academic literature. Effective document management enables:

- **Systematic literature review** -- tracking which papers have been read, annotated, and analyzed
- **Cross-paper synthesis** -- connecting findings, methods, and datasets across studies
- **Reproducible research** -- maintaining clear provenance from source PDF to analysis output
- **Knowledge accumulation** -- building a personal knowledge base that grows over time

## Organization Principles

### Tagging Strategy

Tags should be applied consistently across all documents and notes:

- **Topic tags** -- e.g., `machine-learning`, `bayesian-statistics`, `time-series`
- **Document type tags** -- e.g., `journal-article`, `preprint`, `conference-paper`, `textbook-chapter`
- **Status tags** -- e.g., `unread`, `reading`, `annotated`, `analyzed`
- **Method tags** -- e.g., `regression`, `classification`, `clustering`, `deep-learning`
- **Pipeline tags** -- e.g., `pdf-conversion`, `ocr-required`, `tables-extracted`

### Naming Conventions

Files should follow a consistent naming pattern:

```
AuthorLastName-Year-ShortTitle.md
```

For example: `Vaswani-2017-AttentionIsAllYouNeed.md`

### Cross-Referencing

Every document note should link to:

- Related papers (via `[[wikilinks]]`)
- Key concepts discussed (tagged and linked)
- Methods used (connected to method notes)
- Datasets mentioned (if tracked separately)

## Integration with PDF-to-Markdown Pipeline

The [[PDF-to-Markdown Pipeline]] feeds into this document management system. Each converted paper becomes a tiddler in the vault with:

1. Metadata extracted from the PDF (title, authors, abstract, DOI)
2. Full text in structured markdown
3. Tags applied based on content analysis
4. Links to related papers and concepts already in the vault

## TiddlyWiki as a Research Tool

This vault uses TiddlyWiki via the [[twillm Architecture|twillm]] server (npm package `twillm`, implemented in the [[pdf2md Repository Map|pdf2md repository]]). Key advantages:

- **Non-linear navigation** -- follow conceptual links rather than folder hierarchies
- **Live preview** -- see the wiki at http://localhost:8080 reflecting filesystem changes
- **Transclusion** -- embed content from one tiddler in another for synthesis
- **Dual format support** -- `.md` for content, `.tid` for structural/wiki tiddlers
- **Queryable frontmatter** -- tags, ratings, and custom fields become filterable database entries

See [[twillm Architecture]], [[twillm Dynamic Store]], [[TiddlyWiki Frontmatter Round-Trip]], [[TiddlyWiki Title and Filename Identity]], and [[Directories are ignored]] for the platform details.

## Related Concepts

- [[Conversion Workflows]] -- the portal to all researched conversion workflows
- [[PDF-to-Markdown Pipeline]] -- the technical conversion workflow
- [[PDF Conversion Tools]] -- software comparison for the pipeline
- [[pdf2md Project]] -- the research programme
- [[Recipe-Driven PDF Conversion]] -- the reproducibility framework
- [[Gold-Standard PDF Conversion Corpus]] -- validation corpus
- [[PDF Converter Licensing]] -- licensing considerations
- [[Log]] -- activity tracking for vault development
