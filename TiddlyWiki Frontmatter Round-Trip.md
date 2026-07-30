---
title: TiddlyWiki Frontmatter Round-Trip
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - twillm
  - architecture
  - pdf2md
  - dsa-document-management
---

How TiddlyWiki's Markdown plugin deserializes and serializes YAML frontmatter in [[twillm Architecture|twillm]]'s vault. This is the mechanism that turns `.md` file metadata into queryable tiddler fields and writes edits back to the filesystem.

## Implementation Location

Both components live in TiddlyWiki's `plugins/tiddlywiki/markdown/`:

- `frontmatter-deserializer.js` — `tiddlerdeserializer` for `text/markdown` and `text/x-markdown`
- `frontmatter-serializer.js` — `tiddlerserializer` for the same types
- `yaml.js` — minimal js-yaml-API-compatible parser

## Deserialization (Load)

When a `.md` file is loaded from disk:

1. The `---` YAML frontmatter block is parsed from the file.
2. Each YAML key becomes a tiddler field.
3. **Arrays** on list fields (tags, list) are converted to TiddlyWiki bracketed lists.
4. **Strings** are stored as-is.
5. **Other types** (objects, booleans, numbers) are stored as JSON strings.
6. The `created` and `modified` fields are **ignored** during load (they round-trip through TiddlyWiki's own tracking, not frontmatter).
7. Existing tiddler tags are merged with frontmatter tags (union, not replacement).

The body after the closing `---` becomes the tiddler's text.

## Serialization (Save)

When a tiddler is written back to a `.md` file:

1. A YAML frontmatter block is generated with `---` delimiters.
2. The `text`, `created`, `modified`, `bag`, `revision` fields are **skipped** (they are either the body or internally managed).
3. `type: text/x-markdown` is **omitted** (it is the default for `.md`; only non-default types appear).
4. List fields (tags, list) are written as YAML arrays.
5. The `title` field is emitted first.
6. The body text follows the closing `---`.

## Practical Consequences

### For vault authors
- Tags must use YAML array syntax: `tags: [concept, multi word tag]`, not comma-separated strings.
- Omit `type` from frontmatter — `.md` extension implies `text/x-markdown`.
- `created`/`modified` are optional; if present they should be ISO-8601 strings.
- The `title` in frontmatter wins over filename when they differ.

### For the vault system
- YAML arrays on the `tags` field enable TiddlyWiki's filtering: `[tag[concept]]`.
- Numeric ratings become sortable: `[tag[concept]get[rating]compare:number:gt[6]]`.
- Custom fields become queryable without schema changes.
- The vault is a small queryable database, not just a note folder.

## Tests

Upstream tests are in `editions/test/tiddlers/tests/test-markdown-frontmatter.js` within the TiddlyWiki dependency. These tests are not included in twillm's own test suite but are referenced in `DEVELOPMENT.md`.

## Related Concepts

- [[twillm Dynamic Store]] — how the filesystem watcher and save filter work
- [[twillm Architecture]] — where the Markdown plugin fits in the stack
- [[Coexistance of .md and .tid files]] — how `.md` differs from `.tid` format
- [[TiddlyWiki Title and Filename Identity]] — title vs filename precedence and collision risks
