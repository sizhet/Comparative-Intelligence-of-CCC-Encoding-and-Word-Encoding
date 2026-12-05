# CICWE-006 — Node Hierarchical Differential Tree Intelligence

## From Local Distinctions to Selectively Callable and Growing Structural Intelligence

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Specification-first research proposal; empirical validation pending  
**License:** Apache-2.0

## Abstract

CICWE-005 proposes Per-Node Intelligence as a complement to a shared Euclidean encoding interface. This paper investigates hierarchical differential trees as a candidate organization of that native intelligence. A node may retain distinctions at multiple granularities, perspective-specific evaluation contracts, evidence, callable methods, and explicit unresolved branches. The hierarchy can support selective localization and invocation rather than requiring exhaustive evaluation of every distinction. Its structure and methods may grow in situ through practice, with provisional Space Holders, constrained deltas, validation, and dependency-aware revision. The paper distinguishes structural hierarchy from metric alignment, logical ownership from physical execution, and local growth from globally isolated effects. It preserves existing Subject-SOS role semantics rather than proposing a replacement taxonomy. A deterministic fixture illustrates certified exclusion, unresolved evidence, selective refinement, and localized growth. The research objective is to test whether explicit hierarchical organization improves the accessibility, adaptability, and lifecycle economics of node-associated intelligence relative to credible alternatives. No general superiority or completed engine implementation is claimed.

**Keywords:** CCC Encoding; Per-Node Intelligence; Hierarchical Differential Tree; Subject-SOS; Perspective; UTN; Selective Granularity; Space Holder; CDE; Method Learning.

![Fig-005-Per-Node-Intelligence-and-Hierarchical-Differential-Trees.png](../figures/Fig-005-Per-Node-Intelligence-and-Hierarchical-Differential-Trees.png)

## 1. Introduction

A Euclidean coordinate can provide economical access to a node without exhausting the intelligence associated with that node. CICWE-002 establishes this distinction at the representation level; CICWE-005 develops it into a candidate native node architecture. The next question is how the intelligence within a node should be organized.

A flat collection of attributes and methods is a legitimate baseline. However, tasks often require different levels of distinction. A coarse description may be sufficient for discovery, while a fine distinction may determine whether a candidate can actually perform an operation. Maintaining every distinction at maximum resolution and evaluating every branch for every task may be unnecessary. Conversely, relying exclusively on coarse representations can hide decisive exceptions.

The proposed hierarchical differential tree is a structure for organizing distinctions, their refinement relationships, and the methods that make them computationally accessible. The central hypothesis is not that a tree is inherently intelligent. It is that a tree with declared semantics, evidence, callable methods, and controlled development can become a useful locus of growing structural intelligence.

## 2. Node Identity, Perspective, and Role Semantics

Let $u$ denote a stable node identity, potentially addressed through UTN (Universal Type and Name). For a perspective $p$ and version $v$, let $T_{u,p,v}$ denote a node-associated differential tree or a view of a shared differential structure.

The tree is not the node identity. A node can expose several trees or views, and a tree can reference shared definitions and methods. Neither physical duplication nor one processor per node is required.

Three organizational dimensions must remain distinguishable:

| Dimension | Question | Boundary |
|---|---|---|
| Subject-SOS role | What structural role does this distinction play? | Not replaced by a generic feature taxonomy |
| Perspective | Under what interpretation is the distinction relevant? | Not automatically comparable across perspectives |
| Refinement hierarchy | At what granularity is the distinction represented or evaluated? | Not necessarily a metric hierarchy or inheritance relation |

Where a Subject-SOS role-tree organization is already established, its roles and semantics remain authoritative. A refinement branch may occur within a role-specific structure; it must not silently redefine that role. This paper intentionally does not prescribe a new canonical set of Subject-SOS roles.

A logical tree may reference shared resources or cross-tree dependencies. Such references do not turn every relationship into a parent-child edge. An implementation can use a graph or relational store while exposing a tree-shaped refinement interface. Cyclic dependencies require explicit evaluation controls.

