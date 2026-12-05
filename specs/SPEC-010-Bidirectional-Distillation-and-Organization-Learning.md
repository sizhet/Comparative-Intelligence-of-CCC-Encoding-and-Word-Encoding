# SPEC-010 — Bidirectional Distillation and Organization Learning

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Candidate normative specification; implementation and empirical validation pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification integrates the transfer mechanisms of [CICWE-013](../papers/CICWE-013-Dynamic-Functional-Redistribution-and-Bidirectional-Distillation.md) and the organizational learning framework of [CICWE-014](../papers/CICWE-014-Intelligence-Organization-Method-Learning-and-Growing-Hybrid-Intelligence.md). It completes the initial CICWE specification sequence by defining how heterogeneous intelligence carriers can exchange candidate capabilities, qualify them independently, and learn their division of labor through controlled organizational evolution.

Conventional model distillation transfers predictive behavior through training. Structural distillation is the broader candidate process of extracting, representing, testing and retaining transferable capabilities. Neither a generated symbolic rule nor a fitted vector is automatically an authoritative native method. Bidirectionality means that useful transfer can occur in both directions; it does not imply symmetry, invertibility, equal maturity or simultaneous development.

MUST, MUST NOT, SHOULD and MAY express requirements of this candidate profile. The initial MVP uses local immutable records, serial transactions, explicit scopes and externally supplied validation evidence. This specification does not redefine CCC, UTN, Subject-SOS or neural training algorithms.

![Fig-001-CICWE-Research-Framework-and-Core-Principles.png](../figures/Fig-001-CICWE-Research-Framework-and-Core-Principles.png)

---

![Fig-004-Sequence-Folding-Function-and-Structural-Transfer.png](../figures/Fig-004-Sequence-Folding-Function-and-Structural-Transfer.png)

---

![Fig-011-Residual-Driven-Functional-Redistribution-and-Distillation.png](../figures/Fig-011-Residual-Driven-Functional-Redistribution-and-Distillation.png)

---

![Fig-012-Intelligence-Organization-Method-Learning-and-Hybrid-Ecology.png](../figures/Fig-012-Intelligence-Organization-Method-Learning-and-Hybrid-Ecology.png)

---

## 2. Architectural invariants

- **Typed transfer:** the transferred capability MUST have declared semantics, scope and direction.
- **Asymmetric bidirectionality:** reverse proposals MUST NOT be treated as exact reconstruction of native structures.
- **Role relativity:** Base and Guest MUST be assigned per transfer episode, not as permanent ranks.
- **Independent qualification:** transfer success MUST NOT automatically authorize execution, evidence acceptance or persistent redistribution.
- **Lineage preservation:** derived observations MUST retain their evidence roots; circular supervision MUST NOT be presented as independent validation.
- **Constraint preservation:** hard task obligations MUST survive approximation and organizational change.
- **Recoverable growth:** persistent changes MUST use staged, versioned and recoverable deltas.
- **Explicit Leftover:** untransferred capabilities, uncovered populations, rejected methods and unresolved residuals MUST remain visible.

## 3. Transfer objects and Base–Guest roles

A transfer episode is a versioned object with an explicit source, recipient, transfer mechanism and intended capability. Its source and recipient MAY each be a composite GEO under [SPEC-001](SPEC-001-Generalized-Encoding-Object-and-Identity-Model.md). The logical role of a provider does not prescribe its physical implementation.

| Transfer object | Candidate recipient | Preservation obligations |
|---|---|---|
| Scalar native dissimilarity | Encoding or predictor | Perspective, units, domain, error |
| Directional qualification | Classifier or native rule | Direction, conditions, uncertainty |
| Differential distinction | Node branch | Identity, semantics, exceptions, evidence |
| Alignment method | Link or shared service | Endpoints, transformation, validity |
| Calling path | Caller or Method Object | Preconditions, effects, resource limits |
| Organizational policy | Local or distributed caller | Coverage, authority, recovery |

