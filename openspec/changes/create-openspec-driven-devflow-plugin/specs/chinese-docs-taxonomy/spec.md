## ADDED Requirements

### Requirement: Docs directories shall use Chinese numbered hierarchy
The plugin SHALL create and maintain `docs/` directories using numbered Chinese names, with stable numeric prefixes such as `1-需求与范围`, `1.1-业务背景`, and `1.1.1-现状材料`.

#### Scenario: Plugin creates a new docs tree
- **WHEN** the plugin plans documentation for a project
- **THEN** it creates or proposes a `docs/` tree whose directory names are Chinese and numerically ordered

### Requirement: Every docs directory shall contain index.md
Each directory under `docs/` SHALL contain an `index.md` file that describes the directory content at the correct abstraction level.

#### Scenario: Directory has child folders
- **WHEN** a docs directory contains child directories
- **THEN** its `index.md` summarizes the next-level contents more specifically than the parent and more generally than the children

#### Scenario: Directory is a leaf
- **WHEN** a docs directory has no child directories
- **THEN** its `index.md` may contain the detailed document content for that section

### Requirement: Documentation shall preserve source traceability
Generated documentation SHALL record its source materials, related OpenSpec artifact, owner stage, and validation status.

#### Scenario: Document is generated from an OpenSpec change
- **WHEN** the plugin generates or updates a docs file from proposal, design, specs, or tasks
- **THEN** the document includes traceability back to the source artifact and change name

### Requirement: Documentation content shall be Chinese
The plugin SHALL write docs content in Chinese by default, while preserving fixed technical identifiers such as `index.md`, CLI commands, file paths, API names, and code symbols.

#### Scenario: Technical identifiers appear in Chinese documentation
- **WHEN** documentation mentions commands, paths, APIs, symbols, or filenames
- **THEN** the plugin keeps those identifiers unchanged and explains them in Chinese prose
