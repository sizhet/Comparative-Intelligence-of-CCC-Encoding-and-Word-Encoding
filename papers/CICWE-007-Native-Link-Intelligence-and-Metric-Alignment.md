# CICWE-007 — Native Link Intelligence and Metric Alignment

## From Pairwise Distances to Growing Relationship-Specific Structural Intelligence

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Specification-first research proposal; empirical validation pending  
**License:** Apache-2.0

## Abstract

A shared Euclidean representation enables economical comparison and discovery, but does not necessarily preserve the native structures that make a comparison meaningful. CICWE-005 and CICWE-006 investigate individually addressable node intelligence and hierarchical differential trees. This paper introduces a complementary candidate organization: Native Link Intelligence, in which relationships expose metric correspondences, perspective constraints, directional qualifications, evidence lineage, callable comparison methods, and explicit unresolved distinctions. Metric alignment is treated as a computational object rather than an automatic consequence of shared coordinates or identical branch names. Independently growing node trees can cooperate through selectively constructed and evolving link structures without adopting uniform internal hierarchies. The paper distinguishes mathematical metrics from directional task scores, alignment from aggregation, and geometric residuals from semantic and evidential residuals. A deterministic fixture demonstrates unit conversion, direction-dependent qualification, unresolved evidence, and dependency-aware revision. The proposed architecture extends Space Holder First and In-Situ Co-Growth to relationships and makes the allocation of comparison responsibilities among Encoding, Node, Link, and Caller a candidate object of Intelligence Organization Method Learning. Scalability, reliability, and lifecycle economics remain open empirical questions.

**Keywords:** CCC Encoding; Native Link Intelligence; Metric Alignment; Differential Tree; Perspective; UTN; Two-Ways CCC; Encoding Residual; Space Holder; CDE; Method Learning.

![Fig-006-Native-Link-Intelligence-and-Metric-Alignment.png](../figures/Fig-006-Native-Link-Intelligence-and-Metric-Alignment.png)

## 1. Introduction

A coordinate answers certain questions efficiently. It can support neighborhood retrieval, approximate ranking, clustering, and other geometric operations. A coordinate does not, by itself, specify why two objects are comparable, which distinctions matter to a task, or whether the comparison remains valid after either object changes.

CICWE-005 proposes that each node may retain individually addressable and callable intelligence. CICWE-006 organizes this intelligence through hierarchical differential trees. The present paper asks how two such nodes cooperate when their internal distinctions, levels of refinement, measurement conventions, and developmental histories differ.

Consider two machines with nominally similar capabilities. One reports capacity in kilograms and the other in pounds. One reports continuous operating capacity and the other reports a short-duration peak. Even after unit conversion, the two measurements may not be semantically comparable. A transfer decision may additionally depend on temperature, safety constraints, or evidence freshness. Neither a geometric distance nor a pair of isolated node descriptions necessarily supplies these conditions.

The proposed link is a locus for the intelligence required to establish, maintain, and use such relationships. Its value is not the mere existence of an edge. It is the accessibility of relationship-specific computational semantics.

## 2. Native Relationships and the Euclidean Interface

Let $u$ and $w$ denote stable node identities, and let $z_u,z_w\in\mathbb{R}^d$ be their coordinates under a declared encoding version. The Euclidean distance is

$$d_E(u,w)=\|z_u-z_w\|_2.$$

A native CCC relationship may instead expose a collection of metric-indexed comparisons, qualified predicates, or directional evaluations. The notation below is a candidate interface for CICWE, not a replacement for existing CCC definitions:

$$R_{u,w}^{p,v}(q)=\mathrm{Evaluate}(u,w,p,q,v).$$

Here $p$ denotes a perspective, $q$ a task contract, and $v$ the relevant version context. The result may contain multiple values, uncertainty, evidence references, coverage, and unresolved conditions.

The Euclidean interface can be derived from selected native relationships, learned from other evidence, or used alongside native comparison. These alternatives should be identified in experiments. No assumption is made that every native comparison can be faithfully embedded into a single Euclidean space.

| Computational question | Euclidean interface | Native link interface |
|---|---|---|
| Which candidates are nearby? | Geometric retrieval | Optional relationship-specific retrieval |
| Why are two distinctions comparable? | Not guaranteed by coordinates | Declared alignment and evidence |
| Can one object substitute for another? | Candidate signal | Directional qualification under a task contract |
| What remains unresolved? | Geometric residual or uncertainty proxy | Explicit semantic, coverage, and evidence residuals |
| What changes after a node update? | Encoding-dependent effects | Versioned dependency and alignment revision |

