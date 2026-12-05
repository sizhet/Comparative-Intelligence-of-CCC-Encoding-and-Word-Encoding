# EXT-005 — Recursive Node–Link Role Transformation

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

*From First-Class Relationships to Recursively Organized and Callable Intelligence*

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Candidate research extension; empirical validation pending  
**License:** Apache-2.0

## 1. Motivation and research boundary

A node and a link describe different responsibilities within a particular structural organization. Yet the same relationship may become the subject of a higher-level comparison, and a seemingly elementary node may expose an entire internal network. This extension investigates the engineering consequences of treating these roles as contextual rather than permanently fixed.

[CICWE-010](../papers/CICWE-010-Generalized-Encoding-Objects-and-Recursive-Node-Link-Intelligence.md) introduces Generalized Encoding Objects (GEOs), including composite objects, reified relationships, methods and organized intelligence units. [SPEC-001](../specs/SPEC-001-Generalized-Encoding-Object-and-Identity-Model.md) separates registered object kinds from typed references and scoped qualifications. The present proposal builds on these distinctions: role transformation changes how a subject participates in an organization, not necessarily what subject it is.

> A link at one organizational level can become a node at another, while retaining its original relational semantics and evidence obligations.

This observation is compatible with established graph reification, hierarchical graphs, composition and software encapsulation. The proposed research contribution is their integration with Encoding–Node–Link–Caller Intelligence, residual-driven co-growth, qualified functional redistribution and Method Learning. No novelty claim is made for graph reification itself.

## 2. Identity, kind, role and granularity

Four distinctions are essential.

| Dimension | Meaning | Example |
|---|---|---|
| Identity | Persistent addressable subject | Alignment L-17 |
| Kind | Declared object family | Link |
| Role | Participation in a particular organization | Vertex in an alignment comparison graph |
| Granularity | Level of detail exposed to a caller | Alignment summary or internal conversion procedure |

A reified alignment may have kind `link` and play the role of a node in a higher-level graph. It does not become a physical endpoint of the original alignment. A composite node may expose an internal graph without ceasing to be an addressable composite. A method may mediate a relationship without being identical to the relationship it evaluates.

The distinction also applies to words, concepts and CCC-derived encoding objects. A concept may be a node in a semantic organization, a relationship descriptor in another context, or the subject of a local differential structure. Such changes require explicit semantic bindings; a word's use as a relation label does not by itself establish a native relationship.

This contextual role vocabulary does not replace Subject-SOS role semantics or the UTN identity model. Differential Trees remain a particular organization of distinctions, as described in [CICWE-006](../papers/CICWE-006-Node-Hierarchical-Differential-Tree-Intelligence.md). A graph of reified links is not automatically a Differential Tree.

## 3. Candidate role transformation model

Let an organizational view be $V=(id,v,p,g,N,L)$, with identity, revision, perspective, granularity, node bindings and link bindings. A candidate role binding is

$$B=(G@v_G,V@v_V,r,I,Q,D,R),$$

where $G@v_G$ identifies an exact GEO revision, $r$ is its role in the view, $I$ is the exposed interface, $Q$ its scoped qualification, $D$ its dependencies and $R$ its unresolved obligations. This is an analytical extension, not a new normative serialization requirement.

