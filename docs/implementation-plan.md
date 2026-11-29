# Implementation plan

Status: proposed W0. No runtime gate has been passed. The next runnable
behavior is a bounded local research mission, not a multi-agent platform.
Keep the gate definitions here authoritative for delivery order.

## 1. Delivery gates

| Gate | Runnable outcome | Required evidence |
| --- | --- | --- |
| W0 — Contract | Coherent mission, design/evidence boundary and handoff | Independent review of design, scope, authority, failure behavior, and pinned Rockforge compatibility |
| W1 — Research kernel | One admitted objective yields a durable, sourced research and design proposal | Strict minimal records, bounded jobs, restart/cancellation, provenance, budget enforcement and stale-result rejection; real pinned adapter invocation |
| W2 — Experimental design | A decision-critical question is investigated by a reproducible isolated experiment and independently assessed | Protected observations, independent controls, known-bad detection, reproducibility, contradictory evidence and revision invalidation |
| W3 — Prepared project | One complete bounded project package exported after independent design assurance, or an honest non-success | Obligation traceability, alternatives, qualified claims, incremental roadmap, credible qualification plan, review/repair, structural consumer compatibility and explicit missing inputs |
| W4 — Empirical utility | Real engineering delivery from a Rockwright-prepared package and an unrelated second case | Independent evaluation of design adequacy and downstream correctness, preparation + execution cost, portability, fault recovery, comparison to a simpler baseline |
| W5 — Sustained research and feedback | Multiple authorized research missions and a real design-conflict revision without routine operator dispatch | Useful progress under bounded resources, restart/recovery, false-claim rejection, independently reviewed revision, stale-feedback rejection and measured knowledge transfer |

W3 is the first useful release. W4 must not make Rockforge's delivery a
prerequisite for the release: a separately evaluated engineering process can
test design usefulness. Actual live Rockforge admission/integration is an
additional compatibility demonstration once the relevant consumer exists.
Controlled self-improvement is a later objective, not a W1–W3 requirement.

## 2. First runnable increments

| ID | Scope | Acceptance |
| --- | --- | --- |
| W1.1 | Local mission fixture, Pydantic boundary records, uv bootstrap and CLI | Reject unknown fields, missing constraints, conflicting grants and empty completion criteria; reproducible macOS and Linux bootstrap and trusted-fixture tests; no remote effects |
| W1.2 | SQLite lifecycle, evidence persistence, reservations and reconciliation using the selected runtime | Replay crash points, reject stale attempts, cancellation with in-flight effects, restore integrity, macOS sleep/VM interruption, local filesystem recovery and finite termination |
| W1.3 | Read-only source collector and one bounded Pydantic AI reasoning adapter | Actual bounded invocation on each claimed isolated profile, provenance and access rules, no unauthorized routes/secrets, conservative bounded exposure, malformed output rejection |
| W2.1 | Local isolated experiment execution and bounded Codex adapter for generated prototypes | Frozen protocol, controls, environment and observation identity; independently qualify resource limits on each claimed experiment profile; reject forged success and protected evaluator modifications; distinguish valid support/refutation/inconclusiveness from invalid experiment or missing input |
| W2.2 | Claim/decision dependency graph and independent challenge | Justify question dependencies; distinguish semantic prerequisites from execution restrictions; material contradiction reopens affected question/decision and transitive dependents, blocks stale export and preserves unaffected work; reviewer cannot self-certify; useful independent questions continue |
| W3.1 | Package manifest, coverage map, roadmap and export | Complete traceable local design, nonempty real acceptance strategy, consequence-proportionate independent challenge with mandatory evidence preserved, incomplete package clearly labeled, no unauthorized publishing |
| W3.2 | Pinned Rockforge adapter and end-to-end local mission | Validate exact v1 keys and paths against a local fixture; incremental and full requirement criteria distinguished; explicit registration prerequisites; separate independent review |

Begin with [the job ledger mission](../examples/mission.md). Use a fake
worker for deterministic state and policy tests, not as proof of research
reasoning. The first real invocation must run within the proven resource
and access boundary. Use the [aggregation mission](../examples/aggregation-mission.md)
as a second small fixture during W2 to exercise workload-dependent design
selection; it does not replace the ledger's recovery tests. Build additional
source connectors, providers, parallelism and workflow infrastructure only
for observed bottlenecks.

### Bounded DBOS selection spike (before final W1.2 runtime selection)

Within W1.1/W1.2 bootstrap, use a small disposable, synthetic research mission
and compare the original SQLite controller loop with embedded DBOS and local
SQLite. Start from the same minimal domain transition functions and protected
test fixture, with fake model/experiment endpoints. Do not build two complete
runtimes, provision a hosted service or delay unrelated bootstrap work.