## 3. A Candidate Hierarchical Differential Tree Model

Represent a tree by $T=(B,H,r)$, where $B$ is a set of branch records, $H$ is the declared parent-child refinement relation, and $r$ is a root. The refinement relation is acyclic within a versioned tree view. Other references are recorded separately.

A branch record may contain:

- Stable branch identifier, node reference, perspective, and role reference.
- A distinction definition and its applicability conditions.
- A metric, predicate, or callable method reference with version information.
- Evidence lineage, qualification status, uncertainty, and coverage.
- Refinement children, dependency references, and estimated evaluation cost.
- Development state, provenance, and revision history.

This is a candidate logical contract, not a mandatory storage schema. A branch can hold a value, a method, a reference, or an unresolved question. The existence of a branch does not establish that its claim is true.

### 3.1 Refinement is semantic, not merely geometric

A child can refine a parent by introducing a narrower applicability condition, a finer measurement, an exception, or a more discriminating operation. These relationships have different logical consequences. For example, an exception branch need not inherit a positive conclusion from its parent.

Every edge used for inference should declare what is preserved. A partition edge may support coverage reasoning if its children are exhaustive and disjoint under the declared domain. A descriptive grouping edge does not automatically support either property. A parent summary may be computed from children, but only under a declared aggregation contract.

### 3.2 Granularity is task-relative

Tree depth is not a universal measure of intelligence or precision. A shallow branch may contain a mature specialist method, while a deep branch may remain speculative. A task can require a particular distinction irrespective of depth. Granularity selection should therefore be driven by task semantics and evidence requirements, not a fixed number of levels.

## 4. Hierarchical Computation and Selective Invocation

Consider a caller requesting a result under a task contract $q$. The contract declares the required perspective, acceptance criteria, coverage requirements, permissible approximations, and resource budget. A tree invocation may return a qualified result, a bounded estimate, an unsupported status, or an explicit residual.

A candidate execution path is:

1. Resolve node identity, perspective, and compatible tree version.
2. Evaluate applicable coarse distinctions and mandatory checks.
3. Identify unresolved requirements and eligible refinement branches.
4. Invoke local or delegated methods selectively.
5. Aggregate results only according to declared semantics.
6. Return a qualified decision or explicit unresolved state, with evidence and coverage.

This path need not be strictly top-down. A known task may directly address a fine branch. A failed fine check may require revisiting a coarse assumption. The caller may request several branches in parallel, provided their dependencies and evidence lineage are respected.

### 4.1 Safe exclusion and approximate pruning

For a minimization task with acceptance threshold $\tau$, a branch can be safely excluded when a valid lower bound $L_b$ on all relevant completions satisfies $L_b>\tau$. The bound must apply to the current task, perspective, evidence state, and version. A heuristic estimate is not such a bound.

A branch not visited is unknown unless a valid implication or bound establishes otherwise. Budget exhaustion must not silently convert unknown into failure. Approximate pruning may be useful, but its possible effect on recall and decision risk must be reported.

### 4.2 Selection as a method-learning problem

Among eligible optional refinements, a policy may prioritize expected task benefit minus evaluation cost. The quantities must be expressed in a declared utility scale or handled as separate objectives. Mandatory checks cannot be skipped merely because a learned policy predicts low benefit.

The policy itself can be a versioned method. Practice may reveal that certain tasks should directly invoke a fine branch, or that a cheap coarse check usually eliminates irrelevant work. Such observations motivate controlled policy updates rather than unqualified promotion of a heuristic into a rule.

## 5. Native CCC Computation and Link Boundaries

Node-local trees expose distinctions that can participate in CCC computation. They do not by themselves establish the alignment between two nodes. A pair-specific comparison may need correspondence between branches, compatible units, directional requirements, and evidence of applicability.

For nodes $u$ and $w$, a comparison contract may select branches $b_u$ and $b_w$ and an alignment $a$. A native evaluator can be expressed abstractly as $F_q(b_u,b_w,a)$. Its output may be a distance, predicate, directional qualification, or unresolved result. Not every such output is a mathematical metric.

