# SPEC-008 — Functional Allocation and Redistribution Contract

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Candidate normative specification; implementation and empirical validation pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification operationalizes the functional division proposed in [CICWE-012](../papers/CICWE-012-Functional-Division-of-Encoding-Node-Link-and-Caller-Intelligence.md) and the dynamic redistribution proposed in [CICWE-013](../papers/CICWE-013-Dynamic-Functional-Redistribution-and-Bidirectional-Distillation.md). It composes the calling contracts of [SPEC-005](SPEC-005-Perspective-Granularity-and-Multi-Plane-Calling.md) with the growth and recovery contracts of [SPEC-006](SPEC-006-Space-Holder-Lifecycle-and-In-Situ-Co-Growth.md) and [SPEC-007](SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md).

The objective is to make the division of computational responsibilities inspectable, testable and learnable. The profile distinguishes changing the provider of an operation from changing the meaning of the operation or the authority to accept its result. It covers runtime selection and persistent redistribution, including local, shared and recursively organized intelligence units. It does not prescribe four physical processors, redefine CCC, UTN or Subject-SOS, or specify a neural distillation algorithm.

MUST, MUST NOT, SHOULD and MAY express requirements of this candidate profile. Initial implementation assumes a local serial registry, immutable revisions, explicit task scopes and deterministic validation.

![Fig-001-CICWE-Research-Framework-and-Core-Principles.png](../figures/Fig-001-CICWE-Research-Framework-and-Core-Principles.png)

---

![Fig-004-Sequence-Folding-Function-and-Structural-Transfer.png](../figures/Fig-004-Sequence-Folding-Function-and-Structural-Transfer.png)

---

![Fig-010-Functional-Division-of-Encoding-Node-Link-and-Caller.png](../figures/Fig-010-Functional-Division-of-Encoding-Node-Link-and-Caller.png)

---

![Fig-011-Residual-Driven-Functional-Redistribution-and-Distillation.png](../figures/Fig-011-Residual-Driven-Functional-Redistribution-and-Distillation.png)

---

![Fig-012-Intelligence-Organization-Method-Learning-and-Hybrid-Ecology.png](../figures/Fig-012-Intelligence-Organization-Method-Learning-and-Hybrid-Ecology.png)

---

## 2. Architectural invariants

- **Task primacy:** an allocation MUST preserve all mandatory task obligations.
- **Capability–carrier separation:** provider identity MUST NOT be confused with operation semantics.
- **Execution–authority separation:** delegation MUST NOT silently transfer evidential authority.
- **Scoped eligibility:** a provider MUST be qualified for the actual operation, perspective, direction, granularity and dependency snapshot.
- **Coverage preservation:** approximate retrieval MUST NOT silently become complete eligibility search.
- **Independent promotion:** successful transfer or repeated runtime success MUST NOT automatically authorize persistent redistribution.
- **Recoverable evolution:** persistent changes MUST follow versioned staging, validation, dependency invalidation and recovery contracts.
- **Explicit residual:** unavailable capabilities, rejected proposals and unresolved obligations MUST remain distinguishable from negative evidence.

## 3. Logical responsibilities and capability records

| Locus | Initial responsibilities | Boundary |
|---|---|---|
| Encoding | Localization, ranking, approximate comparison | Geometric proximity alone is not native qualification |
| Node | Object-local distinctions, native methods | Local facts alone do not establish relational compatibility |
| Link | Correspondence, alignment, directional comparison | Qualification in one direction does not imply the reverse |
| Caller | Task interpretation, routing, integration, resource control | Decision control does not confer authority over native facts |

These are logical responsibilities. A node MAY contain an encoding index, a link MAY call a shared alignment method, and a composite GEO MAY contain a local caller. A physical service MAY implement several roles. Conversely, one role MAY be distributed across providers. The identity and version contracts of [SPEC-001](SPEC-001-Generalized-Encoding-Object-and-Identity-Model.md) apply.

A capability is a scoped operation, not an entire provider. A capability record MUST identify the following:

| Field | Semantics |
|---|---|
| capability_id, revision | Stable operation identity and immutable revision |
| provider_ref, logical_role | Versioned carrier and exercised responsibility |
| operation, input_schema, output_schema | Typed invocation and result semantics |
| scope | Population, perspective, direction, granularity and conditions |
| approximation_contract | Error units, bounds or explicit absence of a guarantee |
| coverage_contract | Complete, bounded partial or unknown coverage |
| evidence_contract | Required provenance, freshness and acceptance authority |
| qualification_refs | Scoped qualification records and validation evidence |
| dependency_refs | Exact method, data, model and resource revisions |
| effects, resource_contract | Permitted side effects, budget and termination |
| residual_refs | Known exceptions and unresolved obligations |

A Space Holder MAY advertise an intended capability, but MUST NOT be eligible for qualified-only execution. Capability discovery MUST distinguish unavailable, candidate, qualified, stale, rejected and revoked operations. The absence of an eligible provider is an organizational residual, not evidence that the task predicate is false.

## 4. Allocation and authority maps

Following CICWE-012, let $A_q$ map task obligations to eligible execution providers and $H_q$ map those obligations to acceptance contracts. A candidate persistent allocation is

$$A_t=(id,v,S,B,H,F,D,Q,R),$$

where S is applicability scope, B is a set of execution bindings, H is the authority map, F is fallback policy, D is dependencies, Q is qualification references, and R is explicit residuals. Each binding MUST specify an obligation identifier, operation, provider revision, invocation conditions, result contract and permitted alternatives. The allocation MUST refer to the task contract rather than silently redefining it.

An authority binding specifies the evidence and acceptance procedure for a result. It need not identify a single native provider. A learned provider MAY acquire authority through independent scoped qualification; native provenance alone is also insufficient. A caller MUST check both execution eligibility and result acceptance. An allocation that changes H requires a separately authorized and validated authority amendment; the initial profile prohibits such amendments inside ordinary redistribution transactions.

```mermaid
flowchart TD
    T[Task contract] --> A[Execution allocation]
    T --> H[Evidence and authority contract]
    A --> E[Encoding provider]
    A --> N[Node provider]
    A --> L[Link provider]
    A --> C[Local or shared caller]
    E --> V[Result acceptance]
    N --> V
    L --> V
    C --> V
    H --> V
    V --> R[Qualified result or explicit residual]
    R --> P[Candidate allocation delta]
    P --> G[Independent validation and recovery gate]
    G --> A
```

The feedback arrow represents a new accepted revision, not unrestricted self-modification. The caller MAY compose several providers for one obligation, provided the composition has a declared result contract. Independent evidence MUST NOT be inferred from the number of providers: two models trained on the same labels may reproduce the same error.

## 5. Runtime selection versus persistent redistribution

Runtime selection chooses among already eligible bindings under the accepted policy. It MUST preserve the task scope and record the actual provider and dependency revisions. A fallback invocation is runtime selection if the fallback was already authorized. Persistent redistribution changes the accepted binding, fallback, composition or policy for future tasks and MUST create a new allocation revision.

| Operation | Meaning | Promotion condition |
|---|---|---|
| Replication | Add another implementation | Qualify the replica; active allocation may remain unchanged |
| Approximation | Represent a bounded part of behavior | Validate error, coverage and permitted use |
| Delegation | Assign execution to another provider | Preserve authority and result contract |
| Specialization | Adapt capability to a narrower context | Declare scope and requalify |
| Redistribution | Change accepted responsibilities | Validate affected obligations and recovery |
| Replacement | Retire a previously available provider | Independently validate continuity and fallback removal |

A successful distillation MAY create a candidate capability without changing allocation. The source MAY remain available as an independent reference or fallback. Removal of a source provider is a separate decision, not an automatic consequence of improved average prediction.

A recurrent Calling Path MAY be encapsulated as a Method Object and moved into a node or shared service. Its preconditions, required checks, evidence lineage, side effects and resource obligations MUST survive encapsulation. A trace of one successful invocation is not a qualification of the generalized method.

