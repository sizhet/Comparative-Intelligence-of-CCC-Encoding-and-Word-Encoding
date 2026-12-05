# Structural Claims Registry

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**License:** Apache-2.0  
**Status:** Candidate research registry; not a certification of an implemented architecture.

## 1. Purpose and relationship to the evidence ledger

The registry makes a structural claim an independently addressable research object. It records what is asserted, the assumptions under which it applies, the dependencies that motivate it, and the conditions under which it must be narrowed, challenged or superseded. The companion [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) records supporting arguments and synthetic replay results. Neither document substitutes for independent empirical validation.

The proposed stable identifiers CICWE-SC-001 through CICWE-SC-016 map one-to-one to CE-01 through CE-16 in the evidence ledger. This mapping is a release convention, not a claim that all propositions have equal epistemic status. Dependencies below are conceptual research dependencies, not formal logical entailments or runtime dependency graphs. A downstream claim may survive revision of an upstream claim if its own assumptions and evidence remain sufficient.

## 2. Registry contract

Each claim record has a stable identifier, immutable revision, statement, family, scope, assumptions, evidence references, disposition, conceptual dependencies, challenge conditions and explicit residuals. The registry SHOULD preserve historical revisions and SHOULD NOT silently replace a failed proposition with a weaker one under the same revision. A substantive narrowing requires a new revision; a distinct proposition requires a new identifier and a lineage reference. Evidence admission and operational qualification are separate decisions.

The four families are representation, structure, development and organization. Analytical counterexamples establish limits under their premises; candidate contracts describe proposed invariants; fixture support is limited to tested synthetic inputs; mixed results preserve both positive and negative observations. Empirical benefit remains open unless supported by appropriate real-system evidence. No scalar confidence score is assigned in this release.

## 3. Claim records

### CICWE-SC-001 — Shared geometry does not entail operational equivalence