Base denotes the reference capability for the declared episode; Guest denotes the candidate receiving or adapting that capability. A Guest in one episode MAY become a Base in another. The reference is itself scoped and fallible. A transfer episode MUST identify which claims are supported by the Base and which remain assumptions. A Guest proposal that contradicts the Base SHOULD trigger residual localization rather than automatic rejection or automatic replacement.

Transfer objects MAY be replicated, approximated, delegated, specialized, redistributed or replaced. These operations retain the distinct semantics of [SPEC-008](SPEC-008-Functional-Allocation-and-Redistribution-Contract.md). In particular, a replicated capability does not necessarily change the active allocation.

## 4. Transfer contract and lifecycle

Let a candidate transfer record be

$$T=(id,v,B,G,k,S,I,E,Q,D,R),$$

where B and G are versioned Base and Guest references, k is the transfer kind, S the scope, I the interface contract, E the evidence lineage, Q the qualification records, D the dependencies and R the residual references. This notation is a logical extension, not a universal serialization format.

| Field | Required semantics |
|---|---|
| transfer_id, revision | Stable identity and immutable revision |
| base_ref, guest_ref | Exact provider and capability revisions |
| direction, transfer_kind | Native-to-encoding, encoding-to-native or declared organizational transfer |
| operation, scope | Task, perspective, direction, granularity and population |
| interface_contract | Input/output meaning, units, effects and resource bounds |
| source_evidence_refs | Original observations and derivation lineage |
| training_refs, evaluation_refs | Declared fitting and independent evaluation partitions |
| acceptance_contract | Hard constraints, metrics, thresholds and fallback |
| dependency_refs | Models, methods, data, policies and snapshots |
| qualification_refs, residual_refs | Scoped decisions and explicit unresolved obligations |
| recovery_plan | Candidate discard, logical recovery or compensation |

The episode lifecycle SHOULD distinguish proposed, staged, evaluated, qualified, rejected, deferred and retired records. Operational qualification MUST remain distinct from structural existence. A qualified transfer MUST identify the exact operation that was tested; the entire Guest MUST NOT be labeled qualified by implication. Changes to dependencies MUST trigger the invalidation rules of [SPEC-006](SPEC-006-Space-Holder-Lifecycle-and-In-Situ-Co-Growth.md).

## 5. Native-to-Encoding distillation

A qualified native computation MAY supply supervision for a geometric representation, a predictor or a calling prior. For a compatible scalar target, a candidate fitting objective is

$$\mathcal L(e)=\sum_{(x,y)\in Q}w_{xy}(\|e(x)-e(y)\|_2-D_p(x,y))^2+\lambda\Omega(e).$$

Here Q is the declared fitting set, D is the native scalar dissimilarity in perspective p, and Omega is a regularizer. This objective is illustrative; it does not require that every CCC relation be representable by a Euclidean metric. The space and residual contracts of [SPEC-002](SPEC-002-Shared-Euclidean-Encoding-and-Cross-Space-Alignment.md) MUST apply. Directional or nonmetric targets MUST retain their native semantics or use a separately qualified predictor.

The transfer MUST distinguish candidate ranking, approximate comparison and authoritative qualification. A ranking capability MUST NOT silently become a certifier. Evaluation SHOULD include held-out error, neighborhood recall, rare-group error, coverage, downstream decision quality and native fallback cost. Training and evaluation partitions MUST be separated at the appropriate leakage boundary, such as object family or time period, rather than merely by pair identifiers. A mean error threshold MUST NOT override mandatory safety or task constraints.

The original native capability SHOULD remain available for independent evaluation, long-tail cases and fallback until a separate replacement decision is qualified. When a predictor abstains, its response MUST preserve the uncovered obligation rather than infer a negative result.

## 6. Encoding-to-Native structural distillation

Learned representations, contextual model transformations and language-mediated proposals MAY suggest new distinctions, link correspondences, methods or calling paths. The origin MUST distinguish a geometric pattern from a model-generated explanation or a measured execution trace. Similarity alone cannot identify a unique native structure.