Two-Ways CCC motivates preserving directional conditions. A node's capability may satisfy another node's requirement without the reverse holding. A shared Euclidean representation cannot by itself express arbitrary directional relations through ordinary symmetric distance.

Link Intelligence is a complementary locus for pair-specific alignment and relationship evidence. A node tree may reference link services, but it should not absorb all pairwise knowledge into its own local hierarchy. The allocation of responsibilities is a candidate organizational decision, subject to task semantics and lifecycle cost.

## 6. Encoding Residual and Hierarchical Localization

For a suitable scalar native dissimilarity $D_p$, the encoding residual is

$$r_p(u,w)=\|e_p(u)-e_p(w)\|_2-D_p(u,w).$$

A residual may indicate geometric folding, stale encoding, incorrect evidence, missing distinctions, or incompatible assumptions. The tree provides possible locations for investigation, not a guaranteed decomposition of the residual. In particular, a global residual cannot generally be assigned additively to branches without a justified model.

A candidate two-stage procedure uses encoding to locate candidates, then invokes native tree distinctions and link alignments to qualify them. A small residual does not guarantee operational equivalence, and a large residual does not prove that a particular branch is wrong. Retrieval coverage must be evaluated separately: native qualification cannot recover a candidate omitted by retrieval without expansion or fallback.

Repeated residuals can motivate a new branch, a revised method, a different perspective, or a change to the encoding. The appropriate intervention is itself a research question.

## 7. Space Holder First and In-Situ Growth

A node can enter the system before its differential structure is mature. A Space Holder reserves an address or interface with explicit provisional status. It may delegate to shared intelligence while evidence and local methods accumulate.

A candidate branch lifecycle includes provisional, qualified for a declared scope, superseded, rejected, and retired states. These are proposed lifecycle labels rather than a universal state machine. Qualification is evidence- and scope-dependent; it is not permanent authority.

A localized delta may add a distinction, refine an applicability condition, replace a method, split a branch, or revise an aggregation contract. CDE (Constrained Delta Evolution) provides a research direction for governing such changes:

- Identify the triggering residual and the affected branch.
- Propose a versioned, reversible change where practical.
- Validate targeted cases and affected regression cases.
- Accept, defer, branch, reject, or roll back the change.
- Reconcile dependent links, summaries, caches, and encodings or mark them stale.

Local modification does not imply local consequences. Dependency tracking is required even when a change touches only one branch. A new distinction can change pairwise comparisons and candidate rankings elsewhere.

Non-uniform growth is a hypothesis about resource allocation. Frequently used distinctions may justify specialized methods, while rare distinctions can remain provisional or delegated. Rare high-consequence cases may nevertheless deserve priority. Frequency alone is not a sufficient growth policy.

## 8. Hierarchical Intelligence and Functional Redistribution

A branch can expose a method without owning its implementation. A local evaluator can be promoted to a shared service after its applicability and reuse are validated. Conversely, a shared approximation may be supplemented by a specialized branch when persistent residuals justify the cost.

| Responsibility | Candidate locus | Possible redistribution |
|---|---|---|
| Coarse candidate discovery | Encoding | Native or learned routing |
| Local distinction | Tree branch | Shared specialist method |
| Refinement selection | Caller or tree policy | Learned routing service |
| Pair alignment | Link | On-demand comparison service |
| Decision authority | Caller | Explicitly contracted delegate |

This is a concrete instance of Intelligence Organization Method Learning. The system may learn not only new distinctions, but also where their evaluation should occur, which granularity is appropriate, and how methods should be shared. Redistribution must preserve task semantics, evidence requirements, and decision authority.

The comparative connection to LLMs is functional rather than mechanistic. A learned model may realize hierarchical distinctions through distributed transformations without exposing an explicit tree. An explicit tree may call such a model as a proposal or evaluation resource. Neither arrangement establishes superiority without controlled comparison. Model-generated branches and explanations remain proposals until appropriately qualified.

