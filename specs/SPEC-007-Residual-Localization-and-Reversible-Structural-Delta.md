# SPEC-007 — Residual Localization and Reversible Structural Delta

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Candidate normative specification; implementation and empirical validation pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification operationalizes residual-driven development in [CICWE-011](../papers/CICWE-011-Nonuniform-Maturation-and-Residual-Driven-Structural-Evolution.md) and extends the growth transaction of [SPEC-006](SPEC-006-Space-Holder-Lifecycle-and-In-Situ-Co-Growth.md). It defines diagnostic records, discriminative probes, candidate structural deltas, acceptance gates, and audited recovery. Its objective is to connect actual computation to controlled learning without confusing a discrepancy with its cause or a successful local repair with system-wide improvement.

MUST, MUST NOT, SHOULD and MAY express requirements of this candidate profile. This is an integration interface for Constrained Delta Evolution (CDE), not a replacement for canonical CDE, CCC, UTN or Subject-SOS definitions. The MVP assumes a local, serial, versioned registry and deterministic test fixtures. Distributed transactions and autonomous causal discovery remain open.

![Fig-008-Space-Holder-First-and-In-Situ-Co-Growth.png](../figures/Fig-008-Space-Holder-First-and-In-Situ-Co-Growth.png)

---

![Fig-011-Residual-Driven-Functional-Redistribution-and-Distillation.png](../figures/Fig-011-Residual-Driven-Functional-Redistribution-and-Distillation.png)

---

## 2. Architectural invariants

- **Observation before attribution:** a residual MUST NOT establish its own causal explanation.
- **Scope before arithmetic:** numerical differences MUST use compatible units, perspectives, versions and semantics.
- **Explicit uncertainty:** unknown, stale, contradictory and unvisited information MUST remain distinguishable from verified failure or zero.
- **Localization before promotion:** a proposed repair MUST declare the evidence supporting its target and the remaining alternative explanations.
- **Isolation before acceptance:** staging MUST NOT mutate accepted state or cause unapproved external effects.
- **Dependency-aware validation:** local benefit MUST NOT override mandatory downstream constraints.
- **Audited reversibility:** accepted changes MUST have a declared recovery strategy; recovery MUST NOT reuse an old revision identifier.
- **Collective Learning:** rejected proposals, counterexamples and unresolved obligations SHOULD remain reusable diagnostic material, subject to access and retention policy.

## 3. Residual record and classification

A residual is an observed discrepancy relative to a declared expectation or an explicit gap in the ability to establish that expectation. It may be numerical, categorical, structural, evidential or organizational. Missing evidence is a gap, not a measured error.

Define the candidate logical record

$$R=(id,q,p,s,o,e,\ell,D,H,B,z),$$

where q is the task contract, p the perspective, s the snapshot, o the observation, e the expectation, ell the evidence lineage, D the dependency references, H the competing explanations, B the probe history, and z the disposition. The record MUST also carry uncertainty and a review condition when unresolved. Observations and expectations MUST be separately versioned or immutable within the record.

| Field | Requirement | Meaning |
|---|---|---|
| id, revision | MUST | Stable residual identity and immutable revision |
| task_ref, perspective_ref, snapshot_ref | MUST | Context of the discrepancy |
| observation, expectation | MUST | Typed actual and required behavior; unknown permitted |
| category, scope | MUST | Affected capability or obligation, not asserted cause |
| magnitude, unit | MAY | Comparable numeric discrepancy only |
| evidence_refs, dependency_refs | MUST | Versioned provenance and dependencies |
| hypotheses, probes | MUST | Candidate explanations and diagnostic history; may initially be empty |
| disposition, review_condition | MUST | Current handling and reconsideration trigger |

| Residual family | Example | Candidate localization target |
|---|---|---|
| Encoding | Distance distortion or retrieval miss | Space, calibration, index, perspective |
| Node | Missing local distinction | Differential branch or native method |
| Link | Directional substitution fails | Alignment, endpoint revisions, conditions |
| Organizational | Repeated unnecessary calls | Caller, granularity, allocation policy |
| Evidential | Conflicting or stale observation | Provenance, validity, independent measurement |

