# SPEC-009 — Caller Context, Evidence, and Explicit Leftover

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Candidate normative specification; implementation and empirical validation pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification develops the Caller Intelligence proposed in [CICWE-012](../papers/CICWE-012-Functional-Division-of-Encoding-Node-Link-and-Caller-Intelligence.md) into a context-sensitive invocation, evidence integration and Explicit Leftover contract. It extends [SPEC-005](SPEC-005-Perspective-Granularity-and-Multi-Plane-Calling.md) and [SPEC-008](SPEC-008-Functional-Allocation-and-Redistribution-Contract.md), without replacing their task, capability, allocation or authority semantics.

A caller is not merely a dispatcher. It participates in determining what must be computed, what can be accepted, what remains unknown, and which intelligence should be invoked next. The caller MAY be a human-mediated application, an LLM-assisted controller, a deterministic program or a recursively organized intelligence unit. These implementations do not automatically possess equivalent authority or competence.

MUST, MUST NOT, SHOULD and MAY express requirements of this candidate profile. The initial MVP assumes finite declared obligations, immutable revisions, explicit evidence policies and deterministic acceptance. The proposed wire fields are extensions to existing contracts, not a new definition of CCC, UTN or Subject-SOS.

![Fig-003-LLM-Distributed-Transformation-and-Caller-Intelligence.png](../figures/Fig-003-LLM-Distributed-Transformation-and-Caller-Intelligence.png)

---

![Fig-007-Encoding-Node-Link-Multi-Plane-Architecture.png](../figures/Fig-007-Encoding-Node-Link-Multi-Plane-Architecture.png)

---

![Fig-010-Functional-Division-of-Encoding-Node-Link-and-Caller.png](../figures/Fig-010-Functional-Division-of-Encoding-Node-Link-and-Caller.png)

---

## 2. Architectural invariants

- **Context binding:** a result MUST be interpreted against the actual task context and snapshot.
- **Task preservation:** delegated calls MUST preserve relevant parent obligations.
- **Evidence separation:** a computed value MUST NOT be confused with its evidential qualification.
- **Authority preservation:** routing and integration MUST NOT silently weaken the acceptance contract.
- **Lineage preservation:** derived or repeated evidence MUST NOT be counted as independent merely because it has multiple representations.
- **Explicit Leftover:** unresolved, unvisited, conflicting and unavailable obligations MUST remain distinguishable from verified negative results.
- **Bounded closure:** termination MUST respect resource limits without manufacturing completeness.
- **Learning separation:** a successful trace MAY propose a method but MUST NOT automatically promote it.

## 3. Caller context and task obligations

The task contract of SPEC-005 is retained:

$$q=(g,p,d,\tau,\kappa,\epsilon,B,s).$$

The symbols denote goal, perspective, direction, tolerance, coverage, evidence obligations, budget and snapshot. A caller context is a versioned operational extension:

$$C_q=(id,v,q,X,O,A,H,T,R),$$

where X is contextual information, O the obligation set, A the execution allocation, H the authority map, T the calling trace and R the residual references. This notation does not imply that all context can be represented by a finite universal ontology.

| Field | Required semantics |
|---|---|
| context_id, revision | Stable identity and immutable context revision |
| task_ref, parent_context_ref | Exact task and optional delegation lineage |
| goal, subject_refs, population | Intended result and declared universe |
| perspective_ref, direction, granularity | Semantic interpretation and required resolution |
| assumptions | Explicit propositions, provenance and qualification status |
| tolerance, coverage, evidence_policy | Acceptance requirements inherited from task |
| allocation_ref, authority_ref | Versioned execution and acceptance maps |
| budget, snapshot, termination_policy | Resource ownership and consistency constraints |
| obligations | Addressable required and optional checks |
| access_policy | Permitted evidence access, disclosure and retention |

