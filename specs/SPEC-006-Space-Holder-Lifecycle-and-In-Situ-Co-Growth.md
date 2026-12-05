# SPEC-006 — Space Holder Lifecycle and In-Situ Co-Growth

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Candidate normative specification; implementation and empirical validation pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification defines the lifecycle of provisional intelligence structures and the coordination of their incremental development. It operationalizes [CICWE-009](../papers/CICWE-009-Space-Holder-First-and-In-Situ-Intelligence-Co-Growth.md) and [CICWE-011](../papers/CICWE-011-Nonuniform-Maturation-and-Residual-Driven-Structural-Evolution.md). It composes the identity, representation, native structure and calling interfaces of SPEC-001 through SPEC-005.

A Space Holder reserves an addressable structural commitment before its contents or capabilities become mature. It is neither a fabricated knowledge value nor a promise that the intended capability will eventually be attainable. In-situ growth attaches new intelligence to its relevant logical identity and operational context; it does not require physical colocation or immediate online training.

MUST, MUST NOT, SHOULD and MAY express requirements of this candidate profile. This profile does not replace canonical UTN, Subject-SOS, CCC, Two-Ways CCC or CDE specifications. The proposed local transaction interface is a minimal integration contract, not a complete CDE engine.

![Fig-005-Per-Node-Intelligence-and-Hierarchical-Differential-Trees.png](../figures/Fig-005-Per-Node-Intelligence-and-Hierarchical-Differential-Trees.png)

---

![Fig-008-Space-Holder-First-and-In-Situ-Co-Growth.png](../figures/Fig-008-Space-Holder-First-and-In-Situ-Co-Growth.png)


## 2. Architectural invariants

- **Space Holder First:** provisional structural registration MAY precede mature knowledge, geometry or methods.
- **Existence versus authority:** structural existence MUST NOT confer operational qualification.
- **Stable addressability:** refinement MUST preserve identity when the declared identity semantics remain unchanged.
- **Explicit Residual:** unknown, contradictory, unvisited and stale information MUST NOT be converted into zero, false or verified success.
- **Nonuniform maturation:** different resources and scopes MAY mature independently; depth, age and invocation frequency MUST NOT substitute for qualification.
- **Dependency-aware co-growth:** changes MUST trigger reconsideration of affected consumers, including transitive dependencies.
- **Conformance before runtime:** candidate revisions MUST NOT enter qualified runtime use before applicable validation.
- **Recoverable evolution:** failed or deferred changes MUST preserve accepted state and retain diagnostic provenance.

## 3. Space Holder record and registration

The logical holder model follows CICWE-009:

$$H=(id,kind,scope,I,status,v,D,R).$$

The holder record extends or references the GEO registry in [SPEC-001](SPEC-001-Generalized-Encoding-Object-and-Identity-Model.md). A holder need not be a separate GEO when it is a locally addressable branch or resource. Its reference MUST nevertheless resolve unambiguously within its owner and revision.

| Field | Requirement | Meaning |
|---|---|---|
| id, version | MUST | Stable identity and immutable positive revision |
| kind | MUST | Registered holder family |
| owner_ref | MAY | Versioned owner for a subordinate resource |
| scope | MUST | Intended structural and semantic commitment |
| interfaces | MUST | Permitted exploratory and candidate operations |
| status | MUST | Structural lifecycle state |
| dependencies | MUST | Typed versioned dependencies, possibly unresolved |
| qualifications | MUST | Separate scoped operational records |
| residuals | MUST | Explicit unresolved obligations |
| provenance | MUST | Origin, observations and revision lineage |
| review_condition | SHOULD | Trigger or deadline for reconsideration |

Candidate holder families include encoding, node, differential branch, link, perspective, method and organizational policy. These are resource families, not a replacement Subject-SOS role taxonomy. A holder MUST declare sufficient scope to distinguish it from unrelated resources. An implementation SHOULD detect duplicate registration requests using explicit identity or idempotency keys, not geometric similarity.

