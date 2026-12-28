# Documentation Standard

- **ID:** PES-STD-DOC-001
- **Status:** Active
- **Priority:** High
- **Scope:** All domains and projects.
- **Enforcement:** Documentation review and checks against implementation where practical.
- **Owner:** Personal Engineering System owner

## Documentation layers

1. **Universal** — cross-domain principles and governance in this repository.
2. **Domain** — technology-specific standards and patterns in domain repositories.
3. **Module** — responsibilities, contracts, and usage of meaningful modules.
4. **Project** — purpose, setup, architecture, workflows, and project-specific decisions.

## Requirements

- Keep documentation close to the code or decision it describes.
- Prefer concise Markdown maintained in Git.
- Document why, boundaries, contracts, workflows, and non-obvious constraints; do not narrate every line of code.
- Treat source code as authoritative for implementation behavior.
- Update documentation when relevant behavior, architecture, or workflows change.
- Link to canonical guidance instead of maintaining competing copies.
- Mark proposals and drafts clearly so they are not mistaken for active standards.

## Project onboarding

An agent should inspect repository structure, existing documentation, configuration, and source before asking the user for information that can be discovered. It should identify documentation gaps and propose useful initial project knowledge for review.
