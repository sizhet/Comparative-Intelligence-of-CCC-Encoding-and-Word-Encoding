# EX-009 — Caller-Dependent Semantic and Perspective Resolution Lab

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Executable synthetic laboratory; empirical validation pending  
**License:** Apache-2.0

## 1. Laboratory objective

This Bottom-Up laboratory operationalizes [CICWE-012](../papers/CICWE-012-Functional-Division-of-Encoding-Node-Link-and-Caller-Intelligence.md), [SPEC-005](../specs/SPEC-005-Perspective-Granularity-and-Multi-Plane-Calling.md) and [SPEC-009](../specs/SPEC-009-Caller-Context-Evidence-and-Explicit-Leftover.md). It asks how the same language expression and the same encoded objects can participate in different qualified computations when the caller supplies different goals, perspectives and acceptance contracts.

Unlike [EX-008](EX-008-Structural-Distillation-back-to-Encoding-Lab.md), this laboratory holds the representation fixed. Its candidate intelligence increment lies in semantic resolution and calling organization. A caller does not manufacture a new native fact by choosing a perspective. Rather, it determines which existing facts, alignments and methods are relevant to the task and whether they suffice. The caller may itself be an organized intelligence object, but no autonomous semantic learning is claimed here.

## 2. Research questions

| ID | Question | Observable |
|---|---|---|
| H1 | Can identical language and geometry support different scoped decisions? | Same sentence and coordinates, different confirmed perspectives. |
| H2 | Can a caller distinguish ambiguity from a negative result? | Unconfirmed interpretation returns unresolved. |
| H3 | Can selective refinement preserve a valid decision? | Short-circuit result with unvisited obligations. |
| H4 | Can evidence integration resist duplicate corroboration? | Shared roots do not satisfy a two-source contract. |
| H5 | Can context changes invalidate cached results? | Direction, perspective and snapshot mismatches. |
| H6 | Can calling traces propose reusable methods? | Explicit candidate policy and independent evaluation plan. |

These questions define contract demonstrations, not statistical hypotheses already established by the fixture. The laboratory complements [EX-002](EX-002-Sentence-Folding-and-Calling-Path-Comparison-Lab.md) and [EX-003](EX-003-Multi-Perspective-Node-Differential-Tree-Lab.md).

## 3. Experimental world and task contract

Use a synthetic reference module A and a proposed replacement D. The sentence is always `Can D replace A?`. The fixed encoding coordinates are A = (0, 0) and D = (0.4, 0). The sentence alone does not specify whether replacement means electrical compatibility, mechanical fit or complete installation. The caller must bind that meaning before accepting a result.

| Native distinction | A | D |
|---|---|---|
| Voltage | 24 V | 24 V |
| Continuous current capacity | 5 A | 8 A |
| Width | 40 mm | 55 mm |
| Front service access | Required by installation contract | Unknown |

The synthetic installation bay permits at most 45 mm width. This limit is a caller-supplied confirmed constraint, not inferred from A's width. Electrical replacement requires matching voltage and sufficient continuous current capacity. Mechanical fit requires satisfying the bay limit. Installation requires both electrical compatibility and mechanical fit, plus front service access. These predicates are deliberately simplified; they do not constitute engineering approval of real hardware.

| Perspective | Mandatory obligations | D replacing A |
|---|---|---|
| electrical@1 | voltage, capacity | True |
| mechanical@1 | width | False |
| installation@1 | voltage, capacity, width, service | False; service unvisited under selective execution |
| maintenance@1 | service | Unresolved |
| unspecified | interpretation confirmation | Unresolved |

The same object identities, sentence and Euclidean distance survive every context change. A mechanical failure does not contradict electrical success. The two answers concern different predicates. Conversely, incompatible observations about the same predicate under the same snapshot must not be dismissed as different perspectives without evidence.

## 4. Semantic resolution and calling organization

Retain the task contract $q=(g,p,d,\tau,\kappa,\epsilon,B,s)$ and caller extension $C_q=(id,v,q,X,O,A,H,T,R)$ from the specifications. The fixture projects these contracts onto a finite set of obligations. Its confirmed perspective is supplied by the caller, not guessed by a language model. A missing confirmation is an explicit semantic leftover. A new perspective or direction creates a new context revision rather than rewriting the historical result.

