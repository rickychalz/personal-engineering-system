# Engineering Principles

- **ID:** PES-STD-ENG-001
- **Status:** Active
- **Priority:** Foundational
- **Scope:** All domains and projects, unless an owner-approved [exception](../governance/change-management.md#exceptions) applies.
- **Enforcement:** Decision-making, design review, and implementation review.
- **Owner:** Personal Engineering System owner

These principles establish the engineering identity of the system.

## Priority order

1. **Consistency** — prefer coherent conventions across related codebases and workflows.
2. **Maintainability** — optimize for understandable, changeable software over cleverness.
3. **Explicit architecture** — make boundaries, ownership, dependencies, and important decisions visible.
4. **Pragmatism** — choose the simplest approach that adequately meets real requirements.
5. **Reusability** — reuse when it reduces meaningful duplication without creating coupling or abstraction overhead.
6. **Engineering discipline** — verify changes, manage risk, and leave the system in a comprehensible state.

## Application

- Follow established conventions unless there is a clear reason to change them.
- Prefer straightforward solutions over speculative flexibility.
- Avoid premature abstraction, unnecessary dependencies, and architecture for hypothetical scale.
- Make trade-offs explicit when priorities conflict.
- Treat consistency as a means to reduce cognitive load, not as a reason to force identical designs across different technologies.
- Preserve working behavior and user changes.
- Security and data integrity outrank consistency. Flag an unsafe existing pattern instead of copying it; refactor it only when asked.
