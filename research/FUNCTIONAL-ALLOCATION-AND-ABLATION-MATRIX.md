# Functional Allocation and Ablation Matrix

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**License:** Apache-2.0  
**Status:** Candidate experimental protocol with executable synthetic controls; empirical attribution pending.

## 1. Purpose and research boundary

CICWE investigates how Encoding, Node, Link and Caller Intelligence share the work of solving a problem. The central question is not whether every system needs four separately deployed components, but which computational obligations are performed, where they are performed, how their results are accepted, and whether their allocation can improve through learning.

This document operationalizes [CICWE-012](../papers/CICWE-012-Functional-Division-of-Encoding-Node-Link-and-Caller-Intelligence.md), [CICWE-013](../papers/CICWE-013-Dynamic-Functional-Redistribution-and-Bidirectional-Distillation.md), and [SPEC-008](../specs/SPEC-008-Functional-Allocation-and-Redistribution-Contract.md). It supplements the [Testable Hypotheses](TESTABLE-HYPOTHESES.md), [Baselines](BASELINES-AND-RELATED-WORK.md), and [Falsification and Failure Modes](FALSIFICATION-AND-FAILURE-MODES.md).

A component ablation is not necessarily a functional ablation. Removing an explicit link service while moving its comparison method into a node does not remove relational intelligence. Conversely, retaining a service with an empty or stale capability does not preserve its function. The experiment must identify the actual intervention rather than infer functionality from architectural labels.

## 2. Functional allocation matrix

The following matrix describes a candidate initial allocation, not a permanent partition of intelligence. P denotes primary execution, S denotes supporting execution, and Q denotes coordination of qualification under a separately declared authority contract. A dash denotes no default responsibility, not an architectural prohibition.

| Obligation | Encoding | Node | Link | Caller | Acceptance condition |
|---|---|---|---|---|---|
| FA-01 Candidate localization | P | S | S | Q | Declared ranking scope and coverage |
| FA-02 Approximate scalar comparison | P | S | S | Q | Calibrated error and applicable perspective |
| FA-03 Local distinction evaluation | S | P | S | Q | Qualified object-local evidence |
| FA-04 Semantic and metric alignment | S | S | P | Q | Correspondence and unit contracts |
| FA-05 Directional relational qualification | S | S | P | Q | Direction-specific evidence and method |
| FA-06 Task interpretation | S | S | S | P | Confirmed task semantics |
| FA-07 Perspective and granularity selection | S | S | S | P | Scope and refinement obligations |
| FA-08 Coverage and termination | S | S | S | P | Population accounting and explicit leftover |
| FA-09 Evidence integration | S | S | S | P | Lineage, freshness and acceptance rules |
| FA-10 Residual localization | S | S | S | P | Competing explanations and discriminative probes |
| FA-11 Method proposal | S | S | S | P | Candidate only until qualified |
| FA-12 Persistent redistribution | S | S | S | P | Versioned validation and recovery gate |

Caller coordination does not grant authority over native facts. A learned provider may become an eligible provider of a native operation after independent scoped qualification. The initial profile does not permit ordinary redistribution to amend the authority map. Local callers and recursive GEOs can implement the same logical responsibilities at smaller granularity.

Following SPEC-008, record execution allocation A_q and acceptance contract H_q separately. Each intervention identifies the affected obligation, provider revision, operation, scope, dependencies, fallback and residual. Preserve H_q unless a separate authority-amendment experiment is explicitly authorized. Such amendments are outside the initial MVP.

## 3. Intervention taxonomy

| ID | Intervention | What is changed | What must be controlled |
|---|---|---|---|
| AB-01 | Carrier removal | Physical or logical service | Rebind equivalent capabilities |
| AB-02 | Function removal | An actual computational obligation | Report missing obligation; no silent substitution |
| AB-03 | Information removal | Input evidence or representation | Distinguish information loss from architecture effect |
| AB-04 | Approximation | Exact method replaced by surrogate | Error, scope and fallback |
| AB-05 | Redistribution | Execution provider or composition | Same acceptance contract and task |
| AB-06 | Frozen policy | Disable adaptive routing | Same eligible capabilities and resources |
| AB-07 | Frozen growth | Disable persistent updates | Same initial snapshot and task stream |
| AB-08 | Transfer isolation | Disable one distillation direction | Match data, proposal and training budgets |
| AB-09 | Qualification bypass | Disable a required acceptance check | Negative control only; never deploy |
| AB-10 | Dependency fault | Inject stale or unavailable resource | Explicit failure and recovery |

For every intervention, distinguish immediate inference-time disruption from retraining or adaptation after removal. A frozen model ablation measures sensitivity to a particular perturbation, not the maximum ability of an architecture without that component. Retrained comparators need their own matched training budgets and untouched test data. A disabled feature must not remain accessible through hidden caches or a shared provider unless the experiment is explicitly a carrier-removal test.

