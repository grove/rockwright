# Rockwright design

Status: proposed, 2026-11-29. This is an initial design for review; it
authorizes no deployment, external publication, expenditure or new access.

## 1. Mission and boundaries

Develop a reusable, autonomous research and design laboratory that converts
a bounded objective into a defensible, independently assessed design and
implementation plan. It may instead establish that the objective is infeasible
within constraints or that a decision-critical question cannot be resolved with
available evidence.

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
independent work; if necessary return alternatives or a blocker.

The owner retains control of product intent, binding external obligations,
overall resource limits, access, release and deployment authority. Rockwright
may select design alternatives and revise its own provisional requirements
within explicitly granted scope. A recommended design is not automatically
approved for engineering. External approval is needed to establish a binding
project design unless a separate standing grant specifies its decision
authority and acceptance rules. No response to an optional checkpoint means
continue authorized research, not approve a new mandate.

Non-goals for the initial release: general scientific autonomy, arbitrary
internet action, a workflow language, persistent agents conversing with one
another, automatic target-repository modification, distributed compute,
multi-tenancy, model training or a shared framework with Rockforge.

## 2. Architecture

Start with a small Python application, typed boundary records, one controller,
SQLite for execution state and controller-owned immutable artifacts referenced
by digest. Native macOS or Linux controllers and disposable Linux workers are
the initial deployment targets. Prefer Pydantic AI for reasoning and Codex
for coding/experiments; use DBOS only after the bounded comparative spike.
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
| Execution durability | DBOS (open-source embedded Python runtime with local SQLite) is the preferred candidate, conditional on the comparative spike in the implementation plan; otherwise use the original small SQLite controller/journal |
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

If selected, DBOS owns workflow/step checkpoints and delivery/recovery
mechanics, not research policy, question readiness, reservations, evidence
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
PostgreSQL or distributed deployment is an initial requirement. If local
SQLite or the integration cannot meet the guarantees, select the simpler
fallback rather than silently widening the deployment or weakening policy.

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
2. Decompose the objective into questions and requirements; prioritize
   uncertainties by decision impact, dependency, expected information gain,
   cost and risk. Identify alternatives before committing to a design.
3. Gather and critically assess primary sources, relevant existing designs,
   counterexamples and limitations. Record unanswered questions rather than
   turning lack of evidence into confidence.
4. Form testable hypotheses; for material empirical claims register an
   experiment, controls, measures, acceptance thresholds and stop conditions
   before execution. Run it in an isolated job; collect observations independent
   of the researcher's interpretation.
5. Develop competing designs and evaluate tradeoffs against fixed mandatory
   constraints and decision criteria. Include a simpler or no-build alternative
   where meaningful; preserve rejected alternatives and why they lost.
6. Independently challenge the current design, requirement coverage, sources,
   experiments and plan. Resolve material findings with evidence or return
   to the affected question. No reviewer majority can waive missing evidence.
7. Produce a coherent versioned design package or a truthful non-success
   report. Reconcile in-flight effects before declaring a terminal outcome.

This is iterative, not a waterfall. A result can invalidate a decision and
reopen affected downstream work. Research and design can proceed concurrently
in later releases only when they do not depend on the same unresolved premise.
Do not freeze architecture prematurely merely to make planning easier.

Decompose research around decision-critical uncertainties, not source lists,
technology names or an arbitrary sequence of research phases. Each proposed
question identifies the decision or mandatory obligation it could change,
what evidence could discriminate among alternatives, and a bounded stop rule.
Justify each prerequisite by the observation, claim or decision the next unit
needs and the uncertainty or invariant it resolves. Independent challenge
checks for missing prerequisites, unnecessary sequencing and questions that
split inseparable assumptions. Distinguish semantic dependencies from safety,
access, shared experiment resources and other execution restrictions; removing
a false dependency does not authorize concurrent dispatch. A serial controller
can select another ready question while one awaits evidence. Eliminate or
combine redundant investigations when supported, retaining mandatory evidence
obligations and the reason for the plan change.