## 6. Eligibility, coverage and fallback

For each required obligation, the caller MUST check operation semantics, input types, perspective, direction, granularity, scope, freshness, evidence requirements and resource limits. A provider eligible for approximate ranking is not thereby eligible for a mandatory exact predicate. The interfaces of [SPEC-002](SPEC-002-Shared-Euclidean-Encoding-and-Cross-Space-Alignment.md), [SPEC-003](SPEC-003-Node-Intelligence-and-Differential-Tree-Interface.md) and [SPEC-004](SPEC-004-Native-Link-Intelligence-and-Directional-Alignment.md) remain authoritative for their respective operations.

A fallback contract MUST declare triggers, eligible providers, coverage recovery, maximum resource use and terminal behavior. Typical triggers include stale dependencies, out-of-scope inputs, excessive residual, missing evidence, insufficient coverage and unavailable providers. Fallback MUST NOT bypass mandatory checks. If the remaining budget cannot support a required check, the caller MUST return an unresolved result with the missing obligation.

For example, a distilled encoding may rank compatible-looking replacement components. A task requiring complete eligibility search cannot terminate after top-k candidates unless completeness is independently established. Native recovery MAY enumerate omitted candidates or use a qualified exclusion index. A valid negative predicate may exclude a candidate; an unvisited candidate remains unresolved.

Recursive delegation MUST inherit parent obligations and account for cumulative cost. The MVP SHOULD reject repeated unresolved call keys and use a finite call budget. Parallel providers MUST NOT each consume the entire parent budget independently.

## 7. Candidate redistribution transaction

A persistent allocation change MUST use the structural delta interface of SPEC-007. Its read set includes the accepted allocation, task contracts, capability qualifications and dependency revisions. Its write set identifies changed bindings and policy records. The affected set includes downstream callers, cached results and qualifications relying on changed responsibilities.

| Transaction field | Required semantics |
|---|---|
| transaction_id, base_revision | Unique proposal and exact accepted base |
| residual_refs, rationale | Observed problem and competing alternatives |
| binding_changes | Explicit old and proposed execution bindings |
| authority_changes | Explicitly empty in ordinary MVP redistribution |
| read_set, write_set, affected_set | Versioned dependencies and impact closure |
| qualification_plan | Hard obligations, independent tests and regression cases |
| benefit_estimate | Comparable cost, utility and risk estimates |
| recovery_plan | Previous content, fallback and requalification obligations |
| disposition | Proposed, staged, accepted, rejected, deferred or recovered |

Staging MUST isolate candidate state. Validation MUST bind to the exact candidate and base revisions. A stale validation MUST NOT authorize a modified proposal. Commit MUST reject base conflicts and preserve history. Failed validation MUST leave accepted state unchanged. Affected qualifications MUST be invalidated or independently re-established before use; unaffected resources SHOULD remain available.

Recovery MUST create a new revision rather than reset history. Restoring a previous binding does not restore expired provider qualifications. External side effects require explicit compensation; the MVP restricts candidate execution to read-only or isolated operations.

## 8. Evaluation and allocation method learning

Following CICWE-012, a candidate objective is

$$J(A)=\mathbb E_{q\sim D}[U(q,A)-\lambda C(q,A)-\mu R(q,A)]-K(A).$$

Here D is the declared task distribution, U utility, C execution and maintenance cost, R risk, and K redistribution and requalification cost. This objective applies only among admissible allocations. Hard constraints MUST NOT be exchanged for average utility. Units, weights, workload and uncertainty MUST be declared. Unknown cost or risk MUST NOT be represented as zero without justification.

Evaluation SHOULD include rare and critical regimes, held-out tasks, cold and warm caches, dependency changes, fallback frequency, coverage, latency, total cost and recovery time. The original allocation and a conventional learned router SHOULD be retained as baselines. A flat registry with short-circuit evaluation and a fixed pipeline are additional useful controls. Comparisons MUST provide equivalent evidence and task obligations to competing systems.