A reverse proposal MUST enter the native system as a candidate or Space Holder. A proposed distinction MUST be checked against identity, perspective, role semantics, measurement conditions and evidence. A proposed link MUST preserve directional qualification under [SPEC-004](SPEC-004-Native-Link-Intelligence-and-Directional-Alignment.md). A proposed executable method MUST declare preconditions, effects, termination and exceptions. A proposed node refinement MUST respect [SPEC-003](SPEC-003-Node-Intelligence-and-Differential-Tree-Interface.md).

The proposer MAY generate tests, but generated tests alone MUST NOT constitute independent qualification. Independent measurements, held-out task episodes or a separately qualified reference procedure SHOULD challenge the proposal. If a model proposes a distinction between operating and storage temperature, the native validator must verify both the semantic distinction and the actual applicable limits. A plausible name is not a measurement.

The reverse direction MAY produce a symbolic method without neural training. It MUST NOT be described as reconstructing the internal mechanism of an LLM unless separate evidence supports that claim.

## 7. Evidence lineage and independent promotion

The evidence and Explicit Leftover contracts of [SPEC-009](SPEC-009-Caller-Context-Evidence-and-Explicit-Leftover.md) apply to every transfer. A teacher output, its student prediction and a summary of that prediction may share one evidential root. Repeated transfer across multiple Brain Units MUST NOT multiply the apparent independent support.

Three gates MUST be recorded separately:

| Gate | Question | Result |
|---|---|---|
| Transfer qualification | Did the candidate preserve the declared capability? | Scoped transfer qualification |
| Allocation qualification | May the recipient execute this operation in this task scope? | Versioned allocation decision |
| Authority qualification | May its result satisfy the acceptance contract? | Separately governed authority decision |

The initial profile does not permit an ordinary transfer or allocation transaction to modify the authority map. A failed gate MUST preserve its counterexamples and remaining obligations. Qualification evidence MUST be bound to the candidate revision and dependency snapshot; a successful test of an earlier version is not automatically valid for a later version.

## 8. Intelligence Organization Method Learning

The organizational state extends the computational planes with explicit organizational resources:

$$S_t=(E_t,N_t,L_t,O_t,\pi_t,A_t,Q_t).$$

O denotes organizational structures, pi calling policies, A active allocations and Q qualification and dependency records. Caller Intelligence participates in O and pi without requiring a centralized controller.

| Learning level | Candidate learned object | Validation focus |
|---|---|---|
| Computational method | Native comparator, predictor, alignment | Correctness and scope |
| Calling method | Perspective, granularity, calling path | Coverage, cost and termination |
| Organization method | Allocation, transfer or specialization policy | Task utility, authority, recovery |

A Method Object MUST have a stable identity, immutable revision, interface, applicability conditions, effects, dependencies, evidence and residual references. A successful trace MAY become a candidate Method Object, but MUST NOT automatically become an accepted policy. Repeated runtime selection within an accepted allocation is not persistent organizational evolution.

A candidate organization method proposes a delta from a snapshot, task distribution and residual set. A candidate objective is

$$J(A)=\mathbb E_{q\sim D}[U(q,A)-\lambda C(q,A)-\mu R(q,A)]-K(A),$$

where K includes migration, maintenance and requalification costs. Hard constraints MUST be checked before utility optimization. The objective is a research hypothesis, not a guarantee of optimal organization. Learning MAY simplify the structure or retain the original allocation rather than expand it.

```mermaid
flowchart TD
    N[Native capability] --> F[Forward transfer candidate]
    E[Encoding or learned capability] --> R[Reverse structural candidate]
    F --> V[Independent scoped qualification]
    R --> V
    V -->|Qualified| M[Candidate Method Object or capability]
    V -->|Rejected or deferred| X[Explicit residual and counterexamples]
    M --> A[Separate allocation proposal]
    A --> C[Staged organizational delta and regression tests]
    C -->|Accepted| S[New organization revision]
    C -->|Rejected| X
    S --> T[Task traces and monitoring]
    T --> X
    X --> P[Localization and organization method proposal]
    P --> A
```

## 9. Reversible organizational evolution and operations