The family labels follow CICWE-011; they are not mutually exclusive causes. A task failure MAY produce several linked residual records. Duplicate observations SHOULD be linked rather than counted as independent evidence.

For compatible CCC-derived scalar targets, the encoding residual is

$$r_p(x,y)=\|e_p(x)-e_p(y)\|_2-D_p(x,y).$$

The conditions of [SPEC-002](SPEC-002-Shared-Euclidean-Encoding-and-Cross-Space-Alignment.md) apply. Directional shortfall, categorical incompatibility and missing coverage MUST NOT be silently converted into this symmetric distance residual. A zero residual establishes only agreement on the measured quantity, not operational equivalence.

## 4. Localization and competing explanations

Localization follows task contracts, calling traces and dependency references. It MAY start at a local counterexample or a broad task failure; it need not be top-down. The diagnostic process MUST distinguish the location where failure was observed from the location where a corrective change is proposed.

A hypothesis record SHOULD contain an identifier, proposed cause, affected references, predicted observations, supporting and contradicting evidence, and status. Candidate statuses are `open`, `supported`, `contradicted`, and `unresolved`. Support is scoped to the tested conditions. Several explanations MAY remain supported simultaneously. Contradiction of one hypothesis MUST NOT automatically prove another unless exhaustiveness and exclusivity have been established.

| Diagnostic question | Candidate probe |
|---|---|
| Was the correct perspective selected? | Inspect task and space contracts |
| Is a required distinction already available? | Resolve and invoke the relevant native branch |
| Is the relation direction qualified? | Inspect the directional Link record |
| Is the evidence current and independent? | Trace lineage and repeat an independent observation |
| Was a mandatory operation omitted? | Replay the calling trace against coverage obligations |
| Does the defect persist after a candidate repair? | Run held-out and downstream regression cases |

A shape-based encoding that retrieves a voltage-incompatible component is not necessarily defective. If the task requires electrical compatibility, the caller may have omitted a qualified voltage check. If no such distinction exists, node growth may be needed. If units or operating conditions differ, Link alignment may be the appropriate target. The system MUST preserve these alternatives until discriminative evidence is available.

### 4.1 Probe contract

A probe MUST declare its target, input snapshot, expected discriminative outcomes, cost limit, permitted side effects, and evidence output. It MUST distinguish a completed negative observation from a probe that could not execute. Probes SHOULD prefer existing qualified methods where applicable; exploratory results MUST be labeled accordingly.

A candidate discretionary probe score is

$$J(b)=\mathbb E[\Delta U_{diag}(b)]-\lambda C(b)-\mu Risk(b).$$

This is a scheduling option, not a calibrated universal scoring law. Mandatory checks and hard risk constraints take precedence. Estimates MUST declare their basis; unknown utility MUST NOT be fabricated. The caller SHOULD reserve budget for critical and rare cases. When budget is exhausted, return an unresolved disposition rather than inventing certainty.

## 5. Reversible structural delta contract

Following SPEC-006, let the accepted state be $S_t=(E_t,N_t,L_t,O_t,\pi_t)$. A candidate delta constructs $S'_t=\Delta(S_t)$ in isolation. A delta MAY adjust parameters, add or retire a branch, revise alignment, branch a perspective, change a method or redistribute functional responsibility. It need not increase structural size.

| Delta field | Required semantics |
|---|---|
| transaction_id, base_snapshot | Unique transaction and exact accepted base |
| residual_refs, hypothesis_refs | Diagnostic motivation and uncertainty |
| target_refs, operation_list | Explicit versioned targets and ordered changes |
| read_set, write_set | Resources consulted and changed |
| affected_set | Proposed dependency closure, independently checked |
| preconditions, postconditions | Structural and operational invariants |
| validation_plan | Mandatory checks, regression cases, benefit criterion |
| recovery_plan | Before-images, inverse operations or compensation |
| evidence_refs, disposition | Validation lineage and outcome |