| Holder family | Minimum commitment | Not established by registration |
|---|---|---|
| Encoding | Owner and intended representation interface | Coordinates, metric fidelity |
| Node | Object identity and local interface | Complete distinctions or methods |
| Branch | Parent, role reference and refinement scope | Truth or exhaustive coverage |
| Link | Endpoint identities and relationship scope | Alignment or directional substitution |
| Perspective | Intended interpretation scope | Applicability or calibrated metrics |
| Method | Signature and intended responsibility | Correctness or transferability |
| Policy | Decision scope and permitted actions | Improved organization |

The holder MAY contain no numeric value. If provisional values exist, they MUST be labeled and excluded from qualified-only operations. Empty evidence is not negative evidence. A holder MAY remain unresolved indefinitely, but its resource allocation and review conditions SHOULD be explicit.

## 4. Lifecycle and scoped qualification

Structural states follow SPEC-001: `holder`, `candidate`, `active`, `retired`. Operational states are independently recorded as `candidate`, `qualified`, `stale`, `rejected`, `revoked`. A structural transition creates a new revision; operational records are scoped and versioned. The current view may change without erasing historical records.

| Transition | Preconditions and effect |
|---|---|
| Register → holder | Valid identity, scope and interface; no operational authority |
| Holder → candidate | Proposed content or capability with provenance |
| Candidate → active | Structural acceptance under declared invariants; no automatic qualification |
| Candidate qualification → qualified | Independent evidence satisfies the operation contract |
| Qualified → stale | Relevant dependency or validity condition changes |
| Stale → qualified | New validation against current dependencies, recorded as a new qualification |
| Candidate → rejected | Failed validation; retain failure evidence without promotion |
| Qualified → revoked | Explicit withdrawal of authority, with reason |
| Live structure → retired | Preserve history and handle dependent references |

```mermaid
flowchart TD
    H[Holder] --> C[Candidate revision]
    C --> A[Active structural revision]
    C --> V{Scoped validation}
    A --> V
    V -->|Pass| Q[Qualified operation]
    V -->|Fail or insufficient evidence| R[Reject or defer candidate]
    Q -->|Dependency change| S[Stale qualification]
    S --> V
    R --> C
    A --> T[Retired with provenance]
```

Qualification MUST identify the capability revision, operation, perspective, direction where applicable, input scope, evidence, dependencies and validity conditions. Failure in one scope MUST NOT automatically revoke unrelated qualifications. A qualified-only caller MUST reject a holder or stale qualification, invoke a qualified fallback, or abstain. Exploratory execution MAY use a holder if the task permits it and results are labeled candidate. A retired identity MUST NOT be reused for an unrelated subject.

## 5. In-situ development across computational planes

The accepted state is modeled as

$$S_t=(E_t,N_t,L_t,O_t,\pi_t),$$

where E, N and L are representation, node and link resources, O denotes organizational structures and pi denotes calling and allocation policy. A growth event MAY affect any subset. Co-growth means coordinated development through dependencies, not simultaneous mutation or equal maturity.

| Plane or locus | Candidate growth action | Required downstream consideration |
|---|---|---|
| Encoding | Fit coordinates, recalibrate, branch space | Indexes, thresholds, mappings and retrieval consumers |
| Node | Add distinction, refine branch, replace method | Links, dependent methods and encodings |
| Link | Align branches, revise directional method | Directional consumers and composed relationships |
| Caller | Change granularity or calling path | Coverage, evidence authority and termination |
| Organization | Promote shared method, redistribute responsibility | Interfaces, transition costs and regression obligations |

Encoding changes MUST comply with [SPEC-002](SPEC-002-Shared-Euclidean-Encoding-and-Cross-Space-Alignment.md). Node and link growth MUST comply with [SPEC-003](SPEC-003-Node-Intelligence-and-Differential-Tree-Interface.md) and [SPEC-004](SPEC-004-Native-Link-Intelligence-and-Directional-Alignment.md). Caller changes MUST preserve [SPEC-005](SPEC-005-Perspective-Granularity-and-Multi-Plane-Calling.md) task contracts. External learning services MAY propose updates, but their output MUST enter the same qualification process as local proposals.

A new distinction need not be added to every node. A link need not be materialized for every pair. A qualified native operation MAY remain usable while an encoding is stale, provided its own dependencies remain valid. Conversely, a useful approximate encoding does not qualify a missing native method. Growth MAY simplify, consolidate or remove structure rather than increase its size.

