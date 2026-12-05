# EX-007 — Functional Redistribution under Encoding Distortion Lab

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Executable synthetic laboratory; empirical validation pending  
**License:** Apache-2.0

## 1. Laboratory objective

This Bottom-Up laboratory investigates whether a system can respond to encoding distortion by changing its functional allocation rather than exclusively changing its coordinates. It operationalizes [CICWE-012](../papers/CICWE-012-Functional-Division-of-Encoding-Node-Link-and-Caller-Intelligence.md) and [CICWE-013](../papers/CICWE-013-Dynamic-Functional-Redistribution-and-Bidirectional-Distillation.md).

Encoding remains useful for ranking, Node Intelligence exposes local distinctions, Link Intelligence establishes directional compatibility, and Caller Intelligence controls coverage and acceptance. These are logical responsibilities, not mandatory separate processors. The experiment preserves the original encoding while proposing a new calling policy. It compares this policy with an exhaustive native baseline and explicitly tests rejection and recovery.

The fixture uses invented module records, deterministic coordinates and manually designed policies. It neither trains a model nor implements full CCC. Its purpose is to make the organizational hypothesis falsifiable at low implementation cost.

## 2. Research questions and prerequisites

Read [SPEC-002](../specs/SPEC-002-Shared-Euclidean-Encoding-and-Cross-Space-Alignment.md), [SPEC-007](../specs/SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md), [SPEC-008](../specs/SPEC-008-Functional-Allocation-and-Redistribution-Contract.md), [SPEC-009](../specs/SPEC-009-Caller-Context-Evidence-and-Explicit-Leftover.md), and [SPEC-010](../specs/SPEC-010-Bidirectional-Distillation-and-Organization-Learning.md).

| ID | Question | Observable |
|---|---|---|
| H1 | Can geometric proximity omit a qualified candidate? | Top-2 misses a compatible module. |
| H2 | Can redistribution repair coverage without changing coordinates? | Native enumeration recovers the omitted candidate. |
| H3 | Can Node and Link responsibilities remain distinct? | Voltage exclusion precedes directional capacity evaluation. |
| H4 | Can execution change without changing authority? | Both accepted policies retain native evidence requirements. |
| H5 | Can an inexpensive but inadmissible proposal be rejected? | Geometry-only qualification fails validation. |
| H6 | Can organization evolve reversibly? | Recovery restores the previous bindings as a new revision. |

These are deterministic contract demonstrations, not statistical hypotheses about general performance.

## 3. Experimental world and task contract

Extend [EX-001](EX-001-Shared-Space-Word-Concept-and-CCC-Encoding-Lab.md) with two additional modules. The task is complete eligibility search for a replacement for A, requiring 24 V and at least 5 A. All records are synthetic and do not constitute electrical safety advice.

| Object | Coordinate in S@1 | Voltage | Capacity |
|---|---:|---:|---:|
| A (reference) | 0.00 | 24 V | 5 A |
| B | 0.10 | 12 V | 8 A |
| E | 0.20 | unknown | 8 A |
| F | 0.30 | 24 V | 3 A |
| D | 0.40 | 24 V | 8 A |
| G | 0.50 | 12 V | 2 A |

The population is B,E,F,D,G; the reference is excluded. The declared perspective is `dc-substitution@1`, direction is reference-to-candidate, snapshot is `inventory@1`, and the native evidence authority is `native@1`. The caller must report every candidate as pass, fail or unresolved. Unknown voltage cannot be converted into failure. A known failed mandatory condition permits decision closure while retaining any unvisited conditions as factual leftovers.

The native voltage dissimilarity is $D_V(A,x)=|24-V_x|/24$. The encoded distance is $d_E(A,x)=|e_A-e_x|$. The signed residual is $r=d_E-D_V$. B has residual -0.4 and D +0.4. E has no numerical residual because its voltage is unknown. This scalar comparison is a declared diagnostic adapter, not the complete substitution predicate or a canonical CCC definition.

