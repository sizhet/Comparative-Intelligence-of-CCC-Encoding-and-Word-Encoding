# SPEC-004 — Native Link Intelligence and Directional Alignment

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Candidate normative specification; implementation and empirical validation pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification operationalizes the relationship-specific intelligence proposed in [CICWE-007](../papers/CICWE-007-Native-Link-Intelligence-and-Metric-Alignment.md). A Native Link is an independently addressable locus of alignment, comparison, directional qualification, evidence and developmental history. It need not be a permanently materialized edge or a dedicated processor. Its intelligence may be implemented through local records, shared methods, computed views or services.

The specification extends [SPEC-001](SPEC-001-Generalized-Encoding-Object-and-Identity-Model.md), consumes node and branch interfaces from [SPEC-003](SPEC-003-Node-Intelligence-and-Differential-Tree-Interface.md), and interoperates with the geometric interfaces of [SPEC-002](SPEC-002-Shared-Euclidean-Encoding-and-Cross-Space-Alignment.md). MUST, MUST NOT, SHOULD and MAY express requirements of this candidate profile. This profile does not redefine canonical CCC, Two-Ways CCC, UTN or Subject-SOS semantics. Its directional capacity example is an adapter-level illustration, not a complete CCC algorithm.

![Fig-006-Native-Link-Intelligence-and-Metric-Alignment.png](../figures/Fig-006-Native-Link-Intelligence-and-Metric-Alignment.png)

## 2. Architectural invariants

- **Independent addressability:** relationship identity MUST NOT be inferred from endpoint coordinates or a scalar distance.
- **Ordered semantics:** directional relationships MUST preserve source and target roles; reverse qualification MUST NOT be inferred from forward qualification.
- **Explicit correspondence:** matching names, units or refinement depths MUST NOT establish semantic alignment automatically.
- **Metric integrity:** a directional loss, predicate or arbitrary score MUST NOT be labeled a mathematical metric without justification.
- **Unknown preservation:** missing correspondence, missing evidence and unevaluated distinctions MUST NOT become zero distance or verified failure.
- **Scoped authority:** qualification MUST identify operation, direction, perspective, task scope, versions and evidence.
- **Sparse realization:** the interface MUST NOT require a complete materialized pairwise graph.
- **Recoverable evolution:** changed dependencies MUST be reconciled or marked stale, with history retained.

## 3. Logical link record and identity

Following CICWE-007, the logical link model is

$$L=(u,w,r,p,A,M,E,U,D,S,v).$$

The terms denote endpoints, relationship type, perspective, alignment, methods, evidence, unresolved conditions, dependencies, lifecycle and version. The following wire projection adds an explicit registry identity; it is not a mandated storage layout.

| Field | Requirement | Semantics |
|---|---|---|
| link_id, version | MUST | Stable identity and immutable revision |
| source, target | MUST | Ordered GEO and node references, pinned revisions |
| relationship_type | MUST | Declared relationship semantics |
| perspective | MUST | Interpretation scope, with endpoint perspectives if distinct |
| orientation | MUST | `directed` or explicitly justified `symmetric` |
| alignments | MUST | Versioned correspondence records; may be empty |
| methods | MUST | Versioned local or shared comparison capabilities |
| evidence | MUST | Provenance and evidence references |
| residuals | MUST | Explicit unresolved conditions |
| dependencies | MUST | Typed references to relevant branches, methods and policies |
| status | MUST | Structural lifecycle from SPEC-001 |
| qualifications | MUST | Scoped operational qualification records |
| provenance | MUST | Origin, lineage and revision history |

Multiple links MAY coexist for the same ordered endpoints, including distinct perspectives or relationship types. The tuple of endpoints and relationship descriptors is a discovery key, not necessarily a unique identity. A symmetric link MAY canonicalize its endpoint order only if its declared relationship semantics permit this; this does not make all operations on that link symmetric. An ordinary alignment revision retains link identity; a change to the defining relationship SHOULD create a new identity with lineage. Reified links MAY themselves be GEOs, consistent with [CICWE-010](../papers/CICWE-010-Generalized-Encoding-Objects-and-Recursive-Node-Link-Intelligence.md). Their GEO identity and link-resource identity MUST be explicitly related rather than conflated.

