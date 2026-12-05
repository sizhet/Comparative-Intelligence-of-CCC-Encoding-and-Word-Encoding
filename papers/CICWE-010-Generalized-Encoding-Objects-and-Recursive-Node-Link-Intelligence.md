# CICWE-010 — Generalized Encoding Objects and Recursive Node–Link Intelligence

## Comparative Intelligence of CCC Encoding and Word Encoding

*From Elementary Encoded Units to Recursively Organized Objects, Relationships, and Methods*

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Specification-first research proposal; empirical validation pending  
**License:** Apache-2.0

## Abstract

This paper extends the Encoding–Node–Link architecture of CICWE beyond elementary words and concepts. A generalized encoding object is an identifiable computational subject that exposes one or more qualified representations while retaining access to native structures, relationships, evidence, and methods. Composite objects, native links, method units, and organized intelligence units may themselves become encoding objects. Their internal intelligence may contain further nodes and links, giving rise to recursive organization without requiring recursive expansion during every invocation. The framework separates identity from representation, containment from reference, geometric proximity from operational qualification, and structural recursion from runtime recursion. It combines task-scoped metric alignment, explicit dependency tracking, bounded invocation, Space Holder First, and residual-driven co-growth. An executable fixture illustrates composite localization, link reification, selective invalidation, and bounded traversal. Comparative experiments and falsification criteria are proposed; neither universal encodability nor performance superiority is asserted.

**Keywords:** Generalized Encoding Object; Recursive Node–Link Intelligence; CCC Encoding; UTN; Differential Tree; Multi-Plane Intelligence; Space Holder First; Method Learning; CDE.

![Fig-009-Generalized-Encoding-Objects-and-Recursive-Node-Link-Roles.png](../figures/Fig-009-Generalized-Encoding-Objects-and-Recursive-Node-Link-Roles.png)

## 1. Introduction

[CICWE-001](CICWE-001-Introduction-and-Research-Framework.md) establishes the representation, structure, development, and organization levels of comparative intelligence. [CICWE-005](CICWE-005-CCC-Encoding-and-Per-Node-Intelligence.md) and [CICWE-007](CICWE-007-Native-Link-Intelligence-and-Metric-Alignment.md) distinguish native node and link intelligence from their Euclidean interfaces. [CICWE-008](CICWE-008-Encoding-Node-Link-Multi-Plane-Intelligence.md) integrates these resources into complementary computational planes. [CICWE-009](CICWE-009-Space-Holder-First-and-In-Situ-Intelligence-Co-Growth.md) investigates their asynchronous development.

The next question is whether the unit being encoded must remain elementary. A method, for example, may have a task signature, an internal calling graph, a validation history, and relationships to competing methods. It may nevertheless be useful to locate that method through a compact Euclidean representation. Similarly, an alignment between two objects may acquire its own evidence, alternatives, and local computational methods. Such an alignment can itself become a subject of comparison.

> A structure may be treated as a node at one computational granularity while exposing a network of nodes and links at another.

This is a proposal for compositional access to intelligence, not a claim that every object possesses an intrinsic vector or that every relation should be materialized as a separate entity.

## 2. Generalized Encoding Objects

A generalized encoding object (GEO) is a logical subject with stable identity and a declared interface to native intelligence. The term is descriptive and does not establish a new universal data type.

| Object family | Candidate encoded aspect | Native intelligence retained |
|---|---|---|
| Word or concept | Semantic or CCC proximity | Definitions, perspectives, evidence |
| Composite object | Task-relevant structural profile | Components, constraints, internal relations |
| Native link | Alignment or relationship profile | Endpoints, direction, evidence, comparison methods |
| Method unit | Applicability or behavioral profile | Preconditions, procedure, effects, counterexamples |
| Organized intelligence unit | Capability and resource profile | Calling graph, allocation policy, validation |

A candidate record is

$$G=(id,kind,v,I,N,L,E,D,Q,R),$$

where $I$ denotes interfaces, $N$ and $L$ denote native node and link resources, $E$ denotes available encodings, $D$ denotes versioned dependencies, $Q$ denotes qualification records, and $R$ denotes explicit residuals. The record may reference shared resources rather than owning copies of them. A generalized object can exist without a qualified encoding.

The Universal Type and Name (UTN) research direction motivates stable typed addressability. A candidate implementation may use a UTN-compatible registry, but this paper does not redefine the canonical UTN schema. Identity must not be inferred solely from coordinates: distinct objects may collide in an embedding, and the same object may have multiple representations across perspectives or versions.

## 3. Recursive Node–Link Organization

