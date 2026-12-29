# ADR-0001: Agent authority and approval model

- **Status:** Accepted
- **Date:** 2026-12-29
- **Owners:** System owner

## Context

An audit found that agents could read the approval rules in conflicting ways, or change the files that define them.

## Decision

Meaning changes need owner approval; status takes effect on merge. Unruled choices follow project convention unless material. Approved exceptions override standards within scope. Security and data integrity outrank consistency.

## Alternatives considered

Always asking (slower); proceed and report (riskier); chat-only approval (no durable record).

## Consequences

Behavior is more predictable, with more approval requests for dependencies. These rules are instructions, not technical enforcement.

## Validation

Review agent pull requests for unapproved material choices or stalls.

## References

- [Decision authority](../../governance/decision-authority.md)
