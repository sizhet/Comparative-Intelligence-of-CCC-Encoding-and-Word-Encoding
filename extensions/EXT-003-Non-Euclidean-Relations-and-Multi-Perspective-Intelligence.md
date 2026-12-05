# EXT-003 — Non-Euclidean Relations and Multi-Perspective Intelligence

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

*Beyond Single-Space Fidelity: Native Relations, Perspective Control, and Growing Hybrid Intelligence*

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Exploratory extension; specification-first research; empirical validation pending  
**License:** Apache-2.0

## Abstract

Euclidean encoding provides a powerful common computational interface, but not every native intelligence relation is a Euclidean distance. This extension distinguishes non-Euclidean metrics from nonmetric dissimilarities, directional task relations, context-dependent predicates, and multi-object constraints. It proposes a hybrid organization in which geometric representations, node-local distinctions, native link alignment, and caller-controlled perspectives cooperate without forcing heterogeneous semantics into one scalar distance. A four-cycle metric provides a dimension-independent obstruction to exact Euclidean embedding; a separate synthetic capacity example illustrates directional qualification, perspective-dependent decisions, and unresolved evidence. The extension considers alternative geometries, residual-driven perspective growth, selective distillation, and learning the allocation of relational computation. Its central hypothesis is that preserving native relation semantics while selectively learning useful numerical interfaces can support more reliable and adaptable intelligence organization. No universal performance advantage or new mathematical embedding theorem is claimed.

**Keywords:** Non-Euclidean Metric; CCC Encoding; Word Encoding; Multi-Perspective Intelligence; Native Link Intelligence; Directional Relation; Metric Alignment; Residual Localization; Method Learning.

## 1. Motivation and research boundary

[CICWE-002](../papers/CICWE-002-Shared-Euclidean-Representation-and-Distinct-Intelligence.md) separates geometric equivalence from semantic, evidential, operational and developmental equivalence. [CICWE-007](../papers/CICWE-007-Native-Link-Intelligence-and-Metric-Alignment.md) gives native links responsibility for relationship-specific alignment and qualification. This extension investigates the boundary between these two forms of intelligence.

A common Euclidean representation can make otherwise heterogeneous objects accessible to numerical search. Yet a useful native relationship may express a path length, a conditional capability, a partial order, a logical implication, a constraint on several objects, or a comparison that requires additional evidence. These are not interchangeable mathematical objects.

The term *non-Euclidean relations* in the title is an umbrella for research beyond a single Euclidean interface. In the technical discussion, a non-Euclidean metric specifically means a metric not exactly realizable as ordinary Euclidean distances on the stated domain. A directional score that violates symmetry is not such a metric; it is a different kind of relation. Curved manifolds, graph metrics and nonmetric predicates must not be conflated.

The objective is not to abandon Euclidean encoding or to redefine CCC, UTN, Subject-SOS or Two-Ways CCC. It is to investigate which parts of intelligence can be represented geometrically, which require complementary computation, and how this division can itself be learned.

## 2. A taxonomy of native relationships

| Relation family | Example | Principal qualification requirement |
|---|---|---|
| Euclidean metric | Distance between points in a declared coordinate space | Common space and version |
| Non-Euclidean metric | Shortest-path distance on a four-cycle | Metric definition and domain |
| Pseudometric | Absolute difference in capacity between distinct modules | Distinguish zero distance from identity |
| Nonmetric dissimilarity | A symmetric score violating triangle inequality | Explicit score semantics; no metric pruning assumption |
| Directional task score | Capacity shortfall from requirement to supplier | Ordered endpoints and operating conditions |
| Predicate or partial order | Compatibility or inclusion | Logical semantics and evidence |
| Context-dependent relation | Suitability under a particular installation limit | Caller context and perspective |
| Higher-arity relation | Joint resource allocation among several modules | Complete participating set and joint constraints |

These categories may overlap in their applications, but their mathematical contracts differ. A finite symmetric dissimilarity need not satisfy the triangle inequality. A metric must additionally distinguish points, unless the domain is explicitly quotiented by an equivalence relation. A partial order is not a distance. Unknown evidence is not a numerical distance of zero or infinity.

A single object may expose several of these relations simultaneously. For example, a module can be close to another in a capacity representation, incompatible in a mechanical perspective, and unresolved in a maintenance perspective. There is no contradiction unless the answers concern the same proposition under the same conditions.

## 3. Exact Euclidean representation: a mathematical obstruction

Consider four vertices A, B, C, D of an unweighted cycle, with unit edges AB, BC, CD and DA. The shortest-path distance matrix is