This division is provisional. A learned relation model can implement some native-link responsibilities if it meets the same interface and evidence requirements. Conversely, a native link can expose an approximate geometric representation for discovery.

## 3. A Candidate Native Link Intelligence Architecture

A link is logically identified by its endpoints, relationship type, perspective, and applicable version context. Multiple relationships may coexist between the same endpoints. A symmetric relationship may use a canonical endpoint ordering; a directional relationship must preserve its orientation.

A candidate link record is

$$L=(u,w,r,p,A,M,E,U,D,S,v),$$

where $r$ is relationship type, $A$ the alignment structure, $M$ callable methods, $E$ evidence and lineage, $U$ unresolved conditions, $D$ dependencies, $S$ lifecycle state, and $v$ version information.

This record is a logical contract. It can be implemented as a stored object, a computed view, a cache, a service, or a combination. Logical addressability does not imply dedicated physical execution resources.

### 3.1 Link-local and shared intelligence

A relationship-specific exception may belong to a link, whereas a general conversion method should normally be shared. For example, converting pounds to kilograms is a reusable method; determining that two particular capacity measurements describe the same operating regime may require link-specific evidence.

Duplicating a shared method across every pair would increase maintenance cost. Conversely, moving all relationship-specific exceptions into a global method could obscure provenance and applicability. The allocation is a research variable, not an immutable architectural rule.

### 3.2 Relationship identity and versioning

An alignment may survive changes in coordinates but become invalid after a branch definition changes. A link therefore references stable node and branch identities as well as relevant versions. UTN (Universal Type and Name) may support this addressing. Coordinate equality, textual name equality, and identity equality remain separate notions.

## 4. Metric Alignment Across Heterogeneous Differential Trees