An operation MUST specify whether it changes identity, content, interface, dependency, qualification or policy. Identity changes MUST obey [SPEC-001](SPEC-001-Generalized-Encoding-Object-and-Identity-Model.md). Node and Link changes MUST obey [SPEC-003](SPEC-003-Node-Intelligence-and-Differential-Tree-Interface.md) and [SPEC-004](SPEC-004-Native-Link-Intelligence-and-Directional-Alignment.md). Caller changes MUST preserve [SPEC-005](SPEC-005-Perspective-Granularity-and-Multi-Plane-Calling.md).

A branch MAY preserve a competing candidate without promoting it. Merge requires explicit compatibility evidence and reference reconciliation; geometric proximity is insufficient. Retirement MUST preserve historical addressability or a tombstone. A proposed inverse MUST be validated against the actual state, not merely assumed from the existence of an operation log.

## 6. Dependency localization and validation

Compute the affected closure over the pre-change dependency graph as in SPEC-006:

$$A_0=C,\qquad A_{k+1}=A_k\cup\{a:D(a)\cap A_k\ne\varnothing\}.$$

C denotes changed resources. The implementation MUST also validate newly introduced dependencies and detect missing references. If the dependency graph is incomplete, broaden suspension or validation. Semantic reference cycles do not imply permission for unbounded validation recursion.

Validation MUST distinguish structural acceptance from operational qualification. A structurally accepted candidate MAY leave affected capabilities stale if the task permits suspension and no mandatory availability requirement is violated. A qualified-only caller MUST abstain or use a qualified fallback until requalification. Unaffected capabilities MAY retain authority only when dependency coverage supports that conclusion.

The acceptance gate MUST check current base, invariants, evidence adequacy, required regressions, resource limits, recovery feasibility and the declared benefit criterion. A local loss reduction MUST NOT compensate for a hard constraint failure. An exploratory branch MAY be retained without demonstrated benefit but MUST NOT replace the qualified current state on that basis.

```mermaid
flowchart TD
    R[Observed residual] --> H[Competing explanations]
    H --> P[Bounded discriminative probes]
    P --> L{Localization sufficient for proposal?}
    L -->|No| U[Retain unresolved residual]
    L -->|Yes| D[Stage candidate delta]
    D --> V{Validate dependencies and regressions}
    V -->|Fail| F[Reject or retain candidate branch]
    V -->|Pass and current base| C[Commit new snapshot]
    C --> Q[Requalify affected capabilities]
    Q --> M[Monitor and review]
    M -->|New failure| X[Stage audited recovery]
    X --> V
    U --> H
    F --> H
```

## 7. Recovery semantics

Three recovery situations MUST be distinguished.

| Situation | Required behavior |
|---|---|
| Discard staged candidate | Accepted state unchanged; archive failure evidence |
| Recover committed logical state | Publish a new audited revision after current-state validation |
| Compensate external effect | Execute separately authorized compensation; disclose irreversibility |

Restoring old content does not restore old authority automatically. Evidence may have expired, dependencies may have changed, or a qualification may have been revoked. Recovery MUST recheck these conditions. If later commits depend on the change being recovered, a blind inverse MUST NOT overwrite them. Rebase, branch, or defer with explicit conflict evidence.

The MVP permits recovery only when the committed delta is still the current head and its before-image is available. This conservative restriction is a design choice, not a general limit of CDE. A recovery commit receives a fresh snapshot identifier and fresh revisions for restored resources; dependent qualifications are conservatively suspended. The recovery itself is subject to mandatory validation.

## 8. Operation and response contracts

| Operation | Required behavior |
|---|---|
| `record_residual` | Persist scoped observation and expectation |
| `propose_hypothesis` | Record candidate explanation without authority |
| `plan_probe` | Declare discriminative test and budget |
| `execute_probe` | Return typed observation and lineage |
| `localize` | Update hypotheses and unresolved scope |
| `propose_delta` | Declare constrained candidate change |
| `stage_delta` | Construct isolated candidate and impact set |
| `validate_delta` | Evaluate mandatory and comparative checks |
| `commit_delta` | Recheck base and atomically publish |
| `recover` | Stage and validate audited restoration or compensation |
| `review_residual` | Reassess disposition against current evidence |