A caller MUST distinguish user-provided constraints, inferred preferences, defaults and verified facts. An LLM MAY propose interpretations of natural-language context; inferred mandatory constraints MUST be confirmed or explicitly treated as unresolved when they materially change the decision. Defaults MUST be declared. A changed goal, direction or acceptance policy requires a new context revision; it MUST NOT retroactively alter the meaning of a prior response.

Each obligation MUST identify a predicate or requested output, applicable subjects, scope, required evidence, mandatory flag and completion rule. An obligation may be satisfied by a qualified result, or discharged by a sound certificate under the task's decision semantics. For example, a verified false mandatory conjunct can decide a conjunction without resolving every other conjunct. Those other conjuncts remain individually unknown. A caller MUST NOT generalize a decision-specific discharge into a complete factual assessment.

## 4. Context propagation and recursive callers

A child context MUST reference its parent and specify which obligations it accepts, which assumptions it inherits, and which resources it may consume. It MAY narrow scope or strengthen requirements. It MUST NOT silently weaken tolerance, coverage, evidence or direction. The parent remains responsible for checking whether child responses collectively discharge the original obligations.

A local caller inside a node or link MAY encapsulate its internal implementation. It MUST expose enough of its boundary contract, lineage, coverage and unresolved conditions to support the parent decision. Encapsulation is not permission to conceal a missing mandatory check.

The identity and dependency model of [SPEC-001](SPEC-001-Generalized-Encoding-Object-and-Identity-Model.md) applies to caller and method objects. The parent MUST reserve child budgets before invocation, account for actual consumption and release unused reservations. Active-path cycle detection and finite depth or operation limits MUST prevent unbounded recursive calling. A repeated unresolved request is a potential organizational residual, not a reason to continue indefinitely.

Contextual cache reuse MUST verify compatibility of the original operation, scope, direction, snapshot, evidence policy and qualification. A cached response is not a new observation. Context access SHOULD be minimized: a provider need not receive unrelated personal, proprietary or task information to execute a local operation.

## 5. Evidence-bearing response contract

Each response MUST distinguish the result payload from the grounds for accepting it.

| Field | Required semantics |
|---|---|
| response_id, context_ref, obligation_ref | Exact invocation binding |
| producer_ref, capability_ref | Actual execution provider and operation revision |
| snapshot, dependency_refs | Versions actually used |
| perspective, direction, granularity | Actual semantic scope |
| status, result | Execution outcome and typed value or null |
| qualification_refs | Scoped operational qualification |
| evidence_refs | Supporting, contradicting or limiting evidence |
| coverage | Evaluated, excluded and unresolved scope |
| leftover_refs, residual_refs | Outstanding obligations and observed discrepancies |
| measured_cost, termination_reason | Resource accounting and stopping condition |

The caller-level outcome vocabulary of SPEC-005 remains `qualified`, `approximate`, `unresolved` and `failed`. A failed response MUST carry a failure kind distinguishing a verified negative predicate from an execution error. A Boolean false is a valid result when independently qualified; a timeout is not a Boolean false. An approximate result MUST declare its error semantics and MUST NOT satisfy an exact obligation unless the acceptance contract explicitly permits a certified inference from the approximation.

Encoding distances, node-local facts and link alignments retain their respective contracts in [SPEC-002](SPEC-002-Shared-Euclidean-Encoding-and-Cross-Space-Alignment.md), [SPEC-003](SPEC-003-Node-Intelligence-and-Differential-Tree-Interface.md) and [SPEC-004](SPEC-004-Native-Link-Intelligence-and-Directional-Alignment.md). The caller MUST NOT treat a geometric ranking as native compatibility evidence or reverse a qualified directional result without a separate basis.

## 6. Evidence lineage, integration and conflict

An evidence record MUST identify its observation or derivation, source revision, applicable scope, observation time or freshness rule, method reference, root lineage and access restrictions. Derivation records SHOULD identify transformations and input evidence. A model prediction, its verbal explanation and a cache of the prediction MAY all refer to the same underlying observation; their multiplicity does not establish independent corroboration.

Let $Roots(e)$ be the declared root observation set for evidence e. A candidate conservative independence check is