## 4. Native metric alignment

An alignment is a relationship-specific computational object, not a requirement that endpoint differential trees have identical shape. One-to-one, one-to-many and many-to-many branch correspondences MAY be represented. Each correspondence MUST specify the intended operation, the applicable endpoint branches, and the semantics of any grouping or transformation.

| Alignment field | Requirement | Meaning |
|---|---|---|
| alignment_id, version | MUST | Stable correspondence identity and revision |
| source_branches, target_branches | MUST | Nonempty lists of pinned branch addresses |
| semantic_contract | MUST | Definitions, role references and applicability |
| measurement_contract | MUST | Value types, units, scale and operating regime |
| transformation_ref | MAY | Versioned conversion or comparison method |
| coverage | MUST | Covered, excluded and unresolved requirements |
| uncertainty | MUST | Declared uncertainty or explicit unknown |
| evidence | MUST | Support for correspondence and transformation |
| qualifications | MUST | Scope, direction, versions and permitted operations |
| residuals | MUST | Unresolved distinctions and conflicts |

The following five alignment checks are independent obligations where relevant, not a fixed pipeline:

| Check | Required question |
|---|---|
| Identity | Are the intended endpoint and branch revisions resolved? |
| Semantic | Do distinctions describe compatible concepts and conditions? |
| Measurement | Are value types, scales and units compatible or transformable? |
| Operational | Is the comparison valid for this task and direction? |
| Evidential | Is the supporting evidence sufficient, current and traceable? |

For example, continuous load capacity and short-duration peak load capacity are not automatically comparable even when both are measured in kilograms. A valid unit conversion does not repair that semantic mismatch. Subject-SOS role references MUST retain their existing semantics; this profile does not introduce a substitute role taxonomy. Unknown roles MUST block operations that depend on their interpretation.

For a qualified correspondence $a_i$, a native method may produce $c_i=F_i(x_i,y_i;a_i,q)$. An aggregation $G_q(c_1,\ldots,c_k)$ MUST declare weights, units, overlap policy, missing-value treatment and coverage. Mandatory constraints MUST remain explicit. An observed-only average MAY be returned as partial information but MUST NOT be presented as a complete comparison. A many-to-many correspondence MUST NOT double count a distinction merely because it appears in multiple branches.

## 5. Directional qualification and Two-Ways CCC adapter

A directional request is an ordered contract $q=(u,w,p,op,C,B)$, where $C$ denotes acceptance and evidence conditions and $B$ a resource budget. The adapter MUST preserve the actual source and target roles. In the illustrative substitution task, source means requirement and target means proposed supplier. Other tasks MAY define different roles explicitly.

For compatible nonnegative scalar capacities $a$ and $b$, the illustrative shortfall is

$$s(a\rightarrow b)=\max(0,a-b).$$

The reverse shortfall is independently evaluated as $s(b\rightarrow a)=\max(0,b-a)$. These are directional losses, not mathematical metrics. A mathematical metric requires non-negativity, identity of indiscernibles, symmetry and triangle inequality on its declared domain. A zero directional loss is not proof of identity or general equivalence.

The Two-Ways CCC adapter MUST return separately scoped forward and reverse results, including independent applicability and qualification information. Shared evidence MAY support both directions, but its lineage MUST remain visible; two results derived from one observation MUST NOT be counted as independent corroboration. A reverse operation that is unsupported or not requested MUST be reported as such, not fabricated by negating the forward result. A joint conclusion MUST declare its Boolean or other composition contract.

For conjunctive hard predicates, a verified false predicate establishes failure of the conjunction; unresolved predicates remain individually unknown. If no predicate is false but at least one required predicate is unknown, the conjunction remains unknown. More complex Boolean expressions MAY be supported with explicitly declared unknown-value semantics. The adapter MUST NOT silently assume that the broader Two-Ways CCC framework is exhausted by this example.

## 6. Operations and response contracts

