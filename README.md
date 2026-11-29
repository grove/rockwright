# Rockwright

**An autonomous research, design and planning laboratory for evidence-driven technology development.**

Rockwright takes a bounded objective, constraints, and an explicit research
mandate, then investigates the problem, develops competing designs, resolves
material uncertainties through experiments, and prepares an independently
challenged, implementable project. Its primary output is a qualified design
package, not production software or a stack of plausible reports.

Rockwright is a companion to [Rockforge](https://github.com/grove/rockforge),
an autonomous software engineering factory. Each is independently useful.

**Status: proposed design (W0).** There is no working controller, configured
agent service, or qualified design pipeline yet. The contracts and gates in
this repository are proposals for implementation and review.

## Research and design upfront; engineering downstream

| Rockwright | Rockforge |
| --- | --- |
| Investigates objectives, requirements, prior art and feasibility | Executes a prepared, authorized project |
| Compares architectural alternatives and validates assumptions | Preserves approved architecture and makes delegated implementation decisions |
| Builds disposable prototypes, models and experiments | Implements, verifies, integrates and qualifies production software |
| Defines milestones, binding dependencies and acceptance evidence | Plans and replans execution within the prepared design |
| Proposes new designs or revisions when evidence warrants | Reports out-of-bound design conflicts and continues independent work |

```mermaid
flowchart TD
    O["Objective + research mandate"] --> R["Research and question selection"]
    R --> D["Competing requirements and designs"]
    D --> E["Experiments and independent challenge"]
    E -->|Unresolved uncertainty| R
    E -->|Supported recommendation| P["Prepared project package"]
    P --> A["Separate authorization and admission"]
    A --> F["Rockforge or other engineering process"]
    F -->|Reproducible design conflict| R
```

Autonomy means no routine approvals or human dispatch during a bounded
research mission. It does not mean inventing product intent, fabricating
evidence, acquiring new resources without authority, or promoting a proposed
design into an approved implementation mandate. An exhausted or
irreconcilable mission may finish with an honest non-success outcome.

## Start small

The first useful release prepares one small software project from one
registered objective, using one research/design worker at a time, isolated
experiments, a durable evidence store, and a separate design review. It
exports a local reviewable package. Run the controller natively on macOS or
Linux, with disposable Linux workers (Podman Machine on macOS, rootless
Podman on Linux). No autonomous production deployment,
general agent platform, or dependency on a running Rockforge installation.

The preferred stack is Python, uv, Pydantic, Pydantic AI for reasoning, Codex
for coding and prototypes, SQLite, Git and Podman. DBOS is the preferred
embedded durable-execution candidate, subject to a comparative qualification
spike; the simple SQLite controller remains the fallback. Rockwright and
Rockforge remain separate repositories with independent runtimes. See the
[technology choices](DESIGN.md#technology-choices).

The longer-term goal is sustained, useful research that compounds: reusable
experimental methods, verified knowledge and design capabilities should
measurably improve the development of subsequent capabilities. A later
Rockwright may design successors to either system; Rockforge may implement
them. Neither system can authorize its own replacement.

## Read the proposal

| Document | Purpose |
| --- | --- |
| [Design](DESIGN.md) | Scope, evidence, research loop, authority and architecture |
| [Project handoff](docs/handoff.md) | Design package and Rockforge compatibility, including feedback and revision boundaries |
| [Implementation plan](docs/implementation-plan.md) | Runnable increments, failure tests and empirical qualification |
| [Example mission](examples/mission.md) | Small illustrative objective and independently scored evaluation |
| [Contributor guidance](AGENTS.md) | Scope and engineering conventions |

## License

[Apache License 2.0](LICENSE).