```mermaid
flowchart TD
    S[Same sentence and fixed encoding] --> C[Caller context]
    C --> P{Confirmed perspective?}
    P -->|No| U[Unresolved interpretation]
    P -->|Yes| O[Bind mandatory obligations]
    O --> N[Node distinctions]
    O --> L[Directional link checks]
    N --> E[Evidence and scope checks]
    L --> E
    E --> D[Scoped decision and leftover ledger]
    D --> M[Candidate calling method]
```

Encoding provides candidate localization, not the meaning of replacement or its native qualification. Node operations expose width, service and electrical attributes. The directional link compares the candidate's capacity with the reference requirement. The caller selects the appropriate operations, integrates evidence and enforces termination. These are logical responsibilities and may share one implementation.

Granularity is selected by obligation rather than tree depth. A coarse electrical compatibility summary may be sufficient if qualified for the same direction and evidence contract. Otherwise, the caller invokes voltage and capacity separately. The fixture uses direct leaf checks and does not implement a recursive differential tree. A context-dependent cache must include the perspective, direction, snapshot and evidence policy, not merely the sentence or vector.

## 5. Evidence and decision contracts

A valid false conjunct closes an AND decision even when another conjunct is unknown. This does not establish that the unvisited conjunct is false. The laboratory records an obligation as evaluated only when its result is qualified; an attempted but unsupported check remains unresolved. In this small fixture the certified exclusion set is empty, so evaluated and leftover obligations partition the selected obligation universe.

The caller can request two independent capacity observations. A native measurement and its encoded or verbal restatement share a root and cannot satisfy that contract. A second synthetic observation with a disjoint root and an explicit independence attestation can satisfy the simplified profile. Disjoint roots alone do not establish real statistical independence. Contradictory values remain a conflict even if two records agree and only one disagrees. No majority-vote conflict resolution is authorized.

The budget counts leaf-check attempts, not actual latency, parsing, evidence acquisition or memory overhead. Exhaustion returns a partial ledger rather than inventing negative evidence. The fixed authority policy accepts only qualified native observations for native capacity; an encoded derivative may help locate evidence but does not become a new observation.

## 6. Executable laboratory

Save the following block as `ex009.py` and run `python3 ex009.py` (Python 3.9+, standard library only). All data, attestations and qualifications are synthetic. The immutable context and evidence records are a minimal fixture, not a complete implementation of the specifications.