**Family:** Representation  
**Revision:** 1  
**Disposition:** analytical counterexample  
**Evidence mapping:** [CE-01](CLAIMS-AND-EVIDENCE.md#3-claim-to-evidence-map)  
**Conceptual dependencies:** None declared

**Scope and invariant.** Identical vectors and identical auxiliary inputs can require different decisions.

**Challenge and next evidence.** Find an error in the collision argument; evaluate collision frequency separately. The evidence ledger defines the current support boundary; the proposed test is not a completed experiment.

### CICWE-SC-002 — Word encoding is one contributor to contextual language intelligence

**Family:** Representation  
**Revision:** 1  
**Disposition:** candidate explanation  
**Evidence mapping:** [CE-02](CLAIMS-AND-EVIDENCE.md#3-claim-to-evidence-map)  
**Conceptual dependencies:** CICWE-SC-001

**Scope and invariant.** Separate input encoding, contextual transformations and caller grounding.

**Challenge and next evidence.** Controlled ablations of actual trained models; distinguish contextual embeddings from input embeddings. The evidence ledger defines the current support boundary; the proposed test is not a completed experiment.

### CICWE-SC-003 — Node-local distinctions can be addressed and selectively invoked

**Family:** Structure  
**Revision:** 1  
**Disposition:** candidate contract; fixture  
**Evidence mapping:** [CE-03](CLAIMS-AND-EVIDENCE.md#3-claim-to-evidence-map)  
**Conceptual dependencies:** CICWE-SC-001

**Scope and invariant.** Stable identity, scoped perspective and branch references; unknown is not false.

**Challenge and next evidence.** Compare flat indexed records at matched semantics and cost. The evidence ledger defines the current support boundary; the proposed test is not a completed experiment.

### CICWE-SC-004 — Native links can retain directional and measurement-specific semantics

**Family:** Structure  
**Revision:** 1  
**Disposition:** analytical counterexample; fixture  
**Evidence mapping:** [CE-04](CLAIMS-AND-EVIDENCE.md#3-claim-to-evidence-map)  
**Conceptual dependencies:** CICWE-SC-001, CICWE-SC-003

**Scope and invariant.** Ordered endpoints, compatible units, explicit alignment and evidence.

**Challenge and next evidence.** Test reverse direction and incompatible duty; compare ordered predictors. The evidence ledger defines the current support boundary; the proposed test is not a completed experiment.

### CICWE-SC-005 — Encoding, Node and Link can cooperate under scoped calling contracts

**Family:** Structure  
**Revision:** 1  
**Disposition:** candidate contract; fixture  
**Evidence mapping:** [CE-05](CLAIMS-AND-EVIDENCE.md#3-claim-to-evidence-map)  
**Conceptual dependencies:** CICWE-SC-003, CICWE-SC-004

**Scope and invariant.** Coverage fallback, bounded calls, explicit leftover.

**Challenge and next evidence.** Compare exhaustive and flat short-circuit execution at equal coverage. The evidence ledger defines the current support boundary; the proposed test is not a completed experiment.

### CICWE-SC-006 — Space Holders may precede qualification and mature asynchronously

**Family:** Development  
**Revision:** 1  
**Disposition:** candidate contract; fixture  
**Evidence mapping:** [CE-06](CLAIMS-AND-EVIDENCE.md#3-claim-to-evidence-map)  
**Conceptual dependencies:** CICWE-SC-003, CICWE-SC-004

**Scope and invariant.** Structural existence does not confer operational authority.

**Challenge and next evidence.** Inject stale dependencies and test unaffected branches and recovery. The evidence ledger defines the current support boundary; the proposed test is not a completed experiment.

### CICWE-SC-007 — Node and Link roles may vary by organizational view

**Family:** Structure  
**Revision:** 1  
**Disposition:** candidate contract; fixture  
**Evidence mapping:** [CE-07](CLAIMS-AND-EVIDENCE.md#3-claim-to-evidence-map)  
**Conceptual dependencies:** CICWE-SC-003, CICWE-SC-004

**Scope and invariant.** Preserve identity, direction, scope and evidence through role binding.

**Challenge and next evidence.** Test cyclic references, scope violations and bounded expansion. The evidence ledger defines the current support boundary; the proposed test is not a completed experiment.

### CICWE-SC-008 — Maturation is nonuniform and residuals can trigger localization

**Family:** Development  
**Revision:** 1  
**Disposition:** candidate contract; fixture  
**Evidence mapping:** [CE-08](CLAIMS-AND-EVIDENCE.md#3-claim-to-evidence-map)  
**Conceptual dependencies:** CICWE-SC-006

**Scope and invariant.** Residual is a diagnostic signal, not a causal diagnosis.

**Challenge and next evidence.** Compare discriminative probes against unconditional updates; measure regressions. The evidence ledger defines the current support boundary; the proposed test is not a completed experiment.

### CICWE-SC-009 — Execution allocation can change without transferring evidential authority

**Family:** Organization  
**Revision:** 1  
**Disposition:** candidate contract; fixture  
**Evidence mapping:** [CE-09](CLAIMS-AND-EVIDENCE.md#3-claim-to-evidence-map)  
**Conceptual dependencies:** CICWE-SC-005, CICWE-SC-008

**Scope and invariant.** Preserve acceptance contract, dependencies and recovery.

**Challenge and next evidence.** Reject cheaper bindings that weaken coverage or authority. The evidence ledger defines the current support boundary; the proposed test is not a completed experiment.

### CICWE-SC-010 — Native-to-encoding fitting can improve a compatible scalar surrogate

**Family:** Organization  
**Revision:** 1  
**Disposition:** scoped fixture; mixed  
**Evidence mapping:** [CE-10](CLAIMS-AND-EVIDENCE.md#3-claim-to-evidence-map)  
**Conceptual dependencies:** CICWE-SC-001, CICWE-SC-004, CICWE-SC-009

**Scope and invariant.** Calibrated scalar target, held-out objects, retained native relations.

**Challenge and next evidence.** Measure held-out residual, ranking, decisions and rare-group loss separately. The evidence ledger defines the current support boundary; the proposed test is not a completed experiment.

### CICWE-SC-011 — Encoding-derived proposals can be checked for native structural growth

**Family:** Organization  
**Revision:** 1  
**Disposition:** candidate mechanism; fixture  
**Evidence mapping:** [CE-11](CLAIMS-AND-EVIDENCE.md#3-claim-to-evidence-map)  
**Conceptual dependencies:** CICWE-SC-008, CICWE-SC-009, CICWE-SC-010

**Scope and invariant.** Proposal is not evidence; independent qualification is required.

**Challenge and next evidence.** Compare automated proposals with manual and no-proposal baselines. The evidence ledger defines the current support boundary; the proposed test is not a completed experiment.

### CICWE-SC-012 — Caller context can determine obligations and explicit leftover

**Family:** Structure  
**Revision:** 1  
**Disposition:** candidate contract; fixture  
**Evidence mapping:** [CE-12](CLAIMS-AND-EVIDENCE.md#3-claim-to-evidence-map)  
**Conceptual dependencies:** CICWE-SC-005

**Scope and invariant.** Confirmed perspective, direction, snapshot and coverage.

**Challenge and next evidence.** Use ambiguous language, missing context, conflicts and exhausted budgets. The evidence ledger defines the current support boundary; the proposed test is not a completed experiment.

### CICWE-SC-013 — Endpoint-equivalent folding need not preserve intermediate obligations

**Family:** Representation  
**Revision:** 1  
**Disposition:** analytical counterexample; fixture  
**Evidence mapping:** [CE-13](CLAIMS-AND-EVIDENCE.md#3-claim-to-evidence-map)  
**Conceptual dependencies:** CICWE-SC-001

**Scope and invariant.** Path-dependent guards must be preserved or requalified.

**Challenge and next evidence.** Construct equal endpoints with differing guard outcomes; compare guarded folding. The evidence ledger defines the current support boundary; the proposed test is not a completed experiment.

### CICWE-SC-014 — Some native metrics admit no exact Euclidean realization

**Family:** Representation  
**Revision:** 1  
**Disposition:** analytical counterexample  
**Evidence mapping:** [CE-14](CLAIMS-AND-EVIDENCE.md#3-claim-to-evidence-map)  
**Conceptual dependencies:** CICWE-SC-001

**Scope and invariant.** Four-cycle metric with unit edges and opposite distances two.

**Challenge and next evidence.** Challenge triangle-equality proof; measure approximate and alternative geometry separately. The evidence ledger defines the current support boundary; the proposed test is not a completed experiment.

### CICWE-SC-015 — Professional BU ecology may enable specialization with coordination overhead

**Family:** Organization  
**Revision:** 1  
**Disposition:** mixed; empirical benefit open  
**Evidence mapping:** [CE-15](CLAIMS-AND-EVIDENCE.md#3-claim-to-evidence-map)  
**Conceptual dependencies:** CICWE-SC-007, CICWE-SC-009, CICWE-SC-011

**Scope and invariant.** Matched task contracts, federation costs and lifecycle accounting.

**Challenge and next evidence.** Compare monolithic modular and federated systems under shift and local updates. The evidence ledger defines the current support boundary; the proposed test is not a completed experiment.

### CICWE-SC-016 — Intelligence organization can itself be a learning object

**Family:** Organization  
**Revision:** 1  
**Disposition:** candidate mechanism; mixed  
**Evidence mapping:** [CE-16](CLAIMS-AND-EVIDENCE.md#3-claim-to-evidence-map)  
**Conceptual dependencies:** CICWE-SC-008, CICWE-SC-009, CICWE-SC-011, CICWE-SC-012, CICWE-SC-015

**Scope and invariant.** Separate proposal, qualification, deployment and monitoring.

**Challenge and next evidence.** Compare fixed, routing-only, manual and learned organization on untouched tasks. The evidence ledger defines the current support boundary; the proposed test is not a completed experiment.

## 4. Claim evolution and conformance

A claim lifecycle is distinct from the lifecycle of a Node, Link or executable method. Proposed, retained, challenged, narrowed, superseded and withdrawn are editorial dispositions; none authorizes runtime execution. A challenge records the exact revision, violated assumption or observed counterexample, provenance, competing explanation and proposed follow-up. A negative result must remain visible even when a narrower successor is retained.

A revision proposal should identify its base revision, changed statement, affected assumptions, evidence changes, downstream review set and recovery path. Reviewers should distinguish a counterexample to a universal proposition from a regression in a particular implementation. For example, a slower federated fixture challenges unconditional efficiency claims but does not refute the possibility of specialization benefits. Likewise, a zero embedding residual does not establish operational equivalence.

The following executable registry check is deliberately limited to identity uniqueness, evidence mapping and acyclic conceptual dependencies. It does not validate the scientific propositions.

```python
records = [(1, ()), (2, (1,)), (3, (1,)), (4, (1, 3)), (5, (3, 4)), (6, (3, 4)), (7, (3, 4)), (8, (6,)), (9, (5, 8)), (10, (1, 4, 9)), (11, (8, 9, 10)), (12, (5,)), (13, (1,)), (14, (1,)), (15, (7, 9, 11)), (16, (8, 9, 11, 12, 15))]
ids = {i for i, _ in records}
assert len(ids) == len(records) == 16
assert ids == set(range(1, 17))
assert all(set(d) <= ids for _, d in records)
graph = dict(records)
def visit(i, path=()):
    assert i not in path, "dependency cycle"
    for d in graph[i]:
        visit(d, path + (i,))
for i in ids:
    visit(i)
assert len({f"CE-{i:02d}" for i in ids}) == 16
print("16 claim IDs; complete CE mapping; acyclic dependency graph")
```

## 5. Explicit residuals and Relay priorities

The first priority is to preserve identity, direction, scope, evidence lineage and explicit leftover in an integrated implementation. The second is to compare actual learned encoders and native structures using matched tasks and strong flat baselines. The third is to qualify structural transfer and organization changes on disjoint task families and under distribution shift. The fourth is to measure professional BU ecology over its lifecycle, including coordination, migration, revalidation and maintenance costs.

No claim in this registry establishes biological mechanism, autonomous method discovery, a new scaling law or general superiority over parameter learning. The finite synthetic selection experiments do not establish autonomous organization learning. The negative results in the evidence ledger remain part of the research record. Future Relay Pieces should cite the stable claim ID and revision, supply new evidence with its scope, and state whether they support, challenge, narrow or extend the proposition.

## 6. Release position

CICWE v0.1.0 is a specification-first research program. Preserve claim identity; qualify evidence separately; retain counterexamples; evolve propositions explicitly. The registry is a starting point for collective learning, not a closed theory.
