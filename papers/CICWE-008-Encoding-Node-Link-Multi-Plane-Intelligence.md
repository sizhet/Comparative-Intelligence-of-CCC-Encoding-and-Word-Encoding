# CICWE-008 — Encoding–Node–Link Multi-Plane Intelligence

## Comparative Intelligence of CCC Encoding and Word Encoding

*Complementary Computational Planes, Cross-Plane Residuals, and Learnable Functional Organization*

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Specification-first research proposal; empirical validation pending  
**License:** Apache-2.0

## Abstract

CICWE investigates the distinct intelligence accessible through CCC encoding and learned word encoding despite their shared Euclidean computational interface. The preceding papers examine distributed transformations, connection folding, individually addressable node intelligence, hierarchical differential trees, and native link intelligence. This paper integrates these perspectives into a candidate Encoding–Node–Link Multi-Plane Intelligence architecture. Encoding provides economical geometric operations; nodes expose local distinctions and callable methods; links expose relationship-specific alignment, evidence, and directional qualification. These are logical computational loci rather than mandatory physical layers. A caller coordinates task-dependent invocation, evidence integration, and controlled redistribution of responsibilities. Cross-plane residuals are treated as diagnostic signals rather than automatic evidence of error. The architecture permits provisional space holders, heterogeneous local growth, and selective materialization of relationships. It also distinguishes native computational loci from the organizational planes introduced in MES-SI RP-001. A deterministic fixture illustrates geometric candidate omission, native recovery, directional qualification, unknown evidence, and version-dependent invalidation. The research objective is to determine when explicit multi-plane organization provides useful computational and developmental advantages over competitive alternatives, and whether the organization itself can become an object of Method Learning.

**Keywords:** CCC Encoding; Multi-Plane Intelligence; Node Intelligence; Link Intelligence; Differential Tree; Metric Alignment; Two-Ways CCC; Cross-Plane Residual; Space Holder First; Method Learning; CDE.

![Fig-007-Encoding-Node-Link-Multi-Plane-Architecture.png](../figures/Fig-007-Encoding-Node-Link-Multi-Plane-Architecture.png)

## 1. Introduction

A vector representation makes many numerical operations inexpensive and reusable. It does not necessarily expose the evidence, definitions, and task-dependent relationships underlying those operations. Conversely, explicit native computation can preserve distinctions that are difficult to recover from coordinates, but exhaustive invocation of native structures can be costly. The relevant engineering question is therefore not which representation should replace the other, but how their computational capabilities can cooperate.

CICWE-002 separates geometric, semantic, evidential, operational, and developmental equivalence. CICWE-003 and CICWE-004 examine the distributed and folded intelligence accessible through language models. CICWE-005 through CICWE-007 investigate complementary explicit computational loci. The present paper integrates these results without claiming that the proposed architecture is already implemented or that Transformer intelligence can be decomposed into identical components.

> The intelligence of a multi-plane system depends not only on the intelligence available within its planes, but also on the methods by which their capabilities are selected, combined, verified, and revised.

## 2. What Constitutes a Plane?

A plane is a logical organization of computational resources with declared representation, operations, scope, and interfaces. It need not be a geometric dimension, a physical processor, a separate database, or a strictly independent source of evidence. Several planes may share storage, methods, and observations.

| Locus | Primary accessible intelligence | Typical limitation |
|---|---|---|
| Encoding (E) | Numerical comparison, neighborhood retrieval, approximate localization | Folding, distortion, stale projections |
| Node (N) | Local distinctions, Subject-SOS roles, perspectives, differential trees, callable methods | Local knowledge may not establish cross-node comparability |
| Link (L) | Metric alignment, relational computation, directional qualification, evidence | Sparse coverage, maintenance cost, dependency on endpoints |
| Caller (C) | Task contracts, resource allocation, invocation and decision control | Policy errors, incomplete coverage, coordination overhead |

The caller is a coordinating locus, not necessarily a fourth peer representation plane. It may be centralized, distributed, or embedded within a node or link. The E–N–L distinction is functional, not a prescription for deployment.