$$Roots(e_i)\cap Roots(e_j)=\varnothing.$$

Disjoint roots are necessary for independence under this simple profile, but are not sufficient to establish statistical or causal independence. Shared instruments, training data, sampling biases and common assumptions may create dependence. Unknown lineage MUST NOT be treated as proof of independence. The MVP uses explicit independence attestations in addition to nonempty disjoint root sets when independent corroboration is mandatory.

Evidence integration MUST check semantic compatibility before numerical aggregation. Different units, perspectives, directions or snapshots require an explicitly qualified alignment. Conflicting qualified evidence MUST remain visible until a declared conflict-resolution method establishes a scoped result. The caller MUST NOT resolve contradictions merely by majority vote, confidence averaging or preference for a particular computational plane.

The authority map H from SPEC-008 governs acceptance. Execution may be delegated without transferring authority. The caller MAY accept evidence through a qualified learned provider when the contract permits it; neither native origin nor learned origin alone establishes authority. Evidence access restrictions MUST survive delegation. If necessary evidence cannot be disclosed or independently checked, the response MUST declare the limitation rather than fabricate a certificate.

## 7. Explicit Leftover ledger

Explicit Leftover is the set of task obligations or scope fragments that remain undisclosed to computation, uncomputed, insufficiently supported or unresolved at a declared decision boundary. It differs from a residual: a residual records an observed discrepancy or failure signal; a leftover records what has not been established. A leftover MAY exist without any measured discrepancy, and a residual MAY exist after all required checks have executed.

| Leftover kind | Meaning |
|---|---|
| unvisited | No relevant computation performed |
| unavailable | Required capability or data inaccessible |
| insufficient_evidence | Result lacks required support |
| conflict | Incompatible evidence remains unresolved |
| stale | Dependency or evidence no longer qualifies |
| out_of_scope | Requested inference exceeds qualified scope |
| budget_exhausted | Resource limit prevented completion |
| deferred | Explicitly postponed under declared policy |

Each entry MUST carry a stable identifier, context and obligation reference, affected scope, mandatory flag, reason, known dependencies, attempted calls, possible next actions and status. Entries MAY be aggregated by a declared scope descriptor, provided aggregation preserves mandatory obligations and permits later drilldown. A leftover MUST NOT be deleted simply because a caller has stopped. Resolution requires evidence or a documented change of task scope; superseded entries retain lineage.

For a finite universe U, the MVP partitions coverage into evaluated E, soundly excluded X and unresolved L:

$$U=E\;\dot\cup\;X\;\dot\cup\;L.$$

Here evaluated means the required predicate has a qualified result; it does not merely mean a provider was invoked. A complete eligibility search requires L to be empty. For other decision contracts, a valid certificate MAY discharge a decision while L remains nonempty; the response MUST distinguish decision closure from factual completeness. Unknown universes MUST be declared as such rather than assigned a fabricated coverage percentage.

## 8. Integration, termination and method learning

```mermaid
flowchart TD
    Q[Versioned caller context] --> P[Select qualified calling path]
    P --> E[Encoding response]
    P --> N[Node response]
    P --> L[Link response]
    E --> V[Evidence and authority checks]
    N --> V
    L --> V
    V --> O[Obligation and coverage ledger]
    O --> D{Decision contract satisfied?}
    D -->|Yes| R[Scoped decision plus leftovers]
    D -->|No and budget available| P
    D -->|No and budget exhausted| U[Unresolved plus leftovers]
    R --> M[Candidate method learning]
    U --> M
```

A caller MUST stop when the decision contract is satisfied, a sound exclusion applies, or a resource or safety limit requires termination. Optional work MAY continue only within an authorized budget. If mandatory obligations remain unresolved, the caller MUST abstain or return an explicitly permitted partial result. The termination record MUST identify the decision rule, accepted evidence, remaining scope and reason for stopping.

