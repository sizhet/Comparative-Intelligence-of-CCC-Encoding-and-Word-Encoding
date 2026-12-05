# SPEC-005 — Perspective, Granularity, and Multi-Plane Calling

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Candidate normative specification; implementation and empirical validation pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification defines the coordination interface for task-dependent selection of perspectives, refinement granularity and computational planes. It operationalizes [CICWE-008](../papers/CICWE-008-Encoding-Node-Link-Multi-Plane-Intelligence.md) and [CICWE-012](../papers/CICWE-012-Functional-Division-of-Encoding-Node-Link-and-Caller-Intelligence.md). It composes the identity, encoding, node and link interfaces of SPEC-001 through SPEC-004 without replacing their semantics.

The objective is not to construct a universal pipeline, but to make alternative calling paths comparable, inspectable and eventually learnable. MUST, MUST NOT, SHOULD and MAY express requirements of this candidate profile. The profile does not redefine UTN, Subject-SOS, CCC or Two-Ways CCC. A caller is a logical coordinating locus and need not be a fourth peer representation plane or a central processor.

![Fig-003-LLM-Distributed-Transformation-and-Caller-Intelligence.png](../figures/Fig-003-LLM-Distributed-Transformation-and-Caller-Intelligence.png)

---

![Fig-007-Encoding-Node-Link-Multi-Plane-Architecture.png](../figures/Fig-007-Encoding-Node-Link-Multi-Plane-Architecture.png)

---

![Fig-009-Generalized-Encoding-Objects-and-Recursive-Node-Link-Roles.png](../figures/Fig-009-Generalized-Encoding-Objects-and-Recursive-Node-Link-Roles.png)

---

## 2. Architectural invariants

- **Task primacy:** the task contract MUST determine required semantics, evidence, coverage and permissible approximation.
- **Perspective explicitness:** a perspective MUST NOT be inferred solely from coordinates, branch names or organizational membership.
- **Granularity independence:** role semantics, refinement depth and operational maturity MUST remain distinct.
- **Flexible cooperation:** E–N–L invocation MUST NOT require a fixed order or mandatory participation of every plane.
- **Authority preservation:** routing and execution delegation MUST NOT silently transfer evidential authority.
- **Bounded recursion:** delegated calls MUST preserve termination and resource obligations.
- **Explicit uncertainty:** omitted, unavailable and unvisited resources MUST NOT be treated as verified negative evidence.
- **Recoverable learning:** a proposed calling policy MUST NOT acquire persistent operational authority merely by producing a successful trace.

## 3. Perspective registry and selection

A perspective is a declared interpretation and organization scope. It may expose a particular subset of distinctions, metric definitions, relationship types and operations. It is not necessarily a coordinate space, a physical plane, or an independent observation source.

| Field | Requirement | Meaning |
|---|---|---|
| perspective_id, version | MUST | Stable identity and immutable revision |
| semantic_scope | MUST | Intended questions and applicable population |
| role_refs | MUST | Existing Subject-SOS role references, possibly unresolved |
| distinction_refs | MUST | Applicable node and branch resources |
| metric_refs | MUST | Applicable measurement and comparison contracts |
| capability_refs | MUST | Candidate or qualified operations |
| dependencies | MUST | Versioned inputs, mappings and policies |
| qualifications | MUST | Scoped operational authority |
| residuals | MUST | Missing or conflicting conditions |
| status, provenance | MUST | Structural lifecycle and lineage |

A perspective MAY be registered as a Space Holder before its distinctions and methods mature. Structural status follows [SPEC-001](SPEC-001-Generalized-Encoding-Object-and-Identity-Model.md). A holder MUST NOT satisfy a qualified-only request. A qualified perspective does not confer qualification on every associated operation.

The caller MUST distinguish a task-required perspective from a candidate auxiliary perspective. Auxiliary perspectives MAY assist localization or generate hypotheses. Substituting a perspective for a mandatory evaluation MUST require an explicit semantic correspondence and scoped qualification. A cross-space coordinate mapping from [SPEC-002](SPEC-002-Shared-Euclidean-Encoding-and-Cross-Space-Alignment.md) does not by itself establish such correspondence.