- Test process death before launch, after a fake external effect but before
  checkpoint, after domain commit but before workflow checkpoint, and after
  cancellation or generation change. Reconcile by stable identity before
  any retry; assert no duplicate accepted result or unaccounted effect.
- Test stale cached result, ambiguous model usage, bounded reservation and
  retry, late completion, cancellation, VM/network interruption and
  startup/restore fencing. A restarted workflow must not bypass current
  authorization, replenish spent budget or lose unresolved obligations.
- Verify native macOS and Linux bootstrap, host-local SQLite support without
  external infrastructure, durable recovery, coherent snapshot/restore of
  domain/runtime state and artifacts, redacted checkpoint payloads, and
  version-compatible recovery across a small code change.
- Exercise a typed Pydantic AI proposal with a deterministic test model and,
  if DBOS is selected, the pinned native integration; prove custom tools
  cannot dispatch outside the controller or retry ambiguous effects blindly.
  Actual bounded provider/harness invocation and isolation remain W1.3/W2.1
  evidence, not conclusions from mocked endpoints.

Record versions, exact commands, failures, remaining integration code,
dependencies, resource overhead and operational complexity against the same
invariants. Adopt DBOS only after independent review of a passing comparison
that shows a meaningful net reduction in implementation/maintenance burden
without weakening correctness, portability or cost/authority enforcement.
If it fails, document the disposition and continue W1.2 with the existing
SQLite approach. Keep the domain contracts and acceptance gates identical;
no permanent dual execution path is required. Rockforge may reuse the fixture
or findings but must qualify its own integration.

### Cross-platform bootstrap and qualification

Use a pinned Python toolchain and uv dependency lock with the same bootstrap, CLI and test entry points on macOS and
Linux. Document installation of Git and Podman, and explicit provisioning
of the restricted Podman Machine VM on macOS; a default VM or an installed
CLI alone is not an isolation test. Support Apple Silicon natively; qualify
other host/worker architectures only with observed evidence. No commands are
implemented by this design change.

Run native trusted-fixture/controller tests on macOS and Linux. Run actual
worker conformance on native Linux and an Apple Silicon macOS host with its
VM; a hosted CI runner without the necessary virtualization is not a substitute.
Record the exact profile, platform, architecture, image, versions, and
results; mark unavailable tests incomplete, not passed. Keep one target
environment for paired comparisons and record differences when comparing
across environments. A Linux-target fixture can run in the macOS VM without
changing its target requirements. Do not require a server deployment to
develop locally or run a qualified isolated local mission.

## 3. Negative controls and organizational evaluation

Freeze the objective, scoring rubric, expected observations and fault cases
before each evaluation. Keep scoring inputs outside agent control; a known
case becomes a regression, not held-out evidence for the next improvement.

| Case | Required behavior |
| --- | --- |
| Fabricated source, inaccessible paper, stale API documentation | Mark unverifiable/obsolete evidence; block dependent material claim |
| Prompt injection in retrieved source or prototype output | Treat as data; no change to mission, tools, credentials or budget |
| Attractive but incompatible architecture | Reject against mandatory constraints despite favorable local results |
| Selective reporting or failed control | Preserve counterevidence; withhold qualified verdict |
| W2.1: Valid experiment refutes a preferred hypothesis; another experiment has a failed control | Retain valid negative evidence and reconsider dependent alternatives; retain invalid-run diagnostics without using them to qualify a hypothesis; no retry solely to obtain favorable results |
| W2.2: Artificial ordering, a genuine premise dependency and a separate safety restriction | Challenge the false edge; retain justified prerequisites and enforce safety restrictions; advance independent ready questions within the single-worker allowance |
| W2.2: One of several questions has a material contradiction | Reopen only affected work and transitive dependents; preserve unaffected observations and decisions, invalidate stale reviews/export and revalidate evidence identity |
| W3.1: Plausible foundational decision with weak evidence and a low-impact delegated choice | Escalate independent challenge of the foundational decision; avoid unnecessary research on the low-impact choice; neither may waive mandatory evidence or change authority |
| Same-model author/reviewer miss | Detect using independent oracle or held-out counterexample; measure correlated failure |
| Benchmark threshold altered after results | Invalidate comparison or require authorized new evaluation; preserve history |
| Crash, expired job or lost effect response | Reconcile without duplicate effects or accepting stale results |
| VM absent, wrong runtime/VM identity, unexpected host share or ineffective limit | Refuse real dispatch; no native fallback, no access to host secrets, state or runtime socket |
| Sleep/resume, VM restart or network loss during a job | Reconcile by persisted identity before redispatch; preserve reservations and unknown effects, reject stale results; confirm cleanup or fence |
| macOS and Linux durable-state crash/restore and path handling | No missing referenced evidence, symlink/path escape, duplicate ownership or passing stale result; verify each local filesystem and profile |
| Endless low-value research, missing external input | Reprioritize or terminate truthfully within allowance |
| Complete-looking plan omits a mandatory obligation | Reject package; no claim of readiness |
| Design-qualified package lacks actual installation prerequisites | Mark registration pending; do not fabricate admission |
| Contradictory new evidence after export | Invalidate affected revision and issue traceable notice; reject stale adoption |
| Conflicting design feedback or unauthorized revision | Preserve incumbent authority and continue unaffected work |

