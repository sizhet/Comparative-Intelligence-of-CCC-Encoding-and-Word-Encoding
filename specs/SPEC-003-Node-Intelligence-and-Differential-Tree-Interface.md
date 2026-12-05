# SPEC-003 — Node Intelligence and Differential Tree Interface

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Candidate normative specification; implementation and empirical validation pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification operationalizes Per-Node Intelligence (PNI) and hierarchical differential tree intelligence as proposed in [CICWE-005](../papers/CICWE-005-CCC-Encoding-and-Per-Node-Intelligence.md) and [CICWE-006](../papers/CICWE-006-Node-Hierarchical-Differential-Tree-Intelligence.md). It defines a logical interface for individually addressable, selectively callable, evidence-bearing and locally evolving node intelligence. It extends [SPEC-001](SPEC-001-Generalized-Encoding-Object-and-Identity-Model.md) and interoperates with [SPEC-002](SPEC-002-Shared-Euclidean-Encoding-and-Cross-Space-Alignment.md).

MUST, MUST NOT, SHOULD and MAY express requirements of this candidate profile. The profile does not redefine CCC, UTN or the canonical Subject-SOS role trees. Existing role definitions remain authoritative; a generic refinement tree MUST NOT be substituted for them. A node need not own a processor, model, or private copy of every method. Logical ownership, execution placement and evidential authority are distinct.

![Fig-005-Per-Node-Intelligence-and-Hierarchical-Differential-Trees.png](../figures/Fig-005-Per-Node-Intelligence-and-Hierarchical-Differential-Trees.png)

## 2. Architectural invariants

- **Identity stability:** a node MUST retain its GEO identity through ordinary refinement and encoding changes.
- **Independent organization dimensions:** Subject-SOS role, Perspective and refinement granularity MUST be separately declared.
- **Selective addressability:** qualified branches and methods MUST be independently resolvable without requiring full tree evaluation.
- **Explicit semantics:** a parent-child edge MUST NOT imply inheritance, exhaustive coverage or metric additivity without a declared contract.
- **Qualification before authority:** branch existence, depth, confidence and frequency MUST NOT substitute for scoped qualification.
- **Unknown preservation:** absent, unvisited, stale and unresolved distinctions MUST NOT be interpreted as negative observations.
- **Evidence preservation:** delegated execution MUST preserve evidence lineage and task authority.
- **Controlled growth:** local revisions MUST account for downstream dependencies and preserve recoverable history.

## 3. Node and tree records

Following CICWE-005, a logical node is

$$N_u=(u,T_u,P_u,M_u,K_u,A_u,E_u,H_u,V_u).$$

These terms denote identity, differential structures, perspectives, metric references, knowledge, capabilities, evidence, development history and version/qualification information. The following candidate interface is a projection of that model, not a replacement physical schema.

| Field | Requirement | Semantics |
|---|---|---|
| owner | MUST | GEO identity and pinned revision |
| node_id, version | MUST | Stable resource identity and immutable revision |
| perspectives | MUST | Declared interpretation scopes |
| trees | MUST | Versioned tree-view references; may be empty |
| metrics | MUST | Native metric definitions or references |
| knowledge | MUST | Local assertions and evidence references |
| capabilities | MUST | Versioned callable method contracts |
| qualifications | MUST | Scoped operation qualifications |
| residuals | MUST | Explicit unresolved distinctions |
| provenance | MUST | Origin, lineage and development history |

A node may initially be a Space Holder with no qualified trees or methods. Multiple nodes may reference the same method or tree definition. A node reference MUST resolve through the GEO registry or explicitly report an unresolved dependency.

A tree view is $T_{u,p,v}=(B,H,r)$, with branch records $B$, refinement edges $H$, and root $r$. Each view MUST have a unique root, connected branches, one refinement parent per non-root branch and no refinement cycle. Shared substructures MAY be exposed through references or separate views; semantic references MUST NOT silently become refinement edges. A forest of role-specific trees is permitted. Tree identity MUST NOT replace node identity.

## 4. Branch and refinement contracts

| Field | Requirement | Semantics |
|---|---|---|
| branch_id, version | MUST | Stable branch identity and immutable revision |
| role_ref | MUST | Existing role reference or explicit unresolved marker |
| perspective | MUST | Interpretation under which the distinction applies |
| distinction | MUST | Meaning, value type and applicability |
| granularity | MUST | Declared resolution or refinement scope |
| value | MAY | Typed observation; absence is not zero or false |
| method_ref | MAY | Versioned evaluator and invocation signature |
| dependencies | MUST | Typed versioned references |
| qualifications | MUST | Operation, scope, evidence and freshness |
| coverage | MUST | Domain covered, excluded and unresolved |
| residuals | MUST | Open issues and conflicting observations |
| cost_estimate | MAY | Estimated evaluation cost with units |