A native node can contain its own local encoding; a link can use a shared alignment method; an encoding service can call native computation to refresh a projection. Such nesting does not invalidate the distinction if responsibility and authority remain explicit.

## 3. Candidate State and Interface Model

Let a system snapshot be represented by

$$S_t=(E_t,N_t,L_t,O_t,\pi_t),$$

where $O_t$ denotes optional organizational structures and $\pi_t$ a caller policy. This notation is proposed for CICWE and does not replace existing CCC or UTN definitions.

For stable node identity $u$, perspective $p$, and version $v$, the encoding interface may expose $z_{u,p,v}\in\mathbb R^d$. The native node exposes a role-qualified differential structure $T_{u,p,v}$ and methods. The link between $u$ and $w$ exposes a relationship contract $R_{u,w}^{p,v}$, including alignment, direction, dependencies and evidence. A missing link is not a zero-valued relationship.

A task contract $q$ declares the requested operation, perspective, direction, tolerance, coverage requirement, evidence requirements, and resource budget. A response should identify its producer, snapshot, scope, value or interval, qualification status, evidence lineage, unresolved distinctions, and measured cost. These fields allow a caller to distinguish a candidate suggestion from a certified result.

The authority for each field must be declared. A derived geometric projection must not silently overwrite native evidence. Conversely, a native observation does not automatically invalidate a useful projection outside its stated task scope.

## 4. Multi-Plane Computation and Invocation

A useful initial workflow is geometric localization followed by native node inspection and link qualification. This is a candidate policy, not a mandatory pipeline.

```mermaid
flowchart TD
    C[Caller: task and budget] --> E[Encoding plane]
    C --> N[Native node plane]
    C --> L[Native link plane]
    E --> R[Responses and residuals]
    N --> R
    L --> R
    R --> C
    N -. alignment request .-> L
    L -. refinement request .-> N
    N -. versioned projection update .-> E
    L -. relationship residual .-> E
```

Alternative calling paths include native-first evaluation when a hard constraint is decisive, link-first evaluation when a previously qualified relationship is available, and parallel invocation when latency dominates. A caller can also stop with an explicitly approximate result or abstain when the required evidence cannot be obtained.

A top-k geometric shortlist is not a completeness certificate. Certified termination requires a task-specific guarantee, such as a sound upper bound on unvisited competitors, or exhaustive coverage of the declared population. An approximate result must expose its coverage limitations. A missing response is unknown, not negative evidence.

### 4.1 Two-Ways CCC

A link may support both directions of a comparison or transfer. The direction must remain part of the contract. Even if the Euclidean distance is symmetric, qualification for transferring a method from A to B need not equal qualification from B to A. A directional score should not be called a mathematical metric unless the metric axioms hold. Forward and reverse computations may share evidence without constituting independent corroboration.

### 4.2 Granularity and selective invocation

The caller can request a coarse distinction first, refine a particular differential-tree branch, or invoke a relationship-specific method. The Subject-SOS role semantics must be preserved independently of refinement depth. A shallow branch can contain a mature method; a deep branch can remain provisional. Alignment need not require tree isomorphism.

## 5. Cross-Plane Residuals and Evidence

For comparable scalar quantities under a declared calibration $g_p$, a geometric residual can be written as

$$r_E(u,w,p)=d_{native}(u,w,p)-g_p(\|z_u-z_w\|_2).$$

This expression is meaningful only when the quantities have aligned semantics and units. Otherwise the residual should be represented as an unresolved alignment condition, not a fabricated number.

| Residual | Diagnostic question | Candidate response |
|---|---|---|
| Encoding | Does geometry omit a task-relevant distinction? | Native drilldown, calibration or re-encoding |
| Node | Is a local distinction missing, stale or too coarse? | Refine a branch or acquire evidence |
| Link | Is alignment or directional qualification unresolved? | Revise mapping or invoke a specialist |
| Organizational | Did routing miss a useful resource? | Probe alternative calling paths |
| Evidential | Are sources dependent, conflicting or incomplete? | Trace lineage and seek discriminating evidence |

Residuals can propagate in both directions. A link discrepancy may expose an inadequate node definition; a node update may invalidate a link; repeated geometric omissions may motivate an organizational index rather than a global re-encoding. No residual alone establishes which component is wrong.