## 4. Distortion, localization and functional allocation

Top-2 returns B and E. B fails voltage; E remains unresolved. D is omitted despite satisfying both conditions. The residual and omission suggest several competing explanations: inadequate geometry, unsuitable perspective, overly narrow shortlist, missing native evidence, or inappropriate allocation. A residual alone cannot choose among them.

The controlled intervention holds coordinates and native records fixed and changes only the calling policy. The baseline is a safe but expensive complete native scan. A diagnostic top-2 policy is deliberately incomplete and is never promoted as a complete-search policy.

| Responsibility | Initial complete policy | Candidate redistribution |
|---|---|---|
| Localization | Native population enumeration | Encoding shortlist plus Caller enumeration |
| Voltage distinction | Node | Node, with short-circuit exclusion |
| Directional capacity | Link for every candidate | Link only when voltage has not failed |
| Coverage and evidence | Caller | Caller with explicit fallback |
| Acceptance authority | Native evidence | Unchanged |

The candidate is a persistent change in bindings, not merely a runtime selection among already approved routes. Its fallback enumerates every omitted candidate, so ranking cannot silently become a coverage certificate. In a complete search, finding D is not a reason to stop. The policy also retains E as unresolved and records skipped capacity checks for B and G.

The Link operation computes $s(A\rightarrow x)=\max(0,5-I_x)$, with a pass when the shortfall is zero. It is directional; reverse substitution is not implied. In the fixture it uses a shared method and synthetic capacity evidence. No pairwise link graph is required.

## 5. Validation and recovery contract

A proposed allocation identifies its base revision, provider bindings, authority map, fallback, and validation evidence. The MVP rejects authority amendments outright. An admissible candidate must preserve complete population accounting, match the reference outcomes on validation episodes, retain unresolved obligations and provide a recovery path. A cheap candidate that fails a mandatory obligation is inadmissible regardless of its cost.

The synthetic cost model counts each Node or Link check as one unit and one Encoding ranking as one unit. It omits navigation, data access, training, transaction and maintenance costs. The objective is lexicographic: first preserve mandatory obligations; then compare costs. In the general research framework, migration cost and risk also belong in the evaluation, as discussed in CICWE-012.

Validation uses two separately constructed inventory episodes not used to choose the candidate policy. They are synthetic counterexamples, not statistically independent evidence of deployment performance. A stale base revision cannot commit. Recovery creates a new revision and requires the same validation checks; it does not erase history or automatically restore historical evidence authority.

## 6. Executable laboratory

Save the following block as `ex007.py` and run `python3 ex007.py`. Python 3.9+ and the standard library are sufficient. No network access is needed.

