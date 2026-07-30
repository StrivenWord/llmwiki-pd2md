---
title: twillm Testing and CI
created: "2026-07-27T20:00:00.000Z"
modified: "2026-07-27T20:00:00.000Z"
tags:
  - twillm
  - architecture
  - pdf2md
  - dsa-document-management
---

Test and CI infrastructure for the [[twillm Architecture|twillm]] software.

## Smoke Test

`test/smoke.js` is an end-to-end contract test for `cli.js`. It uses no test framework — it is a standalone Node.js script with assertions.

### What it tests

1. Creates a temporary directory.
2. Copies the repository's `vault/` into the temp dir.
3. Checks `twillm -v` (version output).
4. Checks no-vault failure (exit 1).
5. Runs TiddlyWiki `--version`.
6. Verifies materialization: `twillm-wiki/` created, relative loader path correct.
7. Verifies `.DS_Store` exclusion from template copying.
8. Edits copied template files and confirms they survive reruns (never-overwrite persistence).
9. Deletes one copied template file and confirms restoration on rerun.
10. Runs static rendering and checks that HTML files were produced in `twillm-wiki/output/`.
11. Removes the temporary directory.

The test starts no server, so it is always safe to run.

### What the smoke test does NOT cover

- `--help` output.
- Explicit-vault validation as a directory.
- `notes/`, `content/`, and `.obsidian/` fallback paths.
- User plugin parsing (`+plugin-name`, `++/path/to/plugin`).
- Missing bundled plugin behaviour (graph plugins silently omitted).
- Live watch/save behaviour (server never started).
- Browser-to-vault round trips (no browser).
- YAML frontmatter parsing and serialization (relies on upstream TiddlyWiki tests).
- Shell-tiddler save exclusion.
- `.tid` versus `.md` save selection.
- Child spawn errors and signal forwarding.
- Path behaviour on Windows drives.
- Duplicate title/file collisions.
- A real PDF conversion pipeline (not yet implemented).

## CI Pipeline

### Location

CI exists only in the nested upstream checkout: `twillm/.github/workflows/ci.yml`. The outer directory (this repository) is not a Git repository and has no `.github/`, so that workflow does **not** govern the outer working package.

### Workflow

**Push to `main` and pull requests**: HTTPS URL rewrite, `npm ci`, `npm test` — tests exactly what is committed against the lockfile.

**Nightly at 05:17 UTC and manual dispatch**: Installs the `bidirectional-filesystem` branch HEAD instead of the lockfile pin. Because the TiddlyWiki dependency tracks that moving branch, upstream commits can break twillm without any change here. This job catches the drift within a day.

After pushing to the `bidirectional-filesystem` branch, the workflow can be triggered manually ("Run workflow" on the Actions tab, or `gh workflow run CI`) for immediate feedback instead of waiting for the nightly.

### Fork behaviour

If twillm is forked, the same CI applies with two GitHub caveats:
- Actions must be enabled on the fork before any workflow runs.
- GitHub suspends scheduled workflows in repos with no activity for 60 days — a dormant fork silently loses the nightly drift check.
- Manual dispatch always works once Actions are enabled.

## Related Concepts

- [[twillm CLI]] — the CLI under test
- [[twillm Architecture]] — the runtime design
- [[twillm Dynamic Store]] — the persistence layer tested by the smoke test
- [[pdf2md Repository Map]] — where test and CI files live