Multiple perspectives MAY coexist for one GEO. They may share underlying observations; their outputs MUST NOT be counted as independent corroboration without lineage analysis. Conflicting interpretations SHOULD remain separately inspectable. A new perspective revision MUST preserve prior records and identify affected qualifications. The MVP SHOULD use a manually curated registry and exact revision matching. Dynamic perspective discovery, selection and qualification are subsequent research objectives.

## 4. Granularity and selective refinement

Granularity denotes the level of distinction or computation needed by a task, not a universal numeric depth. A granularity request MUST identify the relevant perspective, operation and required resolution or branch coverage. A coarse method can be exact for a coarse question; a fine method can still be unqualified.

| Granularity dimension | Example |
|---|---|
| Object | Component versus assembled subsystem |
| Distinction | Rated capacity versus capacity under a particular duty cycle |
| Relationship | General compatibility versus directional substitution |
| Method | Composite operation versus constituent calling steps |
| Organization | Whole Brain Unit versus selected internal capabilities |

The caller MAY invoke a coarse summary, refine a selected branch, expand a composite GEO or request a more detailed alignment. The interfaces of [SPEC-003](SPEC-003-Node-Intelligence-and-Differential-Tree-Interface.md) and [SPEC-004](SPEC-004-Native-Link-Intelligence-and-Directional-Alignment.md) govern the actual native operations. A caller MUST NOT invent branch correspondence from equal tree depth.

A coarse result MAY terminate refinement only if it meets the task obligations or establishes a sound exclusion. For example, a verified mandatory predicate failure can establish failure of a conjunction without evaluating other predicates. An approximate bound MAY guide exploration but MUST NOT certify exclusion unless its validity is established for the task and snapshot. Unvisited branches remain unresolved individually.

Refinement SHOULD be selective. A candidate priority is expected reduction in task uncertainty or loss divided by estimated incremental cost, subject to hard obligations. This is a heuristic, not a correctness certificate. Mandatory checks and rare high-consequence cases MUST NOT be starved by a frequency-only policy. A request for more detail MUST NOT silently change the meaning of the requested distinction.

## 5. Task and capability contracts

Following CICWE-012, a task contract can be represented as

$$q=(g,p,d,\tau,\kappa,\epsilon,B,s).$$

Here the symbols denote goal, perspective, direction, tolerance, coverage, evidence obligations, resource budget and snapshot requirement. The following wire projection adds explicit operational controls.

| Task field | Requirement | Meaning |
|---|---|---|
| task_id, goal, operation | MUST | Request identity and intended result |
| subject_refs, population | MUST | Objects or declared search universe |
| perspective_ref | MUST | Required interpretation and revision |
| direction | MUST | Ordered roles or explicitly not applicable |
| granularity | MUST | Required resolution and mandatory distinctions |
| tolerance | MUST | Allowed error, units and approximation mode |
| coverage | MUST | Required completeness or declared partial scope |
| evidence_policy | MUST | Authority, freshness and lineage obligations |
| budget | MUST | Resource limits, units and ownership |
| snapshot | MUST | Consistency requirement and pinned dependencies |
| termination_policy | MUST | Stop, abstain and delegation conditions |

A capability declaration MUST identify producer, operation, accepted types, perspective, direction, granularity, dependencies, qualification and evidence obligations. Cost estimates SHOULD state units and uncertainty. A caller MUST check eligibility before invocation and actual result qualification before acceptance. A prediction that a capability will succeed is not a qualification.

Child tasks MUST inherit relevant hard obligations. They MAY narrow scope or strengthen requirements, but MUST NOT weaken parent requirements without an explicit authorized amendment. The parent MUST account for all delegated resource consumption and unresolved obligations.

## 6. Multi-plane calling and organization

| Locus | Candidate operations | Authority boundary |
|---|---|---|
| Encoding | Retrieve, rank, approximate, map | Numerical and calibrated scope only |
| Node | Resolve branch, evaluate distinction, invoke native method | Object-local scoped evidence |
| Link | Resolve correspondence, align, compare directionally | Relationship-specific scoped evidence |
| Caller | Select, delegate, integrate, terminate | Task decision under declared obligations |

