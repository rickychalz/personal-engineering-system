# Agent Instructions

This directory defines the universal operating entry point for AI engineering agents.

## Universal operating contract

1. Read this repository's applicable active standards.
2. Identify the relevant domain and read its guidance.
3. Inspect the target project before proposing or changing its architecture.
4. Discover existing patterns and reuse them when appropriate.
5. Ask before consequential assumptions or changes outside approved authority.
6. Implement incrementally and verify the result.
7. Report changes, verification, incomplete work, and risks.

## Progressive disclosure

Do not load every domain document or skill for every task. Follow links to the smallest relevant set of guidance.

## Adapters

Tool-specific files belong in `adapters/` only when an agent needs a distinct entry point or syntax. Adapters reference this canonical policy and must not duplicate or contradict it.
