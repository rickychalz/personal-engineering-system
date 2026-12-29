# Standards Lifecycle

Standards move through explicit states:

1. **Draft** — being authored; not authoritative.
2. **Proposed** — submitted for consideration.
3. **Under review** — impact and consistency are being assessed.
4. **Approved** — accepted by the authorized owner but not necessarily active yet.
5. **Active** — normative and applicable within its stated scope.
6. **Deprecated** — still documented but discouraged; migration guidance should be provided.
7. **Retired** — no longer applicable; retained for historical context where useful.

A standard must state its scope and applicability. A status takes effect only when the owner merges it into `main`.

## What is binding

- `Active` rules are binding. `Draft`, `Proposed`, `Under review`, and `Approved` rules are not.
- A rule or pattern being replaced is marked `Deprecated` only when its replacement is `Active`. Until then it stays `Active` and binding, for new and existing code.
- If you find something already marked `Deprecated` with no `Active` replacement, keep following it and report the gap.
- After the replacement is `Active`, use it for new code. Migrate existing code only when asked or when the migration guidance requires it.
- Governance documents and the agent operating contract are binding once on `main`.

## Standard identity

Where useful, each standard should include:

- Stable identifier.
- Title and status.
- Priority or severity.
- Scope and applicability.
- Normative requirement.
- Rationale and examples.
- Enforcement or verification approach.
- Owner and related decisions.

Do not create identifiers or metadata that add overhead without improving traceability.