```python
from dataclasses import dataclass, replace
from itertools import combinations

SENTENCE = 'Can D replace A?'
ENCODING = {'A': (0, 0), 'D': (0.4, 0)}
CAPACITY = {'A': 5, 'D': 8}
OBLIGATIONS = {
    'electrical': ('voltage', 'capacity'),
    'mechanical': ('width',),
    'installation': ('voltage', 'capacity', 'width', 'service'),
    'maintenance': ('service',),
}

@dataclass(frozen=True)
class Context:
    revision: int = 1
    perspective: str = 'electrical'
    confirmed: bool = True
    direction: tuple = ('A', 'D')  # requirement -> supplier
    snapshot: int = 1
    budget: int = 4
    independent: int = 1

@dataclass(frozen=True)
class Evidence:
    value: int
    roots: frozenset
    native: bool = True
    attested: bool = True
    snapshot: int = 1
    subject: str = 'D'

primary = Evidence(8, frozenset({'meter-1'}))
derivative = replace(primary, native=False)
second = Evidence(8, frozenset({'meter-2'}))
conflicting = replace(second, value=3)


def capacity_check(c, evidence):
    required, supplier = c.direction
    if supplier == 'A':
        # Separate synthetic native observation for A.
        evidence = (Evidence(5, frozenset({'meter-A'}), subject='A'),)
    valid = [e for e in evidence if e.native and e.roots
             and e.snapshot == c.snapshot and e.subject == supplier]
    if not valid:
        return None, 'insufficient_evidence'
    if len({e.value for e in valid}) > 1:
        return None, 'conflict'
    groups = combinations(valid, c.independent)
    if not any(all(e.attested for e in g) and
               all(not (a.roots & b.roots)
                   for a, b in combinations(g, 2)) for g in groups):
        return None, 'insufficient_evidence'
    return valid[0].value >= CAPACITY[required], None


def evaluate(c, evidence=(primary,), selective=True):
    if not c.confirmed or c.perspective not in OBLIGATIONS:
        return None, {}, {'interpretation': 'deferred'}, 0
    checks = OBLIGATIONS[c.perspective]
    if c.snapshot != 1:
        return None, {}, dict.fromkeys(checks, 'stale'), 0
    if c.direction not in (('A', 'D'), ('D', 'A')):
        return None, {}, dict.fromkeys(checks, 'out_of_scope'), 0
    if c.direction == ('D', 'A') and c.perspective != 'electrical':
        return None, {}, dict.fromkeys(checks, 'out_of_scope'), 0
    results, leftover, calls = {}, {}, 0
    for key in checks:
        if selective and False in results.values():
            leftover[key] = 'unvisited'
            continue
        if calls >= c.budget:
            leftover[key] = 'budget_exhausted'
            continue
        calls += 1
        if key == 'capacity':
            value, reason = capacity_check(c, evidence)
        elif key == 'service':
            value, reason = None, 'unavailable'
        else:
            value, reason = (key == 'voltage'), None
        if value is None:
            leftover[key] = reason
        else:
            results[key] = value
    assert set(results).isdisjoint(leftover)
    assert set(results) | set(leftover) == set(checks)
    decision = False if False in results.values() else (
        None if leftover else True)
    return decision, results, leftover, calls


def cache_key(c):
    # Conservative exact-context reuse; evidence input is separate.
    return (SENTENCE, c.revision, c.perspective, c.confirmed,
            c.direction, c.snapshot, c.independent, c.budget)


base = Context()
contexts = [base, replace(base, revision=2, perspective='mechanical'),
            replace(base, revision=3, perspective='installation'),
            replace(base, revision=4, perspective='maintenance'),
            replace(base, revision=5, confirmed=False)]
expected = [True, False, False, None, None]
for c, want in zip(contexts, expected):
    result = evaluate(c)
    assert result[0] is want
    print(c.revision, c.perspective, result)

installation = contexts[2]
short = evaluate(installation)
full = evaluate(installation, selective=False)
assert short[0] is full[0] is False
assert short[2] == {'service': 'unvisited'}
assert full[2] == {'service': 'unavailable'}
assert (short[3], full[3]) == (3, 4)
assert evaluate(replace(installation, budget=2))[0] is None
assert evaluate(replace(installation, budget=2))[2] == {
    'width': 'budget_exhausted', 'service': 'budget_exhausted'}
reverse = replace(base, revision=6, direction=('D', 'A'))
assert evaluate(reverse)[0] is False
assert evaluate(replace(base, snapshot=2))[2]['voltage'] == 'stale'
assert cache_key(base) != cache_key(reverse)
assert cache_key(base) != cache_key(contexts[1])
assert cache_key(base) != cache_key(replace(base, snapshot=2))
strict = replace(base, revision=7, independent=2)
assert cache_key(base) != cache_key(strict)
assert evaluate(strict, (primary, derivative))[0] is None
assert evaluate(strict, (primary, primary))[0] is None
assert evaluate(strict, (primary, replace(second, attested=False)))[0] is None
assert evaluate(strict, (primary, second))[0] is True
assert evaluate(strict, (primary, second, conflicting))[2]['capacity'] == 'conflict'
assert evaluate(base, (replace(primary, snapshot=0),))[0] is None
assert evaluate(base, (replace(primary, subject='A'),))[0] is None
assert ENCODING == {'A': (0, 0), 'D': (0.4, 0)}
print('Selective/exhaustive calls:', short[3], full[3])
print('Strict evidence: duplicate unresolved; independent pass; conflict unresolved')
print('All fixture assertions passed.')
```

## 7. Expected observations and interpretation

| Context | Decision | Calls | Leftover |
|---|---|---:|---|
| Electrical | True | 2 | None |
| Mechanical | False | 1 | None |
| Installation, selective | False | 3 | service: unvisited |
| Installation, exhaustive | False | 4 | service: unavailable |
| Maintenance | Unresolved | 1 | service: unavailable |
| Unconfirmed | Unresolved | 0 | interpretation: deferred |
| Installation, budget 2 | Unresolved | 2 | width and service: budget exhausted |
| Reverse electrical | False | 2 | None |

