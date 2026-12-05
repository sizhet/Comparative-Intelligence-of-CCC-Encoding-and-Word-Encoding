# CICWE-012 — Functional Division of Encoding, Node, Link, and Caller Intelligence

## Comparative Intelligence of CCC Encoding and Word Encoding

*From Complementary Computational Loci to Learnable Functional Allocation and Calling Policies*

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Specification-first research proposal; empirical validation pending  
**License:** Apache-2.0

## Abstract

The preceding CICWE papers distinguish shared Euclidean representation from the intelligence available through native nodes, links, and distributed transformations. This paper investigates how Encoding, Node, Link, and Caller Intelligence can divide computational responsibilities without imposing a permanent division of labor. Encoding can provide economical localization; nodes can expose local distinctions and methods; links can perform relational alignment and directional qualification; callers can organize task-specific invocation, evidence integration, and resource allocation. These responsibilities are logical rather than physical and may overlap, migrate, or become recursively organized. The proposed framework distinguishes delegation of execution from delegation of evidential authority, runtime routing from persistent structural evolution, and local cost reduction from system-level improvement. It introduces task contracts, scoped capability declarations, explicit residuals, and reversible allocation changes. A deterministic fixture illustrates candidate omission, native recovery, directional qualification, and the rejection of an apparently inexpensive but inadmissible delegation. The principal research hypothesis is that functional division itself can become an object of Intelligence Organization Method Learning. No superiority over conventional routing, retrieval, graph computation, or learned orchestration is presumed.

**Keywords:** Functional Division; Caller Intelligence; CCC Encoding; Node Intelligence; Link Intelligence; Calling Path; Method Learning; CDE; Multi-Plane Intelligence; Functional Redistribution.

![Fig-003-LLM-Distributed-Transformation-and-Caller-Intelligence.png](../figures/Fig-003-LLM-Distributed-Transformation-and-Caller-Intelligence.png)

---

![Fig-007-Encoding-Node-Link-Multi-Plane-Architecture.png](../figures/Fig-007-Encoding-Node-Link-Multi-Plane-Architecture.png)


---

![Fig-010-Functional-Division-of-Encoding-Node-Link-and-Caller.png](../figures/Fig-010-Functional-Division-of-Encoding-Node-Link-and-Caller.png)

---

## 1. Introduction

[CICWE-001](CICWE-001-Introduction-and-Research-Framework.md) establishes representation, structure, development, and organization as complementary research levels. [CICWE-008](CICWE-008-Encoding-Node-Link-Multi-Plane-Intelligence.md) integrates the computational planes, while [CICWE-011](CICWE-011-Nonuniform-Maturation-and-Residual-Driven-Structural-Evolution.md) investigates selective development under unequal maturity. The present paper asks how the available intelligence should be used and how its division of labor should evolve.

A system may know where to find a relevant object without knowing whether that object satisfies a task. It may know the object's local properties without knowing whether those properties are comparable with another object's properties. It may possess all the necessary computational methods but invoke them in an inappropriate order. These are distinct failure modes. Improving a representation alone cannot be assumed to eliminate all of them.

> The functional division of intelligence need not be fixed. It can itself become an object of learning, optimization, and structural evolution.

The aim is not to establish four mandatory software modules. It is to expose responsibilities sufficiently clearly that competing allocations can be evaluated and revised. A conventional integrated implementation may be preferable for stable, inexpensive tasks. Explicit organization becomes a research opportunity where tasks, evidence, perspectives, and available capabilities change.

## 2. Four Complementary Loci of Intelligence

| Locus | Initial responsibility | Typical output | Important boundary |
|---|---|---|---|
| Encoding (E) | Geometric search, approximate comparison, candidate localization | Ranked candidates, distances, coverage information | Proximity alone does not certify semantic or operational equivalence |
| Node (N) | Native distinctions, local methods, differential-tree computation | Scoped properties, local results, evidence | Local knowledge alone does not establish relational compatibility |
| Link (L) | Metric alignment, relationship computation, directional qualification | Alignment result, conditions, evidence, residual | Missing or stale alignment is not a negative relationship |
| Caller (C) | Task interpretation, invocation, budget, evidence integration | Decision, calling trace, unresolved obligations | Routing authority is not unlimited authority over native facts |