## 4. Candidate ablation matrix

Use the full qualified hybrid as one reference, alongside strong native indexed and fixed hybrid baselines. The following rows are planned experiments; only the small subset in Section 7 is executed here.

| Arm | Intervention | Primary observable | Relevant hypothesis |
|---|---|---|---|
| A00 | Full qualified E/N/L/C | Reference quality, cost and coverage | H-005 |
| A01 | No encoding ranking; native enumeration | Localization cost and time to first qualified result | H-001, H-005 |
| A02 | No node-local distinction function | Unresolved local obligations, false acceptance | H-003 |
| A03 | No directional link function | Unresolved compatibility, directional errors | H-004 |
| A04 | Fixed caller instead of adaptive caller | Routing cost and decision quality under shift | H-012, H-016 |
| A05 | Remove coverage fallback | Omitted qualified candidates | H-005 |
| A06 | Replace node carrier with flat indexed service | Matched results and lifecycle cost | H-003, H-009 |
| A07 | Move link method into shared or node service | Contract preservation and dispatch cost | H-004, H-009 |
| A08 | Remove evidence acceptance gate | Invalid acceptance under fault injection | H-009, H-012 |
| A09 | Freeze structural growth | Adaptation lag and maintenance cost | H-006, H-008 |
| A10 | Disable native-to-encoding transfer | Held-out representation error and ranking | H-010 |
| A11 | Disable encoding-to-native proposals | Qualified structural discoveries per budget | H-011 |
| A12 | Disable role transformation | Reuse, expansion cost and scope errors | H-007, H-013 |
| A13 | Replace federation with matched monolith | Coordination and update costs | H-015 |
| A14 | Freeze persistent allocation; allow runtime routing | Net benefit of organizational evolution | H-016 |
| A15 | Remove ranking and link function together | Interaction of localization and qualification | H-004, H-005 |

A02, A03, A05, A08 and A15 may intentionally violate task requirements. They are diagnostic negative controls, not admissible deployment candidates. A04 retains a minimal task interpreter and acceptance mechanism: removing every caller function would also remove the means of defining and observing the task. An external test harness may supply those functions, but must be counted and disclosed.

## 5. Attribution, interaction and experimental design

For a fixed workload and a higher-is-better scalar metric U, define the conditional removal effect of function i as U(full) minus U(without i). It is conditional on the remaining functions, the selected workload and the intervention type. It is not a universal measure of the intrinsic intelligence of a component.

For two binary interventions, define U11, U10, U01 and U00 with the first and second functions present or absent. The interaction contrast is

    I = U11 - U10 - U01 + U00.

A nonzero contrast indicates nonadditivity on that metric scale under the declared interventions. It does not alone establish a causal mechanism, nor does zero imply absence of interactions on other metrics. Report quality, coverage, abstention and cost separately. Do not collapse hard obligations into a utility score that can compensate for an invalid decision.

A complete four-factor binary design has sixteen arms, but not all arms are semantically meaningful or safe. Use a constrained factorial design, label inadmissible cells, and retain them only as diagnostic observations. For expensive experiments use a predeclared fractional design and report aliased effects. Pair episodes across arms, randomize execution order when appropriate, and account for repeated observations within an object family. Estimate uncertainty across independent families or runs, not across duplicated traces. Report interactions before attributing an improvement to a single locus.

The development partition selects methods and interventions; the qualification partition admits scoped candidates; the untouched test partition estimates generalization. A test result used to change the allocation becomes development evidence for the next revision. Freeze the task contract, native truth, evidence access, tuning budgets, cost model and stopping rules before confirmatory evaluation.

## 6. Metrics and admission

Report correct and incorrect qualified decisions, unresolved decisions, omitted candidates, certified exclusions, execution failures, and unvisited factual obligations. Distinguish population coverage from the rate of fully resolved decisions. For existential tasks, time to first qualified result is meaningful; for complete eligibility search, finding one result does not justify termination.

Report candidate recall, directional errors, evidence lineage violations, stale acceptance, native calls, dispatch, latency, memory, training, migration, maintenance and recovery costs as applicable. Include cold and warm execution and long-tail groups. Missing cost measurements remain explicit residuals, not zeros.

A candidate is eligible for comparative promotion only if it preserves all mandatory obligations and passes independent scoped qualification. Then compare lifecycle utility against BL-02, BL-06 and other relevant strong baselines. A cheap but incomplete arm cannot win the deployment comparison. An expensive but conformant arm can remain a useful reference. See [MVP Roadmap](MVP-VALIDATION-ROADMAP.md) for staged admission.

## 7. Bottom-Up executable ablation fixture