The caller-dependent outcomes demonstrate that a representation is not a complete task contract. The semantic change is not a coordinate change. The reverse direction changes the capacity requirement, not the Euclidean distance. The strict evidence contract changes the acceptable support, not the underlying numerical capacity. These three variations isolate distinct responsibilities of the caller.

The fixture does not implement cache storage; it tests conservative key separation only. Actual reuse would additionally require exact evidence and dependency references, operation revisions, and freshness checks. The reverse capacity observation is generated from a separate synthetic record. The reference requirements and voltage/width predicates are fixed qualified fixture assumptions, not independently acquired measurements. No general evidence verifier is implemented.

## 8. From caller context to organization method learning

A trace can propose a method object containing semantic preconditions, perspective, direction, obligation sequence, evidence policy, cost, termination and leftovers. For example, an installation method may check width before electrical compatibility when width failures are common. In this fixture that alternative would close D's installation decision in one check, but its population-level value is unknown. It must be compared on new episodes, including narrow modules with inadequate capacity, missing width data, and valid installations. The method must not replace the user's intended installation task with a cheaper mechanical-only task.

Following [CICWE-014](../papers/CICWE-014-Intelligence-Organization-Method-Learning-and-Growing-Hybrid-Intelligence.md), distinguish computational method learning, calling method learning and intelligence organization method learning. Semantic interpretation proposals and calling sequences are candidates; persistent redistribution requires the separate acceptance and recovery contracts in [SPEC-008](../specs/SPEC-008-Functional-Allocation-and-Redistribution-Contract.md) and [SPEC-007](../specs/SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md). A successful trace alone is not a qualified method.

## 9. Extension experiments and competing baselines

Compare fixed electrical interpretation, a conventional typed rule engine, exhaustive native evaluation, selective context-aware evaluation and an LLM-assisted interpretation proposal with native verification. Only the selective/exhaustive fixture comparison is executed here; a conventional rule engine may reproduce every result. No architectural superiority is assumed.

| Extension | Measurement and falsification condition |
|---|---|
| Ambiguous language | Compare confirmed interpretation accuracy and abstention; reject silent goal substitution. |
| Perspective discovery | Evaluate novel contexts on independent episodes; reject unqualified auxiliary-perspective substitution. |
| Granularity control | Compare summary and leaf calls including navigation cost; reject unsupported early termination. |
| Evidence lineage | Inject duplicates, stale records and conflicting observations; reject false corroboration. |
| Recursive caller | Test child obligation preservation, budget reservation and cycle limits. |
| Policy learning | Compare learned ordering against fixed and flat-rule baselines on held-out families; reject any mandatory coverage or authority regression. |

Report interpretation accuracy separately from native decision accuracy, abstention, unresolved coverage, evidence-policy violations, and end-to-end cost. Count clarification and fallback costs. Use separate development and final test episodes, including rare and high-consequence perspectives. A policy that improves average cost while silently losing mandatory obligations is inadmissible.

## 10. Acceptance checklist and explicit residuals

- [x] Same sentence and coordinates used across distinct confirmed perspectives.
- [x] Unconfirmed interpretation returns unresolved.
- [x] Directional capacity comparison changes with ordered endpoints.
- [x] Selective decision closure preserves unvisited obligations.
- [x] Budget exhaustion does not become false evidence.
- [x] Duplicate roots and missing independence attestations cannot satisfy strict corroboration.
- [x] Conflicting or stale capacity evidence is not silently accepted.
- [x] Context key distinguishes perspective, direction, snapshot and evidence policy.

Explicit residuals: real language understanding, automatic perspective discovery, complete CCC and Subject-SOS resolution, recursive calling, full evidence provenance and access controls, persistent cache implementation, CDE transactions and autonomous method learning remain unimplemented. The hard-coded predicates and independence attestations are diagnostic scaffolding. The fixture does not establish empirical superiority over conventional context-aware rules. Its local call counts are not runtime benchmarks.

> Preserve the intended question. Select the relevant perspective. Qualify the native answer. Preserve the unresolved remainder.