Evidence integration must preserve root observations and dependencies. A native measurement, its vector projection, and a model-generated description derived from it are not three independent observations. Confidence aggregation must respect shared lineage, calibration and task scope. Unresolved conflicts remain explicit.

## 6. Relationship to Multi-Plane Organizational Intelligence

MES-SI RP-001 distinguishes Native Object Intelligence, Organizational Plane Intelligence and Cross-Plane Intelligence. CICWE's E–N–L decomposition is complementary, not identical. A native link may carry authoritative relationship-specific semantics; an organizational edge may merely route calls. An encoding may be a derived organizational projection or part of a native computation, depending on its contract.

Fourier transformation illustrates revelation by transformation; Mountain-Echo Search illustrates localization by reorganization; CDS analysis illustrates alternative evidence and cross-plane falsification. These are motivating patterns, not mathematically equivalent mechanisms.

The shared principle is **Semantic Coupling, Algorithmic Decoupling**. An organizational plane may replace a chain with a group or differential tree without rewriting native comparison methods, provided the semantic contract remains satisfied. Organizational membership in the same perspective does not establish equal metric values. Derived transformations do not create independent observations.

A future implementation can place a Mountain-Echo routing structure over nodes, links, or both. The routing structure determines which resources are activated; the native resources retain their declared evaluation semantics. The response interface is the point at which their results are collected and qualified.

## 7. Space Holder First and In-Situ Co-Growth

An initial system need not possess complete node trees, mature alignments, or globally optimized coordinates. A provisional identity and a declared space holder can support subsequent development without pretending that missing knowledge already exists.

$$ (E_t,N_t,L_t,O_t)\xrightarrow{\Delta,\;validation}(E_{t+1},N_{t+1},L_{t+1},O_{t+1}). $$

A candidate lifecycle is: registered space holder, candidate computation, qualified computation, revision or suspension, and retirement. Qualification is scoped to a task, perspective, evidence set and version; it is not a universal maturity label.

Growth can be asynchronous. A node may refine a local tree while the encoding remains usable for coarse retrieval. A link may gain a new directional method without requiring global coordinate changes. Dependency tracking must nevertheless identify which prior results have become stale. A changed node version does not require indiscriminate invalidation of unrelated links; it requires checking their declared dependencies.

Constrained Delta Evolution (CDE) motivates staging changes, checking invariants, comparing candidate states, and committing or rolling back under declared authority. A rollback must restore a coherent snapshot or explicitly expose unresolved dependencies. This paper does not prescribe a distributed transaction protocol.

## 8. Functional Redistribution and Method Learning

The initial allocation of responsibilities is not permanent. Repeated successful local comparisons may motivate a shared method. Repeated expensive alignment may motivate a cached link. Repeated failures of a geometric shortlist may motivate an alternative organizational plane. A mature shared method may later be specialized for a difficult node or relationship.

Let $\pi(q,S,b)$ select an invocation policy under budget $b$. A candidate optimization objective is expected task loss plus weighted lifecycle costs, subject to correctness, evidence and authorization constraints:

$$J(\pi)=\mathbb E[\ell(q,\hat y)+\lambda C_{run}+\mu C_{maint}+\nu C_{transition}].$$

The weights and units must be declared. Hard safety or correctness constraints cannot be traded away merely by adjusting weights. Evaluation must include construction, validation, memory and coordination costs, not just query latency.

Intelligence Organization Method Learning investigates how such policies are acquired and revised. MET motivates method evolution and transfer; DGML-IFL motivates counterexample-driven localization of policy failures. A failed route should be recorded with its conditions rather than generalized into a permanent rejection of the plane.

## 9. Bottom-Up Illustrative Fixture

The following synthetic Python fixture models a task requiring a target machine to accept a source method under a minimum capacity constraint. Geometry ranks a near but incompatible candidate first. Native inspection and link qualification recover a farther compatible candidate. The fixture is deliberately small; it is not a CCC engine, learned encoder, or performance benchmark.

