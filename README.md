# Personal Engineering System

A personal, agent-agnostic engineering ecosystem for building consistent, maintainable software across technologies and projects.

The system defines shared engineering principles and governance while allowing each engineering domain to implement them idiomatically.

## What this repository owns

- Universal engineering principles and cross-domain standards.
- Governance, ownership, decision authority, and standards lifecycle.
- Architecture and documentation principles that apply across domains.
- Agent operating principles and the universal instruction entry point.
- Cross-domain decisions, initiatives, and the ecosystem roadmap.

Technology-specific implementation standards, starter packs, and patterns belong in their respective domain repositories.

## Engineering priorities

1. Consistency
2. Maintainability
3. Explicit architecture
4. Pragmatism
5. Reusability
6. Engineering discipline

These priorities guide decisions; they are not a reason to introduce unnecessary abstraction or process.

## Repository map

| Path | Responsibility |
|---|---|
| `governance/` | Ownership, authority, lifecycle, and change control |
| `standards/` | Universal engineering standards |
| `decisions/` | Architecture and governance decision records |
| `agents/` | Universal agent instructions and adapter guidance |
| `skills/` | Cross-domain reusable agent skills |
| `roadmap/` | Ecosystem initiatives and sequencing |

## How to use the system

1. Start with the applicable universal standards in this repository.
2. Read the relevant domain repository's standards and guidance.
3. Inspect the target project's own documentation and implementation.
4. Apply the most specific applicable guidance, respecting the standards hierarchy.
5. Propose changes to established standards rather than silently changing them.

Agents must use progressive disclosure: load only the guidance relevant to the current task.

## Standards hierarchy

When guidance conflicts, apply this order, subject to applicable law and security obligations:

1. Legal, regulatory, and security obligations.
2. Universal standards.
3. Domain standards.
4. Technology-specific standards.
5. Project standards and approved exceptions.
6. Local implementation choices.

A lower-level rule may refine a higher-level rule, but must not silently contradict it. Record justified exceptions and obtain the approval required by governance.

## Status

This repository is the authoritative source for the universal layer of the Personal Engineering System. Domain repositories may link to or summarize relevant rules, but should not redefine universal policy independently.
