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
by digest. Linux, an OS supervisor and disposable isolated workers are proposed
initial deployment choices. Select and pin a noninteractive model adapter only
after a bounded invocation and its credential/budget controls are demonstrated.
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
or promote a claim by re-running until a pass occurs. Unresolved material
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

## 7. Relationship to Rockforge

The [handoff](docs/handoff.md) is a data and authority boundary, not an
orchestration dependency. Rockwright proposes; a separately authorized
owner/installation admits; Rockforge executes. A reproducible design conflict
can initiate authorized new research, but the incumbent project contract
remains binding until an authorized revision is admitted. There is no
automatic transfer of credentials, budgets, project state or deployment
authority.

Eventually Rockwright could research and design improvements to itself and
Rockforge, with Rockforge implementing qualified proposals. Neither a new
design nor a candidate implementation may change its own evaluator,
authority, or activation policy. Activation and rollback require separately
protected authority and independent evidence. Defer this feedback loop until
both systems demonstrate useful independent operation.
