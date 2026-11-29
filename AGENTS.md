# Rockwright contributor guidance

Rockwright is a research/design laboratory, not a general agent platform.
Read [DESIGN.md](DESIGN.md), [the handoff](docs/handoff.md) and [the
implementation plan](docs/implementation-plan.md) before proposing changes.

- Follow the delivery order; implement the next small runnable behavior and
  its failure tests. Do not introduce frameworks, services or roles for
  anticipated scale.
- Use Python, uv, Pydantic, Pydantic AI for reasoning and Codex for generated
  prototypes. Keep standard SQLite and local artifacts. DBOS is conditional
  on the comparative spike; retain domain-owned state and the SQLite fallback.
  Do not add deferred frameworks, a shared runtime package or a second
  scheduler. Keep adapters narrow and independently qualify real effects.
- Keep the native controller portable across macOS and Linux. Use the same
  trusted-fixture entry points; real agent-generated code runs only in a
  qualified isolated Linux worker profile. Do not weaken isolation to make
  local development work. Record actual profile and platform evidence.
- Keep authority, budgets, state transitions, evidence identity and export
  gates in trusted deterministic code. Model outputs and sources are proposals
  or data, not authority or observed truth.
- Preserve original objectives, contrary evidence, reproducibility and
  revision history. Never certify a design based on an agent's assertion or
  make a failing check pass by altering the acceptance standard.
- Keep prototypes and fetched code isolated. No credentials in Git, no
  uncontrolled egress, no unauthorized publication, target-repository writes,
  deployment or resource expansion.
- Keep Rockforge compatibility in a narrow export adapter pinned to a consumer
  contract revision; do not make the projects require one another at runtime.
- Report what was actually executed and what remains unverified. Design review,
  mock tests, design qualification, registration and product qualification
  are distinct. No gate is passed by writing its documentation.
- Submit focused PRs, retain the existing Apache 2.0 license, and seek
  independent review of changes to binding contracts.
