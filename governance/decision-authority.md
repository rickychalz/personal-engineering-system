# Decision Authority

## Authority model

The system owner has final decision authority. Agents may make ordinary implementation decisions inside approved standards, but must not silently alter established standards or architecture.

## Approval required

Seek explicit approval before:

- Changing universal or domain standards.
- Introducing a material architectural direction or exception.
- Replacing foundational technology or dependencies.
- Adding runtime dependencies where the applicable domain policy requires approval.
- Performing destructive or shared Git operations such as force-push, rebase of shared history, or merging.

## Agent autonomy

Agents may autonomously:

- Inspect repositories and discover existing conventions.
- Make implementation choices clearly permitted by approved standards.
- Recommend improvements and prepare decision proposals.
- Create task branches, stage changes, review diffs, and commit locally when appropriate.
- Run verification and report results.

Agents must preserve user changes and ask when material uncertainty could change the implementation.

## Delegation

Any delegated authority must state its scope, limits, and duration or review condition. No authority is inferred from role labels or tool access.