A learning episode SHOULD preserve the original allocation, alternative proposals, actual calling traces, qualification evidence, measured outcomes, failed attempts and residuals. A learned allocation policy is a candidate Method Object. It MUST be qualified on tasks beyond its proposal examples before persistent promotion. Learning MAY recommend retaining the original allocation or simplifying the organization. Structural growth is not necessarily expansion.

## 9. Operations and response contracts

| Operation | Contract |
|---|---|
| `discover_capabilities` | Return candidates with scoped eligibility and residuals |
| `resolve_allocation` | Resolve accepted revision for a task |
| `check_binding` | Check capability and task compatibility |
| `select_provider` | Choose eligible runtime binding without persistent mutation |
| `invoke_binding` | Return typed result, actual revisions, evidence and cost |
| `resolve_fallback` | Recover missing obligations within remaining budget |
| `propose_redistribution` | Construct versioned candidate delta |
| `validate_redistribution` | Return candidate-bound validation and failures |
| `commit_redistribution` | Atomically accept validated revision or report conflict |
| `recover_allocation` | Stage audited restoration and requalification |

Responses MUST distinguish qualified success, verified failure, unresolved, stale, budget exhausted and conflict. They MUST carry actual versions, evidence references, coverage and residuals as applicable. A successful transport response MUST NOT be confused with a successful task predicate.

## 10. Illustrative wire record

The following JSON is a candidate allocation fragment, not a complete production schema. Identifiers are synthetic.

```json
{
  "allocation_id": "allocation:replacement",
  "revision": 2,
  "task_contract_ref": "task:replacement@1",
  "scope": {"perspective_ref": "electrical@1", "direction": "requirement-to-candidate"},
  "bindings": [
    {"obligation": "rank", "provider_ref": "encoding:rank@2", "operation": "rank"},
    {"obligation": "qualify", "provider_ref": "native:check@1", "operation": "qualify"}
  ],
  "authority": {"qualify": "evidence:native-check@1"},
  "fallback": {"trigger": "incomplete-coverage", "provider_ref": "native:enumerate@1"},
  "qualification_refs": ["qualification:allocation@2"],
  "dependency_refs": ["encoding:rank@2", "native:check@1", "native:enumerate@1"],
  "residual_refs": ["residual:long-tail-recall@1"]
}
```

## 11. Executable bottom-up conformance fixture

This standard-library fixture isolates allocation admission, coverage recovery, stale base rejection and audited restoration. It uses synthetic capability declarations, not measured qualifications. The independent validator is represented by deterministic checks; production validation requires evidence and candidate-bound reports.

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Allocation:
    revision: int
    rank: str
    qualify: str
    authority: str
    fallback: bool

# Synthetic capability registry: operation, qualified, authority
providers = {
    'native_rank': ('rank', True, None),
    'encoded_rank': ('rank', True, None),
    'native_check': ('qualify', True, 'native_evidence'),
    'cheap_guess': ('qualify', True, None),
    'holder': ('rank', False, None),
}

initial = Allocation(1, 'native_rank', 'native_check',
                     'native_evidence', True)

def eligible(a):
    r = providers.get(a.rank)
    q = providers.get(a.qualify)
    return bool(r and q and r[:2] == ('rank', True)
                and q[:2] == ('qualify', True)
                and q[2] == a.authority and a.fallback)

def commit(current, base, candidate):
    if base != current.revision:
        return current, 'conflict'
    if candidate.authority != current.authority or not eligible(candidate):
        return current, 'rejected'
    return replace(candidate, revision=current.revision + 1), 'accepted'

# Encoded rank omits B; only B satisfies the synthetic requirement.
voltage = {'A': 12, 'B': 24, 'C': None}

def execute(a, budget):
    if not eligible(a):
        return 'unresolved', []
    candidates = ['A'] if a.rank == 'encoded_rank' else list(voltage)
    if set(candidates) != set(voltage):
        if not a.fallback or budget < 1:
            return 'unresolved', []
        budget -= 1
        candidates += [x for x in voltage if x not in candidates]
    if budget < len(candidates):
        return 'unresolved', []
    matches = [x for x in candidates if voltage[x] == 24]
    status = 'unresolved' if any(voltage[x] is None for x in candidates) else 'complete'
    return status, matches