## 6. Dependency-scoped invalidation and coherent snapshots

Every qualification MUST declare the revisions on which its authority depends. A dependency index SHOULD support reverse lookup. When a revision changes, the MVP MUST conservatively suspend current qualifications that depend directly or transitively on the superseded revision. Scope-sensitive exceptions require evidence that the changed portion cannot affect the consumer contract; they are not assumed by default.

For a changed set C, define the affected closure as the least fixed point of

$$A_{k+1}=A_k\cup\{a:D(a)\cap A_k\ne\varnothing\},\qquad A_0=C.$$

Here dependencies are revision-aware references, and the closure is computed over the pre-change accepted dependency graph. A production implementation MUST include qualifications, caches, indexes and policies that consume affected results. Missing dependency coverage MUST trigger broader suspension or revalidation rather than unsupported claims of independence. The MVP assumes an acyclic validation dependency graph; semantic reference cycles are distinct.

A snapshot MUST bind the relevant revisions and qualification records coherently. A historical snapshot MAY remain available for explicitly historical queries, subject to revocation and evidence validity policy. It MUST NOT be represented as current. A newly committed node revision and an alignment pinned to its previous revision MUST NOT be combined as a freshly qualified result. Stale resources can remain addressable for diagnosis and exploratory use.

## 7. Residual-driven growth and nonuniform maturation

A residual record MUST identify the observed discrepancy, task, perspective, relevant revisions, evidence lineage and unresolved scope. It SHOULD retain competing explanations, proposed probes and review conditions. Numerical residuals require comparable quantities; semantic or operational discrepancies may remain typed nonnumeric records.

| Residual | Candidate localization action |
|---|---|
| Geometric distortion | Check calibration, metric semantics and projection |
| Missing distinction | Inspect node branches and task coverage |
| Directional failure | Check endpoint alignment, conditions and evidence |
| Repeated expensive calls | Compare alternative calling methods |
| Conflicting evidence | Trace lineage and obtain discriminative observations |

A residual MUST NOT be treated as proof of its cause. The system SHOULD prefer low-cost probes that distinguish competing explanations before committing structural changes. An LLM-generated proposal MUST remain a candidate until validated; repeated agreement from shared evidence does not constitute independent corroboration.

Following CICWE-011, maturity MAY be represented by a scoped profile of qualification, coverage, evidence, freshness, robustness and cost. A single scalar MUST NOT replace mandatory qualification. Development allocation SHOULD reserve resources for critical revalidation, rare consequential cases and exploration. Frequency-only allocation MUST NOT silently remove required long-tail coverage. An unresolved holder SHOULD retain a review condition even when deprioritized.

## 8. Candidate growth transaction and operations

A growth transaction MUST declare transaction identity, base snapshot, target revisions, intended scope, proposed delta, affected dependency set, validation obligations, expected benefit, evidence and recovery strategy. The proposed affected set MUST be checked against the actual dependency closure. Staging MUST NOT mutate the accepted snapshot.

```mermaid
flowchart TD
    O[Observe task and residual] --> L[Localize competing causes]
    L --> P[Propose constrained delta]
    P --> S[Stage isolated candidate]
    S --> V{Validate scope and regressions}
    V -->|Pass and base current| C[Atomic commit and invalidate dependents]
    V -->|Fail or conflict| R[Retain accepted state and archive residual]
    C --> Q[Requalify affected capabilities]
    Q --> O
    R --> L
```

| Operation | Required behavior |
|---|---|
| `register_holder` | Reserve identity and scope without authority |
| `resolve_holder` | Resolve exact or current revision explicitly |
| `observe` | Attach evidence and residual to task context |
| `propose_delta` | Declare candidate change and base snapshot |
| `stage_delta` | Construct isolated candidate and dependency impact |
| `validate_delta` | Check invariants, evidence, regression and resources |
| `commit_delta` | Recheck base and atomically publish accepted state |
| `requalify` | Establish new scoped authority against current dependencies |
| `retire_or_branch` | Preserve lineage and reconcile references |
| `recover` | Restore coherent state or perform declared compensation |