Reuse the synthetic inventory and directional replacement task of [EX-007](../examples/EX-007-Functional-Redistribution-under-Encoding-Distortion-Lab.md). The reference requires 24 V and at least 5 A. B and G fail voltage, F fails capacity, D passes, and E has unknown voltage. The complete task must account for all five candidates. The fixture uses three-valued conjunction, a deterministic ranking and a manually defined fallback. It is not electrical safety advice.

Each native predicate attempt costs one unit; ranking costs one unit. Dispatch, training, storage and maintenance are excluded. The same predicate is used when the link carrier is replaced by a shared service. This deliberately tests semantic preservation rather than claiming a dispatch saving.

```python
rows = {'B': (.1,12,8), 'E': (.2,None,8), 'F': (.3,24,3),
        'D': (.4,24,8), 'G': (.5,12,2)}
truth = {'B':False,'E':None,'F':False,'D':True,'G':False}

def run(rank=True, node=True, link=True, fallback=True, shared=False):
    order = sorted(rows, key=lambda k: rows[k][0]) if rank else list(rows)
    if rank and not fallback:
        order = order[:2]
    result, leftover = {}, {}
    cost = int(rank)
    for k in order:
        _, v, a = rows[k]
        n = (None if v is None else v == 24) if node else None
        cost += int(node)
        missing = []
        if not node or v is None:
            missing.append('voltage')
        if n is False:
            result[k] = False
            missing.append('capacity-unvisited')
        else:
            # The shared carrier executes the identical directional method.
            l = a >= 5 if link else None
            cost += int(link)
            if not link:
                missing.append('capacity')
            result[k] = False if l is False else (True if n is True and l is True else None)
        leftover[k] = missing
    omitted = set(rows) - set(result)
    return result, cost, omitted, leftover

full = run()
native = run(rank=False)
no_node = run(node=False)
no_link = run(link=False)
short = run(fallback=False)
shared = run(shared=True)
joint = run(rank=False, link=False)
assert full[0] == truth and full[1] == 9
assert native[0] == truth and native[1] == 8
assert shared == full
assert no_node[0]['D'] is None
assert no_link[0]['D'] is None
assert short[2] == {'F','D','G'}
assert short[1] == 4
assert full[3]['E'] == ['voltage']
assert full[3]['B'] == ['capacity-unvisited']
assert not full[2] and not native[2]
assert joint[0] == no_link[0]
assert joint[1] == 5 and no_link[1] == 6

def correct_resolved(r):
    return sum(v is not None and v == truth[k] for k,v in r[0].items())

interaction = (correct_resolved(full) - correct_resolved(no_link)
               - correct_resolved(native) + correct_resolved(joint))
assert interaction == 0
for name, r in [('full',full),('native',native),('no_node',no_node),
                ('no_link',no_link),('short',short),('shared',shared),('joint',joint)]:
    print(name, r[1], correct_resolved(r), len(r[2]))
print('interaction', interaction)
```

The `shared` flag is an intentionally inert carrier label in this minimal fixture: it does not instantiate another service. Equality therefore demonstrates the expected control result, not a tested migration implementation.

## 8. Interpretation and next experiments

The full hybrid costs nine units, while the strong native short-circuit baseline costs eight. Ranking provides no benefit for this complete-search fixture. Removing fallback reduces cost to four but omits D, so the arm is inadmissible. Removing node or link functions leaves D unresolved. Removing a function is not equivalent to reassigning it. The ranking/link interaction contrast is zero for the count of correctly resolved candidates in this particular fixture; it is not evidence of universal independence.

Next, introduce a real alternate provider with explicit revision and evidence bindings, then compare actual carrier removal against function removal. Sweep collision prevalence, candidate population, predicate cost and task goal. Test held-out object families and changed workload distributions. Add qualified directional surrogates, measure their errors, and compare one-way and bidirectional transfer under matched budgets. For language models, compare intact contextual models, controlled attention or feed-forward interventions and retrained alternatives; do not identify K, Q or V directly with native node or link services.

## 9. Relay and explicit residuals

Archive each arm with intervention ID, task and snapshot, allocation and authority maps, source revisions, actual providers, evidence roots, coverage, raw outcomes, costs, uncertainty and disposition. Link failures to the existing FM registry and [Open Residuals](OPEN-RESIDUALS-AND-RELAY.md). Preserve negative controls and rejected allocations. The fixture does not implement full CCC, UTN, differential trees, neural ablation, independent qualification, distributed BU or CDE. The matrix is prospective; no general contribution ranking or superiority has been established.

The research objective is to learn when a function should be retained, shared, approximated, transferred, specialized or retired, without confusing a change of carrier with a loss of intelligence.

**Preserve obligations. Intervene explicitly. Measure interactions. Qualify redistribution.**