Let $T_{u,p,v_u}$ and $T_{w,p',v_w}$ be two node-associated differential structures. A candidate alignment $A$ contains correspondence records between selected branches or groups of branches.

An alignment record may specify source and target branch references, role semantics, perspective, measurement definition, units, operating conditions, conversion method, uncertainty, evidence, applicability, and qualification status.

### 4.1 Alignment is not tree isomorphism

One branch may correspond to several finer branches on another node. Two nodes may use different refinement depths or share a method without sharing a tree shape. A correspondence can be one-to-one, one-to-many, many-to-one, or unresolved. Aggregation across multiple branches requires an explicit semantic contract; a common ancestor does not automatically justify summation or averaging.

Subject-SOS role semantics remain authoritative where established. Perspective and refinement hierarchy are distinct organizational dimensions. Alignment must not silently replace role semantics with generic feature similarity.

### 4.2 Levels of alignment

| Level | Required distinction | Example |
|---|---|---|
| Identity | Which objects and branches are referenced? | Stable UTN references |
| Semantic | What quantity or predicate is represented? | Continuous versus peak capacity |
| Measurement | Are units, scales and regimes compatible? | Pounds converted to kilograms |
| Operational | Can the values participate in the requested operation? | Replacement under a duty cycle |
| Evidential | What supports the correspondence? | Measurement provenance and validity period |

These are checks, not a guaranteed linear progression. A numerical conversion may be available even when semantic compatibility is unresolved. Such a conversion does not qualify the relationship.

### 4.3 Alignment and aggregation

For a qualified correspondence $a_i$, a comparison method may return $c_i=F_i(x_i,y_i;a_i,q)$. A task-specific aggregation $G_q(c_1,\ldots,c_k)$ is permissible only when its input semantics, weights, coverage, and treatment of uncertainty are declared.

Missing comparisons must not silently become zero distances. A weighted average over observed dimensions may be reported with its coverage, but it cannot be treated as a complete comparison without additional assumptions. Hard constraints should remain explicit rather than being hidden by favorable averages.

## 5. Two-Ways CCC and Directional Qualification

A mathematical metric satisfies non-negativity, identity of indiscernibles, symmetry, and the triangle inequality on its declared domain. A directional task qualification need not satisfy these axioms. Native Link Intelligence should preserve the distinction rather than call every score a metric.

Suppose a task requires capacity $a$ and a candidate supplies capacity $b$ under compatible conditions. A directional shortfall can be expressed as

$$s(a\rightarrow b)=\max(0,a-b).$$

The reverse shortfall is $s(b\rightarrow a)=\max(0,b-a)$. These are directional loss functions, not mathematical metrics. A zero shortfall in one direction does not imply equivalence or a zero shortfall in the reverse direction.

This illustrates a possible use of Two-Ways CCC: evaluating relationships in both directions where the task semantics warrant it. The example does not define or exhaust the broader Two-Ways CCC research framework. Multiple constraints may require Boolean composition, separate evidence, and explicit unknown states. A caller must not infer reverse qualification from forward success.

## 6. Residuals and Selective Native Localization

For a native scalar distance $d_N$ and a calibrated geometric estimate $\widehat d_N=g_p(d_E)$, a geometric encoding residual may be defined as $e=d_N-\widehat d_N$. This residual is meaningful only when both quantities refer to the same declared comparison and scale. Directional predicates and incompatible perspectives require different diagnostics.

Native link residuals can include:

- **Semantic residual:** a proposed correspondence has incompatible definitions or applicability conditions.
- **Coverage residual:** required distinctions have not been aligned or evaluated.
- **Evidence residual:** support is missing, stale, conflicting, or insufficiently independent.
- **Operational residual:** a geometrically plausible candidate fails a native task qualification.
- **Lifecycle residual:** an endpoint or method update invalidates an existing alignment.

Residuals may coexist. A geometric mismatch does not identify its cause automatically. It can initiate localization across encoding, node, link, and caller structures.

A candidate two-stage workflow retrieves candidates geometrically, then selectively invokes native alignments and comparison methods. The caller can request refinement or expand retrieval when coverage is insufficient. Native verification cannot recover an omitted candidate unless an expansion or fallback mechanism is provided.

## 7. Space Holder First and In-Situ Link Growth

A link may initially exist as a Space Holder: an addressable relationship hypothesis with endpoints, intended perspective, unresolved conditions, and an evidence acquisition plan. Its existence does not establish a valid comparison.

A candidate lifecycle is Space Holder → Candidate → Qualified → Revised or Retired. Qualification is scoped to a task, perspective, evidence set, and version. Stale or contested links may return to a provisional state. These are proposed lifecycle labels, not claims of completed validation.

Practice may reveal that a frequently used comparison requires finer alignment, a new exception, or a shared conversion method. A constrained delta can add the relevant correspondence without rebuilding unrelated links. However, local updates may have nonlocal effects through shared dependencies.

A candidate update procedure records the triggering residual, proposes a delta, identifies affected dependencies, validates the revised comparison, and commits or rolls back the change. This is consistent with CDE-oriented development. Evidence and version history should remain accessible after revision.

The co-growth hypothesis can be expressed as a transition over encoding, node, and link states:

$$ (E_t,N_t,L_t)\xrightarrow{\Delta,\;\text{validation}}(E_{t+1},N_{t+1},L_{t+1}). $$

Not all components need change on every transition. A link may mature while coordinates remain unchanged; a node may gain a distinction that requires selected links to be revisited; a persistent link residual may motivate re-encoding. None of these transitions guarantees improvement.

## 8. Functional Distribution and Method Learning

| Locus | Initial responsibility | Candidate redistribution |
|---|---|---|
| Encoding | Economical candidate discovery | Learn task-specific retrieval or residual predictors |
| Node | Native distinctions and local methods | Expose shared comparison primitives |
| Link | Alignment and relationship-specific qualification | Cache recurring comparisons or invoke shared services |
| Caller | Task contract, resource budget and decision control | Learn which links and perspectives to invoke |

A mature link method may be promoted to a reusable method library when its applicability generalizes beyond the original pair. A shared method may be specialized when recurring exceptions justify local adaptation. Both transitions require validation and dependency tracking.

Intelligence Organization Method Learning concerns learning this distribution itself: when to construct a link, when to compute on demand, when to cache, when to invoke a finer branch, and when to defer a decision. The objective must include correctness, coverage, latency, storage, maintenance, and revision costs rather than only the number of comparison calls.

Dense pairwise materialization scales quadratically with the number of nodes. A practical candidate architecture should support sparse task-driven links, reusable alignment templates, lazy computation, and eviction or retirement. A link registry is not necessarily a complete graph.

## 9. Bottom-Up Illustrative Fixture

The following Python 3 fixture uses only the standard library. Two machines have equal coordinates but distinct native capacity descriptions. The fixture checks semantic compatibility before conversion, preserves directional shortfalls, and invalidates a link when an endpoint version changes. It is a deliberately small deterministic illustration, not a CCC engine or a learned embedding experiment.

```python
from dataclasses import dataclass, replace
from math import dist, isclose

@dataclass(frozen=True)
class Node:
    name: str
    coordinate: tuple
    capacity: float
    unit: str
    regime: str
    version: int
    evidence: str | None

@dataclass(frozen=True)
class Link:
    source: str
    target: str
    source_version: int
    target_version: int
    perspective: str = "continuous-capacity"


def kg(node):
    factors = {"kg": 1.0, "lb": 0.45359237}
    return node.capacity * factors[node.unit]


def qualify(link, source, target):
    if (link.source, link.target) != (source.name, target.name):
        return "unresolved", "identity-mismatch"
    if (link.source_version, link.target_version) != (
        source.version, target.version
    ):
        return "unresolved", "stale-alignment"
    if link.perspective != "continuous-capacity":
        return "unresolved", "unsupported-perspective"
    if source.regime != "continuous" or target.regime != "continuous":
        return "unresolved", "semantic-mismatch"
    if not source.evidence or not target.evidence:
        return "unresolved", "missing-evidence"
    if source.unit not in {"kg", "lb"} or target.unit not in {"kg", "lb"}:
        return "unresolved", "unsupported-unit"
    shortfall = max(0.0, kg(source) - kg(target))
    return ("qualified" if shortfall <= 1e-9 else "rejected", shortfall)


def connect(a, b):
    return Link(a.name, b.name, a.version, b.version)


a = Node("A", (0.0, 0.0), 100, "kg", "continuous", 1, "fixture-A")
b = Node("B", (0.0, 0.0), 200, "lb", "continuous", 1, "fixture-B")
assert dist(a.coordinate, b.coordinate) == 0
forward = qualify(connect(a, b), a, b)
reverse = qualify(connect(b, a), b, a)
assert forward[0] == "rejected" and isclose(forward[1], 9.281526)
assert reverse == ("qualified", 0.0)
peak = replace(b, regime="peak")
assert qualify(connect(a, peak), a, peak) == ("unresolved", "semantic-mismatch")
unknown = replace(b, evidence=None)
assert qualify(connect(a, unknown), a, unknown) == ("unresolved", "missing-evidence")
old_link = connect(a, b)
updated = replace(b, capacity=230, version=2, evidence="fixture-B2")
assert qualify(old_link, a, updated) == ("unresolved", "stale-alignment")
assert qualify(connect(a, updated), a, updated) == ("qualified", 0.0)
print("A -> B:", forward)
print("B -> A:", reverse)
print("Revised A -> B:", qualify(connect(a, updated), a, updated))
```

The fixture intentionally treats evidence identifiers as presence indicators, not authenticated measurement records. The operating regime and conversion are simplified. A production contract would need tolerances, uncertainty propagation, evidence qualification, and enforcement of version increments for semantic changes. The equal coordinates are constructed to illustrate non-equivalence; they are not an observed failure of a trained model.

## 10. Comparative Experimental Design

A useful evaluation should compare geometric retrieval alone, a flat native comparator, a shared schema or ontology-based alignment service, a lazy pairwise comparator, and the proposed hybrid with persistent link intelligence. Where appropriate, include learned relation functions and graph-based alternatives. Give all baselines access to equivalent task information and evidence, or explicitly report differences in access.

| Experiment | Intervention | Measurements |
|---|---|---|
| E1 | Introduce heterogeneous units and definitions | Alignment precision, false qualification, unresolved rate |
| E2 | Vary tree depth and branch correspondence | Correctness, refinement calls, coverage |
| E3 | Introduce directional constraints | Forward/reverse decision accuracy |
| E4 | Change endpoint definitions and evidence | Stale result rate, revision cost, recovery time |
| E5 | Vary pair reuse and graph sparsity | Storage, latency, total lifecycle cost |
| E6 | Learn link construction and invocation policy | Held-out task utility, regret, maintenance overhead |

Use independent held-out tasks, repeated trials where stochastic components exist, and explicit resource budgets. Report retrieval recall separately from qualification accuracy. For unresolved results, report both selective accuracy and coverage; abstention should not be rewarded as if it were a correct positive decision. Include maintenance and alignment construction costs in comparisons.

## 11. Testable Hypotheses and Falsification

| ID | Candidate hypothesis | Evidence that would weaken it |
|---|---|---|
| H1 | Explicit metric alignment improves qualification on heterogeneous comparisons. | No improvement over a matched flat or shared-schema baseline. |
| H2 | Selective link refinement preserves correctness while reducing unnecessary evaluations. | Missed decisive distinctions or no net resource savings. |
| H3 | Direction-aware contracts reduce erroneous substitution decisions. | No reduction relative to a direction-aware non-link baseline. |
| H4 | Versioned link dependencies improve revision reliability. | Comparable stale-result rates with greater lifecycle cost. |
| H5 | Sparse, reusable link intelligence is economical under repeated heterogeneous tasks. | Construction and maintenance dominate savings at realistic reuse rates. |
| H6 | Learned responsibility allocation improves held-out task utility. | Static policies match or outperform it after training and maintenance costs. |

These hypotheses are separable. A failure of persistent link caching does not necessarily invalidate explicit alignment, and a successful alignment fixture does not establish the value of learned organization.

## 12. Candidate Conformance Contracts

The following are proposed checks, not completed tests or a finalized specification.

| ID | Check |
|---|---|
| C01 | Preserve endpoint identity and relationship orientation. |
| C02 | Declare perspective, role semantics, and comparison applicability. |
| C03 | Preserve branch references and relevant versions. |
| C04 | Reject or defer incompatible measurement definitions before conversion. |
| C05 | Declare units, conversion methods, and uncertainty handling. |
| C06 | Distinguish mathematical metrics from directional losses and predicates. |
| C07 | Preserve unknown, missing, stale, and conflicting evidence states. |
| C08 | Declare aggregation semantics and coverage; do not silently impute missing distances. |
| C09 | Preserve evidence lineage and avoid counting shared evidence as independent support. |
| C10 | Invalidate or requalify dependent alignments after relevant updates. |
| C11 | Support bounded invocation, explicit residuals, and controlled rollback. |
| C12 | Distinguish provisional link existence from qualified relationship claims. |

A future specification should define concrete fixtures, expected outputs, failure behavior, and tolerances for each check. Passing the illustrative fixture in Section 9 does not constitute conformance with this table.

## 13. Open Residuals and Relay Opportunities

Several research questions remain open. How can a system propose branch correspondences without over-relying on names or embeddings? How can evidence for one alignment be transferred to a related pair without losing applicability conditions? What is the minimum link interface that supports meaningful co-growth? How should conflicting perspectives be selected or combined? When is a persistent link more economical than a computed view?

LLMs may assist with candidate semantic alignment, method proposal, and explanation. Their proposals should be distinguished from qualified native evidence. Conversely, validated native relationships may provide structured training or retrieval material for language-mediated intelligence. Such bidirectional relay is a candidate research direction rather than a demonstrated learning benefit.

The relationship to MSCWEA concerns native metric evidence and encoding residuals; to MET and DGML-IFL, the learning and iterative falsification of alignment methods; to MES-SI, the organization and discovery of callable relationship intelligence; and to LMSI, language-mediated proposals and Language Scaling. These connections identify research interfaces, not independent validation.

Within CICWE, this paper prepares the developmental investigation of Space Holder First and In-Situ Co-Growth across Encoding, Node, and Link Intelligence.

## 14. Conclusion

Native Link Intelligence provides a candidate locus for the relational intelligence that cannot be assumed to follow from shared coordinates or isolated node structures. Its central computational object is the qualified alignment between distinctions, not merely a scalar edge weight. Independently growing node trees may cooperate without becoming structurally identical. Directional qualification, evidence lineage, selective refinement, and controlled revision make relationship intelligence accessible to explicit computation and potential method learning.

The research question is not whether every relationship should become a stored intelligent object. It is which relationship-specific distinctions should be accessible, where their computation should reside, and how that allocation can evolve under explicit task contracts and resource constraints.

## Related CICWE Papers

- [CICWE-001 — Introduction and Research Framework](CICWE-001-Introduction-and-Research-Framework.md)
- [CICWE-002 — Shared Euclidean Representation and Distinct Intelligence](CICWE-002-Shared-Euclidean-Representation-and-Distinct-Intelligence.md)
- [CICWE-003 — LLM Word Encoding and Distributed Transformation Intelligence](CICWE-003-LLM-Word-Encoding-and-Distributed-Transformation-Intelligence.md)
- [CICWE-004 — Word Nodes, Connection Folding and Language-Mediated Intelligence](CICWE-004-Word-Nodes-Connection-Folding-and-Language-Mediated-Intelligence.md)
- [CICWE-005 — CCC Encoding and Per-Node Intelligence](CICWE-005-CCC-Encoding-and-Per-Node-Intelligence.md)
- [CICWE-006 — Node Hierarchical Differential Tree Intelligence](CICWE-006-Node-Hierarchical-Differential-Tree-Intelligence.md)
