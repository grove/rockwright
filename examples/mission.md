# Example research mission: bounded local job ledger

Illustrative only; not an admitted mission, evaluated architecture or
complete Rockforge registration. Use this as a small reference problem
whose design can be challenged by an independent evaluator.

## Objective

Prepare a project to implement a small local CLI job ledger that preserves
job identity and accepted state across process crashes. It must allow a user
to add a job with an idempotency key, inspect its state, claim it, and record
completion, without duplicating a job when a client retries an ambiguous
request. Design for a single Linux host, local storage and one active
executor. Do not design distributed scheduling or claim exactly-once
execution of arbitrary external effects.

## Mandatory constraints

- A repeated add with the same key and payload returns the same job identity;
  a repeated key with a different payload is an explicit conflict.
- An interrupted write must not expose a partially committed ledger record.
- A stale executor result must not complete a newer claim.
- Restart recovery and the state transition rules must be explicit and testable.
- Use local persistent storage and a reproducible toolchain; no paid services,
  network access from experiments or production credentials.
- The delivered design must distinguish durable ledger transitions from
  external job effects and state its limitations.

The research worker may compare data models, storage strategies, transaction
boundaries, recovery protocols and interface choices; no change to mandatory
behavior is delegated. Use only the supplied fixture materials and explicitly
approved source reads. Experiment limits and model cost exposure are supplied
by the installation at admission; this example grants neither.

## Questions and experiments

Investigate whether a simple SQLite transaction design and an append-only
journal design meet the requirements under specified failure assumptions.
Compare complexity, durability, replay/recovery, resource needs and limitations.
Consider whether an existing tool can meet the goal more simply.

Propose a small crash/restart and stale-generation experiment with a frozen
protocol, independent expected outcomes and bounded synthetic workloads.
Do not assume either design passes before observations exist. Test duplicate
requests, payload conflict, incomplete writes and stale completion. Report
untested failure modes and distinguish process interruption from power-loss
durability.

## Deliverable and scoring

Export a candidate project package with requirement IDs, selected architecture
and alternatives, evidence and assumptions, dependency-aware milestones,
incremental acceptance checks and an independent qualification plan. The
evaluator checks mandatory behavior and evidence coverage against this
objective, runs protected fault cases on any supplied prototype and examines
whether the plan preserves the regression floor and accurately describes
external-effect limitations. Keep at least some fault cases and expected
results outside the author worker. Missing evidence or incoherent decisions
prevent design qualification; a justified blocker is acceptable as a research
outcome but not a prepared-project pass.

A later engineering trial tests whether the design can be implemented with
the supplied package, without inventing missing binding decisions or weakening
acceptance. Compare preparation plus engineering cost with a simpler baseline.
