# Agent Operating Contract

This is the entry point for every AI engineering agent.

## Loading order

1. [Decision authority](../governance/decision-authority.md): what you may do without asking.
2. [Engineering principles](../standards/engineering-principles.md) and [agent engineering](../standards/agent-engineering.md): always.
3. Only as the task requires:
   - [Architecture](../standards/architecture-principles.md): structure, boundaries, or dependencies.
   - [Quality](../standards/engineering-quality.md): any code, data, configuration, or interface change.
   - [Documentation](../standards/documentation.md): behavior or documentation changes.
   - [Standards lifecycle](../governance/standards-lifecycle.md) and [change management](../governance/change-management.md): transitions, exceptions, or proposals.
4. The domain repository listed in [domains.md](../domains.md). If none is listed or you cannot read it, say so in your report and do not guess its rules.
5. The target project's documentation, configuration, and source.

## Adapters

Tools do not load files from this folder by themselves. Copy the matching [adapter](adapters/README.md) into each project. Adapters point here and must not add policy.
