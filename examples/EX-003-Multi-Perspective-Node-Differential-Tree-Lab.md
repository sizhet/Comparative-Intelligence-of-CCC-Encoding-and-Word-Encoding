# EX-003 — Multi-Perspective Node Differential Tree Lab

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Executable synthetic laboratory; empirical validation pending  
**License:** Apache-2.0

## 1. Laboratory objective

Following [EX-001](EX-001-Shared-Space-Word-Concept-and-CCC-Encoding-Lab.md) and [EX-002](EX-002-Sentence-Folding-and-Calling-Path-Comparison-Lab.md), this laboratory moves from numerical localization and language-mediated Calling Paths into the internal organization of Per-Node Intelligence (PNI). A single stable object identity exposes several perspective-specific differential tree views. The caller can address a coarse distinction, invoke a fine branch directly, or selectively refine a result under a declared task contract.

The experiment operationalizes [CICWE-005](../papers/CICWE-005-CCC-Encoding-and-Per-Node-Intelligence.md), [CICWE-006](../papers/CICWE-006-Node-Hierarchical-Differential-Tree-Intelligence.md), and [SPEC-003](../specs/SPEC-003-Node-Intelligence-and-Differential-Tree-Interface.md). It tests logical behavior rather than the performance of a production differential tree engine. A tree is an organization of distinctions, not evidence that intelligence exists merely because a hierarchy has been constructed.

## 2. Research questions

| ID | Question | Observable criterion |
|---|---|---|
| H1 | Can one node support distinct perspectives without changing identity? | Electrical and mechanical views return different task outcomes for the same revision. |
| H2 | Can a coarse distinction suffice for a limited task? | Family discovery does not require voltage, capacity or mechanical measurements. |
| H3 | Can selective invocation preserve decision semantics? | Short-circuit and exhaustive evaluation agree on the same conjunction. |
| H4 | Can an immature branch coexist with mature local intelligence? | A holder returns unknown while a qualified branch returns a usable observation. |
| H5 | Can a local structural delta grow a node without replacing its identity? | A new revision resolves a previously missing distinction and retains history. |
| H6 | Can organization become a method-learning object? | Alternative invocation orders can be evaluated on separate episodes without changing acceptance semantics. |

Prerequisites include [SPEC-005](../specs/SPEC-005-Perspective-Granularity-and-Multi-Plane-Calling.md), [SPEC-006](../specs/SPEC-006-Space-Holder-Lifecycle-and-In-Situ-Co-Growth.md), [SPEC-007](../specs/SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md), and [SPEC-009](../specs/SPEC-009-Caller-Context-Evidence-and-Explicit-Leftover.md).

## 3. Experimental world

The synthetic electrical module family from EX-001 is extended with mechanical and maintenance distinctions. The additional measurements are invented laboratory inputs, not real product specifications. Module D has stable identity `module:D`, with a synthetic Euclidean access coordinate `(0.4, 0.0)` inherited from EX-001. Its encoding is not used as proof of any local distinction.

| Node | Family | Voltage (V) | Capacity (A) | Width (mm) | Service access |
|---|---|---:|---:|---:|---|
| A | DC module | 24 | 5 | 40 | front |
| B | DC module | 12 | 8 | 35 | front |
| D | DC module | 24 | 8 | 55 | unknown (holder) |
| E | DC module | unknown | 8 | 38 | rear |

Three task perspectives are declared independently: electrical eligibility requires exactly 24 V and at least 5 A; mechanical eligibility requires width at most 45 mm; maintenance eligibility requires front service access. These are task predicates against fixed requirements, not pairwise CCC distances. Real replacement decisions require additional conditions and Link Intelligence for endpoint correspondence and directional alignment.

D passes the electrical task, fails the mechanical task and remains unresolved for maintenance. These outcomes are not contradictory: the questions differ. A composite installation task requires all three perspectives and therefore fails for D on mechanical grounds even before maintenance evidence is acquired. A discovery task may require only the family distinction. No universal score is inferred.

## 4. Node organization and addressing

The candidate node model is $N_u=(u,T_u,P_u,M_u,K_u,A_u,E_u,H_u,V_u)$, following CICWE-005. This fixture projects only identity, revision, perspective-specific views, branch values and evidence. It does not implement the full model.