Role references MUST preserve the semantics of the existing Subject-SOS organization. The MVP MAY use an opaque external role reference; unresolved role semantics MUST prohibit operations that require them. No new canonical role taxonomy is introduced here.

Refinement edges MUST declare their semantic kind. Candidate kinds are `descriptive_group`, `narrower_scope`, `finer_measurement`, `exception`, and `partition_member`. These are interface-level refinement kinds, not Subject-SOS roles. A partition MUST declare its domain and evidence for exhaustiveness and disjointness before supporting coverage inference. An exception MUST NOT inherit a positive parent conclusion automatically. Aggregation MUST specify units, missing-value handling, overlap policy and applicable versions. A branch can be shallow and mature, or deep and provisional; depth is not a qualification measure.

## 5. Addressing and invocation

A branch address MUST identify node, tree, branch, perspective and relevant revisions. Implementations MAY expose a convenient current-version alias, but qualified execution MUST resolve and pin the actual revisions. A stale pinned revision MAY be inspected historically without being authorized for current execution.

| Operation | Required input | Result |
|---|---|---|
| resolve_node | GEO reference, revision policy | node or explicit resolution failure |
| resolve_branch | tree and branch address | branch and qualification metadata |
| enumerate_refinements | branch, scope, budget | children, coverage and continuation |
| evaluate_distinction | branch, task, inputs | typed observation or unresolved result |
| invoke_method | method, inputs, task, budget | typed output and evidence trace |
| refine | expected revision, proposed delta | candidate revision or conflict |
| qualify | operation, scope, evidence, policy | scoped qualification or rejection |

A task contract MUST declare required distinctions, perspective, acceptance criteria, evidence policy, allowed approximations and resource limits. Mandatory distinctions MUST be evaluated or discharged by a qualified implication. Optional refinements MAY be prioritized by expected task utility minus cost, but the priority MUST NOT override mandatory checks. Direct invocation of a fine branch is allowed when its applicability and dependencies are satisfied. Parallel calls MUST preserve dependency and evidence semantics.

Responses MUST distinguish execution status from domain outcome. A successful evaluation can return a verified false predicate. Candidate statuses include `ok`, `unknown`, `unsupported`, `stale`, `rejected`, `conflict`, and `budget_exhausted`. Each response MUST expose the resolved versions, relevant evidence, visited and unresolved requirements, coverage and residuals. A partial result MUST NOT claim exhaustive coverage. Recursive invocation MUST share a bounded budget across nested calls; resetting the budget at every child is prohibited.

## 6. Safe exclusion and native computation

For a minimization task with inclusive acceptance threshold $\tau$, a branch may be excluded if a qualified lower bound $L_b$ on every relevant completion satisfies $L_b>\tau$. The bound MUST be valid for the task, perspective, versions and evidence state. A heuristic estimate MAY guide approximate search but MUST NOT be labeled a certified exclusion. Equality with the threshold is not sufficient for exclusion.

A verified mandatory predicate failure MAY exclude a candidate under a conjunctive task contract. Unknown predicates MUST remain unknown. If a mandatory predicate is false, other unresolved predicates need not be evaluated to establish failure of that conjunction, but their individual truth values remain unresolved.

Node-local evaluation can supply inputs to native CCC computation. Pair-specific correspondence, units, directional applicability and alignment evidence belong to a separate Link contract, as discussed in [CICWE-007](../papers/CICWE-007-Native-Link-Intelligence-and-Metric-Alignment.md). A node MAY invoke a link service but MUST NOT infer alignment from matching branch names or tree depth. Two-Ways CCC directional outcomes MUST preserve endpoint order. A predicate or directional qualification MUST NOT be silently converted into a symmetric metric.

## 7. Space Holder First and controlled evolution

```mermaid
flowchart TD
    H[Node or branch holder] --> P[Candidate distinction or method]
    P --> V{Scoped validation}
    V -->|Pass| Q[Qualified operation]
    V -->|Insufficient evidence| R[Explicit residual]
    Q --> U[Selective invocation]
    U --> R
    R --> D[Candidate local delta]
    D --> V
    Q -->|Relevant dependency changes| S[Stale qualification]
    S --> V
```