```python
from dataclasses import dataclass, replace
from typing import Optional

@dataclass(frozen=True)
class Module:
    id: str
    x: float
    voltage: Optional[int]
    capacity: int

WORLD = (Module('B', .1, 12, 8), Module('E', .2, None, 8),
         Module('F', .3, 24, 3), Module('D', .4, 24, 8),
         Module('G', .5, 12, 2))
HELD = (
    (Module('H', .1, 12, 9), Module('I', .2, 24, 6),
     Module('J', .9, 24, 7)),
    (Module('K', .1, None, 9), Module('L', .2, 12, 4),
     Module('M', .8, 24, 2)),
)

@dataclass(frozen=True)
class Policy:
    revision: int
    ranking: bool
    fallback: bool
    short_circuit: bool
    authority: str = 'native@1'
    native_checks: bool = True

BASE = Policy(1, False, True, False)
CAND = Policy(2, True, True, True)
TOP2 = Policy(0, True, False, True)


def run(policy, world):
    ranked = sorted(world, key=lambda m: (abs(m.x), m.id))
    order = list(ranked[:2] if policy.ranking else world)
    if policy.ranking and policy.fallback:
        order += ranked[2:]
    result, leftover, evidence = {}, {}, {}
    calls = {'encoding': int(policy.ranking), 'node': 0, 'link': 0}
    for m in order:
        if not policy.native_checks:
            result[m.id] = 'pass'  # deliberately inadmissible proposal
            evidence[m.id] = ('geometry',)
            continue
        calls['node'] += 1
        v = None if m.voltage is None else m.voltage == 24
        ev = [] if v is None else [f'native@1:{m.id}:voltage']
        missing = ['voltage_unknown'] if v is None else []
        if v is False and policy.short_circuit:
            c = None
            missing.append('capacity_unvisited')
        else:
            calls['link'] += 1
            c = max(0, 5-m.capacity) == 0
            ev.append(f'native@1:{m.id}:capacity')
        result[m.id] = ('fail' if False in (v, c) else
                        'pass' if v is True and c is True else 'unresolved')
        evidence[m.id] = tuple(ev)
        if missing:
            leftover[m.id] = tuple(missing)
    for m in world:
        if m.id not in result:
            result[m.id] = 'unresolved'
            leftover[m.id] = ('candidate_unvisited',)
            evidence[m.id] = ()
    return result, leftover, evidence, calls


def admissible(p, episodes):
    if p.authority != BASE.authority or not p.native_checks:
        return False
    if p.ranking and not p.fallback:
        return False
    for world in episodes:
        ref, _, _, _ = run(BASE, world)
        got, left, ev, _ = run(p, world)
        if got != ref or set(got) != {m.id for m in world}:
            return False
        if any(got[k] == 'unresolved' and k not in left for k in got):
            return False
        if any(got[k] == 'pass' and len(ev[k]) != 2 for k in got):
            return False
    return True


history = [BASE]

def commit(base_revision, candidate):
    if base_revision != history[-1].revision:
        return False
    if candidate.revision != base_revision + 1:
        return False
    if not admissible(candidate, HELD):
        return False
    history.append(candidate)
    return True


def cost(output):
    return sum(output[3].values())


def residual(m):
    return None if m.voltage is None else abs(m.x)-abs(24-m.voltage)/24

b, e, f, d, g = WORLD
assert abs(residual(b)+.4) < 1e-12
assert abs(residual(d)-.4) < 1e-12
assert residual(e) is None
ref = run(BASE, WORLD)
partial = run(TOP2, WORLD)
new = run(CAND, WORLD)
assert partial[0]['D'] == 'unresolved'
assert partial[1]['D'] == ('candidate_unvisited',)
assert new[0] == ref[0]
assert new[0] == {'B':'fail','E':'unresolved','F':'fail','D':'pass','G':'fail'}
assert new[1]['E'] == ('voltage_unknown',)
assert new[1]['B'] == ('capacity_unvisited',)
assert new[1]['G'] == ('capacity_unvisited',)
assert cost(ref) == 10 and cost(new) == 9 and cost(partial) == 4
assert new[3] == {'encoding':1,'node':5,'link':3}
assert not admissible(TOP2, HELD)
assert not commit(1, replace(CAND, native_checks=False))
assert not commit(1, replace(CAND, authority='geometry'))
assert len(history) == 1
assert commit(1, CAND)
assert not commit(1, CAND)
assert history[-1].revision == 2
assert commit(2, replace(BASE, revision=3))
assert history[-1].revision == 3 and len(history) == 3
assert run(history[-1], WORLD) == ref
assert WORLD[3].x == .4
for label, output in [('native', ref), ('top2', partial), ('hybrid', new)]:
    print(label, output[0], output[3], 'cost=', cost(output))
print('held-out costs:', [(cost(run(BASE,w)), cost(run(CAND,w))) for w in HELD])
print('history:', [p.revision for p in history])
```

## 7. Observations and interpretation

| Policy | Qualified candidates | Unresolved candidates | Cost units |
|---|---|---|---:|
| Complete native | D | E | 10 |
| Top-2 diagnostic | none | E,F,D,G | 4 |
| Hybrid with fallback | D | E | 9 |