```mermaid
flowchart TD
    N[Module D: stable identity] --> P1[Electrical view]
    N --> P2[Mechanical view]
    N --> P3[Maintenance view]
    P1 --> F[Family discovery]
    P1 --> R[Rating group]
    R --> V[Voltage: 24 V]
    R --> C[Capacity: 8 A]
    P2 --> W[Width: 55 mm]
    P3 --> G[Service group]
    G --> H[Access: Space Holder]
```

The arrows from the node to views are ownership references; arrows within views are descriptive refinement edges. They do not imply metric additivity, exhaustive partition, or logical inheritance. Family is a coarse descriptive distinction, not a certificate of electrical eligibility. The grouping branches are not themselves executable predicates.

Subject-SOS role semantics, Perspective and refinement granularity remain separate. The fixture uses an explicit unresolved external role reference; no operation requiring canonical role semantics is performed. The three perspectives are not a replacement for Subject-SOS role trees.

A branch address pins `(node_id, node_revision, perspective, branch_id)`. For simplicity, each tree view and its branch revisions inherit the node revision in this fixture. A full implementation should resolve separate immutable tree, branch, method and evidence versions as required by SPEC-003. Direct fine-branch invocation is permitted when the task and dependencies are known; traversal of every ancestor is not required.

## 5. Decision and coverage contracts

For the electrical task, let $v$ denote the voltage predicate and $c$ the capacity predicate. The result is $v\land c$ under three-valued logic: any qualified false yields false; all true yields true; otherwise the result is unknown. The mechanical and maintenance tasks have one predicate each. The caller records evaluated predicates, evidence roots and leftovers separately from the decision.

A verified false mandatory predicate permits short-circuit termination. It does not establish the truth of the unvisited predicate. A holder, stale observation, or exhausted budget cannot supply negative evidence. The laboratory counts one unit per attempted leaf evaluation, including attempts that encounter missing evidence. It does not count registry lookups, tree navigation, evidence acquisition or storage costs; the reported counts are not wall-clock performance.

For a separate minimization example, a qualified lower bound on width excess can exclude a candidate only if it is strictly above the inclusive threshold. An unqualified estimate, or equality with the threshold, cannot certify exclusion. This illustrates the bound contract without claiming that the tree itself supplies such a bound.

## 6. Executable laboratory

Save the following code as `ex003.py` and run `python3 ex003.py` (Python 3.9 or later; standard library only). The fixture uses immutable node records, explicit perspective checks, deterministic predicates and a minimal revision registry. Evidence tokens represent synthetic observations, not independently collected measurements.