Responses MUST distinguish `candidate`, `qualified`, `insufficient_evidence`, `budget_exhausted`, `stale_dependency`, `version_conflict`, `rejected`, `deferred`, and successful commit or recovery. Transaction success MUST NOT be confused with qualification of every resource. A residual MAY be marked resolved only within a stated scope and with evidence of the relevant postcondition. Other dispositions include open, investigating, deferred and superseded. Historical residual records MUST remain distinguishable from current obligations.

## 9. Illustrative wire record

```json
{
  "id": "residual:replacement:17",
  "revision": 1,
  "task_ref": "task:electrical-replacement:v1",
  "perspective_ref": "perspective:replacement:v1",
  "snapshot_ref": "snapshot:12",
  "category": "organizational",
  "scope": "mandatory voltage qualification",
  "observation": {"status": "omitted_check"},
  "expectation": {"status": "required_check"},
  "evidence_refs": ["trace:17"],
  "dependency_refs": ["node:component-b:v2", "policy:replacement:v3"],
  "hypotheses": ["missing_distinction", "omitted_call", "alignment_failure"],
  "probes": [],
  "disposition": "open",
  "review_condition": "after native voltage check and trace replay"
}
```

The category is provisional and does not establish cause. The identifiers are illustrative local references, not a new UTN syntax.

## 10. Executable Bottom-Up conformance fixture

The standard-library fixture models a missing mandatory call, a rejected local improvement, dependency invalidation, conflict rejection and audited recovery. It uses synthetic losses and Boolean test results, not measured CCC performance. The validator is deliberately minimal; a production gate must execute independent tests rather than trust proposal-supplied flags.

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Resource:
    value: int
    version: int = 1
    qualified: bool = True

class Registry:
    def __init__(self):
        self.head = 1
        self.state = {k: Resource(v) for k, v in
                      {'policy': 0, 'link': 1, 'index': 1, 'other': 1}.items()}
        self.deps = {'link': {'policy'}, 'index': {'link'}}
        self.history = {}
        self.audit = []

    def closure(self, changed):
        affected = set(changed)
        while True:
            nxt = affected | {k for k, ds in self.deps.items() if ds & affected}
            if nxt == affected:
                return affected
            affected = nxt

    def stage(self, base, value):
        if base != self.head:
            return None
        candidate = dict(self.state)
        for k in self.closure({'policy'}):
            r = candidate[k]
            candidate[k] = replace(r, value=value if k == 'policy' else r.value,
                                   version=r.version + 1, qualified=False)
        return candidate

    def commit(self, base, value, validator):
        candidate = self.stage(base, value)
        if candidate is None:
            return 'version_conflict'
        if not validator(candidate):
            self.audit.append(('rejected', base, value))
            return 'rejected'
        self.history[self.head + 1] = dict(self.state)
        self.state = candidate
        self.head += 1
        self.audit.append(('committed', self.head))
        return 'committed'

    def recover(self, committed_head, validator):
        if committed_head != self.head or committed_head not in self.history:
            return 'version_conflict'
        old = self.history[committed_head]
        candidate = dict(self.state)
        for k in self.closure({'policy'}):
            candidate[k] = replace(old[k], version=self.state[k].version + 1,
                                   qualified=False)
        if not validator(candidate):
            self.audit.append(('recovery_rejected', self.head))
            return 'rejected'
        self.history[self.head + 1] = dict(self.state)
        self.state = candidate
        self.head += 1
        self.audit.append(('recovered', self.head))
        return 'recovered'

# Independent fixture observations: native distinction exists, trace omitted it.
hypotheses = {'missing_distinction', 'omitted_call'}
if True:  # synthetic native branch probe succeeded
    hypotheses.remove('missing_distinction')