| Operation | Input | Result |
|---|---|---|
| resolve_link | identity, revision policy | pinned link or resolution failure |
| discover_links | ordered endpoints, type, perspective, budget | candidates, coverage and continuation |
| resolve_alignment | link and alignment references | pinned correspondence and qualification |
| propose_alignment | branch references, task, evidence | candidate correspondence and residuals |
| evaluate_direction | ordered link, task, budget | typed directional result |
| evaluate_two_ways | two directional contracts, shared budget | separately scoped results |
| localize_residual | comparison trace, residual, budget | candidate causes and probes |
| revise_link | expected revision, delta | candidate revision or conflict |
| qualify | operation, direction, scope, evidence, policy | qualification or rejection |

Execution status follows SPEC-003: `ok`, `unknown`, `unsupported`, `stale`, `rejected`, `conflict`, `budget_exhausted`. Domain outcome is separate: for example, `ok` with a verified false predicate is a successful execution. Responses MUST expose resolved versions, direction, operation, perspective, evidence, coverage, residuals and resource consumption. Unknown outcomes MUST NOT be represented by numeric zero. A partial result MUST identify unresolved mandatory requirements. A nested invocation MUST consume the same bounded budget rather than resetting it. Qualified-only requests MUST NOT execute unqualified alignment methods as authoritative computations.

## 7. Encoding cooperation and evidence drilldown

A geometric retrieval service MAY identify candidate endpoint pairs before native alignment. Cross-space coordinate comparison MUST obey SPEC-002; it is distinct from native metric alignment. Neither coordinate equality nor a qualified cross-space mapping establishes native relationship qualification. A learned comparison MAY perform a native-link responsibility only when its task-specific evidence and qualification contract permits it.

Where a native scalar target $D_p$ and a calibrated geometric distance $d_p^E$ have compatible scale and meaning, the encoding residual follows SPEC-002:

$$r_p(x,y)=d_p^E(x,y)-D_p(x,y).$$

If a diagnostic instead uses native minus predicted distance, it MUST declare that sign convention explicitly. Directional predicates and incompatible semantic scales require other diagnostics.

| Residual class | Candidate localization |
|---|---|
| Semantic | Branch definition or perspective mismatch |
| Coverage | Missing correspondence or omitted candidate |
| Evidence | Stale, conflicting or insufficient support |
| Operational | Task failure despite geometric proximity |
| Lifecycle | Changed endpoint, method or policy revision |
| Geometric | Distortion or calibration mismatch |

A residual MUST NOT be treated as a proven cause. Localization SHOULD compare competing explanations and select discriminative probes. Native verification of retrieved candidates does not establish search completeness. A caller requiring complete coverage MUST use a certified retrieval guarantee or a declared expansion/fallback strategy, or report unresolved coverage. This supports [CICWE-008](../papers/CICWE-008-Encoding-Node-Link-Multi-Plane-Intelligence.md).

## 8. Sparse link realization and controlled co-growth

```mermaid
flowchart TD
    A[Task and ordered endpoint references] --> B[Resolve or propose link holder]
    B --> C[Selective branch correspondence]
    C --> D{Scoped alignment qualification}
    D -->|Qualified| E[Directional native evaluation]
    D -->|Unresolved| R[Explicit residual]
    E --> R
    R --> P[Candidate link or method delta]
    P --> D
    E -->|Dependency changes| S[Stale qualification]
    S --> D
```

A holder MAY reserve a relationship identity without an established correspondence. Structural states (`holder`, `candidate`, `active`, `retired`) and qualification states (`candidate`, `qualified`, `stale`, `rejected`, `revoked`) follow SPEC-001. An active link MAY have no currently qualified operation. A link MAY be materialized, lazily computed, cached, or represented by a shared template with local exceptions. Cache eviction MUST NOT erase evidence or imply that a relationship is false. Cache keys MUST include relevant versions, direction, task and perspective. Negative discovery results MUST distinguish not found from verified absence.

A delta MUST identify its expected base revision, triggering residual, proposed change, affected dependencies, validation plan and recovery information. Candidate changes include adding correspondence, refining granularity, introducing an exception, replacing a conversion method, promoting a reusable method or retiring a link. Acceptance MUST create a new immutable revision. Stale bases MUST produce conflict. The MVP SHOULD conservatively invalidate qualifications pinned to changed dependencies; selective retention requires justified impact analysis. Rollback MUST restore a coherent qualified configuration, including dependencies, not merely an earlier link value. These requirements extend [CICWE-009](../papers/CICWE-009-Space-Holder-First-and-In-Situ-Intelligence-Co-Growth.md) and [CICWE-011](../papers/CICWE-011-Nonuniform-Maturation-and-Residual-Driven-Structural-Evolution.md).