Keep the bounded investigation loop inside each question; the revisioned
question/claim/decision graph determines which work is useful and ready.
Experiments and independent findings can change that graph: a refuted premise
may eliminate an alternative, or a shared observation may resolve multiple
questions. Apply changes through the existing controller and evidence records,
with independent challenge for material consequences. Feedback creates new
revisions, not circular readiness dependencies or another scheduler. Start with
the existing single-worker scope; do not build a general graph engine.

### Logical roles

| Role | Responsibility |
| --- | --- |
| Research director | Select high-value questions and keep the work tied to the mandate |
| Researcher | Find and assess evidence, formulate hypotheses and counterexamples |
| Requirements engineer | Clarify intent, formalize behavior and trace obligations |
| Systems architect | Generate alternatives, interfaces, tradeoffs and decision proposals |
| Experimental engineer | Specify and execute bounded feasibility experiments |
| Design assurance | Independently challenge sources, methods, claims, coverage and conformance |
| Strategic planner | Develop a dependency-aware roadmap, risk retirement and increments |
| Qualification architect | Design independent oracles, negative controls and acceptance predicates |

These are logical roles, not permanent agent identities. Start with one
combined research/design/planning invocation type and a separate assurance
invocation type; the controller runs experiments and validates evidence.
Split proposal roles only when workload or measured failures justify it.
An agent must not independently approve its own proposal or experiment
interpretation. A fresh invocation is useful but does not eliminate
same-model correlated errors. Use independent executable checks, diverse
sources and held-out cases before adding more roles or providers.

## 4. Evidence and decisions

Keep records small and versioned. Initial record types are logical contracts,
not a public schema or a new workflow DSL. Freeze exact types and transitions
in W1 against the first fixture.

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

Distinguish experiment validity from the direction of its result. Under the
registered protocol and independent assessment, valid evidence may support or
refute a hypothesis, or remain inconclusive. Refutation is useful research:
retain it and reconsider the affected alternatives and dependent decisions;
do not retry to obtain a favorable result. Inconclusive evidence may justify a
better discriminating experiment within the remaining allowance, or a recorded
uncertainty. Invalid experiments (for example, failed controls, wrong input or
untrusted observations) do not qualify the hypothesis; retain their diagnostics
and repair the method if justified. Missing inputs, infrastructure failure or
exhausted resources remain explicit blockers or bounded recovery conditions,
not scientific verdicts. Use the existing experiment, observation and finding
records to convey these distinctions. The controller enforces registered
validity/acceptance predicates and evidence identity; independent assurance
assesses semantic interpretations, including the limits of negative results. Unresolved material
contradictions block the dependent decision and package qualification.
Independent assurance evaluates the original objective and evidence directly,
not merely the author's summary. Semantic judgments remain fallible; the
deterministic gate enforces identity, policy, required evidence, coverage and
verdicts, not the truth of arbitrary prose.

## 5. Progress, recovery and authority

Initial research missions are finite. Suggested mission outcomes:
`prepared`, `infeasible`, `blocked`, `budget_exhausted`, `cancelled`.
Prepared means a package meets the registered design-qualification
criteria, not that the product exists or the owner has approved it.
Infeasible requires affirmative evidence within the stated assumptions;
failure to find a solution is blocked or budget exhausted, not a proof.

A question can be open, investigating, awaiting evidence, resolved, or blocked.
Attempts have unique identities, time limits and bounded retries. Track
external effects separately from logical progress, and retain obligations
even after cancellation. A resolved claim or decision can reopen when
contradicted or stale; dependent decisions, reviews and exports are invalidated.
The final record contract must make stale results, unresolved effects and
invalidated package admission mechanically rejectable.

Return a material finding to the affected question, claim or decision rather
than restarting the entire investigation. The correction brief, assembled from
existing records, names the reviewed revision, failed obligation or contradicted
assumption, evidence and verdict, bounded scope, prior remedies and remaining
allowance. Preserve unaffected accepted work and historical observations; reuse
current evidence only under its registered identity and applicability. Invalidate
and re-evaluate all affected transitive dependencies, including reviews, roadmap
and package readiness, even when they span several questions. A wider correction
requires justified replanning under the existing mandate and allowance. Repeated
failures warrant diagnosis of the hypothesis, method, question decomposition or
external prerequisite, not more identical retries or an automatic conclusion
that the objective is infeasible.