[CICWE-005](CICWE-005-CCC-Encoding-and-Per-Node-Intelligence.md) and [CICWE-006](CICWE-006-Node-Hierarchical-Differential-Tree-Intelligence.md) provide the node-side foundation. [CICWE-007](CICWE-007-Native-Link-Intelligence-and-Metric-Alignment.md) establishes the relationship-side foundation. The present division is a candidate allocation, not a new definition of CCC or UTN.

A node may use an internal encoding to locate a differential branch. A link may call a node-local method to evaluate an endpoint condition. An encoding service may invoke a native comparison to recalibrate its projection. A caller may itself be represented as a generalized object with internal nodes and links, as contemplated in [CICWE-010](CICWE-010-Generalized-Encoding-Objects-and-Recursive-Node-Link-Intelligence.md). Such recursion does not erase the distinction between the responsibilities being exercised.

## 3. Caller Intelligence Beyond Dispatch

A dispatcher selects an endpoint. A caller in the proposed research framework additionally maintains a task contract and reasons about whether the responses obtained are sufficient to satisfy it. This is a functional distinction, not a claim that existing orchestration systems lack such capabilities.

The caller may determine the perspective, direction, required coverage, acceptable approximation, and evidence threshold. It can decide whether to invoke a shallow node distinction or a deeper branch, whether to retrieve a stored link or compute an alignment on demand, and whether to expand a candidate set after an unsuccessful search. It can also return an explicit unresolved result rather than force a decision.

A caller is not necessarily a central executive. Local callers can operate inside nodes, links, and composite objects under delegated contracts. A parent caller may receive a bounded result without inspecting the entire internal calling path. However, the delegation must preserve the obligations necessary for the parent decision, including evidence lineage and unresolved conditions.

Three levels of caller development should be distinguished:

1. Fixed calling rules, sufficient for an initial conformance fixture.
2. Context-dependent selection among qualified calling methods.
3. Persistent learning and revision of calling methods and their functional allocation.

The third level is a research objective, not an implied property of a system that merely executes a dynamic workflow.

## 4. Task Contracts and Capability Interfaces

Let a task contract be represented by

$$q=(g,p,d,\tau,\kappa,\epsilon,B,s),$$

where $g$ is the goal, $p$ the perspective, $d$ the requested direction, $\tau$ the tolerance, $\kappa$ the coverage requirement, $\epsilon$ the evidence obligation, $B$ the resource budget, and $s$ the snapshot or consistency requirement. Not every task needs every field; omitted requirements must have declared defaults or be explicitly unresolved.

A capability declaration identifies its producer, operation, input and output types, applicable scope, qualification status, dependencies, cost estimate, and evidence obligations. A response identifies the actual versions used, result status, evidence references, measured cost, and remaining residuals. A capability advertised by a provisional Space Holder cannot be treated as a qualified operation merely because it has an address.

The caller may choose a cheaper approximation only if the task permits it. For example, approximate nearest-neighbor retrieval may be sufficient for exploratory browsing but insufficient for a complete eligibility search. A top-k result is not a coverage certificate unless the relevant search contract establishes that guarantee.

A native response may also be incomplete. The caller must not assume that native computation is automatically authoritative for every perspective or direction. The scope of authority is part of the contract, not an intrinsic property of the storage plane.

## 5. Calling Paths and Cross-Plane Cooperation

```mermaid
flowchart TD
    Q[Task contract] --> C[Caller policy]
    C <--> E[Encoding: localization]
    C <--> N[Node: native distinctions]
    C <--> L[Link: relational qualification]
    E -. calibration request .-> N
    L -. endpoint evidence .-> N
    N -. alignment request .-> L
    C --> V[Evidence and coverage check]
    V --> R[Qualified result or explicit residual]
    R -. learning trace .-> C
```

