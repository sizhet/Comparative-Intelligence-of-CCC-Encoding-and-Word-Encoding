# Falsification and Failure Modes

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**License:** Apache-2.0  
**Status:** Candidate falsification and fault-injection program; integrated validation pending.

## 1. Purpose and epistemic boundary

CICWE proposes complementary Encoding, Node, Link and Caller Intelligence, together with mechanisms for their in-situ growth and organizational evolution. This document asks how those proposals could fail, how failure can be localized, and how negative evidence can be retained as an input to Method Learning. It complements the [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md), [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [Baselines](BASELINES-AND-RELATED-WORK.md), [Open Residuals](OPEN-RESIDUALS-AND-RELAY.md) and [MVP Roadmap](MVP-VALIDATION-ROADMAP.md).

Four classes of failure must remain distinct:

- **Claim falsification:** a counterexample satisfies the premises of a proposition but contradicts its conclusion, or exposes a defect in its derivation.
- **Conformance failure:** an implementation violates a declared interface or invariant. This may challenge feasibility but does not automatically disprove the underlying structural proposition.
- **Comparative failure:** a candidate fails to achieve a predeclared benefit against a strong, information-matched baseline. A correct but expensive implementation can fail here.
- **Organizational failure:** a change in allocation, calling policy or structure degrades required behavior or lifecycle utility. This may overlap with conformance or comparative failure.

An incomplete experiment, unavailable observation or insufficiently powered comparison is inconclusive, not falsification. A single counterexample can defeat a universal preservation claim within its scope; a statistical benefit claim requires a suitable sampling and uncertainty model. No number of successful synthetic examples establishes universal empirical superiority.

## 2. Failure registration and localization

Use stable CICWE-FM identifiers for failure patterns, not for new scientific claims. An incident has its own identity and revision. The candidate record contains the task contract, snapshot, observed outcome, expected outcome, violated invariant or prediction, evidence roots, competing explanations, affected dependencies, proposed probes, containment action and review disposition. Record the relevant SC, H, R and baseline identifiers. Multiple failure patterns can apply to one incident.

Following [SPEC-007](../specs/SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md), a discrepancy is not a diagnosis. A missing candidate might result from a lossy representation, a stale index, an incorrect perspective, a restricted population, an exhausted budget or an invalid native predicate. Probe these alternatives separately before modifying the embedding. An execution error must not be interpreted as a verified negative relation.

Separate severity from confidence in the diagnosis. A suspected authority violation can justify immediate containment even before its cause is established. Conversely, a large but harmless numerical residual may not justify an expensive structural change. Prioritize mandatory obligations and downstream exposure before expected utility.

## 3. Failure-mode registry

The following registry maps all sixteen existing hypotheses to candidate failure modes. The probes are proposed unless explicitly identified as replayed evidence. R identifiers refer to the existing research residual registry, not a same-number mapping.

| ID | Hypothesis / residual | Failure and discriminative probe | Required response |
|---|---|---|---|
| FM-001 | H-001 / R-001 | Distinct objects collide in a shared encoding; compare identical vector inputs against native identity and qualification. | Preserve identity; use native fallback; do not infer equivalence. |
| FM-002 | H-002 / R-002 | Contextual model loses order, polarity or reference; test minimal pairs with matched readout and controlled interventions. | Narrow explanatory claim; distinguish probe failure from model failure. |
| FM-003 | H-003 / R-005 | Differential-tree pruning hides a required distinction; compare flat indexed and exhaustive evaluation. | Reject unsound exclusion; retain unvisited obligations. |
| FM-004 | H-004 / R-006 | Direction, unit or duty mismatch in a link; reverse endpoints and independently vary units and semantics. | Require scoped alignment; reject unsupported reverse qualification. |
| FM-005 | H-005 / R-010 | Top-k retrieval omits a qualifying candidate; compare against full population and certified exclusions. | Recover coverage or return explicit leftover. |
| FM-006 | H-006 / R-007 | Holder treated as qualified, or dependent result remains current after source update; inject missing values and version changes. | Block qualification; invalidate affected dependencies. |
| FM-007 | H-007 / R-009 | Role conversion silently widens authority or creates unbounded recursion; exercise new roles and cyclic references. | Preserve identity and scope; bound traversal. |
| FM-008 | H-008 / R-008 | Residual repair targets wrong component or improves local loss while harming downstream behavior; stage competing repairs. | Reject harmful delta; preserve alternative explanations. |
| FM-009 | H-009 / R-013 | Cheaper provider bypasses native authority or fallback; inject missing capability and stale bindings. | Reject allocation; retain qualified alternatives. |
| FM-010 | H-010 / R-011 | Distillation improves mean error but loses rare distinctions; split by object family and inspect worst groups. | Limit surrogate scope; retain native evidence. |
| FM-011 | H-011 / R-011 | Encoding-derived proposal is accepted as independent native evidence; trace shared roots. | Keep proposal provisional until independently qualified. |
| FM-012 | H-012 / R-004 | Caller silently resolves ambiguous perspective or reports complete coverage after short-circuiting. | Require context resolution and explicit leftover. |
| FM-013 | H-013 / R-012 | Folded path preserves endpoint but violates intermediate guard or effect. | Reject endpoint-only equivalence; restore explicit path. |
| FM-014 | H-014 / R-003 | Euclidean fit is treated as exact native relation, or directional relation as symmetric metric. | Declare distortion and native relation semantics separately. |
| FM-015 | H-015 / R-014 | Federation adds overhead, loses evidence authority or fails under unavailable BU. | Compare lifecycle costs; contain failure and recover locally. |
| FM-016 | H-016 / R-015, R-013 | Organization learned on one workload regresses after shift or repeatedly reorganizes without net gain. | Monitor drift; defer, retain baseline or recover under a new revision. |
| FM-017 | H-006, H-016 / R-016 | Biological analogy is promoted to mechanistic identity without independent biological evidence. | Restrict to analogy; require separate experimental program. |

The registry is intentionally extensible. For example, distributed split-brain behavior, external side effects and privacy failures require additional patterns once a distributed runtime exists. No completeness claim is made for this initial taxonomy.

## 4. Analytical counterexamples and negative controls

An exact encoding collision between two objects with different required decisions defeats the assertion that a deterministic function of that encoding alone can always produce both correct decisions. Adding identity, context or native evidence changes the input interface and is not a counterexample to the collision argument. It may, however, be an effective alternative architecture.

A second control is the four-cycle shortest-path metric described in [EXT-003](../extensions/EXT-003-Non-Euclidean-Relations-and-Multi-Perspective-Intelligence.md). If opposite vertices A and C are distance two and each adjacent distance is one, both B and D must be the midpoint of A and C in an exact Euclidean realization. Their required mutual distance two is then impossible. Increasing Euclidean dimension cannot remove this exact obstruction. Approximate embeddings and alternative metrics remain legitimate competitors.

A third control is endpoint-equivalent computation. For input x, the paths `2*x` followed by `+3`, and `x+1` followed by `2*y+1`, both yield `2*x+3`. At x=6 their intermediate values are 12 and 7. Under an intermediate upper bound of 10, only the second path satisfies the guard. Endpoint equality is therefore insufficient for guard-preserving method encapsulation. See [EXT-001](../extensions/EXT-001-Sequence-Folding-Function-and-Cross-Substrate-Transfer.md).

These examples establish limitations of particular interfaces or equivalence claims. They do not establish that CICWE is the only architecture capable of handling them. A typed relational system, a context-aware model, or a guarded compiler may reproduce the same correct behavior.

## 5. Fault-injection protocol

At P0 reproduce analytical controls and source fixtures. At P1 inject one fault at a time into an integrated candidate runtime: stale revisions, missing attributes, wrong perspective, wrong direction, unsupported authority, omitted candidates, duplicate evidence roots and exhausted budget. Test combined faults after individual controls are understood. At P2 compare correct implementations on matched tasks, including flat indexed native execution. At P3 test actual encoders, transfer and BU failures. At P4 introduce workload shift, migration cost and repeated organization changes.

Freeze the task contract and expected oracle before injection. Keep the unmodified baseline, exact fault configuration, seed where applicable, environment, dependency versions, trace and actual output. Measure incorrect qualified decisions, unresolved decisions, execution failures, coverage, recovery latency and lifecycle cost separately. A system that abstains on every task may avoid false qualification but does not establish useful coverage.

For comparative experiments freeze a minimum meaningful benefit and uncertainty procedure before evaluation. A confidence interval entirely below the required benefit can challenge that scoped prediction; an interval crossing the threshold is inconclusive. Do not tune on the untouched test set and then reuse it as confirmatory evidence.

## 6. Bottom-up executable negative-control fixture

The following Python 3.9+ standard-library fixture exercises a small decision gate. It deliberately uses supplied Boolean oracle values and synthetic costs, not a trained encoder, CCC engine or integrated runtime. The gate reports multiple violations without attributing a causal explanation. A valid but slower candidate is distinguished from a contract violation. Recovery creates a new revision and requires renewed qualification.

```python
from dataclasses import dataclass, replace
from math import isfinite

@dataclass(frozen=True)
class Run:
    snapshot: int = 1
    direction: str = 'requirement-to-supplier'
    authority: str = 'native'
    qualified: bool = True
    oracle: bool = True
    evaluated: frozenset = frozenset({'A', 'B'})
    excluded: frozenset = frozenset()
    leftover: frozenset = frozenset()
    cost: float = 8.0
    completed: bool = True
    independent_check: bool = True

POP = frozenset({'A', 'B'})

def assess(r, baseline=10.0, threshold=0.1):
    if not r.completed:
        return ('inconclusive', ())
    faults = []
    if r.snapshot != 1:
        faults.append('stale')
    if r.direction != 'requirement-to-supplier':
        faults.append('direction')
    if r.authority != 'native':
        faults.append('authority')
    if r.qualified and not r.oracle:
        faults.append('false-qualification')
    a, b, c = r.evaluated, r.excluded, r.leftover
    if a | b | c != POP or a & b or a & c or b & c or c:
        faults.append('coverage')
    if faults:
        return ('reject-contract', tuple(faults))
    if not r.independent_check:
        return ('defer-qualification', ())
    if not isfinite(r.cost) or r.cost < 0:
        return ('invalid-cost', ())
    if not r.qualified:
        return ('unresolved', ())
    if r.cost > baseline * (1 - threshold):
        return ('retain-baseline', ())
    return ('candidate-admissible', ())

r = Run()
assert assess(r)[0] == 'candidate-admissible'
assert assess(replace(r, cost=12))[0] == 'retain-baseline'
assert assess(replace(r, cost=9.5))[0] == 'retain-baseline'
assert assess(replace(r, cost=float('nan')))[0] == 'invalid-cost'
assert assess(replace(r, completed=False))[0] == 'inconclusive'
assert assess(replace(r, independent_check=False))[0] == 'defer-qualification'
assert assess(replace(r, qualified=False))[0] == 'unresolved'
assert assess(replace(r, oracle=False))[1] == ('false-qualification',)
assert assess(replace(r, snapshot=2))[1] == ('stale',)
assert assess(replace(r, direction='reverse'))[1] == ('direction',)
assert assess(replace(r, authority='encoding'))[1] == ('authority',)
assert assess(replace(r, evaluated=frozenset({'A'})))[1] == ('coverage',)
assert assess(replace(r, evaluated=frozenset({'A'}),
                      leftover=frozenset({'B'})))[1] == ('coverage',)
assert assess(replace(r, excluded=frozenset({'A'})))[1] == ('coverage',)
assert assess(replace(r, snapshot=2, authority='encoding', cost=0))[1] == ('stale', 'authority')

@dataclass(frozen=True)
class Organization:
    revision: int
    binding: str
    qualified: bool

original = Organization(1, 'native', True)
candidate = Organization(2, 'shared', True)
recovered = Organization(candidate.revision + 1, original.binding, False)
assert recovered.revision == 3 and recovered.binding == original.binding
assert not recovered.qualified and original.qualified
print('17 assertions passed; recovery requires requalification')
```

Expected output:

```text
17 assertions passed; recovery requires requalification
```

The fixture assumes certified exclusions are supplied correctly; it checks partition consistency, not exclusion soundness. Its independent-check flag is supplied rather than authenticated. It covers one complete-coverage contract, not existential closure. It checks neither false negatives nor all possible decision classes. The illustrative ten-percent threshold is not a project-wide admission standard. These limitations are explicit residuals, not hidden guarantees.

## 7. Organizational failure and controlled recovery

A candidate organization may be valid on its qualification distribution and inefficient on a later distribution. [EX-010](../examples/EX-010-Growing-Hybrid-Intelligence-and-Organization-Learning-Lab.md) records synthetic costs of 16 versus 11 on qualification and 10 versus 12 on test for original versus shared organization. This is a scoped negative comparative result, not evidence that all shared services are inferior. Preserve both results. The test observations may motivate a new candidate but cannot serve as its untouched confirmatory test.

Use [SPEC-008](../specs/SPEC-008-Functional-Allocation-and-Redistribution-Contract.md) to separate execution allocation from acceptance authority. Contain a mandatory contract violation before optimizing cost. For cost-only regression, compare continued execution, routing adjustment, requalification and recovery, including migration and maintenance costs. A staged delta can be discarded; an accepted change requires an audited recovery action. External effects may require compensation rather than simple rollback.

Avoid organizational oscillation by evaluating candidate dwell times, switching costs and hysteresis against changing workloads. These are proposed control methods, not mandatory universal constants. Monitor rare critical tasks even when average utility improves. A local repair can invalidate dependent links, encodings or methods; scope recovery to known dependencies and conservatively invalidate uncertain ones.

## 8. Falsification dispositions and Relay

For each incident retain the original observation, competing explanations and evidence for the chosen disposition. A claim may be retained, narrowed, branched or withdrawn; an implementation may be repaired without changing its specification; a comparative candidate may be rejected while its underlying mechanism remains valid. Do not retroactively rewrite a prediction to match an observed result.

A minimum failure Relay includes the exact claim or contract revision, minimal reproducible counterexample, expected and observed outcomes, baseline, dependency snapshot, reproduction instructions, and the remaining uncertainty. Include a proposed discriminative probe if the cause is unknown. A patch without a failing regression test should explain why such a test is unavailable. A counterexample without a patch remains a valuable contribution.

The immediate priorities are P0 preservation of negative controls, P1 integrated fault injection, and P2 fair comparison against optimized native baselines. P3 and P4 remain open. This document does not certify an integrated system, establish independent evidence, or prove autonomous Organization Method Learning. It adds a candidate failure registry and a small executable gate to the existing research program.

## 9. Conclusion

Falsification is not an interruption of intelligence growth. It is a disciplined means of locating the limits of a claim, implementation or organization. The objective is not to preserve every proposed architecture, but to preserve the evidence needed to learn which architectures are useful and under what conditions.

**Expose the failure. Localize before repairing. Qualify before promoting. Relay the remaining uncertainty.**