Repeated successful alignments MAY motivate a shared Method Object. Promotion MUST validate applicability beyond the original pair; specialization MUST preserve lineage and local exceptions. A caller MAY learn when to materialize, refine, reuse or retire links, consistent with [CICWE-012](../papers/CICWE-012-Functional-Division-of-Encoding-Node-Link-and-Caller-Intelligence.md). Delegation of execution does not automatically transfer evidential authority. Rare high-consequence relationships SHOULD not be discarded solely because invocation frequency is low.

## 9. Illustrative wire record

This intentionally provisional link does not authorize comparison.

```json
{
  "link_id": "link:a-to-b:capacity",
  "version": 1,
  "source": {"id": "geo:a", "version": 1, "node_id": "node:a", "node_version": 1},
  "target": {"id": "geo:b", "version": 1, "node_id": "node:b", "node_version": 1},
  "relationship_type": "capacity-substitution",
  "perspective": "continuous-capacity",
  "orientation": "directed",
  "alignments": [],
  "methods": [],
  "evidence": [],
  "residuals": [{"code": "ALIGNMENT_NOT_ESTABLISHED", "status": "open"}],
  "dependencies": [{"kind": "node", "id": "node:a", "version": 1}, {"kind": "node", "id": "node:b", "version": 1}],
  "status": "holder",
  "qualifications": [],
  "provenance": {"origin": "synthetic-fixture"}
}
```

## 10. Executable bottom-up conformance fixture

The following Python 3.10+ fixture uses synthetic capacity observations and a predeclared alignment. It checks a limited subset of interface behavior; evidence strings stand for fixture assumptions, not real qualification certificates.

```python
from dataclasses import dataclass, replace
from math import isfinite, isclose

@dataclass(frozen=True)
class Node:
    id: str
    version: int
    capacity: float | None
    unit: str
    regime: str
    evidence: str | None

@dataclass(frozen=True)
class Link:
    source: tuple
    target: tuple
    qualified: bool
    perspective: str = "continuous-capacity"
    method_version: int = 1


def evaluate(link, source, target, method_version=1):
    if (link.source[0], link.target[0]) != (source.id, target.id):
        return "rejected", None, None
    if (link.source[1], link.target[1], link.method_version) != (
        source.version, target.version, method_version
    ):
        return "stale", None, None
    if not link.qualified:
        return "unknown", None, None
    if link.perspective != "continuous-capacity":
        return "unsupported", None, None
    if source.regime != "continuous" or target.regime != "continuous":
        return "unsupported", None, None
    factors = {"kg": 1.0, "lb": 0.45359237}
    for n in (source, target):
        if n.unit not in factors:
            return "unsupported", None, None
        if not n.evidence or n.capacity is None:
            return "unknown", None, None
        if not isfinite(n.capacity) or n.capacity < 0:
            return "rejected", None, None
    loss = max(0.0, source.capacity * factors[source.unit]
                    - target.capacity * factors[target.unit])
    return "ok", loss == 0.0, loss


a = Node("a", 1, 100, "kg", "continuous", "obs-a")
b = Node("b", 1, 250, "lb", "continuous", "obs-b")
fwd = Link(("a", 1), ("b", 1), True)
rev = Link(("b", 1), ("a", 1), True)
assert evaluate(fwd, a, b) == ("ok", True, 0.0)
status, outcome, loss = evaluate(rev, b, a)
assert status == "ok" and outcome is False and isclose(loss, 13.3980925)
assert evaluate(fwd, b, a)[0] == "rejected"
assert evaluate(replace(fwd, qualified=False), a, b) == ("unknown", None, None)
assert evaluate(fwd, a, replace(b, regime="peak"))[0] == "unsupported"
assert evaluate(fwd, a, replace(b, evidence=None)) == ("unknown", None, None)
assert evaluate(fwd, a, replace(b, capacity=None)) == ("unknown", None, None)
assert evaluate(fwd, a, replace(b, version=2))[0] == "stale"
assert evaluate(fwd, a, b, method_version=2)[0] == "stale"
assert evaluate(fwd, a, replace(b, unit="unknown"))[0] == "unsupported"
assert evaluate(fwd, a, replace(b, capacity=float("nan")))[0] == "rejected"
print("11 illustrative assertions passed")
```

