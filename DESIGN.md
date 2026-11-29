# Rockwright design

Status: proposed, 2026-11-29. This is an initial design for review; it
authorizes no deployment, external publication, expenditure or new access.

## 1. Mission and boundaries

Develop a reusable, autonomous research and design laboratory that converts
a bounded objective into a defensible, independently assessed design and
implementation plan, or establish with evidence that an existing solution
already meets the objective. Infeasibility or unresolved critical uncertainty
are honest outcomes, not reasons to manufacture work.

Start with software engineering research. The design output is useful with or
without Rockforge. Research can include reading sources, requirements discovery,
architecture exploration, mathematical analysis, simulations, disposable
prototypes and benchmarks, evaluation design and strategic planning. Do not
confuse a working prototype with a production implementation.

A research mission states the objective, intended users/use cases, mandatory
constraints, excluded outcomes, supplied facts, assumptions open to challenge,
decision criteria, available inputs, permitted methods and tools, scope of
delegated design choices, budget and termination limits. Missing or ambiguous
intent is not delegated authority. Investigate it as a question and proceed on
independent work; if necessary return alternatives or a blocker. Use available
evidence to challenge whether the objective addresses the intended use; do not
confuse technical feasibility with user value or invent missing validation.

The owner retains control of product intent, binding external obligations,
overall resource limits, access, release and deployment authority. Rockwright
may select design alternatives and revise its own provisional requirements
within explicitly granted scope. A recommended design is not automatically
approved for engineering. External approval is needed to establish a binding
project design unless a separate standing grant specifies its decision
authority and acceptance rules. Autonomy serves the research objective and
must remain observable, interruptible and recoverable. No response to an
optional checkpoint means continue authorized research, not approve a new
mandate.

Non-goals for the initial release: general scientific autonomy, arbitrary
internet action, a workflow language, persistent agents conversing with one
another, automatic target-repository modification, distributed compute,
multi-tenancy, model training or a shared framework with Rockforge.

## 2. Architecture

Start with a small Python application, typed boundary records, one controller,
SQLite for execution state and controller-owned immutable artifacts referenced
by digest. Native macOS or Linux controllers and disposable Linux workers are
the initial deployment targets. Prefer Pydantic AI for reasoning and Codex
for coding/experiments; start with the smallest qualifying SQLite controller.
Consider DBOS only for a concrete residual durability or maintenance gap and
a passing bounded comparison.
Pin and qualify the selected versions and credential/budget controls.
Reuse proven patterns from Rockforge, not its scheduler or database. Extract
shared code only after both implementations establish a real need.

| Component | Responsibility |
| --- | --- |
| Controller | Admission, question/attempt lifecycle, scheduling, policy, reservations, reconciliation and deterministic gates |
| Research adapter | Bounded model jobs producing structured proposals and evidence references |
| Source collector | Approved read-only retrieval; source provenance, excerpts, access and freshness |
| Experiment runner | Isolated reproducible prototype/measurement jobs with protected observations |
| Evidence store | Immutable artifacts, claims, counterevidence, decisions, dependencies and revision history |
| Assurance/export | Independent challenge and coverage findings, validation of evidence bindings, deterministic packaging |

The controller is trusted ordinary code, not an LLM scheduler. Agents and
retrieved documents are untrusted inputs. Agents cannot change the mission,
certify their own claims, grant privileges, overwrite evidence, or dispatch
external effects directly. Git records versioned design artifacts; the
controller owns execution state; the evidence store owns observed artifacts.
A fresh agent invocation can reconstruct the current research frontier from
these records without conversational continuity.

### Technology choices

| Layer | Initial choice |
| --- | --- |
| Application and contracts | Python, uv lockfile, Pydantic models at untrusted boundaries; ordinary typed Python for domain logic |
| Reasoning | Pydantic AI for bounded research, design, planning and independent assurance invocations; one pinned model configuration initially |
| Coding and prototyping | Direct pinned noninteractive Codex adapter when a mission needs generated code; deterministic experiment and verification runners remain independent |
| Execution durability | Small SQLite controller/journal and OS supervision; DBOS only for a demonstrated residual gap and passing comparison |
| State and knowledge | Host-local standard SQLite, relational revision/provenance records, content-addressed immutable artifacts, Git for versioned code/designs and reusable assets |
| Workers and operations | Podman, Git, foreground CLI or OS supervisor, structured redacted logs; native macOS and Linux controllers with Linux workers |
| Evaluation | pytest, focused fault injection and property-based tests (Hypothesis where useful); independent experiment oracles |