```python
from dataclasses import dataclass, replace
from typing import Optional

@dataclass(frozen=True)
class Node:
    id: str
    revision: int
    voltage: Optional[int]
    capacity: int
    width: int
    access: Optional[str]
    family: str = 'DC module'

nodes = {
    'A': Node('module:A', 1, 24, 5, 40, 'front'),
    'B': Node('module:B', 1, 12, 8, 35, 'front'),
    'D': Node('module:D', 1, 24, 8, 55, None),
    'E': Node('module:E', 1, None, 8, 38, 'rear'),
}
views = {
    'electrical': ('family', 'voltage', 'capacity'),
    'mechanical': ('width',),
    'maintenance': ('access',),
}
requirements = {
    'discovery': (('electrical', 'family'),),
    'electrical': (('electrical', 'voltage'), ('electrical', 'capacity')),
    'mechanical': (('mechanical', 'width'),),
    'maintenance': (('maintenance', 'access'),),
}
requirements['installation'] = (requirements['electrical'] +
    requirements['mechanical'] + requirements['maintenance'])
checks = {
    'family': lambda x: x == 'DC module',
    'voltage': lambda x: x == 24,
    'capacity': lambda x: x >= 5,
    'width': lambda x: x <= 45,
    'access': lambda x: x == 'front',
}

def leaf(node, perspective, branch, revision):
    if revision != node.revision:
        return None, None, 'stale'
    if branch not in views.get(perspective, ()):
        return None, None, 'out_of_scope'
    value = getattr(node, branch)
    if value is None:
        return None, None, 'unavailable'
    root = f'{node.id}:v{revision}:{branch}:observation'
    return checks[branch](value), root, 'ok'

def evaluate(node, task, budget=10, exhaustive=False, order=None):
    required = requirements[task]
    path = tuple(order) if order is not None else required
    if len(path) != len(required) or set(path) != set(required):
        raise ValueError('Order must preserve all mandatory obligations')
    if budget < 0:
        raise ValueError('Negative budget')
    values, evidence, leftover, trace = {}, {}, {}, []
    for address in path:
        if not exhaustive and False in values.values():
            leftover[address] = 'unvisited'
            continue
        if len(trace) >= budget:
            leftover[address] = 'budget_exhausted'
            continue
        result, root, status = leaf(node, *address, node.revision)
        trace.append(address)
        if status == 'ok':
            values[address] = result
            evidence[address] = root
        else:
            leftover[address] = status
    decision = (False if False in values.values() else
                True if len(values) == len(required) else None)
    assert set(values).isdisjoint(leftover)
    assert set(values) | set(leftover) == set(required)
    return dict(decision=decision, evidence=evidence, leftover=leftover,
                calls=len(trace), trace=trace, revision=node.revision)

D = nodes['D']
assert evaluate(D, 'discovery')['calls'] == 1
assert evaluate(D, 'electrical')['decision'] is True
assert evaluate(D, 'mechanical')['decision'] is False
assert evaluate(D, 'maintenance')['decision'] is None
assert leaf(D, 'mechanical', 'voltage', 1)[2] == 'out_of_scope'
assert leaf(D, 'electrical', 'voltage', 1)[0] is True
b = evaluate(nodes['B'], 'electrical')
assert b['decision'] is False and b['calls'] == 1
assert b['leftover'][('electrical', 'capacity')] == 'unvisited'
assert evaluate(nodes['E'], 'electrical')['decision'] is None
assert evaluate(D, 'electrical', budget=1)['decision'] is None
assert evaluate(D, 'electrical', budget=0)['calls'] == 0
for node in nodes.values():
    for task in requirements:
        assert evaluate(node, task)['decision'] == evaluate(
            node, task, exhaustive=True)['decision']

def certified_exclusion(lower_bound, threshold, qualified):
    return qualified and lower_bound > threshold

assert certified_exclusion(10, 0, True)
assert not certified_exclusion(10, 0, False)
assert not certified_exclusion(0, 0, True)

# Minimal staged local growth; evidence is synthetic and externally supplied.
history = {(n.id, n.revision): n for n in nodes.values()}
current = {n.id: n for n in nodes.values()}

def grow_access(node_id, base_revision, observation, verified):
    old = current[node_id]
    if old.revision != base_revision:
        return 'conflict', old
    if not verified or observation not in ('front', 'rear'):
        return 'rejected', old
    candidate = replace(old, revision=old.revision + 1, access=observation)
    for task in ('discovery', 'electrical', 'mechanical'):
        if evaluate(candidate, task)['decision'] != evaluate(old, task)['decision']:
            return 'rejected', old
    history[(node_id, candidate.revision)] = candidate
    current[node_id] = candidate
    return 'accepted', candidate

assert grow_access(D.id, 1, 'front', False)[0] == 'rejected'
assert current[D.id] == D
status, D2 = grow_access(D.id, 1, 'front', True)
assert status == 'accepted' and D2.id == D.id and D2.revision == 2
assert evaluate(D2, 'maintenance')['decision'] is True
assert evaluate(D2, 'installation')['decision'] is False
assert history[(D.id, 1)].access is None
assert leaf(D2, 'maintenance', 'access', 1)[2] == 'stale'
assert grow_access(D.id, 1, 'rear', True)[0] == 'conflict'

# Compare two hand-written calling policies on separate synthetic episodes.
voltage_first = requirements['electrical']
capacity_first = tuple(reversed(voltage_first))
held_out = [Node('test:F', 1, 12, 8, 40, 'front'),
            Node('test:G', 1, 24, 3, 40, 'front'),
            Node('test:H', 1, 12, 2, 40, 'front')]
for order in (voltage_first, capacity_first):
    results = [evaluate(n, 'electrical', order=order) for n in held_out]
    assert all(r['decision'] is False for r in results)
    print('policy', order[0][1], 'calls', sum(r['calls'] for r in results))
for key, node in nodes.items():
    print(key, [(t, evaluate(node, t)['decision'], evaluate(node, t)['calls'])
                for t in requirements])
print('D revision 2 maintenance:', evaluate(D2, 'maintenance')['decision'])
print('All fixture assertions passed.')
```

## 7. Expected observations and interpretation

| Node | Discovery | Electrical | Mechanical | Maintenance | Installation |
|---|---|---|---|---|---|
| A | True | True | True | True | True |
| B | True | False | True | True | False |
| D v1 | True | True | False | Unknown | False |
| E | True | Unknown | True | False | False |
| D v2 | True | True | False | True | False |