```mermaid
flowchart TD
    Q[Task contract] --> C[Caller policy]
    C <--> E[Encoding plane]
    C <--> N[Node plane]
    C <--> L[Link plane]
    N -. alignment request .-> L
    L -. refinement request .-> N
    E -. evidence drilldown .-> N
    C --> V{Evidence and coverage check}
    V -->|Satisfied| R[Scoped result]
    V -->|Unresolved| U[Refine or abstain]
    U --> C
    R -. trace .-> M[Candidate method learning]
    M -. qualified policy revision .-> C
```

Encoding-first localization, native-first mandatory checks, link-first reuse and parallel invocation are all admissible. A known identity MAY be inspected directly. A missing link MAY be computed on demand; it MUST NOT be interpreted as a zero-valued relationship. The caller MAY use an organizational index or Mountain-Echo-style calling structure to discover capabilities. Such routing structures MUST preserve the native operation contracts. The E–N–L decomposition is not identical to MES-SI RP-001's native and organizational plane distinction. Semantic coupling and algorithmic decoupling permit a routing change without a native algorithm change when the interface obligations remain satisfied.

The caller MUST distinguish execution provider from evidential authority. A shared service can execute a node method; an encoding cache can return a scoped result; neither thereby acquires authority to revise the underlying evidence. Nested callers MAY encapsulate internal paths provided the parent receives the required evidence, coverage and cost accounting.

## 7. Calling operations and response contracts

| Operation | Required behavior |
|---|---|
| `resolve_perspective` | Return exact revision or explicit unresolved status |
| `select_granularity` | Propose sufficient resolution and outstanding checks |
| `discover_capabilities` | Return scoped candidates, not guaranteed eligible providers |
| `plan_calls` | Produce a bounded candidate calling graph |
| `invoke` | Execute an eligible operation under a task contract |
| `refine_call` | Request additional resolution without losing parent obligations |
| `integrate` | Combine compatible results and preserve lineage |
| `terminate` | Check coverage, evidence, budget and result status |
| `propose_policy_delta` | Stage a versioned calling-method revision |

Each response MUST identify the producer, operation, actual snapshot, perspective, direction, granularity, result or interval, qualification, evidence references, coverage, residuals and measured cost. The caller-level outcome MAY be `qualified`, `approximate`, `unresolved` or `failed`. These outcome labels are separate from resource lifecycle and qualification enums. `failed` MUST distinguish a verified task predicate failure from an execution error; an execution error MUST NOT become a negative predicate. An approximate outcome is admissible only when the task permits it. A missing response MUST be represented explicitly.

Calling traces SHOULD record selected and alternative capabilities, selection rationale, dependencies, actual costs, visited scope, exclusions and termination reason. Trace retention MUST respect applicable access constraints. Evidence references SHOULD identify root observations so that a native measurement and its derived encoding are not counted twice.

## 8. Coverage, termination and resource control

A top-k shortlist is not a completeness certificate. For a complete eligibility search, every member of the declared population MUST be evaluated or excluded by a valid certificate. For a certified optimum, unvisited competitors MAY be excluded by sound task-specific bounds. An empty shortlist does not establish absence. If the budget expires before required coverage is obtained, the caller MUST return unresolved or a permitted approximate result with the missing scope.

Recursive invocation MUST have a finite budget and an explicit termination policy. The MVP SHOULD use a call-depth limit, an operation-count budget and active-path cycle detection keyed by operation, resource, perspective, direction, granularity and snapshot. A repeated call on a different revision is not necessarily the same call; it still consumes budget. Parallel calls MUST reserve resources before execution so aggregate spending cannot exceed the parent budget. Memoization MAY reuse a result only under a compatible contract and fresh dependencies. Cache hits do not create independent evidence.

## 9. Residuals and calling-method evolution

Encoding, node, link, organizational and evidential residuals MUST remain distinguishable. A missed candidate may arise from geometry, an incomplete index, a perspective mismatch or a poor routing policy. A residual is a localization signal, not a diagnosis. A numerical encoding residual MUST use the sign and calibration declared by its producing interface; SPEC-002 uses encoded minus native distance for comparable scalar targets. Other conventions require explicit conversion.