A composite object can expose an internal graph $H_G=(V_G,A_G)$, where vertices reference objects and edges reference native relationships. An external caller may treat $G$ as a single node under a declared contract. An internal caller may address a component or relationship directly. Neither view is intrinsically more intelligent; each serves different tasks and costs.

```mermaid
flowchart TD
    E[Qualified encoding interface] --> G[Composite object identity]
    G --> N1[Native node A]
    G --> N2[Native node B]
    G --> L[Native link object]
    L --> M[Alignment method]
    L --> Q[Evidence and qualification]
    N1 --> S[Local differential structure]
    M -. optional encoding .-> ME[Method representation]
```

The diagram describes logical access, not a compulsory execution order. A link may refer back to its endpoints without owning them. Shared methods may be referenced by many objects. Consequently, the full native structure is generally a graph rather than a tree. A Differential Tree remains a particular organization of distinctions; recursive object composition must not replace the Subject-SOS role semantics discussed in [CICWE-006](CICWE-006-Node-Hierarchical-Differential-Tree-Intelligence.md).

Containment, dependency, invocation, and semantic reference must be typed separately. A containment hierarchy can be constrained to be acyclic while semantic references permit cycles. Invocation cycles require a declared termination strategy, such as a bounded budget, a decreasing measure, or a justified fixed-point computation. A visited set alone is insufficient for algorithms whose valid semantics require revisiting a state.

## 4. Links as First-Class Encoding Objects

Reifying a relationship means assigning it an identity and an interface so that it can be inspected, compared, revised, and invoked. For example, an alignment between a temperature sensor and a controller may include a unit conversion, calibration conditions, uncertainty, and a method for detecting stale calibration. A second alignment may serve a different operating range. The two alignments can be compared as objects without identifying them with either endpoint.

Reification is selective. A transient adjacency need not acquire an independent lifecycle. Persistent, costly, contested, reusable, or safety-relevant relationships are candidate subjects for reification. Sparse storage and on-demand evaluation remain competitive alternatives to full pairwise materialization.

Two-Ways CCC motivates evaluating both directions of a relationship under their respective contracts. A conversion or transfer qualified from A to B does not automatically qualify the reverse operation. A symmetric Euclidean distance cannot by itself express such directionality. Links between link objects are possible, but they must have explicit semantics rather than being generated merely because recursion is available.

## 5. Metric Alignment Across Object Families and Granularities

For a perspective $p$ and a versioned encoding map $e_p$, define a geometric distance

$$d^E_p(a,b)=\|e_p(a)-e_p(b)\|_2.$$

A native comparison $c_{p,t}(a,b)$ may instead be a task-conditioned score, directional qualification, or structured response. It is not necessarily a mathematical metric. Where a calibrated mapping $h_{p,t}$ exists and the native quantity is scalar and comparable, an encoding residual may be defined as

$$r_{p,t}(a,b)=c_{p,t}(a,b)-h_{p,t}(d^E_p(a,b)).$$

Otherwise the residual should be represented as a typed discrepancy or an unresolved comparison, not an invented scalar. A projection that preserves component similarity need not preserve composite behavior. Two methods with similar signatures can have incompatible preconditions; two devices with similar components can differ because of their wiring.

Cross-family comparison requires a declared common task and measurement contract. A word and a method may both be relevant to a query without sharing a meaningful native metric. Cross-granularity comparison similarly requires a mapping between the aggregate and component-level semantics. The aggregate may be a lossy summary, not an invertible representation. Evidence lineage must survive aggregation so that a component observation and its derived composite summary are not counted as independent observations.

## 6. Selective Expansion and Bounded Invocation

The generalized object interface supports several possible routes: direct native invocation, encoding-assisted candidate discovery, link-mediated qualification, and selective internal expansion. A caller should choose a route according to the task, uncertainty, cost, and available guarantees. Geometry is optional; exact typed lookup or a mature native index may be preferable.

A candidate invocation request contains object identity, operation, perspective, task scope, expected version, budget, and required qualification. A response includes result or explicit unknown, consumed resources, evidence references, coverage, and residuals. Budget exhaustion must not silently become a negative answer. If a composite result requires all components, partial traversal cannot certify it without an admissible bound or other justified guarantee.

Recursive access introduces costs beyond native comparisons: graph traversal, serialization, dispatch, caching, validation, and dependency maintenance. Memoization may reduce repeated work only when cache keys preserve relevant versions, context, and operation semantics. Shared subgraphs should not be expanded repeatedly simply because multiple parents reference them.

## 7. Space Holder First and Recursive Co-Growth

A composite object may begin with a stable identity, a provisional interface, and unresolved component roles. Its internal structure may grow through practice rather than being fully specified before registration. A native link can likewise begin as a holder for an unqualified alignment. Missing contents remain unknown, not zero or false.