```python
from math import isclose

nodes = {
    'source': {'z': 0.0, 'kg': 100, 'mode': 'continuous', 'v': 1},
    'near': {'z': 0.1, 'kg': 120, 'mode': 'peak', 'v': 1},
    'far': {'z': 0.4, 'kg': 110, 'mode': 'continuous', 'v': 1},
    'unknown': {'z': 0.2, 'kg': None, 'mode': 'continuous', 'v': 1},
}

def qualify(a, b):
    x, y = nodes[a], nodes[b]
    if x['kg'] is None or y['kg'] is None:
        return 'unknown'
    if x['mode'] != y['mode']:
        return 'rejected'
    return 'qualified' if y['kg'] >= x['kg'] else 'rejected'

rank = sorted((n for n in nodes if n != 'source'),
              key=lambda n: abs(nodes[n]['z'] - nodes['source']['z']))
shortlist = rank[:1]
assert shortlist == ['near']
assert qualify('source', shortlist[0]) == 'rejected'
assert qualify('source', 'unknown') == 'unknown'
qualified = [n for n in rank if qualify('source', n) == 'qualified']
assert qualified == ['far']
assert qualify('far', 'source') == 'rejected'
assert isclose(abs(nodes['far']['z'] - nodes['source']['z']), 0.4)

# A relationship cache depends on both endpoint versions.
cache = {'pair': ('source', 'far'), 'versions': (1, 1),
         'result': qualify('source', 'far')}
nodes['far']['kg'] = 90
nodes['far']['v'] += 1
current = tuple(nodes[n]['v'] for n in cache['pair'])
assert current != cache['versions']
assert qualify(*cache['pair']) == 'rejected'
print('rank:', rank, 'initial qualified:', qualified,
      'unresolved:', ['unknown'], 'cache stale:', current != cache['versions'])
```

The fixture demonstrates eight assertions concerning routing, qualification, direction, unknown evidence and revision. It does not establish that the recovered candidate is globally optimal: an unresolved candidate remains. The capacity rule is a simplified synthetic relationship, not a real machine safety assessment. The fallback scans all candidates; its extra work must be counted. A native-only scan would recover the same result without the geometric stage, making it an essential baseline.

## 10. Comparative Experimental Design

Use matched task populations, observation access, resource budgets and evaluation contracts. Separate policy-development tasks from held-out evaluation tasks. Report repeated runs where stochastic methods are used.

| Baseline / variant | Purpose |
|---|---|
| B0: encoding-only retrieval | Measure geometric localization and omission |
| B1: native exhaustive evaluation | Reference for known finite population, where feasible |
| B2: encoding plus fixed native reranking | Isolate benefits of explicit qualification |
| B3: shared on-demand alignment without persistent links | Measure the value of materialization |
| B4: competitive learned retrieval or routing | Compare against learned organization |
| P: adaptive E–N–L with optional organizational planes | Evaluate policy learning and controlled growth |

Include stationary workloads, distribution shift, heterogeneous perspectives, sparse observations, repeated queries and version updates. Ablate each plane and policy mechanism separately. Report precision, recall, abstention, coverage, calibration, latency, work, memory, maintenance, and stale-result rates. Measure the cost of constructing and validating the system over a declared horizon. No baseline should be denied evidence available to the proposed system unless the evidence-access difference is explicitly the experimental variable.

## 11. Testable Hypotheses and Falsification

| ID | Hypothesis | Falsification condition within declared scope |
|---|---|---|
| H-008-01 | Native qualification reduces task-relevant geometric errors | No improvement at matched coverage and budget |
| H-008-02 | Selective native invocation reduces work relative to exhaustive evaluation | Equivalent quality requires equal or greater lifecycle cost |
| H-008-03 | Persistent links benefit recurring heterogeneous comparisons | On-demand alignment matches quality at lower total cost |
| H-008-04 | Residual-guided localization improves repair efficiency | Random or fixed repair policy performs as well under matched resources |
| H-008-05 | Dependency-aware co-growth reduces stale decisions | No reduction relative to a competitive invalidation baseline |
| H-008-06 | Learned responsibility allocation improves held-out task utility | Fixed or learned baseline matches or exceeds utility after learning costs |

