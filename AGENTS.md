# Repository Guidelines

## Project Structure & Module Organization

This repository is currently a documentation and OpenSpec workspace, not an application codebase.

- `docs/` contains generated and maintained Markdown documentation. The current primary document is `docs/data-scene-collaboration-center.md`.
- `openspec/` contains OpenSpec configuration and future spec-driven change artifacts. `openspec/config.yaml` declares the `spec-driven` schema.
- `*.xls` files at the repository root are source reference materials. Treat them as inputs for documentation extraction, not as edited working files unless a task explicitly asks for spreadsheet updates.
- `.codex/` contains local agent skill metadata and should not be treated as product source.

## Build, Test, and Development Commands

There is no app build pipeline in this workspace. Use these commands for repository checks:

- `openspec list --json` lists active OpenSpec changes and verifies the CLI can read the workspace.
- `rg --files` shows tracked workspace content quickly.
- `sed -n '1,120p' docs/data-scene-collaboration-center.md` previews documentation changes.

When adding generated Markdown from spreadsheets, document the source filename, sheet name, row counts, and any totals used for validation.

## Coding Style & Naming Conventions

Markdown should use clear heading hierarchy, short paragraphs, and tables for structured feature lists. Use fenced `mermaid` blocks for module relationships and workflows. Prefer lowercase, hyphenated English filenames for generated docs, for example `docs/data-scene-collaboration-center.md`.

Keep source references in backticks. Preserve Chinese domain terms from the source material; do not translate product/module names unless requested.

## Testing Guidelines

No automated tests are configured. Validate documentation changes manually:

- Confirm extracted row counts match the source sheet.
- Check totals such as work months and amounts when present.
- Verify Markdown tables have consistent columns.
- Ensure every Mermaid block has matching opening and closing fences.

## Commit & Pull Request Guidelines

This workspace has no `.git` metadata, so no project-specific commit history is available. If this directory is later placed under version control, use concise conventional-style messages such as `docs: add data scene collaboration guide`.

Pull requests should include a short summary, the source document or sheet used, validation evidence, and screenshots or rendered previews for Mermaid-heavy documentation.

## Agent-Specific Instructions

Do not invent source code, tests, or build commands that are not present. Before modifying documentation derived from spreadsheets, inspect the workbook structure and preserve the source-to-document traceability in the Markdown.
