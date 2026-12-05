# SPEC-002 — Shared Euclidean Encoding and Cross-Space Alignment

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Candidate normative specification; implementation and empirical validation pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification defines a candidate interoperability profile for Euclidean representations of Generalized Encoding Objects (GEOs), including CCC-derived and learned word representations. It extends [SPEC-001](SPEC-001-Generalized-Encoding-Object-and-Identity-Model.md) and operationalizes the representation-level distinction in [CICWE-002](../papers/CICWE-002-Shared-Euclidean-Representation-and-Distinct-Intelligence.md).

A shared numerical interface enables common retrieval and numerical operations. It does not establish shared semantic, evidential, operational or developmental intelligence. The profile therefore separates coordinate-space compatibility, cross-space mapping, native metric calibration and task qualification. MUST, MUST NOT, SHOULD and MAY express candidate normative requirements, not claims about existing CCC or LLM implementations. This specification does not redefine UTN, CCC, Subject-SOS or the internal architecture of an LLM.

![Fig-002-Shared-Euclidean-Space-and-Distinct-Intelligence-Origins.png](../figures/Fig-002-Shared-Euclidean-Space-and-Distinct-Intelligence-Origins.png)

---

![Fig-006-Native-Link-Intelligence-and-Metric-Alignment.png](../figures/Fig-006-Native-Link-Intelligence-and-Metric-Alignment.png)

---

![Fig-011-Residual-Driven-Functional-Redistribution-and-Distillation.png](../figures/Fig-011-Residual-Driven-Functional-Redistribution-and-Distillation.png)

---

## 2. Architectural invariants

1. Object identity MUST remain independent of coordinates and mapping results.
2. Equal vector dimensions MUST NOT establish coordinate-space compatibility.
3. Every geometric result MUST identify its space, perspective, representation versions and operation.
4. Cross-space comparison MUST use an explicitly qualified mapping or return an unresolved result.
5. Geometric similarity MUST NOT automatically establish native equivalence, directional qualification or evidential authority.
6. Unknown, stale, unsupported and contradictory information MUST remain explicit.
7. A mapping MUST NOT overwrite source representations or their evidence lineage.
8. Qualification MUST be scoped to a task, domain, direction and relevant revisions.

## 3. Coordinate-space and representation contracts

A coordinate space is a versioned numerical and semantic interface, not a universal container for all intelligence. A space registry MUST resolve the following fields before qualified comparison.

| Field | Requirement | Meaning |
|---|---|---|
| space_id, space_version | MUST | Immutable coordinate-system revision |
| dimension | MUST | Positive integer |
| perspective | MUST | Declared comparison perspective or explicit learned-representation scope |
| metric | MUST | `euclidean_l2` for this profile |
| preprocessing | MUST | Normalization, centering and other transformations, including identity |
| construction_ref | MUST | Model, fitting procedure or other construction provenance |
| domain | MUST | Declared applicability domain |
| status | MUST | Candidate, qualified, stale, rejected or revoked |

A representation extends the encoding record in SPEC-001. It MUST pin its owner identity and source revision, space revision, model/version, dimension, status and provenance. Contextual representations MUST additionally identify the context, layer, pooling or extraction policy where these affect interpretation. A context reference may be a privacy-preserving identifier rather than the original text. The extraction policy MUST be reproducible to the extent required by the task.

Coordinates MAY be absent for a Space Holder. Present coordinates MUST be finite real numbers of the declared dimension. Missing coordinates MUST NOT be replaced by a zero vector. A zero vector is a valid numerical point only when explicitly produced by the declared construction procedure.

Two representations can share a space only if their coordinate conventions and declared compatibility contract agree. The MVP requires exact space revision equality; later compatibility adapters MAY certify compatible revisions. A common model name alone is insufficient. A change of normalization, extraction layer or coordinate basis SHOULD create a new space revision when it changes comparison semantics.

## 4. Same-space geometric operations

For eligible representations $e_s(x)$ and $e_s(y)$ in the same space revision $s$:

$$d_s^E(x,y)=\|e_s(x)-e_s(y)\|_2.$$

The operation identifier is `euclidean_distance`. Squared distance, cosine similarity and dot product MUST use different operation identifiers. A caller MUST NOT silently substitute one for another. Cosine similarity is outside this MVP profile; unit normalization does not eliminate the need to declare the operation.