A candidate policy delta MUST identify base policy revision, triggering traces and residuals, proposed changes, applicable scope, affected dependencies, validation plan and recovery path. A successful trace is not yet a transferable Method Object. Candidate policies SHOULD be tested against fixed routes, native-first evaluation and competitive flat registries, including held-out tasks and counterexamples. Persistent promotion MUST require scoped validation and authorization; stale base revisions MUST cause conflict. Failed proposals SHOULD remain available for learning. These requirements connect [CICWE-011](../papers/CICWE-011-Nonuniform-Maturation-and-Residual-Driven-Structural-Evolution.md) with [CICWE-014](../papers/CICWE-014-Intelligence-Organization-Method-Learning-and-Growing-Hybrid-Intelligence.md).

Runtime selection among existing qualified routes is distinct from persistent organizational evolution. The latter MAY change functional allocation, encapsulate a recurring path or introduce a new perspective. It MUST preserve task and evidence obligations through a controlled delta. A complete CDE transaction engine is outside this profile.

## 10. Illustrative wire record

```json
{
  "task_id": "task:substitution-01",
  "goal": "find all eligible replacements",
  "operation": "directional_eligibility",
  "subject_refs": ["geo:source@1"],
  "population": ["geo:a@1", "geo:b@1", "geo:c@1"],
  "perspective_ref": "perspective:continuous-duty@1",
  "direction": "source_requirement_to_target_capability",
  "granularity": {"mandatory": ["capacity", "duty_compatibility"]},
  "tolerance": {"approximation_allowed": false},
  "coverage": "complete",
  "evidence_policy": {"require_scoped_native_qualification": true},
  "budget": {"operations": 6},
  "snapshot": "snapshot:1",
  "termination_policy": {"max_depth": 4, "on_exhaustion": "unresolved"}
}
```

The references are illustrative, not registered production resources. The operation-count budget is an MVP abstraction rather than a latency or energy guarantee.

## 11. Executable bottom-up conformance fixture

This deterministic Python fixture tests a coarse geometric shortlist, native exclusion, directional link qualification, coverage recovery, perspective mismatch, stale evidence and bounded recursion. It uses synthetic Boolean predicates, not a complete CCC implementation.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Evidence:
    value: bool | None
    perspective: str = "duty@1"
    snapshot: int = 1
    direction: str = "source-to-target"

class Budget:
    def __init__(self, limit):
        self.left = limit
    def spend(self):
        if self.left <= 0:
            return False
        self.left -= 1
        return True

def scoped(e, perspective, snapshot, direction):
    if (e.perspective, e.snapshot, e.direction) != (
        perspective, snapshot, direction
    ):
        return None
    return e.value

nodes = {"a": Evidence(False), "b": Evidence(True),
         "c": Evidence(True)}
links = {"b": Evidence(True), "c": Evidence(None)}

def search(limit, recover=True, perspective="duty@1", snapshot=1,
           direction="source-to-target"):
    budget = Budget(limit)
    population = ("a", "b", "c")
    shortlist = ("a",)  # synthetic encoding rank
    order = shortlist + tuple(x for x in population if x not in shortlist) if recover else shortlist
    outcomes = {x: None for x in population}
    trace = []
    for x in order:
        if not budget.spend():
            break
        local = scoped(nodes[x], perspective, snapshot, direction)
        trace.append(("node", x, local))
        if local is False:
            outcomes[x] = False
            continue
        if local is None or not budget.spend():
            continue
        relation = scoped(links.get(x, Evidence(None)), perspective,
                          snapshot, direction)
        trace.append(("link", x, relation))
        outcomes[x] = relation
    unresolved = tuple(x for x in population if outcomes[x] is None)
    eligible = tuple(x for x in population if outcomes[x] is True)
    return ("unresolved" if unresolved else "qualified",
            eligible, unresolved, trace, budget.left)

def guarded_call(key, active, budget, depth, max_depth=4):
    if key in active or depth >= max_depth or not budget.spend():
        return "unresolved"
    return "admitted"