| | A | B | C | D |
|---|---:|---:|---:|---:|
| A | 0 | 1 | 2 | 1 |
| B | 1 | 0 | 1 | 2 |
| C | 2 | 1 | 0 | 1 |
| D | 1 | 2 | 1 | 0 |

This is a genuine metric. Nevertheless it cannot be embedded isometrically in any finite-dimensional Euclidean space. If A and C are two units apart, B must lie exactly at their midpoint because AB + BC = AC. The same argument places D at that midpoint. Consequently BD would be zero rather than two. Increasing Euclidean dimension does not remove this obstruction.

A general finite-distance diagnostic is the centered Gram matrix

$$G=-\tfrac12 J D^{\circ 2}J,\qquad J=I-\tfrac1n\mathbf{1}\mathbf{1}^{T}.$$

Here the square is elementwise. For a symmetric, nonnegative, hollow distance matrix, exact Euclidean realization is possible if and only if G is positive semidefinite. The rank gives the minimal Euclidean embedding dimension. For the four-cycle, the vector (1,-1,1,-1) is an eigenvector of G with eigenvalue -1. This is an algebraic certificate of non-Euclidean structure, not merely a failure of a particular optimizer.

A square with unit sides preserves the four edge distances but represents the two diagonals as square root of two rather than two. Its mean absolute residual over the six unordered pairs is $(2-\sqrt{2})/3$. This is one illustrative approximation, not an optimality claim.

Alternatively, the four vertices can be represented as (0,0), (1,0), (1,1), (0,1) with Manhattan distance. This exactly preserves the cycle metric. The coordinate set alone does not determine the relation: the distance operator is part of the interface.

This example distinguishes insufficient embedding dimension, unsuitable geometry, incomplete training, and inherently non-Euclidean target structure. An observed residual alone does not identify which explanation applies.

## 4. Multi-perspective intelligence beyond geometry

Following [SPEC-005](../specs/SPEC-005-Perspective-Granularity-and-Multi-Plane-Calling.md), a perspective is a semantic and organizational scope, not necessarily a coordinate system. A candidate relation interface is

$$R^{p,v}_{r}(u,w;q)=(y,\sigma,E,C,U),$$

where r is relation type, p the perspective, v the snapshot, q the task contract, y the typed result, sigma its qualification status, E evidence lineage, C coverage, and U explicit unresolved conditions. The ordered endpoints remain significant when the relation is directional.

A native CCC may expose several metric-indexed comparisons or qualified predicates. This notation describes an interface for accessing them, not a replacement CCC definition. Node differential trees retain local distinctions; link intelligence aligns distinctions and applies relation-specific methods. Caller intelligence chooses the relevant interpretation and coordinates required operations.

For a capacity requirement a and supplier b, define the directional shortfall

$$s(a,b)=\max(0,I_a-I_b).$$

With compatible continuous-duty capacities of 8 A and 10 A, the forward shortfall is zero and the reverse shortfall is 2 A. No single symmetric distance can equal both. A directed learned decoder on two embeddings could represent this asymmetry; the impossibility concerns a single symmetric distance, not all embedding-based computation.

Suppose the supplier is 55 mm wide while the installation limit is 45 mm. Electrical suitability can pass while mechanical suitability fails. An unknown service-access attribute remains unresolved. The caller may conclude that the complete installation fails under a mandatory conjunction, while preserving the unresolved service-access condition. A weighted average must not compensate for a failed mandatory requirement unless the task contract explicitly authorizes that trade-off.

## 5. Alternative geometries and functional division

The shared Euclidean interface of [SPEC-002](../specs/SPEC-002-Shared-Euclidean-Encoding-and-Cross-Space-Alignment.md) remains intact. Additional geometries should be introduced as separately versioned candidate capabilities, not silently substituted for its L2 metric.

| Candidate representation | Potential use | Limitation to investigate |
|---|---|---|
| Euclidean | General numerical retrieval | Distortion and folding |
| Manhattan or other norm | Additive distinctions | Domain-dependent suitability |
| Graph shortest paths | Connectivity and route relations | Graph maintenance and query cost |
| Hyperbolic geometry | Some hierarchical structures | Curvature, fitting and numerical stability |
| Product or multi-space representation | Separate relation families | Cross-space alignment and aggregation |
| Directed decoder | Asymmetric compatibility prediction | Calibration, evidence and generalization |
| Native typed relation | Exact task-specific semantics where available | Computational and maintenance costs |

None is automatically superior. A hierarchy need not be hyperbolic; a graph metric need not be non-Euclidean; a multi-space representation does not automatically preserve all distinctions. A learned decoder can serve as a qualified computational provider only within its demonstrated scope.