assert eligible(initial)
proposal = replace(initial, rank='encoded_rank')
assert initial.rank == 'native_rank'
assert not eligible(replace(initial, rank='holder'))
assert not eligible(replace(initial, qualify='cheap_guess'))
assert not eligible(replace(proposal, fallback=False))
current, status = commit(initial, 1, proposal)
assert status == 'accepted' and current.revision == 2
assert current.authority == initial.authority
assert execute(current, 4) == ('unresolved', ['B'])
assert execute(current, 0) == ('unresolved', [])
assert commit(current, 1, proposal) == (current, 'conflict')
assert commit(current, 2, replace(current, authority='guess')) == (current, 'rejected')
restored, status = commit(current, 2, initial)
assert status == 'accepted' and restored.revision == 3
assert restored.rank == initial.rank
print('13 assertions passed')
```

The result retains C as unresolved even after exhaustive enumeration because its voltage is unknown. Recovery finds B without inventing a complete qualification result. The fixture does not implement real CCC, distributed transactions, dynamic evidence revocation, measured costs or autonomous policy learning.

## 12. Candidate conformance matrix

These are proposed acceptance tests, not a report of completed implementation.

| ID | Test | Expected behavior |
|---|---|---|
| ALLOC-01 | Same capability, different carrier | Preserve operation semantics and separate provider identity |
| ALLOC-02 | Holder advertises operation | Reject qualified-only invocation |
| ALLOC-03 | Wrong perspective or direction | Reject binding |
| ALLOC-04 | Rank substituted for exact predicate | Reject substitution |
| ALLOC-05 | Execution delegated without evidence | Reject result acceptance |
| ALLOC-06 | Top-k omits valid candidate | Recover coverage or report unresolved |
| ALLOC-07 | Unknown native value | Preserve unresolved state |
| ALLOC-08 | Fallback exceeds budget | Report missing obligation |
| ALLOC-09 | Runtime route changes | Accepted allocation revision unchanged |
| ALLOC-10 | Candidate staging fails | Accepted state unchanged |
| ALLOC-11 | Stale base or validation | Reject commit |
| ALLOC-12 | Cheaper path violates hard constraint | Reject regardless of score |
| ALLOC-13 | Dependency revision changes | Invalidate affected qualifications |
| ALLOC-14 | Restore prior binding | New revision and current qualification checks |
| ALLOC-15 | Correlated provider evidence | Do not count as independent confirmation |
| ALLOC-16 | Learned policy promoted | Require independent held-out validation and recovery plan |

## 13. MVP sequence and explicit residuals

Phase 1 SHOULD implement a static capability registry and separate execution and authority bindings. Phase 2 SHOULD add scoped runtime routing, fallback and trace capture. Phase 3 SHOULD implement isolated redistribution transactions, regression gates and dependency-scoped invalidation. Phase 4 SHOULD compare candidate allocation policies using matched workloads and held-out tasks. Only after these gates SHOULD autonomous policy proposals be enabled.

Open residuals include automatic semantic compatibility checking, uncertainty calibration, distributed authority governance, multi-provider evidence aggregation, nonlocal dependency discovery, concurrency and the cost of maintaining multiple fallback providers. Full bidirectional distillation and autonomous Intelligence Organization Method Learning remain research objectives. The local serial profile deliberately restricts authority amendments and external effects; these restrictions are design choices, not universal architectural necessities.

The next research step is to learn when replication, specialization, delegation or redistribution is preferable, and when retaining the original organization is the best method. [CICWE-014](../papers/CICWE-014-Intelligence-Organization-Method-Learning-and-Growing-Hybrid-Intelligence.md) provides the broader research framing. Successful and failed allocation episodes SHOULD be archived as Collective Learning material, with explicit evidence and residuals.

> Conformance before runtime. Qualification before redistribution. Recovery before replacement. Explicit Residual before unsupported authority.