Keep the projects in separate repositories, with independent installation,
state, authority, dependency pins and release lifecycles. Use the existing
version-pinned project handoff; do not add a shared package, common scheduler,
live cross-system database or runtime dependency. Reuse implementation patterns
and conformance fixtures when useful, not speculative infrastructure.

Pydantic AI is a reasoning adapter, not an owner of the research mission.
Typed agent tools may query approved knowledge and return proposed work;
actual experiment launch, acquisition, cost reservation and evidence acceptance
remain controller-mediated. Model output validation does not establish truth.
Pin provider/model, approved tools, per-invocation allowance and transport;
controller-owned metering and the existing resource/egress boundary apply to
every model call, including review and tool retries. Use the existing worker
boundary for any generated code. The Pydantic AI adapter cannot read arbitrary
host files, execute untrusted tools in the controller, or authorize its own
proposals.

Keep the execution-harness boundary small: start a bounded job with a stable
identity, observe, cancel, collect structured outputs and artifact references.
Normalize status and usage without making domain logic depend on Codex events.
Add a second harness only when justified and independently qualified; ACP
and MCP are deferred interoperability options, not initial dependencies.

If the SQLite baseline meets the required guarantees with acceptable cost,
keep it; no DBOS spike is required. If selected, DBOS owns workflow/step
checkpoints and delivery/recovery mechanics, not research policy, question
readiness, reservations, evidence
validity or mission outcome. Keep one application-owned authoritative SQLite
domain ledger; DBOS-managed tables (or a separate system database) are runtime
checkpoints, not a second task ledger. Use deterministic workflow control,
stable identities and replay-safe steps; persist domain intent before external
effects and reconcile unknown outcomes before retrying. A model request or
experiment may have executed before its checkpoint was saved. Every dispatch,
replay, result acceptance and cancellation rechecks current generation, grant
and reservation; a cached step result is not current acceptance authority.
Back up and restore both logical stores and referenced artifacts coherently;
fence dispatch and reconcile after restoration. No hosted DBOS service,
PostgreSQL or distributed deployment is an initial requirement. If DBOS cannot qualify, retain a qualifying SQLite baseline. If neither
qualifies, resolve the gap or report a blocker without weakening policy.

Pydantic AI documents a native DBOS integration for model/MCP calls. Evaluate
it only with the selected pinned versions (prefer the documented
`DBOSDurability` capability inside an explicit DBOS workflow where available);
custom tool I/O still needs explicit durable/reconciliation boundaries. Do not
require nested durable agent sessions when a bounded invocation suffices.

Defer Microsoft Agent Framework, Temporal, Durable Task, ACP, MCP, Dolt and
DoltLite, PostgreSQL, vector search, dashboards and OpenTelemetry until an
observed problem justifies them. Preserve explicit knowledge revisions,
counterevidence and dependency invalidation in SQLite; a new knowledge backend
may not weaken those contracts.