Responses MUST distinguish success, candidate, insufficient evidence, stale dependency, version conflict, rejected and deferred outcomes. Commit MUST NOT overwrite a newer accepted state. A rejected candidate MUST leave accepted state unchanged. Recovery after a committed change SHOULD create a new audited revision rather than reuse a version identifier. External irreversible effects require isolation or compensation; this profile does not promise physical rollback.

## 9. Illustrative wire record

```json
{
  "id": "node:component-a:thermal-branch",
  "version": 1,
  "kind": "differential_branch",
  "owner_ref": {"target_id": "node:component-a", "target_version": 1, "relation": "references"},
  "scope": "continuous-duty thermal limit under declared conditions",
  "interfaces": ["collect_observation", "propose_distinction"],
  "status": "holder",
  "dependencies": [],
  "qualifications": [],
  "residuals": [{"id": "res:thermal-1", "type": "missing_evidence", "detail": "continuous-duty measurement unavailable"}],
  "provenance": {"origin": "task:component-selection"},
  "review_condition": "new continuous-duty measurement received"
}
```

This is a proposed subordinate holder record, not a complete GEO serialization. It deliberately omits a thermal value. A later measurement may support a candidate distinction; it cannot establish unrelated operational capabilities.

## 10. Executable bottom-up conformance fixture

The following Python 3 example models an immutable-by-convention snapshot, a holder, two dependent resources and an unrelated resource. The validation predicate is synthetic. It demonstrates conservative transitive invalidation, conflict rejection and explicit requalification, not a production transaction engine.

```python
from copy import deepcopy

state = {"epoch": 1, "resources": {
    "node": {"v": 1, "status": "holder", "q": "candidate", "value": None, "deps": {}},
    "link": {"v": 1, "status": "holder", "q": "candidate", "deps": {"node": 1}},
    "index": {"v": 1, "status": "holder", "q": "candidate", "deps": {"link": 1}},
    "other": {"v": 1, "status": "active", "q": "qualified", "deps": {}}
}}

def eligible(s, key, seen=frozenset()):
    r = s["resources"][key]
    if key in seen or r["status"] != "active" or r["q"] != "qualified":
        return False
    return all(d in s["resources"] and s["resources"][d]["v"] == v
               and eligible(s, d, seen | {key}) for d, v in r["deps"].items())

def grow(s, base, value):
    if base != s["epoch"]:
        return s, "conflict"
    if type(value) not in (int, float) or not 0 <= value <= 1:
        return s, "rejected"
    out = deepcopy(s)
    rs = out["resources"]
    rs["node"].update(v=rs["node"]["v"] + 1, status="active",
                      q="qualified", value=value)
    affected = {"node"}
    while True:
        more = {k for k, r in rs.items() if set(r["deps"]) & affected}
        if more <= affected:
            break
        affected |= more
    for k in affected - {"node"}:
        if rs[k]["q"] == "qualified":
            rs[k]["q"] = "stale"
    out["epoch"] += 1
    return out, "accepted"

def requalify(s, key, deps, independent_check):
    if not independent_check or set(deps) != set(s["resources"][key]["deps"]):
        return s, False
    if not all(eligible(s, d) and s["resources"][d]["v"] == v
               for d, v in deps.items()):
        return s, False
    out = deepcopy(s)
    r = out["resources"][key]
    r.update(status="active", q="qualified", deps=dict(deps))
    # This fixture refreshes qualification metadata, not resource content.
    out["epoch"] += 1
    return out, True

assert state["resources"]["node"]["value"] is None
assert not eligible(state, "node")
s1, result = grow(state, 1, 0.6)
assert result == "accepted" and eligible(s1, "node")
assert state["resources"]["node"]["v"] == 1
s2, ok = requalify(s1, "link", {"node": 2}, True)
assert ok and eligible(s2, "link")
s3, ok = requalify(s2, "index", {"link": 1}, True)
assert ok and eligible(s3, "index")
s4, result = grow(s3, s3["epoch"], 0.8)
assert result == "accepted" and s4["resources"]["link"]["q"] == "stale"
assert s4["resources"]["index"]["q"] == "stale" and not eligible(s4, "index")
assert eligible(s4, "other") and s4["resources"]["other"] == s3["resources"]["other"]
assert grow(s4, s3["epoch"], 0.9) == (s4, "conflict")
assert grow(s4, s4["epoch"], 1.5) == (s4, "rejected")
assert requalify(s4, "link", {"node": 2}, True) == (s4, False)
assert requalify(s4, "link", {"node": 3}, False) == (s4, False)
s5, ok = requalify(s4, "link", {"node": 3}, True)
assert ok and eligible(s5, "link") and not eligible(s5, "index")
print("Fourteen fixture assertions passed.")
```