The diagram shows permissible cooperation, not a mandatory execution sequence. A known object may be inspected directly without geometric retrieval. A relational query may begin with a link index. A cheap local rejection may avoid an expensive alignment. An uncertain encoding may trigger native computation and later calibration.

Calling paths should record why an operation was selected, which alternatives were available, what evidence was obtained, and why execution terminated. A trace is an observation of a particular execution, not yet a transferable method. Method learning requires identifying the conditions under which the path remains useful, testing alternatives, and retaining counterexamples.

Recursive calls require explicit termination conditions, budgets, and cycle handling. A caller must not create an unbounded cycle in which a node asks a link to resolve a distinction and the link repeatedly asks the same node for the same unresolved evidence. Memoization may reduce repeated work but does not itself establish correctness or termination for changing state.

## 6. Functional Allocation and Evidential Authority

The execution location of an operation and the authority for its result are different concepts. A shared service can execute a node-local calculation without becoming the owner of the underlying node evidence. An encoding cache can return a previously qualified link result without gaining authority to revise the alignment.

Define a candidate allocation $A_q$ mapping each required operation to an eligible provider, with a separate authority map $H_q$ identifying the contract and evidence required to accept the result. Multiple providers may be eligible. An operation may be split among providers, but the composition must preserve the task obligations.

| Redistribution | Potential benefit | Required safeguard |
|---|---|---|
| Native comparison to encoding approximation | Lower latency | Declared error and coverage bounds |
| Link computation to shared alignment service | Reuse | Preserve endpoint scope and directional semantics |
| Repeated caller subpath to node-local method | Reduced coordination | Preserve preconditions, evidence and termination |
| Local method to shared method library | Transfer and maintenance | Requalification in receiving contexts |
| Central caller to distributed callers | Parallelism and specialization | Budget ownership and consistent decision obligations |

An allocation change that saves execution time but silently weakens an evidence requirement is inadmissible. This remains true when a learned router predicts that the cheaper path will usually succeed. Prediction of success and qualification of the result are different operations.

## 7. Runtime Selection and Persistent Redistribution

The state notation from CICWE-008 is retained:

$$S_t=(E_t,N_t,L_t,O_t,\pi_t).$$

A runtime choice by policy $\pi_t$ need not change any persistent state. A persistent redistribution changes the available methods, responsibility contracts, organizational structures, or policy itself. It therefore requires versioning, dependency checks, and validation.

For a candidate allocation $A$ under task distribution $D$, a possible evaluation objective is

$$J(A)=\mathbb E_{q\sim D}[U(q,A)-\lambda C(q,A)-\mu R(q,A)]-K(A),$$

where utility measures task performance, cost includes invocation and maintenance, risk measures declared failure consequences, and $K$ is the cost of changing the allocation. Hard task and evidence constraints define admissibility before this objective is evaluated. The weights and utility are application-specific; the expression is not a universal intelligence metric.

A change can be useful for one workload and harmful for another. A stable workload may justify promotion of a repeated calling path into a specialized method. A rapidly changing workload may favor flexible dispatch and delayed specialization. The cost of requalification, stale caches, and rollback must be included rather than counting only successful invocation latency.

## 8. Residual-Driven Functional Evolution

[CICWE-009](CICWE-009-Space-Holder-First-and-In-Situ-Intelligence-Co-Growth.md) permits provisional capability registration, while CICWE-011 emphasizes localization before structural revision. These principles apply directly to functional division.

An organizational residual may arise when the available capabilities are sufficient but the selected calling path fails to use them effectively. Examples include repeated expensive native inspection, omission of a candidate outside a geometric neighborhood, invocation of an alignment in the wrong direction, or repeated coordination between units that could share a qualified method.

