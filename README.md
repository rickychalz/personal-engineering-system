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
| [`agents/`](agents/README.md) | **Agents start here.** Operating contract and tool adapters |
| [`governance/`](governance/README.md) | Ownership, authority, lifecycle, and change control |
| [`standards/`](standards/README.md) | Universal engineering standards |
| [`domains.md`](domains.md) | Registry of domain repositories |
| [`decisions/`](decisions/README.md) | Architecture and governance decision records |
| [`proposals/`](proposals/README.md) | Draft changes and draft skills (not authoritative) |
| [`skills/`](skills/README.md) | Approved cross-domain agent skills |
| [`roadmap/`](roadmap/README.md) | Ecosystem initiatives and sequencing |
| [`CONTRIBUTING.md`](CONTRIBUTING.md) | How to prepare a change |

## How to use the system

Follow the loading order in the [agent operating contract](agents/README.md).

## Standards hierarchy

When guidance conflicts, apply this order:

1. Legal, regulatory, and security obligations.
2. Owner-approved exceptions, only within their recorded scope.
3. Universal standards.
4. Domain standards.
5. Technology-specific standards.
6. Project standards.
7. Local implementation choices.

A lower level may refine a higher level but must not silently contradict it. See [exceptions](governance/change-management.md#exceptions).

Between universal standards, security and data integrity outrank consistency. Do not copy an insecure or data-corrupting pattern. Flag the existing instance, but do not refactor it unless asked.

## Status

This repository is the authoritative source for the universal layer of the Personal Engineering System. Domain repositories may link to or summarize relevant rules, but must not redefine universal policy.