Calling traces SHOULD preserve rejected alternatives, costs, conflicts and leftover resolution attempts, not only successful paths. These records provide candidate learning material for context interpretation, evidence selection, refinement, delegation and stopping methods. [CICWE-014](../papers/CICWE-014-Intelligence-Organization-Method-Learning-and-Growing-Hybrid-Intelligence.md) motivates learning these organizational methods. Persistent promotion MUST follow [SPEC-007](SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md) and SPEC-008, including independent validation and recovery. A leftover may motivate a Space Holder under [SPEC-006](SPEC-006-Space-Holder-Lifecycle-and-In-Situ-Co-Growth.md), but does not qualify the new capability.

## 9. Operations

| Operation | Required behavior |
|---|---|
| `bind_context` | Register immutable task interpretation |
| `delegate_context` | Preserve inherited obligations and budget |
| `accept_response` | Check actual scope, versions and authority |
| `trace_evidence` | Resolve declared lineage or report missing roots |
| `integrate_evidence` | Preserve conflicts and dependence information |
| `record_leftover` | Register unresolved obligation and reason |
| `resolve_leftover` | Attach qualifying evidence or authorized scope change |
| `evaluate_closure` | Distinguish decision closure from coverage completeness |
| `terminate` | Return scoped outcome, cost and remaining obligations |
| `propose_caller_delta` | Stage a candidate calling-method revision |

Operations MUST return explicit status, context revision, result or null, evidence references and leftover or residual references as applicable. Errors MUST NOT silently mutate accepted context or allocation.

## 10. Illustrative wire record

The following synthetic response describes an incomplete replacement-component search. A qualified negative result for A does not exclude unvisited B.

```json
{
  "context_ref": "replacement-task@1",
  "response_id": "response-01",
  "obligation_ref": "complete-eligibility",
  "producer_ref": "caller@1",
  "capability_ref": "eligibility-search@1",
  "snapshot": "catalog@3",
  "dependency_refs": ["catalog@3", "voltage-check@2"],
  "perspective": "electrical-replacement@1",
  "direction": "required-to-candidate",
  "granularity": "mandatory-voltage",
  "status": "unresolved",
  "result": null,
  "qualification_refs": ["voltage-check-q@2"],
  "evidence_refs": ["measurement-A@1"],
  "coverage": {"universe": ["A", "B"], "evaluated": ["A"], "excluded": [], "unresolved": ["B"]},
  "leftover_refs": ["leftover-B@1"],
  "residual_refs": [],
  "measured_cost": {"operations": 1},
  "termination_reason": "budget_exhausted",
  "leftovers": [{"id": "leftover-B@1", "obligation_ref": "complete-eligibility", "scope": ["B"], "mandatory": true, "kind": "budget_exhausted", "status": "open"}]
}
```

## 11. Executable Bottom-Up conformance fixture

This standard-library fixture tests a narrow finite-universe profile. The qualification and independence flags are synthetic inputs, not real-world certificates. It does not implement the full registry, authorization system or recursive caller.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Evidence:
    roots: frozenset
    attested: bool = False

@dataclass(frozen=True)
class Response:
    subject: str
    context: str
    snapshot: str
    direction: str
    qualified: bool
    value: bool | None
    evidence: Evidence


def independent(a, b):
    return bool(a.roots and b.roots and a.attested and b.attested
                and a.roots.isdisjoint(b.roots))


def integrate(universe, responses, context, snapshot, direction):
    accepted = {}
    conflicts = set()
    for r in responses:
        if (r.subject not in universe or r.context != context
                or r.snapshot != snapshot or r.direction != direction
                or not r.qualified or type(r.value) is not bool
                or not r.evidence.roots):
            continue
        if r.subject in accepted and accepted[r.subject] != r.value:
            conflicts.add(r.subject)
        accepted[r.subject] = r.value
    for subject in conflicts:
        accepted.pop(subject, None)
    leftover = set(universe) - accepted.keys()
    return accepted, leftover, conflicts


def closure(universe, responses):
    values, leftover, conflicts = integrate(
        universe, responses, "q@1", "catalog@3", "forward")
    return ("unresolved" if leftover else "qualified",
            {s for s, value in values.items() if value}, leftover, conflicts)


