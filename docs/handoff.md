# Project handoff and design revision

Status: proposed. The compatibility target is the [Rockforge project contract
at revision 9a74c1f](https://github.com/grove/rockforge/blob/9a74c1f681ef93367f34c20aa24dfdcfdf1ef854/docs/project-contract.md). That contract is itself proposed
and may change. No current Rockforge loader is assumed to exist. Pin a
consumer revision for each handoff; revise the adapter and rerun conformance
when it changes. Do not create a competing project schema in Rockforge.

## 1. Output package

Rockwright produces a versioned candidate bundle for the target project.
Existing project files may satisfy these roles; preserve their authoritative
locations rather than copying the same requirements into multiple roadmaps.

| Artifact | Required content |
| --- | --- |
| Mission/requirements | Finite objective, intended behavior, mandatory/optional obligations, exclusions, acceptance criteria and source references |
| Architecture and decisions | Component boundaries, interfaces, invariants, compatibility, selected alternatives and rationale, technology constraints |
| Delegation | Binding decisions versus ordinary implementation choices and expressly permitted bounded alternatives, selection rules and evidence |
| Roadmap | Incremental useful outcomes, binding dependencies, prepared initial tasks and requirement/capability coverage |
| Qualification plan | Independent acceptance checks, claim-to-evidence mapping, negative controls, regression floor, evidence producers/trust assumptions and limitations |
| Environment | Reproducible toolchain, services, external inputs, setup and resource requirements |
| Contributor instructions | Navigation, conventions and applicable constraints |
| Evidence and review | Sources, reproducible experiments, counterevidence, unresolved issues and independent findings at the candidate revision |
| Manifest | Exact package/artifact identities, input mission and contract revisions, qualification outcome, missing prerequisites and decision history |

Recommended filenames for new target projects are MISSION.md, DESIGN.md,
AGENTS.md, docs/adr/, docs/implementation-plan.md and docs/qualification.md.
These are conventions, not a required duplicate set of files. A package
may include authorized prototype code or proposed tests as separately marked
research artifacts; they are not implicitly accepted production code,
trusted qualification harnesses or independently verified observations.

## 2. Rockforge adapter

Map the package into the pinned consumer's existing v1 TOML contract:
schema_version, project (id, repository, target_branch), mission
(document, target), documents (instructions, architecture, qualification,
optional environment), execution (max_parallel_tasks, attempt_timeout_seconds,
max_attempts_per_task), and checks.<id> (argv, timeout_seconds).
The adapter accepts the destination and execution limits as explicit inputs,
not invented settings. F1/F2 require one parallel task. Use nonempty real
check entry points, not a dummy command that passes. If a check does not yet
exist, say so and withhold registration readiness for tasks that require it.

Prepare the requirement and capability mapping, including incremental task
acceptance and dependency predicates, full mandatory all-of qualification,
protected inputs and transitive dependencies, approved evidence/producer/trust
mapping, and current-evidence rules. These are proposed registration inputs,
not additional TOML keys. Show that an initial task can be accepted without
claiming its entire requirement is already qualified. Preserve established
regression obligations.

The output must distinguish:

- **Design-qualified:** the registered design criteria are met; implementation
  work and qualification remain to be done.
- **Registration candidate:** the package is structurally compatible with the
  pinned consumer; actual approval, repository identity, protected evidence
  mapping, recipes, credentials, budgets and required services remain subject
  to installation validation. Missing prerequisites are explicit.
- **Admitted:** the authorized Rockforge installation has validated and frozen
  the actual registration and approved design references. Only that
  installation can establish this state.
- **Product-qualified:** the engineering process has independently established
  the required integrated evidence. Rockwright cannot claim this from design
  evidence alone.

A candidate configuration requests behavior, never privileges. Do not insert
secrets, privileged hooks, assumed credentials, new spending grants or
controller policy. No automatic push, PR merge, deployment, or admission in
the first release; export to an authorized local destination for review.

## 3. Engineering feedback and revisions

Rockforge may produce a design-conflict record containing project/mission and
base design revisions, affected obligations and dependencies, observed
counterexample or failing workload, reproduction instructions, evidence
identities, alternatives already attempted within delegation and remaining
uncertainty. Distinguish a genuine architectural conflict from a local bug,
a weak checker or a missing external prerequisite.

Rockwright can accept this as a bounded research mission only under a valid
research grant. Investigate the conflict, reproduce it where feasible, assess
the impact on current requirements and other design decisions, compare
alternatives and produce an independently challenged revision proposal. The
proposal identifies the exact base, changed decisions/requirements (if
separately authorized), preserved obligations, migration/compatibility risk,
affected acceptance evidence and plan adjustments.

No cross-system automatic approval. A trusted owner or explicitly delegated
authority adopts the revision; the Rockforge installation independently
validates it at a safe revision boundary. Preserve history and resource
consumption, invalidate affected evidence, tasks and outstanding results, and
re-establish dependencies before resuming affected work. Unrelated authorized
work can continue. Reject stale, conflicting, unauthenticated or out-of-grant
revisions. If no viable revision can be approved, keep the original blocker.

The first version implements file-based exchange with explicit operator
admission. A later version may route authenticated proposals automatically
under a standing grant with scoped resources and revision-bound admission.
Neither system needs to wait for the other for its ordinary work.

### Evidence from engineering delivery

At W4/W5, later authorized evaluations and research may also consume optional
feedback about successful or difficult delivery, not only binding-design
conflicts. Use the existing file-based exchange and evidence records. A
feedback record identifies the package/design and implementation revisions,
affected obligations and decisions, observed outcome and measurement method,
qualification/evidence references, workload and environment, limitations,
resource and rework history where available, and proposed question for research.
Distinguish observed outcomes from hypotheses about their causes. A fast merge
or passing check alone is not evidence of design quality; include relevant
qualification, missing observations and contradictory results. Successful
delivery may suggest reusable methods or design choices; difficult delivery
may expose avoidable coupling, an unrepresentative experiment, or expensive
qualification. Implementation defects, missing services and weak checkers do
not automatically imply a design problem.

Only accept feedback within authorized source, retention and research bounds.
Verify provenance and applicability, reject stale or conflicting conclusions
as current authority, and preserve their historical evidence when permitted.
Research may derive a scoped methodological finding or propose a design
revision through the existing independently challenged and authorized path.
Feedback alone never changes a binding requirement, grants resources, admits
a project or activates a revision. No new required Rockforge TOML key, shared
state, live integration, or automatic feedback requirement for W1–W3.