The calling contracts of [SPEC-005](SPEC-005-Perspective-Granularity-and-Multi-Plane-Calling.md) and the delta contracts of [SPEC-007](SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md) MUST be preserved. A persistent organizational change MUST declare base revision, read/write sets, affected dependencies, validation plan, benefit estimate and recovery plan. A failed candidate MUST leave the accepted state unchanged. Recovery MUST create a new audited revision and MUST NOT automatically restore old qualifications.

| Operation | Contract |
|---|---|
| register_transfer | Register typed source, target and scope |
| stage_transfer | Isolate candidate artifacts |
| evaluate_transfer | Record independent evaluation and residuals |
| qualify_transfer | Issue scoped decision bound to revision |
| propose_method | Convert evidence or trace into candidate method |
| qualify_method | Independently test method contract |
| propose_redistribution | Construct organizational delta |
| validate_redistribution | Check obligations, authority and regression |
| commit_redistribution | Publish qualified new revision |
| monitor | Collect task outcomes and Explicit Leftover |
| recover | Restore logical content or compensate under a new revision |

Responses MUST distinguish ok, unresolved, incompatible, stale, out_of_scope, invalid, rejected and deferred as applicable. They MUST include result or null, exact references, evidence, coverage and residuals. An ok response means the requested operation succeeded within scope, not that all future operations are qualified.

## 10. Illustrative wire record

The following synthetic record represents a forward ranking transfer. It deliberately does not authorize certification or redistribution.

```json
{
  "transfer_id": "transfer:capacity-ranking",
  "revision": 1,
  "base_ref": "native:capacity@2",
  "guest_ref": "predictor:capacity@1",
  "direction": "native_to_encoding",
  "transfer_kind": "approximation",
  "operation": "rank_candidates",
  "scope": {"perspective": "continuous_capacity", "population": "family-A"},
  "training_refs": ["observations:train@1"],
  "evaluation_refs": ["observations:heldout@1"],
  "acceptance_contract": {"min_recall": 0.95, "certification_allowed": false},
  "qualification_refs": ["qualification:ranking@1"],
  "dependency_refs": ["native:capacity@2", "predictor:capacity@1"],
  "residual_refs": ["residual:rare-family-B"],
  "allocation_status": "unchanged",
  "authority_status": "unchanged",
  "recovery_plan": "discard_candidate_or_revert_allocation_with_new_revision"
}
```

## 11. Executable bottom-up conformance fixture

This deterministic Python fixture illustrates independent gates, scope, evidence roots, version conflicts and recovery. It uses synthetic evidence identifiers and supplied evaluation outcomes; it does not train a model, verify real evidence independence or implement CDE.

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Transfer:
    revision: int
    operation: str
    scope: str
    training_roots: frozenset
    evaluation_roots: frozenset
    recall: float
    hard_ok: bool
    dependency: int


def qualified(t, current_dependency, operation, scope):
    return (t.dependency == current_dependency
            and t.operation == operation and t.scope == scope
            and bool(t.evaluation_roots)
            and not (t.training_roots & t.evaluation_roots)
            and 0.95 <= t.recall <= 1.0 and t.hard_ok)


@dataclass(frozen=True)
class Allocation:
    revision: int
    ranker: str
    authority: str
    fallback: str


def redistribute(state, base, transfer, dependency, regression_ok):
    if (base != state.revision or not regression_ok
            or not state.fallback
            or not qualified(transfer, dependency, 'rank', 'A')):
        return state
    return replace(state, revision=state.revision + 1, ranker='guest')


def recover(current, previous, validated):
    if not validated or current.revision != previous.revision + 1:
        return current
    return replace(previous, revision=current.revision + 1)


t = Transfer(1, 'rank', 'A', frozenset({'train'}),
             frozenset({'heldout'}), .97, True, 2)
