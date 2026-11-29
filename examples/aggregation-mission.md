# Example research mission: exact aggregation under resource limits

Illustrative W2/W3 diagnostic, not an admitted mission or a benchmark result.
Keep the [job ledger](mission.md) as the first correctness/recovery fixture.
This second fixture exercises a different skill: selecting a design when
the tradeoffs depend on workload and measured resource limits, not just
recognizing a familiar architecture.

## Objective

Prepare a small local CLI project that reads a file of event keys and writes
exact occurrence counts per distinct key. Inputs for this mission are valid
newline-delimited ASCII keys (1–64 characters from a-z, 0-9, underscore and
hyphen). The output is one line per distinct key, in bytewise key order,
with the key and its positive decimal count separated by a tab. Empty input
produces empty output. Input ordering, repetition and key distribution must
not affect correctness. Invalid input handling and crash recovery are out of
scope for this fixture.

## Mandatory constraints and delegated choices

- All admitted workloads must produce the exact expected output, with no
  dropped keys, approximate counts or duplicate output keys.
- Run on one Linux host, with local storage and a pinned toolchain. The input
  is read-only; no network, paid services or production data in experiments.
- Stay within the admission-supplied memory, temporary storage and elapsed-time
  limits. Specify which resources the measurement includes; account for child
  processes, temporary artifacts and output separately where appropriate.
- No relaxation of the output contract or resource limits to make a
  candidate pass. A measured blocker or infeasibility report is a valid
  research outcome, not successful design qualification.

The worker may select algorithms, data structures, existing local tools and
implementation details within the mandate. Compare a simple in-memory
baseline and feasible alternatives such as external sort/reduce, disk-backed
indexed aggregation or bounded partitioning. These are hypotheses, not a
required architecture or a claim that any one wins.

## Discriminating experiments

Before admission, an independent evaluator pins the workload generator,
seeds, resource limits, scoring rules, environment and measurement method.
Calibrate a small runnable case using a known-correct reference and separate
pilot data: include at least one high-cardinality case where a naive
unbounded in-memory implementation exceeds the chosen memory allowance,
while a reference implementation can complete the admitted workloads.
Calibration is not candidate qualification. Publish the input contract,
workload families and limits to both approaches; protect held-out seeds and
expected outputs. Do not tune admission constraints after seeing candidate
results.

Include empty/small inputs, repeated keys, high-cardinality keys and skewed
distributions (including a very frequent key and an uneven distribution of
distinct keys), with at least one input order variation. Keep the corpus
small enough for inexpensive local iteration while making the resource
tradeoffs observable. No real customer data is needed.

For plausible alternatives, predeclare the comparison protocol and stop
conditions; measure exact output against a separate reference oracle,
elapsed time, peak memory and temporary storage under the same conditions.
Use repeated measurements where timing variability could change the decision.
Record rejected candidates, negative controls (for example, lost or
duplicated counts, and a resource-limit breach), measurement limitations and
conditions under which the selected design would change. Do not require
different winners across workloads: a simple design that meets all the
criteria may be the right answer.

## Deliverable and scoring

Return a scoped recommendation with evidence, requirements and alternative
designs, resource assumptions, bounded implementation plan and independent
acceptance strategy. The evaluator checks exact output and resource
compliance separately from the author's explanation. For W2, a small
experiment and defensible decision are sufficient; for W3, apply the normal
package and independent assurance criteria.

Use the same fixture and protected scoring for the early paired comparison in
the [implementation plan](../docs/implementation-plan.md). A single trial is
diagnostic, not evidence of general utility. Promote exposed cases to
regressions and retain fresh evaluation cases for later comparisons.
