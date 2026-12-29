# Agent Engineering Standard

- **ID:** PES-STD-AI-001
- **Status:** Active
- **Priority:** High
- **Scope:** AI coding and engineering agents operating within this ecosystem.
- **Enforcement:** Agent instruction review, task planning, and completion review.
- **Owner:** Personal Engineering System owner

## Instruction architecture

Load guidance progressively, in the order set by the [agent operating contract](../agents/README.md). Keep entry points concise. Adapters must not redefine engineering policy.

## Required operating behavior

Before implementation, agents must:

1. Read applicable universal standards.
2. Read relevant domain guidance.
3. Inspect project documentation, configuration, and source.
4. Discover existing patterns and utilities.
5. Check whether documentation matches implementation where relevant.
6. Identify consequential uncertainty and ask before making assumptions that could materially change the result.

## Adaptive workflow

- **Simple:** discover, implement, verify, report.
- **Medium:** plan, implement incrementally, test, update documentation where needed.
- **Complex:** clarify, review architecture, prepare a detailed plan, implement in increments, perform comprehensive verification and review.

Use the lightest workflow that adequately manages the task's risk and complexity.

## Autonomy and safety

- [Decision authority](../governance/decision-authority.md) is the single source for what needs approval.
- Preserve user work and inspect diffs before committing.
- Multi-agent execution is exceptional: use it only when parallelism provides more value than token, coordination, and review costs.

## Reporting

Every completion report states what changed, what was verified, what remains incomplete, and any blockers or known risks. Detail should scale with task complexity.