These hypotheses require preregistered thresholds, workloads, uncertainty reporting and a declared evaluation horizon. Failure may be localized to a workload or policy rather than the entire architecture. A negative result should remain available for subsequent Relay.

## 12. Candidate Conformance Contracts

The following are proposed checks, not completed certification tests.

| ID | Required behavior |
|---|---|
| MP-01 | Stable identities remain distinguishable from coordinates. |
| MP-02 | Every response declares perspective, task scope and version. |
| MP-03 | Derived projections cannot silently replace authoritative evidence. |
| MP-04 | Missing nodes, links and responses remain distinguishable from negative results. |
| MP-05 | Directional qualification is preserved through invocation and caching. |
| MP-06 | Numeric residuals require comparable semantics and units. |
| MP-07 | Evidence lineage prevents duplicate independent-evidence claims. |
| MP-08 | Approximate termination is distinguished from certified termination. |
| MP-09 | Dependency changes invalidate or requalify affected results. |
| MP-10 | Candidate structural deltas require validation and authorized commitment. |
| MP-11 | Plane replacement preserves declared native semantics or explicitly revises the contract. |
| MP-12 | Policy comparisons include construction, execution, maintenance and transition costs. |

## 13. MVP Roadmap and Open Residuals

Begin with stable identities, a fixed encoding, small node trees and explicit sparse link contracts. Establish deterministic conformance fixtures before adaptive runtime. Next compare fixed invocation policies and on-demand versus persistent alignment. Introduce versioned updates and residual localization only after the baseline behavior is reproducible. Finally evaluate learned policy selection and controlled redistribution on held-out tasks.

Important open residuals include the economics of sparse versus dense links, calibration across heterogeneous perspectives, completeness bounds for approximate routing, concurrent evolution and rollback, and transfer of learned policies across domains. A further question is whether language-mediated methods can propose useful alignment or organizational changes while native verification retains authority. LLM proposals must remain candidates until their contracts are checked.

The architecture may fail to justify its coordination overhead on simple homogeneous tasks. It may also become difficult to maintain when dependencies are highly dynamic. These are legitimate research outcomes, not reasons to conceal unfavorable comparisons.

## 14. Relationship to the Research Program

- [CICWE-001 — Introduction and Research Framework](CICWE-001-Introduction-and-Research-Framework.md)
- [CICWE-002 — Shared Euclidean Representation and Distinct Intelligence](CICWE-002-Shared-Euclidean-Representation-and-Distinct-Intelligence.md)
- [CICWE-003 — LLM Word Encoding and Distributed Transformation Intelligence](CICWE-003-LLM-Word-Encoding-and-Distributed-Transformation-Intelligence.md)
- [CICWE-004 — Word Nodes, Connection Folding and Language-Mediated Intelligence](CICWE-004-Word-Nodes-Connection-Folding-and-Language-Mediated-Intelligence.md)
- [CICWE-005 — CCC Encoding and Per-Node Intelligence](CICWE-005-CCC-Encoding-and-Per-Node-Intelligence.md)
- [CICWE-006 — Node Hierarchical Differential Tree Intelligence](CICWE-006-Node-Hierarchical-Differential-Tree-Intelligence.md)
- [CICWE-007 — Native Link Intelligence and Metric Alignment](CICWE-007-Native-Link-Intelligence-and-Metric-Alignment.md)
- [MES-SI and RP-001](https://github.com/sizhet/Mountain-Echo-Search-and-Structural-Intelligence)
- [MSCWEA](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications)
- [MET](https://github.com/sizhet/Method-Evolution-and-Transfer)
- [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization)

## 15. Conclusion

Encoding, Node and Link Intelligence can be studied as complementary computational planes with explicit responsibilities and interfaces. Their value is not established by the number of planes, the richness of a diagram, or the success of a small fixture. It must be demonstrated through task-specific comparison, evidence qualification, lifecycle economics and controlled evolution.

The deeper CICWE hypothesis is that the organization of these capabilities can itself become a growing intelligence. A system may learn not only new distinctions and methods, but also where to place them, when to invoke them, how to coordinate them, and when to revise their allocation. This is a concrete research route from comparative encoding toward Intelligence Organization Method Learning.