Encoding may retrieve candidates; Node may expose local distinctions; Link may align units, meanings and directions; Caller may select perspectives, enforce coverage and integrate evidence. These are logical responsibilities, not fixed physical components. Native methods may be distilled into geometric or learned approximations, and encoding residuals may propose native structural changes. Transfer of execution is separate from transfer of evidential authority, as specified in [SPEC-008](../specs/SPEC-008-Functional-Allocation-and-Redistribution-Contract.md).

## 6. Bottom-up executable fixture

The following Python 3 standard-library fixture combines two deliberately separate worlds: an exact graph metric and a synthetic module task. The graph does not model the modules. No fitted embedding, real CCC engine or LLM is required.

```python
from itertools import combinations
from math import dist, sqrt, isclose

vertices = range(4)
D = [[min(abs(i-j), 4-abs(i-j)) for j in vertices]
     for i in vertices]
pairs = list(combinations(vertices, 2))
assert all(D[i][i] == 0 for i in vertices)
assert all(D[i][j] == D[j][i] > 0 for i,j in pairs)
assert all(D[i][k] <= D[i][j]+D[j][k]
           for i in vertices for j in vertices for k in vertices)
# Centered Gram quadratic form: z has zero sum, so Jz = z.
z = [1,-1,1,-1]
quadratic = -0.5 * sum(z[i]*D[i][j]**2*z[j]
                       for i in vertices for j in vertices)
assert quadratic == -4
square = [(0,0),(1,0),(1,1),(0,1)]
errors = [abs(dist(square[i],square[j])-D[i][j]) for i,j in pairs]
mae = sum(errors)/len(errors)
assert isclose(mae, (2-sqrt(2))/3)
assert all(sum(abs(a-b) for a,b in zip(square[i],square[j]))
           == D[i][j] for i,j in pairs)

modules = {
    'R': (8, 'continuous', 40, True),
    'S': (10, 'continuous', 55, None),
    'P': (10, 'peak', 40, True),
    'U': (None, 'continuous', 40, None),
}

def shortfall(a,b):
    ia,da,_,_ = modules[a]
    ib,db,_,_ = modules[b]
    if da != db or ia is None or ib is None:
        return None
    return max(0,ia-ib)

def evaluate(a,b,p,limit=45):
    _,_,width,service = modules[b]
    if p == 'electrical':
        s = shortfall(a,b)
        return None if s is None else s == 0
    if p == 'mechanical':
        return width <= limit
    if p == 'maintenance':
        return service
    return None

def installation(a,b,limit=45):
    results = {p:evaluate(a,b,p,limit) for p in
               ('electrical','mechanical','maintenance')}
    decision = (False if False in results.values() else
                None if None in results.values() else True)
    return decision, tuple(p for p,v in results.items() if v is None)

assert shortfall('R','S') == 0
assert shortfall('S','R') == 2
assert shortfall('R','P') is None
assert shortfall('R','U') is None
assert evaluate('R','S','electrical') is True
assert evaluate('R','S','mechanical') is False
assert evaluate('R','S','maintenance') is None
assert evaluate('R','S','unconfirmed') is None
assert installation('R','S') == (False, ('maintenance',))
assert installation('R','S',60) == (None, ('maintenance',))
assert installation('R','R') == (True, ())
print('cycle Gram quadratic:', quadratic)
print('square L2 MAE:', round(mae,6))
print('square L1: exact on all six pairs')
print('directional shortfalls:', shortfall('R','S'), shortfall('S','R'))
print('installation 45 mm:', installation('R','S'))
print('installation 60 mm:', installation('R','S',60))
```

Expected output:

```text
cycle Gram quadratic: -4.0
square L2 MAE: 0.195262
square L1: exact on all six pairs
directional shortfalls: 0 2
installation 45 mm: (False, ('maintenance',))
installation 60 mm: (None, ('maintenance',))
```

The electrical predicate is deliberately limited to capacity and duty, not complete electrical safety or compatibility. A duty mismatch returns unresolved rather than asserting that no conversion or qualification could ever be established. The mechanical predicate uses an absolute caller-supplied width limit, not pairwise width similarity. The installation example evaluates all three predicates, retaining unknown maintenance information even when the conjunction is false. The fixture tests semantics, not computational speed.

## 7. Residual-driven perspective and geometry growth

A geometric discrepancy should be recorded with its metric contract, perspective, snapshot, units and evidence. For a compatible scalar target, use the SPEC-002 convention $r=d_E-D_p$. For directional or logical relations, retain a typed discrepancy instead of subtracting unrelated quantities. A missing perspective is a semantic or coverage residual, not automatically a geometric residual.