The fixture treats qualification refresh as metadata rather than a content revision. Its epoch identifies the resulting snapshot. Real qualification records require their own immutable identifiers, evidence and audit history. The Boolean validation input is a stand-in for independent validation, not evidence. The fixture assumes a complete fixed dependency graph and serial execution; atomic persistence, concurrent writers, revocation and external effects are not implemented.

## 11. Candidate conformance matrix

| ID | Test | Required outcome |
|---|---|---|
| GROW-01 | Register empty holder | Addressable; no fabricated value |
| GROW-02 | Qualified-only call to holder | Refuse or qualified fallback |
| GROW-03 | Refine same identity | New immutable revision |
| GROW-04 | Structural activation alone | No automatic qualification |
| GROW-05 | Change direct dependency | Suspend affected authority |
| GROW-06 | Change transitive dependency | Suspend downstream authority |
| GROW-07 | Unrelated resource | Preserve valid authority |
| GROW-08 | Stale base commit | Conflict; no overwrite |
| GROW-09 | Failed candidate validation | Accepted state unchanged |
| GROW-10 | Requalify against old revision | Reject |
| GROW-11 | Requalify without evidence | Reject or defer |
| GROW-12 | Mix incompatible snapshots | Reject qualified result |
| GROW-13 | Missing dependency coverage | Broader suspension or revalidation |
| GROW-14 | Retire or branch identity | Preserve lineage and resolve dependents |
| GROW-15 | Rare mandatory task | Preserve required coverage or abstain |
| GROW-16 | Irreversible external effect | Isolation or declared compensation |

These are candidate acceptance tests, not a claim of completed implementation. The fixture exercises a subset of the matrix.

## 12. MVP sequence and evaluation

Start with a local holder registry, manually declared scopes, exact revision dependencies and a serial snapshot store. Implement exploratory versus qualified invocation, then isolated staging and conservative invalidation. Add evidence-backed requalification and residual archives before introducing automatic proposals. Finally compare alternative holder allocation and co-growth policies on held-out chronological task streams.

Compare eager construction, ordinary lazy initialization, independent native growth, incremental embedding and periodic global rebuild under matched task contracts, observations and budgets. Measure time to first qualified capability, cumulative construction and maintenance cost, coverage, abstention, invalidation fan-out, missed invalidations, regression rate and recovery cost. Record failed proposals and validation overhead. A benefit explained entirely by lazy initialization does not establish an additional advantage of coordinated co-growth.

## 13. Explicit residuals and relay opportunities

Open implementation questions include distributed identity and transaction consistency, incomplete dependency discovery, scope-sensitive invalidation, automatic holder creation, evidence independence, long-tail allocation, and recovery from irreversible effects. Full UTN and Subject-SOS integration and canonical CDE conformance require separate work. The MVP does not assume that every residual is reducible or every holder should mature.

[CICWE-013](../papers/CICWE-013-Dynamic-Functional-Redistribution-and-Bidirectional-Distillation.md) motivates cross-plane transfer as a source of candidate growth. [CICWE-014](../papers/CICWE-014-Intelligence-Organization-Method-Learning-and-Growing-Hybrid-Intelligence.md) motivates learning the policies that decide when to reserve, refine, validate, consolidate or retire intelligence. Such policies MUST themselves be evaluated and qualified before persistent deployment. Collective Learning should retain failed growth trajectories and their applicability boundaries alongside successful methods.

The intended outcome is a growing, inspectable hybrid intelligence substrate, not a claim that autonomous intelligence evolution has already been achieved.