Primary references: [DBOS Python programming guide](https://docs.dbos.dev/python/programming-guide),
[DBOS workflow recovery](https://docs.dbos.dev/production/workflow-recovery),
[Pydantic AI agents](https://pydantic.dev/docs/ai/core-concepts/agent/),
[Pydantic AI durable execution with DBOS](https://pydantic.dev/docs/ai/capabilities/durable_execution/dbos/),
and [Codex noninteractive mode](https://developers.openai.com/codex/noninteractive).
These describe integration surfaces, not tested Rockwright guarantees.

### Host portability and execution profiles

The control plane runs natively on macOS (Apple Silicon first; other macOS
architectures require conformance evidence) and Linux. Linux remains the
standard worker environment, not a requirement for the developer's host.
Start with a small worker lifecycle adapter and installation-selected profiles;
do not introduce another scheduler, database or platform-specific mission logic.

| Profile | Controller | Workers and intended use |
| --- | --- | --- |
| `local-test` | Native macOS or Linux, foreground | Fake workers and trusted, pre-authored fixtures only; never a sandbox or evidence of real isolation |
| `local-isolated` | Native macOS or Linux | Disposable Linux containers; rootless Podman in a dedicated Podman Machine VM on macOS, rootless Podman directly on Linux |
| `server` | Native Linux on dedicated compute, supervised by systemd | Same isolated Linux worker contract for sustained unattended operation |

Use a foreground CLI during development; launchd is an optional macOS
supervisor for local operation. Profile selection is installation-owned and
cannot be requested or downgraded by an agent or candidate project. All real
agent code execution, experiment and protected verification jobs require a
qualified isolated profile. Missing runtime, unavailable limits or failed
preflight block dispatch, never fall back to native execution.

Keep SQLite, immutable evidence, controller credentials and singleton locks
on the host's supported local filesystem outside worker/VM shares. Use only
explicitly provisioned per-job input/output staging and bounded validated
artifact transfer; do not share the host home, state directory, credential
stores, Git metadata or runtime socket. The trusted launcher selects the
expected runtime/VM identity and verifies mounts and permissions. On macOS,
inspect the VM's host shares and connections as well as container mounts;
default VM configuration is not an isolation proof. Containers share their
Linux kernel (on macOS, the VM kernel); neither profile is assumed suitable
for hostile multi-tenancy.

Pin compatible host tools, VM/runtime and architecture-specific image
digests (arm64 and amd64 where supported). Demonstrate CPU, memory, process,
disk, time, network and credential boundaries and the scoped metered gateway
on each claimed profile, including across the macOS VM boundary; never
substitute unrestricted VM networking or raw provider credentials. Run
offline jobs without network access. Record host OS/architecture, worker
architecture, image, runtime/VM, limits, filesystem and toolchain in evidence.
Emulated or VM benchmark results do not qualify a different target environment.

Persist runtime identity and launch intent before dispatch. On controller
restart, laptop sleep/resume, VM loss/restart or network interruption,
reconcile jobs, deadlines, generations, effects and reservations before
resuming; retain uncertainty, reject stale results and do not duplicate work.
An unreachable VM is not proof of job termination. Require verified cleanup
or fence the affected runtime; no availability claim during host suspension.
Exercise platform-specific durable file publication and restore on supported
local filesystems. Qualify profiles independently; host unit tests or a
Linux-only runtime test cannot establish macOS isolation or sustained autonomy.

See upstream [Podman Machine documentation](https://docs.podman.io/en/latest/markdown/podman-machine.1.html)
and [machine initialization options](https://docs.podman.io/en/latest/markdown/podman-machine-init.1.html).
Pin and test the selected versions and effective configuration before admission.

## 3. Research loop

1. Register the objective, decision rules, evidence requirements and operating
   envelope; reject contradictory authority or missing mandatory inputs.
2. Check the incumbent and existing alternatives against the full objective.
   Investigate only unsatisfied obligations and decision-critical uncertainties;
   prioritize by impact, dependency, information gain, cost and risk.
3. Gather necessary primary evidence, counterexamples and limitations.
   Verify existing claims before reuse; unanswered questions remain uncertainty.
4. Prefer the smallest experiment that can resolve a material uncertainty.
   For material empirical claims, register the testable hypothesis, experiment,
   controls, measures, acceptance thresholds and stop conditions before execution.
   Run it in an isolated job; collect observations independent of the researcher's
   interpretation.
5. Compare only plausible alternatives against fixed constraints and criteria.
   Prefer an adequate existing or simpler solution; retain reasons for rejection.
   Favor understandable boundaries and reversible choices over speculative
   extensibility. Do not prototype or redesign when existing evidence suffices.
6. Independently challenge the current design, requirement coverage, sources,
   experiments and plan. Resolve material findings with evidence or return
   to the affected question. No reviewer majority can waive missing evidence.
7. Produce the required versioned package or a truthful non-success report.
   A no-build recommendation is valid when the mandate permits it and all
   required evidence and independent review pass; no dummy engineering project.
   Reconcile in-flight effects before declaring a terminal outcome.

This is iterative, not a waterfall. A result can invalidate a decision and
reopen affected downstream work. Research and design can proceed concurrently
in later releases only when they do not depend on the same unresolved premise.
Do not freeze architecture prematurely merely to make planning easier.

Decompose by decisions and uncertainties: name the discriminating evidence,
justify prerequisites, and challenge missing or unnecessary dependencies.
Apply safety/resource restrictions separately. Update question/claim/decision
dependencies on new revisions, not circular readiness edges; remove redundant
work and keep mandatory obligations. Review material changes independently.
Independent ready questions can progress serially without a graph engine.

### Logical roles

Start with two invocation types: a combined research/design/planning worker
and separate design assurance. The former selects questions, clarifies intent,
compares designs, proposes experiments and prepares the roadmap and oracles;
the latter independently challenges evidence, assumptions, coverage and
conformance. The controller runs experiments and validates evidence.
Split responsibilities only for a measured need. Authors cannot assure their own work;
use independent checks, diverse sources and held-out cases to address
correlated errors.

## 4. Evidence and decisions

Keep records small and versioned. The table describes required information,
not a database table count, public schema or workflow DSL. W1 defines only the
mission, question, source, claim and execution records needed for its fixture;
add experiment/decision dependencies and assurance in W2, package/export in W3.
Do not prebuild later records or generalized adapters.

| Record | Minimum content |
| --- | --- |
| Mission | Identity/revision, intent, obligations, constraints, grants, evidence rules, allowances |
| Question | Identity, decision(s) affected, alternatives, dependencies, priority, status, stop rule |
| Source | Origin/identifier, version or retrieval date, relevant locator, digest where available, access/license constraints |
| Claim | Scoped proposition, supporting and contradictory evidence IDs, assumptions, uncertainty, status and dependencies |
| Experiment | Hypothesis, protocol, pinned inputs/environment, independent measures, controls, thresholds and resource reservation |
| Observation | Experiment/attempt identity, environment and artifact digests, measured result, producer and limitations |
| Decision | Alternatives, mandatory constraints, tradeoffs, supporting claims, rejected options, authority, revision and open risks |
| Finding | Reviewed snapshot, affected obligation/claim, evidence, severity, required resolution and verdict |
| Package | Exact artifact manifest, coverage map, decision and review references, unresolved issues and qualification verdict |

Distinguish observed facts, reported results, derived conclusions, hypotheses
and decisions. A paper's existence is not validation of every claim in it.
Cite original sources where available; identify secondary or inaccessible
material. Do not treat copied citations, fabricated identifiers, repeated
LLM assertions, or prototype self-reports as independent evidence. Preserve
negative findings and failed experiments, not just supporting results.
Store only authorized material; respect license, confidentiality and data
retention restrictions. Never export sensitive source contents simply to make
a claim reproducible.

Evidence adequacy is claim-specific. For example, an API behavior claim may
need a pinned official source and a compatibility test; a performance claim
needs a representative workload, controls, measurements and variation; a
correctness claim may need a proof or an independent executable oracle.
An empirical result outside its tested conditions is not a universal result.
A design with a justified unresolved implementation choice may qualify only
if the choice has explicit bounds and acceptance criteria and cannot
invalidate a mandatory obligation.

Record selection criteria and alternatives before decisive experiments;
changes require rationale, history and a fresh evaluation against affected
criteria. Do not silently change thresholds, discard contradictory data,
or promote a claim by re-running until a pass occurs.

A valid experiment can support or refute a hypothesis, or be inconclusive.
Retain negative evidence and revise affected decisions; do not retry for a
preferred outcome. Improve an inconclusive or invalid method only if useful
within the allowance. Failed controls are not hypothesis evidence; missing
inputs and execution failures are blockers/recovery conditions, not verdicts.
Use existing records and independent assessment.

Unresolved material contradictions block the dependent decision and package
qualification.
Independent assurance evaluates the original objective and evidence directly,
not merely the author's summary. Semantic judgments remain fallible; the
deterministic gate enforces identity, policy, required evidence, coverage and
verdicts, not the truth of arbitrary prose.

## 5. Progress, recovery and authority

Initial research missions are finite. Suggested mission outcomes:
`prepared`, `infeasible`, `blocked`, `budget_exhausted`, `cancelled`.
Prepared means the registered deliverable meets its design-qualification
criteria, not that the product exists or the owner has approved it. A
recommendation to retain/reuse an existing solution may qualify only when the
mission allows a decision-only deliverable; it is not product qualification
or a substitute for W3's actual prepared-project demonstration.
Infeasible requires affirmative evidence within the stated assumptions;
failure to find a solution is blocked or budget exhausted, not a proof.

A question can be open, investigating, awaiting evidence, resolved, or blocked.
Attempts have unique identities, time limits and bounded retries. Track
external effects separately from logical progress, and retain obligations
even after cancellation. A resolved claim or decision can reopen when
contradicted or stale; dependent decisions, reviews and exports are invalidated.
The final record contract must make stale results, unresolved effects and
invalidated package admission mechanically rejectable.

Correct only affected questions/decisions using recorded findings and scope.
Preserve unrelated evidence and history; invalidate all affected downstream
claims, plans, reviews and exports. Revalidate applicability and identity.
Wider work requires justified replanning within authority and allowance;
diagnose repeated failures rather than retry blindly or infer infeasibility.

Investigate only questions that could change a decision, retire a risk or
unblock an obligation. Keep finite question budgets, the mission allowance
and protected reserves. A director can change approach, not authority.
Stop when evidence is sufficient,
a bound is reached or a higher-value question takes priority; record the reason.
No endless surveys, prototype polishing or agent debate.

Persist intent before external effects. Reserve conservative exposure across
model, experiment, retrieval, storage and cleanup services; reconcile
ambiguous effects before retries. Reject unbounded strict-budget exposure.
Use short database transactions, generation-bound attempt results, immutable
evidence before database references, startup reconciliation and testable
backup/restore. No controller transaction wraps a network call.

Run disposable workers with no host credentials, protected evaluator inputs,
scoped read-only source access, explicit egress and resource limits, and
revocable job capability. Do not execute fetched code on the controller or
let retrieved content redefine the task. Commands, packages, network routes,
data sources and paid services must be authorized; model and experiment
egress cannot bypass metering. Treat prototypes, external content and
generated scripts as hostile. First prove the boundary on synthetic data.
If isolation, access or cost bounds cannot be established, block the action.

## 6. Design qualification and compounding

The export gate requires traceable mandatory obligations, coherent binding
decisions and interfaces, independently assessed evidence for critical
assumptions, an achievable dependency-aware plan, explicit unresolved risks,
and an independent review with no unresolved material findings affecting
the proposed mission. Qualify the proposed design for its stated context,
not all imaginable contexts. Export a separately marked nonpassing package
when useful, without claiming readiness.

Scale additional assurance to impact, reversibility, external effects and
evidence strength; challenge foundational or uncertain decisions more deeply
than low-impact preferences. Never waive required evidence, independent
review or authority limits. No new scoring engine.

Evaluate usefulness, design quality and downstream delivery, not activity.
Challenge whether prior conclusions, checks and metrics reflect intended
outcomes; report missing evidence of value. Compare against a simpler
baseline under matched objectives, allowances and independent
scoring. Measure omitted obligations, unnecessary work, false acceptance or
abstention, decision reversals, cost and downstream rework; include failures.
Use existing evaluation records, not a complexity score or new audit process.

Retain verified facts, reproducible negative results, experiment fixtures,
decision rationale and independent evaluation methods with provenance,
applicability and invalidation rules. Reuse must be authorized and tested on
fresh cases. Compounding means an earlier capability measurably improves
the development of a distinct later capability, net of adaptation,
maintenance, verification and opportunity cost; artifact accumulation and
ordinary reuse alone are not compounding. Do not introduce a second research
agenda that displaces the registered mission.

Retain supported lessons about research methods, not just technical findings.
At W5 feed relevant lessons (evidence, consequence, applicability and
invalidation) into later question selection using existing records. Review
material generalizations independently, record application or justified nonuse,
and test transfer on fresh cases. Findings are revisable, not authority;
earlier gates only retain evidence. Eliminate obsolete methods rather than
accumulate rules.

Source: *Loops and Graphs: how to stop babysitting agents and only approve the
last step (full course)* (supplied excerpt; original URL/author unknown;
links to [Agent Layers](https://agent-layers.vercel.app/)). Practitioner
guidance, not qualification evidence; the course itself was not evaluated.

## 7. Relationship to Rockforge

The [handoff](docs/handoff.md) is a data and authority boundary, not an
orchestration dependency. Rockwright proposes; a separately authorized
owner/installation admits; Rockforge executes. A reproducible design conflict
can initiate authorized new research, but the incumbent project contract
remains binding until an authorized revision is admitted. There is no
automatic transfer of credentials, budgets, project state or deployment
authority.

Later authorized research may learn from successful and failed delivery
through the same optional revision-bound [handoff](docs/handoff.md#evidence-from-engineering-delivery).

Eventually Rockwright could research and design improvements to itself and
Rockforge, with Rockforge implementing qualified proposals. Neither a new
design nor a candidate implementation may change its own evaluator,
authority, or activation policy. Activation and rollback require separately
protected authority and independent evidence. Defer this feedback loop until
both systems demonstrate useful independent operation.