The same-version mutations above are separate synthetic test inputs, not legal registry updates. A production registry MUST prevent such mutations of immutable revisions. The fixture does not implement a full CCC engine, independent evidence verification, recursive invocation or a transactional registry. Its exact zero comparison is limited to the illustrative arithmetic; production numerical tolerance MUST be declared by the task contract.

## 11. Candidate conformance matrix

| ID | Required test | Expected behavior |
|---|---|---|
| LINK-01 | Equal coordinates, distinct identities | No automatic relationship equivalence |
| LINK-02 | Reverse ordered request | Reject mismatched direction or resolve independent reverse link |
| LINK-03 | Multiple relationships per pair | Preserve distinct identities and scopes |
| LINK-04 | Compatible units and semantics | Correct qualified conversion |
| LINK-05 | Continuous versus peak | No automatic comparison |
| LINK-06 | Missing mandatory observation | Unknown, not zero or false |
| LINK-07 | Forward pass, reverse fail | Preserve both outcomes |
| LINK-08 | Holder without qualification | No authoritative execution |
| LINK-09 | Endpoint revision change | Stale or independently requalified |
| LINK-10 | Method revision change | Stale or independently requalified |
| LINK-11 | Overlapping correspondence groups | No undeclared double counting |
| LINK-12 | Shared evidence in both directions | Preserve common lineage |
| LINK-13 | Incomplete candidate retrieval | Explicit coverage or fallback |
| LINK-14 | Sparse link cache eviction | Preserve relationship history and semantics |
| LINK-15 | Conflicting delta base | Reject commit; retain prior revision |
| LINK-16 | Failed revision or rollback | Restore coherent dependency state |

These are candidate acceptance tests, not completed test results. The fixture exercises selected cases only.

## 12. MVP sequence and evaluation

1. Implement local ordered link registry and pinned node/branch references.
2. Add one-to-one correspondence, explicit semantic checks and a small shared conversion library.
3. Implement separate directional results and three-valued conjunctive qualification.
4. Integrate sparse candidate discovery and native evidence drilldown with SPEC-002.
5. Add dependency invalidation, candidate revisions and recoverable commits.
6. Compare lazy, cached and materialized realization under matched tasks and budgets before learning allocation policies.

Evaluation SHOULD compare against a flat metadata comparator, a shared stateless relation service, embedding-only retrieval and a dense precomputed pairwise baseline. Use held-out endpoint pairs, heterogeneous refinement depths, incompatible regimes, missing evidence, version changes and rare constraints. Report directional false acceptance and false rejection separately, unresolved coverage, retrieval recall, latency, storage, alignment construction cost and revision maintenance cost. Match evidence and task semantics across baselines; a more expressive record alone is not evidence of improved intelligence. If a simpler shared comparator achieves equivalent reliability and lifecycle cost, retain that result as a falsification or scope-limiting observation.

## 13. Explicit residuals and relay opportunities

The initial profile chooses strict revision pinning, explicit ordered relationships, one-hop correspondence resolution and conservative invalidation. Distributed registry consistency, generalized many-to-many alignment discovery, calibrated uncertainty propagation, canonical UTN and Subject-SOS adapters, full Two-Ways CCC semantics and CDE transaction integration remain open. Automatic method promotion and bidirectional distillation require independent qualification and safeguards against circular evidence. The economics of sparse realization versus dense materialization remain empirical questions. No universal metric embedding or guaranteed efficiency gain is claimed.

The next engineering relay is to coordinate Encoding, Node, Link and Caller interfaces without forcing identical internal representations. Link Intelligence is valuable when it makes comparison methods, exceptions, evidence and unresolved relationships accessible for controlled reuse and growth. Whether persistent link-local intelligence is preferable to on-demand computation is itself a candidate Intelligence Organization Method Learning problem.