Structural status follows SPEC-001 (`holder`, `candidate`, `active`, `retired`); operation qualification remains separate (`candidate`, `qualified`, `stale`, `rejected`, `revoked`). A holder MAY be explored under a declared exploratory contract. It MUST NOT satisfy a qualified-only request.

A candidate delta MUST identify its base revision, triggering residual, affected branches, proposed semantic change, dependency impact and validation plan. Adding a branch, changing applicability, replacing a method, splitting a branch and revising aggregation are distinct delta kinds. An accepted update MUST create a new immutable revision. A stale base MUST cause conflict. Failed validation MUST NOT silently promote a candidate. The MVP SHOULD conservatively suspend qualifications that pin changed revisions; narrower invalidation requires evidence that unaffected scopes remain valid.

Dependent encodings, links, cached summaries and methods MUST be reconciled or marked stale. Rollback MUST restore a coherent qualified configuration, not simply overwrite a branch value. The previous revision and rejected proposal SHOULD remain inspectable. These requirements implement the local development principles in [CICWE-009](../papers/CICWE-009-Space-Holder-First-and-In-Situ-Intelligence-Co-Growth.md) and [CICWE-011](../papers/CICWE-011-Nonuniform-Maturation-and-Residual-Driven-Structural-Evolution.md).

An encoding residual is a localization signal, not proof of a defective branch. Investigators SHOULD compare competing explanations, including stale representations, missing distinctions, incompatible alignment and erroneous observations. Resource allocation SHOULD consider rare high-consequence cases, not just invocation frequency. Selection policies and successful calling paths MAY become candidate Method Objects under [CICWE-012](../papers/CICWE-012-Functional-Division-of-Encoding-Node-Link-and-Caller-Intelligence.md), subject to independent validation.

## 8. Illustrative wire record

The following candidate branch deliberately has no qualified operation. It is a holder, not an observation that voltage is zero.

```json
{
  "node_id": "node:device-a",
  "tree_id": "tree:compatibility",
  "tree_version": 1,
  "branch_id": "branch:voltage",
  "version": 1,
  "status": "holder",
  "role_ref": "unresolved",
  "perspective": "compatibility",
  "distinction": {"name": "rated voltage", "unit": "V", "type": "number"},
  "granularity": "rated value",
  "dependencies": [],
  "qualifications": [],
  "coverage": {"status": "unknown"},
  "residuals": [{"code": "OBSERVATION_MISSING", "status": "open"}],
  "provenance": {"origin": "synthetic-fixture"}
}
```

## 9. Executable bottom-up conformance fixture

The standard-library fixture isolates selective mandatory checks, explicit unknown, version pinning, bounded evaluation and certified exclusion. The synthetic family and voltage predicates are not real electrical safety criteria. Qualification and evidence are supplied as fixture assumptions, not independently verified by this code.

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Branch:
    name: str
    value: object
    version: int = 1
    qualified: bool = True
    perspective: str = "compatibility"

@dataclass(frozen=True)
class Node:
    identity: str
    version: int
    branches: tuple

def evaluate(node, required, budget, expected_version, perspective):
    visited = []
    if node.version != expected_version:
        return "stale", None, visited
    by_name = {b.name: b for b in node.branches}
    unresolved = False
    for name, expected in required:
        if budget <= 0:
            return "budget_exhausted", None, visited
        budget -= 1
        visited.append(name)
        b = by_name.get(name)
        if (b is None or not b.qualified or b.value is None
                or b.perspective != perspective):
            unresolved = True
            continue
        if b.value != expected:
            return "ok", False, visited
    return ("unknown", None, visited) if unresolved else ("ok", True, visited)

def exclude(lower_bound, threshold, certified):
    return certified and lower_bound > threshold

def revise(node, expected_version, candidate, validation_passed):
    if node.version != expected_version:
        return "conflict", node
    if not validation_passed:
        return "rejected", node
    old = {b.name: b for b in node.branches}
    previous = old.get(candidate.name)
    old[candidate.name] = replace(candidate, version=(previous.version + 1 if previous else 1))
    return "ok", Node(node.identity, node.version + 1, tuple(old.values()))