B requires one electrical leaf evaluation rather than two under voltage-first short-circuiting. D requires three installation checks before mechanical failure; maintenance remains unvisited in that particular call. A separate maintenance call at revision 1 exposes the missing observation. The two leftovers have different meanings: unvisited versus unavailable. E can be rejected for installation despite unresolved voltage because rear access violates a mandatory condition.

The two hand-written policies each require four checks across the three held-out episodes. This deliberately provides no evidence of superiority of either order. Changing the task distribution can change the preferred order. A flat metadata implementation with the same predicates and short-circuit policy can reproduce these results. The fixture therefore establishes a semantic interface, not a unique advantage of tree storage.

## 8. In-situ growth and method learning

The maintenance holder of D becomes the target of a localized growth proposal. The fixture stages an access observation, rejects an unverified proposal, checks unchanged decisions in other perspectives, and commits a new revision only after the synthetic verification flag is supplied. The flag stands for an external qualification process; it does not implement that process. The old revision remains inspectable. Current execution rejects an old revision reference.

A production implementation must also invalidate or reconcile dependent Link alignments, encodings, indexes and cached results. The fixture does not implement a dependency graph or CDE transaction engine. It does not automatically transfer old qualification records to a new revision. Its observations are treated as supplied fixture inputs under each snapshot, not as a demonstration of independent requalification.

The growth path is holder → candidate observation → validation → accepted revision → new scoped invocation. A failure may instead remain deferred or rejected. This illustrates nonuniform maturation: a maintenance distinction can grow while the electrical and mechanical values remain unchanged. A deep branch is not necessarily mature; a shallow branch may be fully qualified for a narrow task.

Calling traces can become candidate Method Objects. A reusable policy must declare the task signature, mandatory obligations, perspective, dependencies, ordering rule, stopping semantics, evidence requirements and resource limits. A successful trace alone is not a learned method. Compare policies on independent episodes, preserve failures and measure costs before promoting a policy through SPEC-007 and [SPEC-010](../specs/SPEC-010-Bidirectional-Distillation-and-Organization-Learning.md).

## 9. Extension experiments and comparative baselines

| Experiment | Baseline and measurement | Falsification condition |
|---|---|---|
| E1: Hierarchical vs flat | Same predicates, equal evidence, count calls and actual navigation cost | No advantage after overhead is included |
| E2: Perspective switching | Single global score vs explicit views; count wrong acceptances | Explicit views do not improve scoped decisions |
| E3: Coarse-to-fine | Direct fine invocation vs traversal; measure latency and missed obligations | Traversal adds cost without benefit |
| E4: Holder growth | Full rebuild vs incremental revision; measure affected dependencies and requalification cost | Local update is more costly or unsafe |
| E5: Calling policy | Fixed order vs candidate learned order on held-out episodes | No cost improvement or decision regression |
| E6: Rare exceptions | Add uncommon incompatible conditions and test coverage | Coarse pruning silently misses mandatory exceptions |

Report task distribution, evidence availability, decision accuracy, unresolved obligations, branch visits, storage overhead, actual runtime, update cost and recovery cost separately. Do not compare a qualified exhaustive result against an approximate result without recording the coverage difference. Include negative results and long-tail cases. A learned policy must not remove mandatory obligations to achieve a favorable cost score.

## 10. Acceptance checklist and explicit residuals

- [ ] Stable node identity is preserved across views and revisions.
- [ ] Perspective mismatch and stale revision are rejected explicitly.
- [ ] Coarse discovery does not imply fine compatibility.
- [ ] Selective and exhaustive decisions agree under the same contract and sufficient budget.
- [ ] Unvisited, unavailable and budget-exhausted obligations remain explicit.
- [ ] Unqualified bounds cannot certify exclusion.
- [ ] Rejected growth leaves the accepted revision unchanged; accepted growth preserves history.
- [ ] Calling policy comparisons preserve mandatory obligations and report actual costs.

The executable fixture covers only a projection of these requirements. Canonical Subject-SOS role resolution, real CCC computation, automatic tree construction, qualified bound derivation, independent evidence acquisition, transitive invalidation, full recovery transactions and autonomous method learning remain explicit research residuals. The tree diagram is a logical view; the executable implementation uses direct leaf addressing through a registry rather than a generic recursive traversal engine.

**A node can expose many perspectives without becoming many identities.**

**A branch can reserve intelligence without claiming qualification.**

**Selective computation can close a decision without erasing unknowns.**

**The organization of local intelligence is itself a candidate object of method learning.**