assert hypotheses == {'omitted_call'}
r = Registry()
original = dict(r.state)
assert r.closure({'policy'}) == {'policy', 'link', 'index'}
assert r.stage(1, 1) is not None
assert r.state == original
# Policy 2 is cheaper but skips a mandatory check; reject it.
assert r.commit(1, 2, lambda s: s['policy'].value == 1) == 'rejected'
assert r.head == 1 and r.state == original
assert r.commit(1, 1, lambda s: s['policy'].value == 1) == 'committed'
assert all(not r.state[k].qualified for k in ('policy', 'link', 'index'))
assert r.state['other'] == original['other']
assert r.commit(1, 1, lambda s: True) == 'version_conflict'
# Recovery may restore structure only; operational authority remains suspended.
assert r.recover(2, lambda s: False) == 'rejected'
assert r.head == 2
assert r.recover(2, lambda s: not s['policy'].qualified) == 'recovered'
assert r.head == 3 and r.state['policy'].value == 0
assert r.state['policy'].version == 3 and not r.state['policy'].qualified
assert r.recover(2, lambda s: True) == 'version_conflict'
print('16 fixture assertions passed')
```

The recovery validator here permits a suspended structural state, not qualified operation of the old policy. The fixture does not implement requalification, concurrency, durable storage, automatic causal inference or a general inverse algebra.

## 11. Candidate conformance matrix

| ID | Test | Required outcome |
|---|---|---|
| RES-01 | Missing observation | Explicit unknown; no numeric zero |
| RES-02 | Incompatible units or perspective | Reject numeric residual |
| RES-03 | Large residual with competing causes | No automatic attribution |
| RES-04 | Shared evidence repeated | No false independent corroboration |
| RES-05 | Discriminative probe | Scoped hypothesis update |
| RES-06 | Exhausted probe budget | Unresolved disposition |
| RES-07 | Candidate staging | Accepted state unchanged |
| RES-08 | Stale base | Version conflict |
| RES-09 | Local improvement violates hard constraint | Reject |
| RES-10 | Transitive dependency change | Suspend affected authority |
| RES-11 | Independent resource | Preserve valid qualification |
| RES-12 | Incomplete dependency index | Broaden suspension or defer |
| RES-13 | Failed recovery validation | Preserve current state |
| RES-14 | Successful logical recovery | Fresh revision; no automatic authority |
| RES-15 | Recovery conflicts with later commit | Reject blind inverse |
| RES-16 | Irreversible external effect | Explicit compensation or refusal |

The fixture exercises a subset of these obligations. Its assertion count is not a count of fully implemented conformance cases.

## 12. MVP sequence and evaluation

1. Implement typed residual and evidence records with explicit unknown states.
2. Add deterministic trace replay and native probes for a small replacement task.
3. Implement isolated staging, reverse dependency lookup and a serial commit gate.
4. Add recovery with fresh revisions, then scoped requalification and historical replay.
5. Collect diagnostic episodes and compare alternative localization policies under matched budgets.

Compare full rebuild, residual-magnitude-only repair, fixed diagnostic order, and dependency-scoped discriminative probing. Measure localization accuracy against injected faults, probe cost, time to qualified recovery, unnecessary invalidations, missed regressions, unresolved coverage and maintenance overhead. Include multiple simultaneous faults and cases with no identifiable cause. No performance advantage is assumed. A failed experiment is evidence for revising the method, not a reason to remove the case.

## 13. Explicit residuals and Relay opportunities

Diagnostic traces SHOULD record preconditions, alternatives, probe outcomes, costs, failed repairs and remaining uncertainty. They can become candidate method objects for [CICWE-014](../papers/CICWE-014-Intelligence-Organization-Method-Learning-and-Growing-Hybrid-Intelligence.md). Successful traces alone do not establish transferability; held-out fault families and counterexamples are required. This provides a concrete Relay toward MET and DGML-IFL without asserting equivalence to those frameworks.

Open obligations include calibrated diagnostic uncertainty, automated dependency discovery, multi-cause localization, concurrent delta reconciliation, durable atomic commit, external compensation, cross-BU recovery and learning probe policies without feedback leakage. The identity and recursive organization model of [CICWE-010](../papers/CICWE-010-Generalized-Encoding-Objects-and-Recursive-Node-Link-Intelligence.md) permits future extension to composite methods and organizational deltas. The functional redistribution of [CICWE-013](../papers/CICWE-013-Dynamic-Functional-Redistribution-and-Bidirectional-Distillation.md) must pass the same gate when it changes accepted responsibilities.

**Conformance before runtime. Localization before revision. Recovery before uncontrolled growth. Explicit Residual before unsupported certainty.**