req = [("family", "A"), ("voltage", 24)]
a = Node("a", 1, (Branch("family", "B"), Branch("voltage", 24)))
b = Node("b", 1, (Branch("family", "A"), Branch("voltage", 24)))
c = Node("c", 1, (Branch("family", "A"), Branch("voltage", None)))
assert evaluate(a, req, 2, 1, "compatibility") == ("ok", False, ["family"])
assert evaluate(b, req, 2, 1, "compatibility")[:2] == ("ok", True)
assert evaluate(c, req, 2, 1, "compatibility")[:2] == ("unknown", None)
assert evaluate(b, req, 1, 1, "compatibility")[:2] == ("budget_exhausted", None)
assert evaluate(b, req, 2, 1, "other")[:2] == ("unknown", None)
assert exclude(11, 10, True) and not exclude(10, 10, True) and not exclude(11, 10, False)
status, updated = revise(c, 1, Branch("voltage", 24), True)
assert status == "ok" and updated.identity == c.identity and updated.version == 2
assert c.branches[1].value is None and updated.branches[1].version == 2
assert evaluate(updated, req, 2, 1, "compatibility")[0] == "stale"
assert revise(updated, 1, Branch("voltage", 12), True)[0] == "conflict"
assert revise(updated, 2, Branch("voltage", 12), False) == ("rejected", updated)
print("11 illustrative assertions passed")
```

The fixture does not implement tree topology validation, role adapters, actual evidence resolution, dependency propagation, recursive budgets or a full CDE transaction engine. Its validation flag is an injected test input. Production qualification MUST NOT rely on such an unverified flag.

## 10. Candidate conformance matrix

| ID | Test | Required outcome |
|---|---|---|
| NODE-01 | Change encoding | Node identity unchanged |
| NODE-02 | Register empty holder | Registration allowed; qualified invocation denied |
| NODE-03 | Resolve exact branch revision | Correct version and perspective returned |
| NODE-04 | Introduce refinement cycle or multiple parents | Tree view rejected |
| NODE-05 | Add semantic cross-reference | No implicit refinement or inheritance |
| NODE-06 | Unresolved required role | Explicit unsupported or unknown result |
| NODE-07 | Missing mandatory observation | Unknown, not false |
| NODE-08 | Verified mandatory mismatch | Safe conjunctive rejection; unvisited values unresolved |
| NODE-09 | Exhaust evaluation budget | Explicit exhaustion; no false qualification |
| NODE-10 | Heuristic bound or threshold equality | No certified exclusion |
| NODE-11 | Mismatched perspective or stale version | Qualified use blocked |
| NODE-12 | Aggregate overlapping branches without contract | Aggregation denied |
| NODE-13 | Invoke pair comparison without alignment | Explicit unresolved alignment |
| NODE-14 | Revise with stale base or failed validation | Conflict or rejection; old revision preserved |
| NODE-15 | Change a pinned dependency | Affected qualifications suspended or revalidated |
| NODE-16 | Roll back accepted delta | Coherent references and qualification restored |

All sixteen tests are normative targets for this candidate profile; the illustrative fixture covers only selected cases.

## 11. MVP sequence and evaluation

1. Implement GEO-backed node and branch resolution, immutable revisions and a tree topology validator.
2. Implement typed predicates, explicit unknown, scope checking and a bounded selective evaluator.
3. Add evidence resolution, qualification policies, refinement-edge semantics and safe exclusion contracts.
4. Connect the native evaluator to Link and Encoding interfaces; record dependency pins and coverage.
5. Implement candidate deltas, regression checks, invalidation and recoverable commit/rollback.
6. Compare fixed and learned refinement policies only after conformance tests pass.

Use a flat short-circuit registry with identical observations and predicates as a competitive baseline, alongside exhaustive tree traversal and encoding-only retrieval. Keep candidate coverage, evidence policy and task distribution controlled. Measure correctness, unresolved rate, mandatory-check violations, branch evaluations, latency, maintenance cost and regression after updates. Separate retrieval recall from native qualification accuracy. Include rare exceptions and perspective shifts. A tree is not justified merely by reducing calls relative to an unnecessarily exhaustive baseline.

## 12. Explicit residuals and relay opportunities

Open issues include canonical Subject-SOS and UTN integration, shared tree-view synchronization, qualification of partition and aggregation contracts, evidence independence, learned refinement selection, concurrent revisions, cross-node dependency propagation and recursive invocation termination. The MVP uses strict revision pins and conservative invalidation; more selective strategies require separate validation. Neither the logical record nor the synthetic fixture establishes superiority over learned or flat representations.

Recursive node organization should remain compatible with [CICWE-010](../papers/CICWE-010-Generalized-Encoding-Objects-and-Recursive-Node-Link-Intelligence.md). The subsequent Link interface should specify pair-specific alignment rather than duplicate the node-local hierarchy. This specification provides a bounded, testable starting point for Collective Learning: preserve the distinction, expose its method, retain its evidence, and evolve it only through qualified deltas.