e = Evidence(frozenset({"measurement-A"}), True)
f = Evidence(frozenset({"measurement-B"}), True)
a = Response("A", "q@1", "catalog@3", "forward", True, False, e)
b = Response("B", "q@1", "catalog@3", "forward", True, True, f)
from dataclasses import replace
u = {"A", "B"}
assert not independent(e, e)
assert independent(e, f)
assert not independent(e, Evidence(frozenset(), True))
assert not independent(e, replace(f, attested=False))
assert closure(u, [a]) == ("unresolved", set(), {"B"}, set())
assert closure(u, [a, b]) == ("qualified", {"B"}, set(), set())
assert closure(u, [a, replace(b, snapshot="catalog@2")])[2] == {"B"}
assert closure(u, [a, replace(b, direction="reverse")])[2] == {"B"}
assert closure(u, [a, replace(b, context="q@2")])[2] == {"B"}
assert closure(u, [a, replace(b, value=None)])[2] == {"B"}
assert closure(u, [a, replace(b, qualified=False)])[2] == {"B"}
assert closure(u, [a, b, replace(b, value=False)])[3] == {"B"}
assert closure(u, [a, b, b])[0] == "qualified"
assert closure(u, [a, b, replace(b, value=False)])[0] == "unresolved"
print("14 fixture assertions passed")
```

## 12. Candidate conformance matrix

| ID | Test | Required outcome |
|---|---|---|
| CTX-01 | Changed context revision | Reject incompatible reuse |
| CTX-02 | Child weakens mandatory constraint | Reject delegation |
| CTX-03 | Reverse-direction result | Do not accept forward obligation |
| CTX-04 | Stale snapshot | Requalify or leave unresolved |
| CTX-05 | Timeout | Never infer negative predicate |
| CTX-06 | Shared evidence root | Do not count independent support |
| CTX-07 | Missing lineage | No independence certificate |
| CTX-08 | Contradictory evidence | Preserve conflict |
| CTX-09 | Unvisited candidate | Preserve leftover |
| CTX-10 | Complete search with missing scope | Abstain or permitted partial result |
| CTX-11 | Sound conjunct exclusion | Decision closure without false factual completeness |
| CTX-12 | Exhausted parent budget | Stop delegated execution |
| CTX-13 | Unauthorized evidence access | Deny and report limitation |
| CTX-14 | Duplicate cached response | No new independent observation |
| CTX-15 | Leftover resolution | Preserve prior record and evidence lineage |
| CTX-16 | Successful calling trace | Candidate method only until validated |

These are candidate system tests, not claims of completed implementation.

## 13. MVP roadmap, baselines and explicit residuals

Begin with a finite catalog, human-authored task contexts, fixed authority maps and deterministic predicates. Implement the obligation ledger and acceptance checks before adding learned routing. Add explicit root lineage, conflict retention, bounded delegation and resumable leftover processing. Then test a learned caller against a fixed workflow and a conventional rule engine with identical evidence and budget contracts. Include missing data, stale versions, directional mismatch, conflicting measurements and long-tail cases. Measure false closure, mandatory leftover recall, qualified decision rate, cost, evidence traceability and recovery cost separately. A lower leftover count is not necessarily improvement: it may reflect unjustified closure. Report abstention and unresolved scope alongside accuracy and latency.

Open residuals include automatic context interpretation, semantic equivalence across perspectives, statistical evidence dependence, privacy-preserving evidence verification, distributed budget ownership, infinite or changing search universes and autonomous caller method learning. The finite-universe partition and conservative independence rule are MVP choices, not universal theories. A later Relay Piece SHOULD test whether explicit leftover management improves learning and task performance relative to simpler incomplete-result tracking. No empirical superiority is asserted.

> A caller should know not only what intelligence has established, but also what it has not established, why, and under which context further intelligence should be called.

**Conformance before runtime. Evidence before acceptance. Explicit Leftover before unsupported closure.**
