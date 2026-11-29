# Rockwright contributor guidance

Use [DESIGN.md](DESIGN.md) for binding research/evidence boundaries,
[the handoff](docs/handoff.md) for export, and
[the implementation plan](docs/implementation-plan.md) for delivery order.

**Build only what is needed.** Check whether existing behavior, evidence or
technology already satisfies the whole objective. Prefer no change,
elimination, reuse and direct solutions; investigate only remaining
decision-critical gaps. Add no speculative roles, abstractions, dependencies
or options. Justify complexity by actual need and lifetime cost. Prefer clear,
changeable designs and small experiments for fast feedback. Stop when the
criteria are met. Never weaken correctness, security, independent verification
or mandatory guarantees.

- Implement only the next runnable increment. One research/design invocation
  and independent assurance; ordinary code owns authority and state. Start
  with SQLite; DBOS only for a demonstrated gap and passing comparison.
- Enforce pinned profiles, budget, isolation and evidence rules. Use native
  macOS/Linux controllers and qualified disposable Linux workers. Do not
  expose installation credentials, execute untrusted code in the controller
  or grant agents direct authority over effects.
- Preserve provenance, contrary evidence, constraints and revision history.
  No self-approval, fabricated evidence or moving acceptance thresholds.
- Keep Rockforge compatibility in the pinned export adapter. No shared runtime,
  automatic admission, unauthorized publication or target-repository writes.
- Submit focused PRs; preserve Apache 2.0 and seek independent review of
  binding contract changes. Report actual results and unverified limitations.