The response MUST distinguish a numerical result from a qualified native decision. A qualified geometric result means the geometric operation meets its declared contract; it does not mean the underlying objects are semantically equivalent. A distance of zero MUST NOT merge identities. Thresholds MUST be calibrated for the relevant task and space, not transferred merely because two spaces have the same dimension.

An approximate nearest-neighbor index MAY be used. Its index revision, candidate budget and approximation policy MUST be recorded. A missing candidate is not verified negative evidence. When the task requires exhaustive coverage, the caller MUST use a certified coverage mechanism or native fallback, or report that coverage remains unresolved.

## 5. CCC-derived and learned representations

For a declared perspective $p$, native CCC comparisons may admit a scalar target dissimilarity $D_p(x,y)$. A candidate fitting objective is

$$\min_e\sum_{(x,y)\in\Omega_p}w_{xy}(\|e(x)-e(y)\|_2-D_p(x,y))^2+\lambda R(e).$$

The fitting record MUST identify the observed pair set, scalar reduction policy, weights, objective, constraints and data revisions. Unobserved pairs MUST NOT be interpreted as zero distance. Weights MUST NOT be treated as calibrated probabilities without separate justification. Directional, uncertain or nonmetric relationships MUST remain available in native form. Euclidean distance is symmetric and cannot exactly encode an arbitrary asymmetric relation as a single distance.

Learned word representations MAY expose the same numerical interface. Their construction record MUST distinguish static embeddings from contextual representations and identify relevant model and extraction revisions. Learned geometric regularities MUST NOT be described as explicit native CCC evidence unless such evidence is separately supplied.

The two families may be compared on a common task distribution, but the comparison MUST distinguish geometric retrieval quality, native decision quality, evidence availability, cost and adaptation behavior. Neither family is presumed superior.

## 6. Cross-space alignment

A mapping is a directed, versioned capability from source space $s$ to target space $t$:

$$T_{s\rightarrow t}:\mathbb R^{d_s}\rightarrow\mathbb R^{d_t}.$$

A candidate affine implementation is $T(z)=Az+b$, where $A$ has shape $d_t\times d_s$. Orthogonal, nonlinear and learned mappings MAY be supported by separate profiles. A rectangular or rank-deficient mapping need not be invertible. A reverse mapping MUST be separately declared and qualified; a transpose is not generally an inverse.

| Mapping field | Requirement |
|---|---|
| mapping_id, version | Stable identity and immutable revision |
| source_space, target_space | Exact directed space references |
| source_scope, target_scope | Perspective and domain compatibility |
| method_ref | Algorithm and parameter revision |
| anchor_ref | Correspondence identities and evidence |
| evaluation_ref | Held-out evaluation and acceptance criteria |
| supported_operations | Explicit task capabilities |
| error_profile | Error measures, coverage and limitations |
| status, dependencies | Qualification and invalidation information |

Anchors MUST be supported by declared identity or semantic correspondence evidence. Similar spelling or proximity alone is insufficient. Training and evaluation anchors SHOULD be separated by object family or other leakage-sensitive grouping where appropriate. A mapping qualified for retrieval MUST NOT automatically authorize native equivalence or other operations.

For a source object $x$ and target object $y$, the mapped distance is

$$d_{s\rightarrow t}(x,y)=\|T_{s\rightarrow t}(e_s(x))-e_t(y)\|_2.$$

This is a target-space geometric result, not a native metric. The response MUST identify the mapping and direction. The MVP permits only one mapping hop. Multi-hop composition requires separately evaluated cumulative error and dependency contracts. Mapping uncertainty MUST NOT be presented as a certified bound unless the bound has actually been established.

```mermaid
flowchart LR
    S[Source encoding] --> M[Qualified directed mapping]
    M --> T[Target-space representation]
    Y[Target encoding] --> D[Euclidean comparison]
    T --> D
    D --> C[Candidate localization]
    C --> N[Native qualification]
    N --> R[Evidence and explicit residual]
```

## 7. Calibration, residuals and evidence drilldown

When native and geometric quantities are comparable in perspective, units and scope, a signed encoding residual MAY be computed:

$$r_p(x,y)=d_p^E(x,y)-D_p(x,y).$$

If a calibration function is needed, its identity and revision MUST be recorded and the residual MUST use the calibrated quantity. Otherwise a typed discrepancy MUST be returned rather than subtracting incompatible quantities. A mapping anchor error, native metric residual and task decision error are distinct measurements and MUST NOT be conflated.