A role transformation $T(B,V')$ proposes a binding in another view. It may preserve the GEO identity or create a distinct derived object with explicit lineage. The latter is appropriate when the transformed object has a materially different identity contract, such as a newly packaged method with its own lifecycle.

| Transformation | Result | Obligation retained |
|---|---|---|
| Link reification | Addressable relationship object | Endpoint identities, direction and evidence |
| Link-to-node binding | Relationship as a vertex in a higher view | Original link kind and scope |
| Node expansion | Internal graph exposed selectively | Composite interface and containment semantics |
| Method encapsulation | Calling path exposed as a method object | Preconditions, effects, coverage and evidence |
| Method-to-link binding | Qualified method used to evaluate a relation | Endpoint-specific applicability |
| View contraction | Subgraph exposed as a single callable unit | Boundary behavior and unresolved internal obligations |

A transformation is not necessarily invertible. Expanding an aggregate may require native references that its encoding does not contain. Reifying a relation does not reconstruct its historical execution trace. Contracting a graph may hide internal distinctions while preserving only a subset of its operations.

```mermaid
flowchart TD
    A[Node A] --> L[Native directed alignment L]
    L --> B[Node B]
    L --> R[Reified link identity]
    R --> V[Node binding in higher-level view]
    V --> C[Compare alternative alignments]
    R --> M[Internal method and evidence]
    M --> P[Candidate reusable method object]
    P --> Q[Scoped qualification]
```

The arrows represent logical relationships, not a mandatory execution sequence. Reification, role binding and method promotion are separate operations.

## 4. Recursive organization and selective expansion

Consider a control assembly containing a sensor, controller and conversion link. At assembly granularity the caller may invoke a single compatibility operation. At diagnostic granularity the caller may inspect the sensor unit, conversion direction, calibration evidence and controller input requirements. At a higher organizational granularity the conversion link itself may be compared with alternative conversion methods.

A relation between two alignment objects is a new relation with its own meaning, such as substitution eligibility or cost comparison. It is not inherited from the endpoints of either alignment. A link between links can itself be reified, but this is useful only when a task justifies the additional organization.

The caller should distinguish containment, endpoint, semantic reference, dependency and invocation. Containment is acyclic in the MVP; semantic references may cycle. Invocation requires a budget or another justified termination contract. A visited set is suitable for simple inspection, not a universal recursion strategy for iterative algorithms.

Selective expansion can avoid unnecessary detail when a qualified aggregate interface suffices. Conversely, a residual, missing qualification or changed dependency may require expansion. [SPEC-005](../specs/SPEC-005-Perspective-Granularity-and-Multi-Plane-Calling.md) provides the task and granularity constraints. Budget exhaustion must remain explicit rather than being interpreted as an absent relation.

## 5. Encoding, qualification and role-specific intelligence

An alignment object may receive an encoding for discovery among alternative alignments. A method may receive an encoding for applicability retrieval. Neither representation is required for registration, and neither authorizes execution. A collision between two alignment vectors does not establish equality of endpoints, direction, measurement semantics or calibration evidence.

A role binding can expose a subset of the original object's operations. Qualification transfer is admissible only when the receiving contract is covered by the original qualification and all relevant dependencies remain current. A forward conversion cannot authorize reverse conversion merely because its arithmetic inverse exists. A method qualified for a temperature range cannot silently be promoted to a universal conversion service.

Under [SPEC-004](../specs/SPEC-004-Native-Link-Intelligence-and-Directional-Alignment.md), identity, semantic, measurement, operational and evidential alignment remain distinct obligations. Under [SPEC-008](../specs/SPEC-008-Functional-Allocation-and-Redistribution-Contract.md), changing the execution provider does not automatically change acceptance authority. Reification and encapsulation should preserve evidence lineage: an aggregate result and its underlying observation are not independent evidence.

## 6. Bottom-Up executable fixture

The following Python 3.9+ standard-library fixture uses a synthetic Celsius-to-Fahrenheit alignment. Its formula is conventional; the research object is the organization of its invocation. Two links share a formula but have different endpoints and qualification ranges. A link is exposed as a node in an alignment catalog, a composite is expanded through typed references, and a candidate method is qualified for a finite demonstration contract. No physical calibration is performed.

```python
from dataclasses import dataclass
from math import dist

@dataclass(frozen=True)
class Link:
    id: str
    version: int
    source: str
    target: str
    lo: int
    hi: int
    root: str
    vector: tuple

links = {
    'L1': Link('L1', 1, 'sensor-A', 'controller-A', 0, 50,
               'synthetic-A', (0., 0.)),
    'L2': Link('L2', 1, 'sensor-B', 'controller-B', 0, 20,
               'synthetic-B', (0., 0.)),
}
history = {(l.id, l.version): l for l in links.values()}

@dataclass(frozen=True)
class Binding:
    object_id: str
    version: int
    view: str
    role: str

catalog = Binding('L1', 1, 'alignment-catalog', 'node')

def convert(binding, source, target, value):
    link = links[binding.object_id]
    if binding.version != link.version:
        return 'stale', None, ()
    if (source, target) != (link.source, link.target):
        return 'unresolved-direction-or-endpoint', None, ()
    if not link.lo <= value <= link.hi:
        return 'out-of-scope', None, ()
    return 'ok', value * 9 / 5 + 32, (link.root,)

assert catalog.role == 'node' and catalog.object_id == 'L1'
assert isinstance(links[catalog.object_id], Link)
assert dist(links['L1'].vector, links['L2'].vector) == 0
assert links['L1'].id != links['L2'].id
assert convert(catalog, 'sensor-A', 'controller-A', 25) == (
    'ok', 77., ('synthetic-A',))
assert convert(catalog, 'controller-A', 'sensor-A', 77)[0] == (
    'unresolved-direction-or-endpoint')
other = Binding('L2', 1, 'alignment-catalog', 'node')
assert convert(other, 'sensor-B', 'controller-B', 25)[0] == 'out-of-scope'
assert convert(other, 'sensor-A', 'controller-A', 10)[0] == (
    'unresolved-direction-or-endpoint')

# Typed inspection graph: the endpoint back-reference is not containment.
refs = {
    'assembly-A': [('contains', 'sensor-A'), ('contains', 'L1'),
                   ('contains', 'controller-A')],
    'sensor-A': [('references', 'assembly-A')],
    'L1': [('endpoint', 'sensor-A'), ('endpoint', 'controller-A')],
    'controller-A': [],
}

def inspect(root, budget):
    pending, seen, order = [root], set(), []
    while pending:
        item = pending.pop(0)
        if item in seen:
            continue
        if len(order) == budget:
            return order, tuple(dict.fromkeys(
                x for x in [item] + pending if x not in seen))
        seen.add(item)
        order.append(item)
        pending.extend(target for _, target in refs[item])
    return order, ()

assert inspect('assembly-A', 8) == (
    ['assembly-A', 'sensor-A', 'L1', 'controller-A'], ())
assert inspect('assembly-A', 1)[1] == ('sensor-A', 'L1', 'controller-A')

# A distinct method object packages the original link invocation.
@dataclass(frozen=True)
class Method:
    id: str
    version: int
    dependency: Binding
    admitted_inputs: tuple

method = Method('M1', 1, catalog, (0, 25, 50))
# Independently specified expected outputs for a finite synthetic suite.
expected = {0: 32., 25: 77., 50: 122.}
assert all(convert(catalog, 'sensor-A', 'controller-A', x)[1] == y
           for x, y in expected.items())

def invoke(method, value):
    if links[method.dependency.object_id].version != method.dependency.version:
        return 'stale', None, ()
    if value not in method.admitted_inputs:
        return 'outside-method-qualification', None, ()
    return convert(method.dependency, 'sensor-A', 'controller-A', value)

assert invoke(method, 25) == convert(catalog, 'sensor-A', 'controller-A', 25)
assert invoke(method, 10)[0] == 'outside-method-qualification'
assert len(set(invoke(method, 25)[2] + convert(
    catalog, 'sensor-A', 'controller-A', 25)[2])) == 1

# A changed calibration scope invalidates dependent role and method bindings.
links['L1'] = Link('L1', 2, 'sensor-A', 'controller-A', 0, 20,
                   'synthetic-A-revised', (0., 0.))
history[('L1', 2)] = links['L1']
assert invoke(method, 25)[0] == 'stale'
assert convert(catalog, 'sensor-A', 'controller-A', 25)[0] == 'stale'
assert convert(other, 'sensor-B', 'controller-B', 10)[0] == 'ok'
current = Binding('L1', 2, 'alignment-catalog', 'node')
assert convert(current, 'sensor-A', 'controller-A', 25)[0] == 'out-of-scope'
assert history[('L1', 1)].hi == 50
print('Role binding, bounded inspection, method scope and invalidation: PASS')
```

The fixture checks 19 assertion statements. The method interface is deliberately qualified only for three enumerated inputs; it does not generalize a finite test suite to a continuous domain. The synthetic link scope is supplied as an assumption, not established by measurements. The role binding is a view, not a duplicate link. The method object is a distinct derived identity with a pinned dependency. The fixture does not implement a general graph registry, CCC engine, learned encoder or complete CDE transaction.

## 7. Interpretation and developmental consequences

| Observation | Interpretation |
|---|---|
| L1 and L2 have equal coordinates | Encoding does not establish identity or applicability |
| L1 plays a catalog node role | Reification preserves original relationship semantics |
| Reverse invocation is unresolved | Directional qualification is not inherited |
| Inspection visits four objects | Cyclic references need not cause infinite inspection |
| Budget one leaves three objects pending | Partial expansion is not complete coverage |
| M1 returns the same evidence root as L1 | Encapsulation does not create independent evidence |
| L1 revision changes | Dependent bindings become stale; L2 remains usable |

A higher-level node may begin as a Space Holder for a relationship that is not yet mature. Its comparison interface, encoding and internal method can develop asynchronously. [SPEC-006](../specs/SPEC-006-Space-Holder-Lifecycle-and-In-Situ-Co-Growth.md) distinguishes structural existence from operational qualification. A new role may therefore be registered without being admitted to qualified execution.

A residual may motivate reification, expansion, contraction or specialization. For example, repeated disagreement among alignment alternatives may justify making their evidence structures independently addressable. Conversely, unused reified links may impose maintenance costs without improving decisions. [SPEC-007](../specs/SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md) motivates competing explanations, dependency-aware deltas and recovery. Restoring old content must not silently restore revoked or stale authority.

## 8. From role transformation to Organization Method Learning

The research target is not merely the ability to transform roles but the ability to learn when such transformations are useful. Candidate methods include deciding which links deserve independent identities, which subgraphs should be encapsulated, when to expand a composite, when to specialize a shared method and when to retire redundant views.

A candidate objective is expected task utility minus execution, maintenance and migration costs, subject to hard semantic, evidence and coverage constraints. Reification may improve reuse and diagnosis while increasing registry and invalidation costs. Contraction may reduce dispatch overhead while making diagnostic access more difficult. Neither transformation is intrinsically beneficial.

[CICWE-014](../papers/CICWE-014-Intelligence-Organization-Method-Learning-and-Growing-Hybrid-Intelligence.md) distinguishes computational, calling and organizational method learning. A learned choice among existing views is calling method learning; a persistent change to the available view organization is a candidate organizational transformation. Learning a general rule for proposing such changes is a further research objective. The fixture performs none of these learning operations automatically.

## 9. Testable hypotheses and competitive evaluation

| Hypothesis | Test and falsification condition |
|---|---|
| H1: selective reification improves reuse | Compare repeated alignment tasks with direct typed edges; reject if total cost rises without benefit |
| H2: selective expansion improves diagnosis | Compare localized and exhaustive inspection on injected faults; reject if required faults are missed |
| H3: scoped bindings preserve decisions | Compare transformed and original interfaces across direction, range and version cases; any unauthorized result falsifies conformance |
| H4: role-aware invalidation limits disruption | Compare dependency-scoped and global invalidation; reject if stale results escape or savings disappear |
| H5: learned transformation policies generalize | Train on one task family, qualify on another split and test on unseen families; reject if gains vanish after overhead |
| H6: encoding assists method discovery | Compare exact registry lookup and embedding-assisted retrieval at matched coverage; reject if rare qualified methods are lost |

Competitive baselines include flat typed records, ordinary property graphs with edge properties, reified graphs without embeddings, composite software interfaces, exhaustive traversal, and manually designed role policies. Match information access and evidence contracts. Measure decision accuracy, unresolved coverage, dispatch, memory, update cost, diagnostic latency and worst-case behavior. Separate training, admission and untouched test episodes. A flat registry can reproduce every result of the present fixture; no superiority is established.

## 10. Explicit residuals and Relay invitation

Open work includes canonical UTN integration, Subject-SOS-compatible view construction, automated role discovery, learned cross-granularity encoding, dependency cycles, distributed consistency, multi-endpoint relations, recursive method invocation and cost-aware transformation learning. Evidence independence requires more than distinct root labels. Full CDE recovery, actual CCC computations and empirical evaluation remain pending.

A practical Relay should first implement typed view bindings over an existing graph store, then compare reification and direct edges on a small reproducible workload. Introduce dependency changes and ambiguous endpoints before adding learned retrieval. Only after conformance should a candidate learner propose transformations. Publish failed transformations, resource overhead and unvisited obligations alongside successful examples.

## 11. Conclusion

Recursive Node–Link Role Transformation offers a candidate way to organize intelligence at multiple granularities without conflating identity, geometry, role and authority. A link may become a node in another view; a node may expose a network; a method may become a callable relationship evaluator. These transformations are meaningful only under explicit contracts and qualification. Their selection and evolution may become an important branch of Intelligence Organization Method Learning.

> Preserve identity across views. Transform roles under explicit semantics. Qualify each exposed capability. Learn when transformation is worth its cost.