Following [SPEC-007](../specs/SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md), competing hypotheses may motivate discriminative probes: increase dimension; refit the same geometry; test the target's metric properties; compare another geometry; inspect native distinction alignment; or check caller semantics and evidence freshness. The four-cycle certificate rules out exact L2 realization regardless of dimension, but does not rule out useful approximate retrieval.

A new geometry or perspective can begin as a Space Holder with declared identity, intended interface and unresolved qualification. Candidate changes should be isolated, evaluated against task obligations and dependency versions, then accepted, rejected, branched or deferred. Recovery restores prior content through a new revision, with appropriate requalification. The existing Euclidean interface need not be retired when a new relation provider matures.

Multiple perspectives may share the same observations. Their agreement is not independent corroboration without lineage and independence checks. Cross-perspective correspondence must be separately qualified; neither equal dimension nor a coordinate mapping establishes semantic equivalence.

## 8. From relation learning to organization method learning

Three levels of method learning are relevant: learning a relation computation, learning when to invoke it, and learning how to organize the available relation providers. The third is the subject of [CICWE-014](../papers/CICWE-014-Intelligence-Organization-Method-Learning-and-Growing-Hybrid-Intelligence.md).

A candidate organization policy may choose geometry, perspective, refinement depth, native fallback and evidence integration according to the task. An admissible policy can be evaluated by expected task utility minus computation, maintenance and migration costs, subject to hard qualification and coverage constraints. A low residual is not sufficient for admission. The policy should retain critical and rare distinctions even if their contribution to mean error is small.

Bidirectional distillation can support this process. Native relations can supervise compatible numerical approximations; collisions and prediction failures can suggest missing native distinctions. Neither direction guarantees an inverse or uniquely identifies a cause. The proposal and qualification stages must remain separate. See [EX-008](../examples/EX-008-Structural-Distillation-back-to-Encoding-Lab.md) and [EX-009](../examples/EX-009-Caller-Dependent-Semantic-and-Perspective-Resolution-Lab.md).

## 9. Competitive evaluation and falsification

| Hypothesis | Test and possible counterevidence |
|---|---|
| H1: Geometry selection improves fidelity | Compare fitted L2 and alternative metrics at matched resources; reject advantage if held-out error does not improve. |
| H2: Native directional checks improve task reliability | Compare against a trained directed decoder with the same evidence; reject advantage if errors and coverage are equivalent. |
| H3: Explicit perspectives reduce semantic substitution | Test ambiguous and conflicting contexts; reject if a conventional context-aware rule engine matches results at lower cost. |
| H4: Hybrid routing improves cost at fixed qualification | Include fallback, indexing and maintenance costs; reject if native-only computation dominates. |
| H5: Residual-driven growth improves long-tail coverage | Use held-out object families and rare critical conditions; reject if coverage stagnates or regressions increase. |
| H6: Learned organization adapts to changing tasks | Compare fixed and learned routing on temporal splits; reject if adaptation costs exceed benefits or hard obligations fail. |

Baselines should include Euclidean-only retrieval, optimized Euclidean embedding, alternative metric retrieval, directed learned scoring, native-only typed computation, fixed hybrid routing and learned hybrid routing. Use matched evidence access, task populations, resource budgets and acceptance contracts. Report mean and worst-group distortion, directional errors, false qualification, unresolved coverage, latency, memory, update cost and recovery cost separately. Separate training, qualification and final test populations where feasible; the deterministic fixture is not such a benchmark.

## 10. Explicit residuals and research relay

Open questions include automatic relation-type discovery, selecting geometries without overfitting, qualified cross-perspective alignment, sparse link construction, higher-arity constraints, uncertainty calibration, and learning when a native relation should remain unencoded. The cost of maintaining several representations may outweigh their benefit. Real CCC-derived supervision and contextual LLM representations require empirical study. Full CDE transactions, dynamic perspective discovery and autonomous organization learning are not implemented here.

A useful first relay is a finite metric benchmark with exact Euclidean certificates, followed by a directional task benchmark and then a mixed-perspective benchmark with missing evidence. Each stage should publish its failure cases, data lineage, resource accounting and reproducible baselines. Subsequent work can investigate whether a learned caller can select the appropriate relation provider without silently weakening the task contract.

## 11. Conclusion

Euclidean encoding is a valuable computational interface, not a universal constraint on intelligence structure. A growing hybrid system may preserve native relation semantics while learning alternative representations and better methods of cooperation. The proposed research direction is not simply to encode more, but to learn what to encode, what to retain natively, which perspective to invoke, and how to qualify the resulting intelligence.

> Preserve relation semantics before optimizing representation.  
> Distinguish geometric obstruction from missing intelligence.  
> Select perspectives according to task obligations.  
> Learn the organization of complementary relational capabilities.
