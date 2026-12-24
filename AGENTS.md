# Repository Guidelines

## Project Overview

Mitgalgel is a data pipeline training exercise. Each student has an individual pipeline environment. A host triggers incidents in pipeline components, and students investigate and resolve them. The exercise has six stages, with small architecture changes between stages. Keep contributions consistent with this model.

## Air-Gapped Network Requirement

The project must operate entirely within an air-gapped network. Use internal network routes and services only. Do not introduce external routes, internet API calls, CDN assets, telemetry, or runtime downloads. Make all dependencies, container images, and assets available locally or through internal repositories so deployment and operation work without internet access.

## Project Structure & Module Organization

- `README.md` describes the project and exercise structure.
- `docs/` contains Markdown documentation and Mermaid diagrams.
- `docs/example.md` demonstrates a flowchart, and `docs/example2.md` demonstrates a sequence diagram.

The repository currently contains documentation. Source code, tests, assets, and build configuration have yet to be introduced. Document their locations and commands when adding them.

## Development & Validation Commands

- `git status --short` lists pending changes.
- `git diff --check` checks tracked changes for whitespace errors.
- `git diff -- README.md docs/` reviews documentation changes.

Build, test, and local runtime commands are pending implementation. For documentation changes, inspect the Markdown preview and render Mermaid diagrams in a compatible viewer to verify syntax and connections.

## Style & Naming Conventions

Use concise Markdown with descriptive headings and fenced code blocks. Put Mermaid diagrams inside fenced blocks tagged `mermaid`, using four spaces for diagram indentation. Follow the existing `.md` extension and use descriptive lowercase filenames for new documentation. Formatting and linting tools have yet to be configured.

## Testing Guidelines

Automated testing frameworks and coverage requirements are pending implementation. Check documentation against the actual repository behavior. When introducing executable components, include appropriate validation commands and document test locations and naming conventions.

## Commit & Pull Request Guidelines

Git history currently contains only `Initial commit`, so commit conventions are still emerging. Use short, imperative subjects describing the change, such as `Document stage one pipeline`.

Pull requests should explain the purpose, affected files or exercise stages, and validation performed. Link relevant issues when available and include a rendered diagram when it helps reviewers assess architecture changes.