## 9. Bottom-Up Illustrative Fixture

The following synthetic Python fixture uses a two-level compatibility tree. The root checks family membership; a fine branch checks a required voltage. The family condition is mandatory, so a known mismatch safely excludes a candidate. Missing evidence remains unknown. The fixture uses exhaustive candidate coverage to isolate hierarchical invocation from retrieval recall. It is not real electrical qualification guidance.

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Node:
    uid: str
    family: str | None
    voltage: int | None
    evidence: str | None
    version: int = 1
    encoding_version: int = 1

def evaluate(node, required_family, required_voltage):
    trace = ['family']
    if node.family is None:
        return 'unknown', trace
    if node.family != required_family:
        return 'fail', trace
    trace.append('voltage')
    if node.voltage is None or node.evidence is None:
        return 'unknown', trace
    return ('pass' if node.voltage == required_voltage else 'fail'), trace

nodes = [Node('A', 'X', 24, 'fixture-A'),
         Node('B', 'Y', 24, 'fixture-B'),
         Node('C', 'X', None, None),
         Node('D', 'X', 12, 'fixture-D')]
results = {n.uid: evaluate(n, 'X', 24) for n in nodes}
assert results['A'][0] == 'pass'
assert results['B'] == ('fail', ['family'])
assert results['C'][0] == 'unknown'
assert results['D'][0] == 'fail'
assert sum(len(t) for _, t in results.values()) == 7
# A synthetic, externally supplied evidence update; not autonomous discovery.
updated = replace(nodes[2], voltage=24, evidence='fixture-C-new', version=2)
assert evaluate(updated, 'X', 24)[0] == 'pass'
assert updated.version != updated.encoding_version
assert nodes[2].voltage is None
print(results)
print('After update:', evaluate(updated, 'X', 24), 'encoding stale')
```

The fixture visits seven branch checks rather than eight checks in a policy that always evaluates both levels. This count is a logical operation count, not measured latency or total cost. A flat short-circuit predicate can achieve the same count; the example therefore demonstrates semantics, not a tree-specific performance advantage. The update preserves the original immutable record and marks the representation stale through a version mismatch. A production implementation would require branch-level provenance, validated evidence, dependency tracking, and a more precise freshness contract.

## 10. Comparative Experimental Design

The MVP should compare equivalent task contracts and matched evidence access, not a fully equipped proposed architecture against an artificially restricted baseline.

| Experiment | Baselines | Primary observations |
|---|---|---|
| Selective evaluation | Flat exhaustive and flat short-circuit rules | Calls, latency, correctness, unknown rate |
| Granularity routing | Fixed-depth and direct-address policies | Cost at matched coverage and risk |
| Encoding-assisted qualification | Vector-only and native-only retrieval | Recall, qualification error, fallback cost |
| Incremental growth | Full rebuild and incremental flat store | Update cost, stale dependencies, regression errors |
| Method sharing | Per-node copies and shared service | Reuse, maintenance cost, applicability failures |
| Long-tail development | Uniform allocation and demand-driven policies | Rare-case performance, memory, lifecycle cost |

Use synthetic fixtures first, then versioned domain datasets with explicit ground truth and held-out tasks. Record build, maintenance, query, validation, and reconciliation costs separately. Compare quality at matched budgets and cost at matched quality. Include negative results and cases where the flat baseline wins. For learned policies, separate training and evaluation tasks to avoid leakage.

## 11. Testable Hypotheses and Falsification

| ID | Candidate hypothesis | Evidence against the hypothesis |
|---|---|---|
| H1 | Hierarchical invocation reduces evaluation cost on tasks with reusable coarse exclusions. | No advantage over matched short-circuit baselines after overhead. |
| H2 | Task-directed granularity improves cost-quality tradeoffs over fixed-depth invocation. | Equal or worse tradeoffs on held-out tasks. |
| H3 | Native refinement reduces task-critical errors caused by encoding folding. | No improvement at matched coverage, or excessive fallback cost. |
| H4 | Localized growth reduces revision cost while preserving dependent correctness. | Reconciliation dominates savings or regressions increase. |
| H5 | Versioned method sharing improves lifecycle economics across related nodes. | Applicability failures or maintenance costs offset reuse. |
| H6 | Non-uniform growth improves resource allocation without unacceptable long-tail degradation. | Rare-case performance or risk worsens beyond declared limits. |

Thresholds, workloads, and statistical procedures should be fixed before confirmatory evaluation. These hypotheses are not validated results.

## 12. Candidate Conformance Contracts

The following checks are proposed for a future specification and test suite. They are not a report of completed conformance.

| ID | Required behavior |
|---|---|
| C01 | Resolve node, perspective, role, branch, and version unambiguously. |
| C02 | Preserve existing Subject-SOS role semantics. |
| C03 | Reject cyclic refinement edges within a tree version. |
| C04 | Declare inference and aggregation semantics for relevant edges. |
| C05 | Preserve unknown and unsupported states independently of failure. |
| C06 | Permit certified pruning only with applicable bounds or implications. |
| C07 | Enforce mandatory task checks despite optional routing policies. |
| C08 | Preserve evidence lineage and avoid duplicate independent-evidence claims. |
| C09 | Keep provisional branches distinguishable from qualified branches. |
| C10 | Validate deltas and track affected dependencies, including stale encodings. |
| C11 | Preserve directional comparison and link-alignment semantics. |
| C12 | Record invocation cost, coverage, method version, and decision authority. |

Conformance Before Runtime means that these contracts should be made testable before a complex adaptive engine is deployed. Passing the illustrative fixture is not sufficient to satisfy this table.

## 13. Open Residuals and Relay Opportunities

Several questions remain deliberately open. How should role-specific trees share refinements without semantic leakage? When should a distinction become a separate perspective rather than a child branch? Can an LLM propose useful branch definitions and methods while preserving evidence boundaries? How can cross-tree dependencies be localized without costly global reconciliation? When does a graph representation outperform a tree-shaped interface? How should rare but consequential distinctions receive growth resources?

The MET and DGML-IFL research directions motivate learning refinement and invocation methods through iterative falsification and localization. MES-SI motivates alternative organizational planes for discovering relevant branches. MSCWEA motivates studying encoding residuals and native drilldown. These are research interfaces, not claims of implemented interoperability.

The next structural question is how independently growing node trees can cooperate through pair-specific Link Intelligence without imposing uniform hierarchies or assuming automatic branch correspondence. This is an explicit Relay opportunity.

## 14. Conclusion

Hierarchical Differential Tree Intelligence is a candidate way to organize the native intelligence associated with a CCC-encoded node. Its potential value lies in selective access to meaningful distinctions, callable methods, evidence, and controlled development, rather than tree depth alone. A common Euclidean interface can coexist with heterogeneous native structures. Node-local refinement, link alignment, and caller-level decision control remain distinct responsibilities that may be redistributed under explicit contracts.

The central research direction is to learn how to organize, locate, invoke, and revise distinctions, not merely to accumulate them. Whether this architecture provides a practical advantage remains a falsifiable engineering question.

## Related CICWE Papers

- [CICWE-001 — Introduction and Research Framework](CICWE-001-Introduction-and-Research-Framework.md)
- [CICWE-002 — Shared Euclidean Representation and Distinct Intelligence](CICWE-002-Shared-Euclidean-Representation-and-Distinct-Intelligence.md)
- [CICWE-003 — LLM Word Encoding and Distributed Transformation Intelligence](CICWE-003-LLM-Word-Encoding-and-Distributed-Transformation-Intelligence.md)
- [CICWE-004 — Word Nodes, Connection Folding and Language-Mediated Intelligence](CICWE-004-Word-Nodes-Connection-Folding-and-Language-Mediated-Intelligence.md)
- [CICWE-005 — CCC Encoding and Per-Node Intelligence](CICWE-005-CCC-Encoding-and-Per-Node-Intelligence.md)