Prioritize work that could change a decision, retire a major risk, or unblock
a mandatory obligation. Set finite per-question budgets and an overall
allowance with protected verification and cleanup reserves. A research
director can propose a different approach, but not widen authority.
Stop a research branch when further evidence is unlikely to affect the
decision under the registered threshold, when bounds are reached, or when a
higher-value unresolved question takes priority. No endless literature survey,
prototype polishing, or agent debate. Record why investigation stopped.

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

Match additional assurance to decision consequences: affected obligations and
interfaces, downstream rework, reversibility, critical uncertainties, evidence
strength and external effects. A low-impact delegated preference may need only
the registered evidence and ordinary review; foundational decisions and
hard-to-reverse choices warrant stronger independent challenge, counterexamples
or discriminating experiments as appropriate to the claim. Unknown impact or
weak evidence escalates assurance; model confidence is not a substitute.
Do not waive mandatory evidence or independent package review for any class of
decision, or infer new authority from favorable evidence. Decisions outside
scope remain proposals for separately authorized consideration. Use the existing
risk, claim, decision and assurance records; no new scoring engine is required.

Evaluate actual design quality and downstream delivery, not document count,
source count, number of agents or time spent researching. Compare against
a simpler baseline under comparable objectives, allowances and independent
scoring. Track unsupported claims, missed obligations, critical design
reversals, false acceptance/rejection, preparation time/cost, downstream
rework and cost per qualified outcome including unsuccessful research.

Retain verified facts, reproducible negative results, experiment fixtures,
decision rationale and independent evaluation methods with provenance,
applicability and invalidation rules. Reuse must be authorized and tested on
fresh cases. Compounding means an earlier capability measurably improves
the development of a distinct later capability, net of adaptation,
maintenance, verification and opportunity cost; artifact accumulation and
ordinary reuse alone are not compounding. Do not introduce a second research
agenda that displaces the registered mission.

Distinguish technical findings about the object of research from methodological
findings about how to investigate, decompose or qualify future work. A diagnosed
blind spot, effective discriminating experiment, or unnecessary investigation
can yield a candidate methodological finding. Retain its evidence, conditions,
proposed consequence for question selection or experimental method, applicability,
limitations and invalidation trigger in existing claim and decision records.
Independent assurance assesses material generalizations. At W5, assemble
relevant supported findings into the research director's handoff and record
whether subsequent plans apply them, find them inapplicable or justify an
alternative. Stale, contradicted or unresolved findings cannot silently become
rules. They cannot change product intent, mandatory evidence, or authority.
Compare fresh cases with and without a retained finding under comparable
conditions, including the cost of using and maintaining it. Improved research
method transfer is not automatically evidence of compounding. Earlier gates
retain useful evidence through their existing records; no separate learning
service or early-gate prerequisite is introduced.

These refinements adapt the distinction between task correction and planning
feedback in *Loops and Graphs: how to stop babysitting agents and only approve
the last step (full course)* (owner-supplied article excerpt; original author
and publication URL not provided; excerpt links to the companion
[Agent Layers course](https://agent-layers.vercel.app/)). The excerpt is
practitioner guidance, not qualification evidence. Research can succeed by
refuting a hypothesis; dependency and authority rules remain independent of
model judgment. The linked course itself was not evaluated for this refinement.

## 7. Relationship to Rockforge

The [handoff](docs/handoff.md) is a data and authority boundary, not an
orchestration dependency. Rockwright proposes; a separately authorized
owner/installation admits; Rockforge executes. A reproducible design conflict
can initiate authorized new research, but the incumbent project contract
remains binding until an authorized revision is admitted. There is no
automatic transfer of credentials, budgets, project state or deployment
authority.

Later authorized research may use evidence from successful as well as failed
engineering delivery to challenge research methods and design assumptions.
Keep this optional, revision-bound feedback within the existing file-based
handoff and evidence boundary; it cannot revise the incumbent design or make
either system depend on the other at runtime. See the handoff for scope and
adoption rules.

Eventually Rockwright could research and design improvements to itself and
Rockforge, with Rockforge implementing qualified proposals. Neither a new
design nor a candidate implementation may change its own evaluator,
authority, or activation policy. Activation and rollback require separately
protected authority and independent evidence. Defer this feedback loop until
both systems demonstrate useful independent operation.