r = search(6)
assert r[1] == ("b",)
assert r[2] == ("c",) and r[0] == "unresolved"
assert ("link", "a", False) not in r[3] and not any(t[:2] == ("link", "a") for t in r[3])
assert search(6, recover=False)[2] == ("b", "c")
assert search(1)[2] == ("b", "c")
assert search(6, perspective="peak@1")[1] == ()
assert search(6, snapshot=2)[2] == ("a", "b", "c")
assert search(6, direction="target-to-source")[1] == ()
assert r[4] == 1
assert guarded_call("x", {"x"}, Budget(2), 0) == "unresolved"
assert guarded_call("x", set(), Budget(2), 4) == "unresolved"
assert guarded_call("x", set(), Budget(1), 0) == "admitted"
print("12 fixture assertions passed")
```

The fixture intentionally does not certify the full search: candidate C remains unknown even after recovery. It demonstrates why recovering a valid candidate and certifying completeness are different outcomes. A flat short-circuit implementation could reproduce these results; no comparative advantage is established by this fixture.

## 12. Candidate conformance matrix

| ID | Required test | Expected outcome |
|---|---|---|
| CALL-01 | Unknown perspective | Explicit unresolved result |
| CALL-02 | Unqualified perspective substitution | No authoritative substitution |
| CALL-03 | Holder-only capability | No qualified result |
| CALL-04 | Coarse verified mandatory failure | Sound exclusion; other branches unresolved |
| CALL-05 | Unvisited branch | No inferred negative evidence |
| CALL-06 | Geometric shortlist omission | Recovery or explicit incomplete coverage |
| CALL-07 | Reverse directional request | Independent qualification required |
| CALL-08 | Stale dependency | Reconcile or reject qualification |
| CALL-09 | Duplicate evidence lineage | No independent double counting |
| CALL-10 | Budget exhaustion | Bounded termination with residual |
| CALL-11 | Active-path cycle | Bounded termination or qualified alternative |
| CALL-12 | Parallel budget reservation | No aggregate overspend |
| CALL-13 | Child weakens parent obligations | Reject unauthorized delegation |
| CALL-14 | Execution provider changes | Preserve evidential authority |
| CALL-15 | Stale policy delta base | Conflict without silent commit |
| CALL-16 | Failed policy validation | Preserve prior qualified policy and residual |

The fixture exercises portions of this matrix; the remaining tests require registry, evidence and policy transaction implementations. Passing the fixture does not establish full conformance.

## 13. MVP sequence and evaluation

1. Register fixed perspectives, typed capabilities and pinned snapshots using SPEC-001 through SPEC-004.
2. Implement deterministic task contracts, selective native calls and explicit unknown responses.
3. Add encoding-first, native-first and link-first routes with comparable trace accounting.
4. Implement coverage recovery, scoped evidence integration, recursion guards and budget enforcement.
5. Add candidate policy deltas, held-out evaluation and reversible promotion only after the preceding interfaces conform.

Evaluation SHOULD compare identical task populations, evidence access and resource budgets. Report correctness, candidate recall, certified coverage, abstention, invocation counts, latency, maintenance cost and policy revision cost. Include rare cases, perspective shifts, missing links, stale projections and correlated evidence. Report failed cases rather than only successful traces. Competitive baselines SHOULD include exhaustive native evaluation, flat short-circuit metadata, fixed encoding-first routing and a learned router with equivalent evidence access. A benefit in query latency alone does not establish a lifecycle benefit.

## 14. Explicit residuals and relay opportunities

Open work includes canonical Subject-SOS and UTN integration, dynamic perspective construction, calibrated granularity selection, cross-perspective semantic mappings, distributed budget reservation, parallel cancellation, evidence independence analysis, multi-hop alignment and full CDE transactions. The MVP deliberately chooses exact revision matching, manually declared perspectives and deterministic routing. These are conservative design decisions, not claims of optimal architecture.

[CICWE-009](../papers/CICWE-009-Space-Holder-First-and-In-Situ-Intelligence-Co-Growth.md) motivates provisional perspective and capability holders; [CICWE-010](../papers/CICWE-010-Generalized-Encoding-Objects-and-Recursive-Node-Link-Intelligence.md) motivates recursive granularity; [CICWE-013](../papers/CICWE-013-Dynamic-Functional-Redistribution-and-Bidirectional-Distillation.md) motivates changes to functional allocation. The research relay to MET and DGML-IFL is the extraction, falsification and transfer of calling methods. MES-SI provides a complementary organizational search direction, not a mandatory routing algorithm.

The central specification principle is that selecting a perspective, selecting a granularity and selecting a computational plane are related but independently accountable decisions. Their composition is itself a candidate object of Method Learning. Its value must be established through conformance and comparative experiments rather than inferred from architectural complexity.