A residual record SHOULD identify the affected objects, direction, perspective, source versions, observation, comparison basis, evidence, suspected causes and unresolved questions. A large residual may originate in encoding distortion, missing native distinctions, incorrect alignment, stale data or task mismatch. It is a localization signal, not a causal diagnosis.

Evidence drilldown SHOULD expose native comparison records and their dependencies where available. When unavailable, the response MUST state that limitation. Native evidence authority MUST remain separate from the execution of a geometric surrogate. A learned prediction can propose a new distinction or mapping, but independent qualification is required before operational promotion.

## 8. Lifecycle, freshness and controlled evolution

Space Holder First permits a registered space or representation without qualified coordinates. A mapping may similarly begin as a candidate. Candidate artifacts MAY participate in explicitly exploratory computation, but MUST NOT satisfy qualified-only requests.

Updates MUST preserve old revisions and lineage. A changed model, space, source object or anchor dependency MUST trigger impact analysis. The MVP conservatively marks dependent qualifications stale. Historical pinned results remain distinguishable from current qualified results. Requalification MUST use the affected task contract and relevant evaluation evidence.

Incremental insertion, local recalibration and global refitting are alternative evolution strategies. A local update MUST NOT silently change the coordinate basis of unaffected records. A basis-changing update MUST publish a new space revision and reconcile or invalidate affected indexes and mappings. Rollback MUST restore a coherent set of pinned dependencies, not merely an old vector.

## 9. Operation and response contracts

| Operation | Required behavior |
|---|---|
| register_space | Validate immutable space metadata |
| register_encoding | Validate owner, space, coordinates and provenance |
| compare_same_space | Reject incompatible revisions or unavailable coordinates |
| map_encoding | Validate direction, scope, freshness and operation qualification |
| compare_cross_space | Map explicitly, then compare in target space |
| retrieve_candidates | Report approximation and coverage limitations |
| compute_residual | Require calibrated comparable quantities |
| invalidate_dependency | Mark affected qualifications stale |

A response MUST contain operation, status, relevant references, result or null, evidence references and explicit residuals. Candidate statuses include `ok`, `unresolved`, `incompatible`, `stale`, `out_of_scope`, and `invalid`. `ok` is scoped to the requested operation. A native qualification is a separate operation and response.

Illustrative response (synthetic values, not empirical measurements):

```json
{
  "operation": "compare_cross_space",
  "status": "ok",
  "source_space": "ccc-demo@1",
  "target_space": "word-demo@1",
  "mapping_ref": "affine-demo@1",
  "perspective": "demo-retrieval",
  "result": {"metric": "euclidean_l2", "distance": 0.25},
  "qualification_scope": "candidate_retrieval",
  "native_qualification": null,
  "evidence_refs": ["synthetic-anchor-evaluation@1"],
  "residuals": ["native equivalence not evaluated"]
}
```

## 10. Executable bottom-up conformance fixture

This standard-library Python fixture demonstrates a deliberately small subset of the profile. Its mapping is stipulated, not learned; its qualification flag is synthetic. It is not a CCC engine, a mapping evaluation experiment or a complete registry.

```python
from dataclasses import dataclass, replace
from math import dist, isfinite

@dataclass(frozen=True)
class Encoding:
    owner: str
    space: str
    perspective: str
    vector: tuple | None
    dimension: int = 2
    status: str = 'qualified'

@dataclass(frozen=True)
class Mapping:
    source: str
    target: str
    perspective: str
    status: str = 'qualified'
    operation: str = 'retrieval'

def eligible(e):
    return (e.status == 'qualified' and e.vector is not None
            and len(e.vector) == e.dimension
            and all(isfinite(v) for v in e.vector))

def compare(a, b):
    if not eligible(a) or not eligible(b):
        return None
    if (a.space, a.perspective, a.dimension) != (b.space, b.perspective, b.dimension):
        return None
    return dist(a.vector, b.vector)

def mapped(a, m, operation='retrieval'):
    if (not eligible(a) or a.dimension != 2 or m.status != 'qualified'
            or a.space != m.source or a.perspective != m.perspective
            or operation != m.operation):
        return None
    x, y = a.vector
    return replace(a, space=m.target, vector=(-y, x))

a = Encoding('A', 'ccc@1', 'demo', (1., 0.))
b = Encoding('B', 'word@1', 'demo', (0., 1.25))
m = Mapping('ccc@1', 'word@1', 'demo')
assert compare(a, b) is None
assert compare(a, replace(a, owner='C')) == 0
assert a.owner != replace(a, owner='C').owner
assert compare(mapped(a, m), b) == 0.25
assert mapped(b, m) is None
assert mapped(a, m, 'native_equivalence') is None
assert mapped(a, replace(m, status='stale')) is None
assert compare(replace(a, vector=None), a) is None
assert compare(replace(a, vector=(float('nan'), 0.)), a) is None
assert compare(a, replace(a, space='ccc@2')) is None
print('10 illustrative assertions passed')
```

