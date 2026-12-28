# Architecture Principles

**Status:** Active  
**Scope:** Cross-domain architecture decisions.

## Boundaries and ownership

- Keep responsibilities and module boundaries explicit.
- Place behavior with the component or layer that owns it.
- Depend on stable contracts rather than incidental implementation details.
- Avoid circular dependencies and hidden cross-module coupling.

## Abstraction and reuse

- Introduce abstractions in response to demonstrated needs.
- Prefer idiomatic implementations within each technology.
- Share concepts and standards across domains; share code only when there is genuine cross-project value.
- Accept deliberate duplication when it preserves independence and clarity.

## Change and evolution

- Design for likely, evidenced change rather than imagined future requirements.
- Make foundational decisions explicit and record their rationale.
- Prefer incremental, reversible changes where practical.
- Treat migrations and compatibility as part of the design, not afterthoughts.

## Architecture decisions

Material decisions should identify context, decision, alternatives, consequences, and status. Use [ADRs](../decisions/README.md) for decisions whose rationale future maintainers will need.