The hybrid preserves all decision outcomes while leaving B and G capacity checks unvisited. It reduces Link calls from five to three, but introduces one ranking call. The diagnostic policy is cheaper because it fails to satisfy coverage, not because it is a superior complete-search method.

The held-out episodes deliberately include a distant passing candidate and an episode with no passing candidate but an unknown voltage. Both preserve outcomes. Each has native cost 6 and hybrid cost 6. Thus the observed saving is not universal even within this tiny fixture.

A flat native short-circuit policy without ranking would cost 8 on the main inventory, outperforming the hybrid for this complete-search task. This is a crucial competing explanation: the saving arises from selective native computation, not from encoding itself. Ranking may help time-to-first-qualified-result under a different task contract, but the present experiment does not establish that advantage. Changing the task from complete search to first match requires explicit authorization and a separate evaluation.

The authority-changing and geometry-only proposals are rejected. Revision 2 is accepted by the limited synthetic validator; revision 3 restores the initial bindings. All revisions remain in history. This is a local serial transaction illustration, not a full CDE implementation or proof of evidence independence.

## 8. Organization method learning and bidirectional transfer

A candidate organization method can be expressed as: detect omission, retain native authority, enumerate uncovered obligations, short-circuit sound failures, compare admissible policies, and retain a recovery path. The method itself should carry scope, dependencies, validation episodes, counterexamples, cost model and residuals.

Native-to-Encoding distillation could subsequently improve ranking from native pair observations. Encoding-to-Native structural distillation could propose a missing voltage distinction or a new calling order. Neither is performed here. A proposal must be independently qualified before execution redistribution, and execution qualification does not grant acceptance authority. Base and Guest roles may reverse across episodes without implying an inverse mapping.

The present intervention is manually proposed. It demonstrates the object of Intelligence Organization Method Learning, not autonomous learning. [CICWE-014](../papers/CICWE-014-Intelligence-Organization-Method-Learning-and-Growing-Hybrid-Intelligence.md) provides the broader research framework.

## 9. Extension experiments and competing baselines

1. Compare flat native short-circuit, exhaustive native, fixed hybrid, learned router and recalibrated encoding on identical task contracts.
2. Vary distortion and shortlist size; measure omission rate, qualified recall, unresolved coverage and time to first valid result separately from complete-search cost.
3. Introduce heterogeneous Node and Link costs and include index maintenance, validation and migration overhead.
4. Add rare voltage classes and missing evidence; report worst-group coverage rather than only mean accuracy.
5. Change a dependency revision and require affected capabilities to become stale before requalification; compare conservative and precise invalidation.
6. Learn candidate calling policies from traces, separate training and evaluation by inventory family, and test whether the learned policy beats manual short-circuit baselines.

Report failed proposals and negative results alongside successful ones. No comparison may treat a partial answer as equivalent to a complete answer merely because its cost is lower.

## 10. Acceptance checklist and explicit residuals

- [ ] Reproduce the signed residuals and missing-value handling.
- [ ] Reproduce candidate omission and native recovery without modifying coordinates.
- [ ] Preserve all population outcomes and factual leftovers.
- [ ] Reject unsupported authority transfer and incomplete coverage.
- [ ] Compare costs only under equivalent obligations.
- [ ] Validate on separate synthetic episodes and retain counterexamples.
- [ ] Reject stale-base commits and preserve revision history during recovery.
- [ ] Distinguish manually designed redistribution from learned organization.

Explicit residuals include real CCC computation, actual embedding training, automatic causal localization, statistical validation, full capability registries, evidence revocation, dependency invalidation, distributed transactions, and autonomous organization method learning. The fixture's synthetic evidence identifiers are not independently acquired observations. Its validator does not implement the full SPEC-008 conformance matrix. The flat short-circuit baseline is analytically counted here; it should be benchmarked in future experiments with measured costs.

> Preserve task obligations before optimizing allocation.  
> Distinguish representation error from organizational error.  
> Redistribute execution without silently redistributing authority.  
> Learn from both successful and rejected organizational changes.