## 11. Candidate conformance matrix

| ID | Test | Required outcome |
|---|---|---|
| ENC-01 | Same-space finite vectors | Correct L2 result |
| ENC-02 | Equal dimensions, different spaces | Reject direct comparison |
| ENC-03 | Identical coordinates, different owners | Preserve identities |
| ENC-04 | Missing coordinates | Explicit unresolved result |
| ENC-05 | Nonfinite or wrong dimension | Reject invalid encoding |
| ENC-06 | Different space revisions | Require compatibility contract |
| ENC-07 | Qualified directed mapping | Target-space result with provenance |
| ENC-08 | Reverse mapping not registered | Reject reverse operation |
| ENC-09 | Mapping outside task scope | Reject qualification |
| ENC-10 | Stale mapping dependency | Block qualified use |
| ENC-11 | Incompatible native metric units | Typed discrepancy, no scalar residual |
| ENC-12 | Asymmetric native relation | Preserve direction in native records |
| ENC-13 | Approximate retrieval misses candidate | Report coverage limitation |
| ENC-14 | Context or extraction policy changes | Reconcile space compatibility |
| ENC-15 | Basis-changing update | New revision and dependency reconciliation |
| ENC-16 | Rollback | Restore coherent pinned state |

The fixture covers only selected numerical and eligibility checks. Full conformance requires structured response validation, registry integration, evidence and lifecycle tests.

## 12. MVP sequence and evaluation

Begin with a small synthetic GEO registry and two explicitly distinct two-dimensional spaces. Verify identity preservation and rejection of invalid comparisons before adding any learned mapping. Next fit a mapping using declared anchors and evaluate on held-out objects. Report retrieval recall, rank agreement, anchor error, coverage, native decision error and total cost separately. Include identity/no-alignment, native-only retrieval, and independently fitted spaces as baselines. Compare against ordinary affine alignment and orthogonal alignment where appropriate; do not presume a structural advantage.

Add native drilldown and explicit residual routing only after the numerical contracts pass. Introduce incremental updates and dependency invalidation before attempting bidirectional distillation. Evaluate long-tail and out-of-domain cases separately; aggregate performance can conceal systematic failures. Acceptance thresholds MUST be declared before evaluation and justified by task requirements. No universal numerical threshold is specified here.

Open residuals include anchor discovery, cross-perspective semantics, non-Euclidean native relationships, contextual drift, mapping composition, uncertainty calibration, distributed index consistency and the cost of repeated qualification. These are Relay opportunities rather than implied capabilities of the MVP.

## 13. Related CICWE papers

- [CICWE-001 — Introduction and Research Framework](../papers/CICWE-001-Introduction-and-Research-Framework.md)
- [CICWE-003 — LLM Word Encoding and Distributed Transformation Intelligence](../papers/CICWE-003-LLM-Word-Encoding-and-Distributed-Transformation-Intelligence.md)
- [CICWE-007 — Native Link Intelligence and Metric Alignment](../papers/CICWE-007-Native-Link-Intelligence-and-Metric-Alignment.md)
- [CICWE-008 — Encoding–Node–Link Multi-Plane Intelligence](../papers/CICWE-008-Encoding-Node-Link-Multi-Plane-Intelligence.md)
- [CICWE-009 — Space Holder First and In-Situ Intelligence Co-Growth](../papers/CICWE-009-Space-Holder-First-and-In-Situ-Intelligence-Co-Growth.md)
- [CICWE-013 — Dynamic Functional Redistribution and Bidirectional Distillation](../papers/CICWE-013-Dynamic-Functional-Redistribution-and-Bidirectional-Distillation.md)

The governing principle is shared numerical computation without forced equivalence of intelligence. Conformance precedes runtime authority; unresolved differences remain explicit for Collective Learning.