Growth may proceed at different granularities. A component can acquire a new distinction without changing the composite interface; a composite can learn a new coordination method without rewriting its components. If a change affects a declared dependency, the corresponding qualification must be reconsidered. Unrelated qualifications should remain intact when their dependency scope is demonstrably unaffected.

A candidate CDE-inspired transaction records a proposed delta, affected identities, dependency closure, validation requirements, and rollback information. The transaction may create a branch, revise an alignment, promote a method, or retire a redundant holder. Qualification is task- and version-specific. Rollback must restore coherent references and qualification state, not merely old coordinates.

## 8. Method Objects and Intelligence Organization Method Learning

A method can be a generalized encoding object with a task signature, preconditions, procedure, resource profile, observed outcomes, and explicit counterexamples. Encoding may help discover candidate methods, while native invocation and link intelligence determine applicability. A method representation is not executable code and similarity is not a proof of transferability.

A local method may become a shared resource when evidence supports broader applicability. Conversely, a shared method may be specialized to a node or link when residuals expose a local distinction. Promotion and specialization should retain provenance, version history, and the scope of validation.

Intelligence Organization Method Learning extends this idea to policies governing when to encapsulate a subgraph, when to expose internal components, when to reify a link, and when to allocate computation to an encoding, node, or link plane. These policies can themselves be represented as method objects. This does not require an infinite hierarchy of meta-methods: an implementation may fix a bounded control layer and evolve only selected policies.

## 9. Bottom-Up Illustrative Fixture

The following standard-library Python fixture demonstrates a deliberately small subset of the proposal. Two composite objects have identical encoding coordinates but different native compatibility. A link is independently addressable. Version-scoped qualification becomes stale after a relevant change, while an unrelated record remains qualified. Bounded traversal terminates on cyclic references. The fixture is not a CCC engine or a learned embedding model.

```python
from math import dist

objects = {
    'A': {'kind': 'composite', 'vector': (0., 0.), 'v': 1,
          'refs': ['sensor', 'alignment']},
    'B': {'kind': 'composite', 'vector': (0., 0.), 'v': 1,
          'refs': ['other']},
    'sensor': {'kind': 'node', 'unit': 'C', 'v': 1, 'refs': []},
    'other': {'kind': 'node', 'unit': 'V', 'v': 1, 'refs': []},
    'alignment': {'kind': 'link', 'v': 1, 'refs': ['sensor', 'A']},
}


def qualified(record):
    return all(objects[k]['v'] == v for k, v in record.items())


def traverse(root, budget):
    pending, seen, order = [root], set(), []
    while pending and len(order) < budget:
        key = pending.pop(0)
        if key in seen:
            continue
        seen.add(key)
        order.append(key)
        pending.extend(objects[key]['refs'])
    complete = all(key in seen for key in pending)
    return order, complete


assert dist(objects['A']['vector'], objects['B']['vector']) == 0
assert objects['sensor']['unit'] != objects['other']['unit']
assert objects['alignment']['kind'] == 'link'
assert traverse('A', 10) == (['A', 'sensor', 'alignment'], True)
assert traverse('A', 1) == (['A'], False)
q_a, q_b = {'sensor': 1, 'alignment': 1}, {'other': 1}
assert qualified(q_a) and qualified(q_b)
objects['sensor']['v'] += 1
assert not qualified(q_a) and qualified(q_b)
print('Seven fixture assertions passed.')
```

The dependency records are manually declared and the graph is tiny. The fixture does not establish automatic dependency discovery, semantic compatibility, scalability, or the superiority of recursive organization. The traversal implements reachability, not general recursive method execution.

## 10. Comparative Experimental Design

| Baseline | Main comparison |
|---|---|
| Flat vector retrieval | Candidate recall and native qualification errors |
| Flat native object registry | Addressing and dispatch overhead |
| Conventional property graph | Relationship reification and traversal cost |
| Hierarchical composite objects | Selective expansion and reuse |
| Lazy graph construction | Growth and maintenance costs |
| Recursive E–N–L with learned routing | Incremental value of organizational learning |

Use identical task contracts, source evidence, and candidate pools wherever possible. Include compositional queries, directional transfer tasks, version changes, shared subgraphs, long-tail objects, and adversarial geometric collisions. Separate training and held-out tasks for learned policies. Measure task success, candidate recall, false qualification, abstention, latency distributions, memory, update cost, and evidence coverage. Report preprocessing and maintenance costs as well as query costs. Ablate reification, recursion, encoding, and learned routing independently. A conventional graph or composite implementation may realize the same capabilities at lower cost; that outcome must be reported rather than reclassified as a success for CICWE.