The residual does not prove that the caller is responsible. An apparent routing failure may instead arise from a stale encoding, missing node distinction, invalid alignment, or incorrect task contract. Competing causal hypotheses should be tested through bounded probes. A candidate delta may revise the calling policy, improve a capability, change its scope, or redistribute an operation. It may also leave the organization unchanged when evidence is insufficient.

The CDE-inspired workflow is to preserve a baseline snapshot, propose a bounded delta, identify dependencies, test local and cross-plane obligations, and accept, branch, defer, or reject the delta. Rollback restores the prior qualified configuration; observations from failed experiments remain available as evidence. This is a proposed application of constrained evolution, not a complete CDE implementation.

## 9. Intelligence Organization Method Learning

A candidate learning unit is a scoped calling method containing a task pattern, preconditions, capability requirements, calling graph, termination rules, evidence obligations, cost observations, counterexamples, and version history. Its identity can remain stable while its qualified scope changes.

The learning process may compare alternative paths on matched tasks, localize failure differences, abstract a reusable subpath, test transfer into another perspective, and register the result as a candidate method. Promotion requires independent validation; repeated success on the training traces alone is insufficient.

This connects method learning with functional division in two directions. Better methods can change where a responsibility is most economically performed. Conversely, a new allocation can expose new observations from which methods can be learned. The two processes need not occur at the same timescale.

A learned calling method may be represented as a generalized encoding object for candidate retrieval. Its geometric similarity to another method is only a localization aid. Transfer still requires checking native preconditions and relational qualification. This provides a concrete relay from method encoding to method execution without equating the two.

## 10. Bottom-Up Illustrative Fixture

The following synthetic fixture models a replacement-component search. Encoding ranks a 12 V component first, a compatible 24 V component second, and an unknown component third. Node inspection establishes local voltage; link qualification establishes a directional fit. A caller requiring complete coverage cannot stop after a failed top-one search. The fixture uses deliberately simple data and does not implement a general CCC engine.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Component:
    name: str
    distance: float
    voltage: int | None

items = [Component('A', .1, 12), Component('B', .4, 24),
         Component('C', .6, None)]
links = {('B', 'target'): True, ('target', 'B'): False}

def qualify(item, direction):
    if item.voltage is None:
        return 'unknown'
    if item.voltage != 24:
        return 'rejected'
    pair = (item.name, 'target') if direction == 'forward' else ('target', item.name)
    fit = links.get(pair)
    return 'unknown' if fit is None else ('qualified' if fit else 'rejected')

def call(k, complete, direction='forward'):
    ranked = sorted(items, key=lambda x: x.distance)
    selected = ranked if complete else ranked[:k]
    results = {x.name: qualify(x, direction) for x in selected}
    return results, len(selected) == len(ranked)

def admissible(provider):
    return {'native': True, 'distance_only': False}[provider]