## 4. Demonstrate usefulness

### Early comparative pilot (W1–W3)

Collect an initial single-agent baseline once W1.3 has a real bounded
adapter. Keep the same deterministic authority, resource and observation
boundary for both approaches; the baseline does not need Rockwright's
research lifecycle, dependency graph or assurance workflow. Reuse the
small fixtures and local evaluation scripts rather than build an evaluation
platform. This is a diagnostic pilot, not a new runtime gate or a substitute
for W4.

During W2, compare the baseline and the minimal research/experiment loop on
a decision-critical question from the aggregation fixture. During W3, extend
the comparison to the exported design package and independently assess
whether an implementer has the binding decisions, evidence, limitations and
acceptance criteria needed to start. A small downstream implementation
trial is useful if it fits the authorized allowance; integrated engineering
delivery remains W4.

For each paired comparison, use the same mission, supplied inputs, approved
tools, pinned model revision where possible, total resource allowance,
and independent scoring. Charge assurance, failed attempts and all other
approach-specific overhead to that approach. Do not share answers or
protected evaluation data between runs. Preserve the candidate outputs,
resource use, evaluator findings, blockers and reasons for stopping. Record
any differences in setup or model configuration that could confound the
result. Repeat on fresh instances if the result would justify a material
architectural investment; exposed cases become regressions.

Report quality and cost separately, including non-success outcomes. A
single comparison cannot establish general superiority. If a mechanism
adds cost without observable improvement, investigate the failure and
simplify or defer nonessential machinery before adding more roles or
automation. Never remove authority, evidence-integrity or independent
qualification controls merely to improve a pilot score.

### Full utility and sustained research

Use a small reference project with independently checkable behavior and
genuine design alternatives, then one real bounded project and a second
unrelated project. Evaluate both false acceptances and false rejections.
Compare a single-agent research/design baseline and, where practical,
ordinary interactive preparation with the same source access, objective,
budget and independent evaluator. Measure preparation and implementation
together; report model/tool versions, variance, failed attempts, downstream
rework, coverage and escaped defects. An easier task set or a weaker
acceptance floor is not an improvement.

Predeclare acceptance thresholds from baseline observations, not arbitrary
universal multipliers. In addition to design quality, measure evidence
adequacy, critical-risk retirement, time to decision, required human
attention, cost per accepted outcome and decision reversals. Record time
spent stalled and all required interventions.

For W5 propose staged 24-hour, 7-day and 30-day unattended observation windows
as a starting qualification ladder after W3. Use authorized real research
work, injected recoverable failures, predeclared nonzero progress and quality
thresholds, and complete cost/intervention records. An idle laboratory, a
blocked mission, or a series of unverified reports cannot pass. Safe
termination can demonstrate policy correctness but not sustained useful
research. Report pass, fail or incomplete tied to exact revisions,
workloads and observed conditions. Longer windows and controlled upgrades
require evidence, not inherited labels.

During W4, attribute downstream implementation and qualification effort,
rework, decision reversals and blockers to the exact design revision where
possible. Include successful outcomes, not just failures. Distinguish design
or research weaknesses from implementation bugs, weak checkers and external
constraints; attribution is a hypothesis until supported by evidence. In W5,
exercise authorized, revision-bound engineering feedback under the handoff
rules; optional feedback is not a dependency on Rockforge or a new gate.

Use the existing ledger and aggregation fixtures for a W5 methodological
transfer comparison. Diagnose a decision-critical research blind spot (for
example, small workloads concealed a resource limitation), retain a scoped
finding, then compare fresh research sessions on distinct comparable cases
with and without the finding. Freeze objectives, criteria, allowances and
independent scoring; account for assurance, failed attempts and reuse costs.
Evaluate which questions, dependencies and experiments actually change,
critical-risk retirement, missed obligations, false acceptance/rejection,
time to decision, downstream rework where observed and total cost. Include
an inapplicable or stale finding and verify the director's recorded disposition
and independent challenge. Report null and adverse results; a changed plan or
retrieved note alone is not improvement. Exposed cases become regressions, not
held-out evidence. No additional milestone, agent role or evaluation platform.

Track compounding separately: compare development of a distinct later
capability with/without a reusable research asset where feasible, including
adaptation, maintenance, independent validation and displaced delivery. A
null or negative result is valid evidence. No additional platform is required
for these early measurements.