## 11. Testable Hypotheses and Falsification

| ID | Hypothesis | Falsification criterion within declared workload |
|---|---|---|
| H10-01 | Native drilldown reduces false qualification after geometric retrieval. | No improvement at matched recall and comparable budget. |
| H10-02 | Selective expansion reduces total task cost for compositional queries. | Equal or higher total cost than flat or hierarchical baselines at matched quality. |
| H10-03 | Selective link reification improves reuse of alignment methods. | No measurable reuse benefit after maintenance cost is included. |
| H10-04 | Dependency-scoped co-growth reduces unnecessary revalidation. | Stale results increase or revalidation cost does not decrease. |
| H10-05 | Generalized method encoding improves candidate discovery. | Held-out candidate recall or downstream task success fails to improve at matched budget. |
| H10-06 | Learned organization policies outperform fixed policies on changing workloads. | No held-out benefit after learning and adaptation costs are included. |

Thresholds, workloads, repetitions, and uncertainty reporting should be fixed before confirmatory experiments. These hypotheses are conditional and independently falsifiable; failure of one does not establish or refute the others.

## 12. Candidate Conformance Contracts

| ID | Proposed check |
|---|---|
| C10-01 | Identity remains distinct from coordinates. |
| C10-02 | Encoding carries perspective and version. |
| C10-03 | Containment, reference, dependency, and invocation edges are typed. |
| C10-04 | Link reification preserves endpoint identity and direction. |
| C10-05 | Cross-family comparisons require declared alignment. |
| C10-06 | Unknown values are not interpreted as zero or negative evidence. |
| C10-07 | Recursive invocation has explicit termination or budget semantics. |
| C10-08 | Incomplete expansion cannot silently certify a complete result. |
| C10-09 | Evidence lineage survives aggregation. |
| C10-10 | Dependent qualifications are invalidated on relevant version changes. |
| C10-11 | Shared resources retain provenance during promotion and specialization. |
| C10-12 | Structural deltas support coherent rollback or declared recovery. |

These are proposed checks, not completed conformance tests. The fixture exercises only selected aspects of C10-01, C10-04, C10-07, C10-08, and C10-10.

## 13. MVP Roadmap and Open Residuals

Phase 1 establishes typed identities, native references, explicit unknowns, and a small registry with deterministic fixtures. Phase 2 adds perspective-specific encodings, selective expansion, link qualification, and competitive flat and graph baselines. Phase 3 adds versioned dependencies, incremental updates, evidence lineage, and reversible candidate deltas. Phase 4 investigates learned routing and organizational policy evolution on held-out changing workloads. Each phase should have an independently reproducible exit criterion before the next is treated as validated.

Open residuals include how to choose object boundaries, how to encode behavior without hiding critical preconditions, how to detect semantic changes in shared methods, how to allocate budgets across nested calls, and when recursive organization becomes more costly than a flat representation. The possibility of multiple perspectives over the same subgraph raises additional questions about identity reconciliation and evidence duplication. Automatic discovery of useful encapsulation boundaries is a research question, not an assumed capability.

## 14. Relationship to the SI Research Program

MSCWEA motivates Euclidean interfaces for native CCC metric structures. LMSI motivates language-mediated access and Language Scaling. MES-SI motivates independently evolving organizational planes; MET and DGML-IFL motivate method evolution, transfer, and counterexample-driven localization. CDE motivates constrained and reversible structural changes. CICWE-010 brings these directions together at the level of generalized objects and recursive access, without asserting that their interfaces have already been implemented or proven compatible.

Relevant preceding papers include [CICWE-002](CICWE-002-Shared-Euclidean-Representation-and-Distinct-Intelligence.md), [CICWE-003](CICWE-003-LLM-Word-Encoding-and-Distributed-Transformation-Intelligence.md), and [CICWE-004](CICWE-004-Word-Nodes-Connection-Folding-and-Language-Mediated-Intelligence.md). The analogy to LLM representations remains comparative: a learned token representation is not necessarily an independently callable native object, and contextual transformations do not imply explicit recursive link records.

## 15. Conclusion

Generalized encoding objects extend the unit of representation from elementary concepts to composite structures, relationships, methods, and organized intelligence units. Recursive Node–Link Intelligence proposes that these objects expose native intelligence at multiple granularities while preserving identity, evidence, qualification, and bounded access. The architecture is valuable only where the additional organization yields measurable benefits relative to simpler alternatives. Its central research direction is not unlimited recursion, but learning which structures should be encapsulated, exposed, linked, invoked, and allowed to grow under explicit computational contracts.