partial, covered = call(1, False)
assert partial == {'A': 'rejected'} and not covered
full, covered = call(1, True)
assert covered and full['B'] == 'qualified'
assert full['C'] == 'unknown'
reverse, _ = call(1, True, 'reverse')
assert reverse['B'] == 'rejected'
assert not admissible('distance_only')
assert admissible('native')
assert sum(v == 'qualified' for v in full.values()) == 1
print('Seven fixture assertions passed.')
```

The fixture separates coverage of the enumerated candidate set from knowledge completeness: C remains unknown even after all candidates have been inspected. It also demonstrates that forward qualification cannot be reused automatically in the reverse direction. The allocation check is a hard-coded illustration of a contract, not an automated proof of provider equivalence. A flat registry with short-circuit evaluation can reproduce these results and is an essential baseline.

## 11. Comparative Experimental Design

| Baseline | Comparison question |
|---|---|
| Encoding-only retrieval | What is lost when native qualification is omitted? |
| Exhaustive native evaluation | Does selective invocation save resources at matched coverage? |
| Flat short-circuit registry | Does explicit organization add value beyond ordinary conditional evaluation? |
| Fixed E–N–L pipeline | Does context-dependent routing justify its overhead? |
| Conventional learned router | Do explicit scope and evidence contracts improve reliability? |
| Shared method service with static delegation | Does persistent redistribution improve lifecycle cost? |

Use matched workloads, identical evidence, declared task obligations, and equal resource limits. Separate stable tasks from perspective shifts, sparse relationships, stale dependencies, and rare high-consequence tasks. Report qualification error, unresolved rate, candidate coverage, latency distributions, native calls, maintenance cost, and change-validation cost. Measure policy training and inference overhead separately. Do not treat abstention as either success or failure without a task-specific scoring rule.

## 12. Testable Hypotheses and Falsification

- **H1 — Selective invocation:** adaptive calling reduces native work at matched qualification and coverage. Falsify if savings disappear after routing overhead or obligations are weakened.
- **H2 — Directional qualification:** explicit link contracts reduce invalid reverse reuse. Falsify if a matched conventional representation performs equally well.
- **H3 — Organizational localization:** calling traces improve localization of routing failures. Falsify if diagnostic accuracy or cost does not improve over ordinary tracing.
- **H4 — Persistent redistribution:** qualified promotion of repeated subpaths reduces lifecycle cost. Falsify if maintenance and requalification outweigh savings.
- **H5 — Scoped transfer:** native method preconditions improve transfer reliability relative to similarity-only selection. Falsify if matched tests show no improvement.
- **H6 — Distributed calling:** delegated local callers improve scaling without violating global obligations. Falsify if coordination overhead or inconsistency dominates.

These hypotheses are proposed, not validated. Negative results should delimit the conditions under which the architecture is useful rather than be removed from the research record.

## 13. Candidate Conformance Contracts

1. Each task declares its required scope and decision obligations.
2. Each invoked capability identifies its qualification status and version.
3. Approximate localization is not silently promoted to native qualification.
4. Candidate coverage and evidence completeness are reported separately.
5. Unknown results remain distinguishable from rejection.
6. Directional results are not reused in reverse without qualification.
7. Delegated execution preserves evidence authority and lineage.
8. Recursive calls obey termination and resource constraints.
9. Persistent allocation changes are versioned and reversible.
10. Dependency changes trigger scoped invalidation or requalification.
11. Candidate methods cannot be promoted solely on training traces.
12. Failed changes and unresolved residuals remain explicitly recorded.

## 14. MVP Roadmap and Open Residuals

Begin with a fixed caller, a small encoding index, a native node registry, and sparse directional links. Establish conformance before introducing adaptive routing. Next add trace collection and compare alternative calling paths under matched task contracts. Introduce one reversible method promotion, measure its full lifecycle cost, and test rollback after a dependency change. Only then investigate distributed callers and learned allocation policies.

Open residuals include compositional evidence guarantees, calibration under distribution shift, decentralized budget control, attribution of organizational failure, and the minimum trace granularity needed for transferable method learning. Another important question is whether explicit responsibility boundaries become unnecessary in mature stable workloads. The framework must allow such consolidation rather than preserve modularity for its own sake.

## 15. Relationship to the Research Program

The proposal connects the native computational loci of CICWE with the organizational-plane distinction of CICWE-008. It also suggests relays to MET and DGML-IFL through scoped method learning, to CDE through reversible structural changes, and to MES-SI through alternative organization of calls. These are conceptual research connections, not claims of implementation compatibility. The language-mediated intelligence discussed in [CICWE-004](CICWE-004-Word-Nodes-Connection-Folding-and-Language-Mediated-Intelligence.md) may assist method proposal and interpretation, but generated proposals remain subject to native qualification.

## 16. Conclusion

Encoding, Node, Link, and Caller Intelligence provide a candidate vocabulary for separating computational responsibilities without fixing them permanently. Their cooperation can support economical localization, native distinction, relational qualification, and task-aware decision control. The important next step is to investigate whether the methods of allocating and reorganizing these responsibilities can themselves be learned. Such learning must preserve scope, evidence, coverage, and reversibility. The value of the proposed architecture remains an empirical question to be tested against strong conventional alternatives.