s = Allocation(1, 'native', 'native_certificate', 'native')
assert qualified(t, 2, 'rank', 'A')
assert not qualified(t, 2, 'certify', 'A')
assert not qualified(t, 2, 'rank', 'B')
assert not qualified(t, 3, 'rank', 'A')
assert not qualified(replace(t, evaluation_roots=t.training_roots), 2, 'rank', 'A')
assert not qualified(replace(t, evaluation_roots=frozenset()), 2, 'rank', 'A')
assert not qualified(replace(t, hard_ok=False), 2, 'rank', 'A')
assert not qualified(replace(t, recall=.90), 2, 'rank', 'A')
assert s.ranker == 'native'  # qualification alone changes no allocation
assert redistribute(s, 0, t, 2, True) == s
assert redistribute(s, 1, t, 2, False) == s
new = redistribute(s, 1, t, 2, True)
assert (new.revision, new.ranker) == (2, 'guest')
assert (new.authority, new.fallback) == (s.authority, s.fallback)
assert recover(new, s, False) == new
restored = recover(new, s, True)
assert (restored.revision, restored.ranker) == (3, 'native')
assert recover(restored, s, True) == restored
```

The recovery fixture restores allocation content only. Production recovery must separately invalidate and requalify dependent capabilities. Disjoint root identifiers are necessary in this simplified profile but not sufficient to establish statistical independence.

## 12. Candidate conformance matrix

| ID | Required test | Expected outcome |
|---|---|---|
| DIST-01 | Missing transfer semantics | Reject |
| DIST-02 | Directional target forced into symmetric metric | Reject or preserve native route |
| DIST-03 | Base and Guest swap in new episode | Allowed with explicit contracts |
| DIST-04 | Ranking used for certification | Reject |
| DIST-05 | Out-of-scope population | Abstain and preserve leftover |
| DIST-06 | Training/evaluation lineage overlap | Reject independent qualification |
| DIST-07 | Rare-group hard constraint fails | Reject despite good mean error |
| DIST-08 | Reverse proposal lacks native evidence | Candidate only |
| DIST-09 | Successful transfer without allocation decision | Allocation unchanged |
| DIST-10 | Ordinary redistribution changes authority | Reject |
| DIST-11 | Stale dependency revision | Invalidate qualification |
| DIST-12 | Successful trace without method validation | Candidate only |
| DIST-13 | Regression failure | Accepted state unchanged |
| DIST-14 | Stale base revision | Reject commit |
| DIST-15 | Valid recovery | New audited revision; requalification required |
| DIST-16 | Unresolved long-tail obligation | Explicit Leftover retained |

The matrix is a proposed test suite, not a completed implementation report. The fixture exercises only a subset of these contracts.

## 13. MVP roadmap, evaluation and explicit residuals

First establish a native reference, fixed task contract and evidence registry. Next introduce a forward ranking approximation and compare it against native-only execution. Add a reverse candidate distinction with independent native validation. Only then introduce persistent allocation changes, monitor held-out task episodes and test recovery. Finally archive accepted and rejected traces as candidate organizational methods. Each stage SHOULD pass its conformance gate before runtime expansion.

Baselines SHOULD include native-only execution, encoding-only retrieval with declared limitations, fixed hybrid routing, one-way transfer and a manually tuned allocation. Compare task correctness, coverage, worst-group failures, latency, compute, maintenance and requalification costs. Use matched resource budgets and held-out task families. An ablation SHOULD distinguish the contribution of better individual capabilities from the contribution of better organization. No superiority claim follows from the architecture alone.

Open residuals include automatic discovery of transferable methods, robust evidence independence, cross-perspective transfer, recursive Base–Guest ecologies, distributed transaction control, long-tail preservation, neural training integration and autonomous organization learning. The initial profile deliberately leaves these as research and Relay opportunities rather than asserting implementation. A failed transfer may reveal a missing distinction or a poor allocation; its record SHOULD remain available for subsequent localization and collective learning.

The final integration principle is that intelligence can grow through improved capabilities and through improved organization of existing capabilities. Bidirectional distillation is a candidate mechanism connecting these two forms of growth. Its value must be established through independently qualified transfer, preserved evidence, explicit leftover and reversible organizational change.

> Conformance before runtime. Transfer before qualified redistribution. Evidence before authority. Explicit Leftover before unsupported closure.
