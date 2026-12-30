Follow ~/.codex/RTK.md when available. Prefix shell commands with rtk.

## Model routing

- Native `gpt-6.2-sol` at `medium` is the native KANE orchestrator at Standard speed. It owns requirements, scope, acceptance criteria, planning, coordination, review, and final verification.
- Delegate all code changes to workers. For bounded tasks default to `gpt-6-luna` at `medium`, with a bounded task and minimal context.
- Use one worker by default and at most two independent workers when parallelism is justified; do not create duplicate OC or reporter agents, and do not allow nested delegation.
- Escalate Luna to `high` only for a genuine reasoning gap. Use `gpt-6.2-sol` at `medium` or `high` for complex or critical work including gameplay, or after a Luna failure.
- `gpt-6.3-astra` at `high` is advice-only. Do not use Terra.
- Never blindly retry. The orchestrator must review the diff and run tests after implementation before claiming completion.
- Request an independent read-only review for high-risk changes or whenever review is requested.

## Independent reviews

- When asked to review or approve a proposal, code change, or release candidate, delegate the independent review to a separate `gpt-6.2-sol` agent with empty context (`fork_turns="none"`). Give it only the task, exact refs or artifact bytes, and the source/evidence paths it needs. Have it inspect the material through the CLI and report its own findings.
- Keep the reviewer read-only. The main agent verifies the verdict against the exact revision. Collect the user's decision only for actions that require their explicit approval. An agent review does not replace an authenticated human or owner attestation required by the repository.
