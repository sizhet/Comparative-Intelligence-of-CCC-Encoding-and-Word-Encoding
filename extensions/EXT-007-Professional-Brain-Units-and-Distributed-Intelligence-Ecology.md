# EXT-007 — Professional Brain Units and Distributed Intelligence Ecology

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

*From Individual Intelligence Scaling to Federated, Specialized and Co-Growing Intelligence*

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Candidate research extension; empirical validation pending  
**License:** Apache-2.0

## 1. Motivation and research boundary

[CICWE-014](../papers/CICWE-014-Intelligence-Organization-Method-Learning-and-Growing-Hybrid-Intelligence.md) makes the organization of intelligence an object of Method Learning. [EXT-006](EXT-006-Organizational-Plasticity-and-Intelligence-Division-of-Labor.md) examines the evolution of functional allocation. This extension moves the unit of organization from an individual capability to an ecology of Professional Brain Units (BUs).

> Intelligence scaling can proceed through the growth of an ecology of intelligence units, not only through the growth of an individual intelligence unit.

A Professional BU is a scoped, addressable organization of intelligent capabilities, with declared interfaces, evidence responsibilities and a developmental lifecycle. Professional denotes specialization and accountability, not consciousness, human professional accreditation or a particular neural architecture. A BU may contain learned models, native structural methods, local callers and external services. It need not be a separate machine or a separately trained model.

The motivating hypothesis is that heterogeneous units can preserve useful local distinctions while sharing transferable capabilities. A single general-purpose system may instead exploit shared representations, avoid coordination overhead and achieve better generalization. Neither arrangement is presumed superior. Existing modular software, federated systems, multi-agent architectures, mixture-of-experts and ensemble learning are important comparison families. The proposed research emphasis is on co-growing native and learned intelligence, explicit evidence authority, reversible federation and learning the organization itself.

## 2. Anatomy of a Professional BU

Following [CICWE-010](../papers/CICWE-010-Generalized-Encoding-Objects-and-Recursive-Node-Link-Intelligence.md), a BU can be represented as a composite Generalized Encoding Object (GEO). Its internal structure can be selectively exposed without requiring every caller to inspect every component.

| Logical resource | Candidate BU responsibility |
|---|---|
| Encoding | Local retrieval, approximation and candidate discovery |
| Node | Domain distinctions, differential trees and local methods |
| Link | Native alignment, directional comparisons and relationships |
| Caller | Local task grounding, orchestration and evidence integration |
| Method registry | Reusable computational, calling and organizational methods |
| Developmental control | Space Holders, residual localization, qualification and recovery |

A candidate BU descriptor is

$$B=(id,v,S,I,E,N,L,C,M,Q,D,R),$$

where S is the semantic and operational scope, I the public interface, E/N/L the encoding, node and link resources, C the caller, M the method registry, Q the scoped qualifications, D the dependencies and R the explicit residuals. This is a logical profile, not a mandatory physical partition or a new UTN taxonomy. Some resources can be shared or absent. An absent resource may be registered as a Space Holder but cannot satisfy a qualified-only invocation.

A BU can expose a narrow operation without exporting its entire native knowledge. For example, a measurement BU may expose unit conversion, while a mechanical BU retains authority for fit and a maintenance BU retains authority for service accessibility. Local qualification does not automatically authorize a composite decision.

## 3. Ecology, federation and the division of labor

An ecology contains versioned BUs, typed inter-BU links, discovery services, allocation policies and federation-level obligations. A local caller can become a participant in a larger caller. A federation can itself become a BU at a higher granularity. This is recursive organization, not unbounded runtime recursion.

| Organizational form | Potential advantage | Potential liability |
|---|---|---|
| All-in-one | Shared learning and low dispatch overhead | Interference, opaque responsibilities, broad invalidation |
| Independent specialists | Local expertise and isolated development | Duplicated resources and missing cross-domain coverage |
| Shared base with specialists | Reuse of common representations | Shared failure modes and dependency concentration |
| Federated BU ecology | Scoped collaboration and selective evolution | Alignment, communication and governance costs |

The term federation does not imply federated parameter training. It denotes cooperation under explicit interfaces while preserving the identities and qualifications of participating units. A federation may use centralized discovery, distributed discovery or a hybrid arrangement. No globally shared Euclidean coordinate system is assumed. Cross-BU encoding comparisons require the alignment contracts of [SPEC-002](../specs/SPEC-002-Shared-Euclidean-Encoding-and-Cross-Space-Alignment.md).

A caller may discover a capability by semantic type, approximate encoding, prior calling path or a structured query. Discovery produces candidates, not authority. The selected provider must satisfy scope, version, direction, evidence and resource obligations. Inter-BU links can carry these alignments and their residuals. A common vocabulary alone does not establish operational equivalence.

## 4. Competition, cooperation and evidence authority

Competition is meaningful when providers answer the same scoped task under comparable obligations. A faster approximate answer must not be compared with a complete native qualification as if the outputs were interchangeable. Useful competition can include alternative methods within one BU, independent BUs, or different organizations of the same BUs.

Cooperation becomes necessary when a task crosses domain boundaries. A replacement decision may require electrical, mechanical and maintenance qualifications. Each BU contributes a typed result with evidence roots and dependencies. The federation caller integrates the results according to the task contract. Under three-valued conjunction, one qualified negative can close a negative decision, but unvisited obligations remain explicit. An unknown result is not a negative observation.

Votes can help select candidate methods or allocate probes; they cannot by themselves establish truth. Multiple BUs derived from one measurement or one base model may repeat the same error. Disjoint evidence roots are necessary for certain independence claims but are not sufficient without an appropriate independence assessment. [SPEC-009](../specs/SPEC-009-Caller-Context-Evidence-and-Explicit-Leftover.md) provides the relevant caller boundary.

A federation should distinguish the execution provider from the acceptance contract. Under [SPEC-008](../specs/SPEC-008-Functional-Allocation-and-Redistribution-Contract.md), redistribution can change who computes a result without changing the evidence required to accept it. This distinction permits a common service to execute a method on behalf of several BUs without inventing independent authority.

## 5. Base–Guest transfer and reversible federation

[SPEC-010](../specs/SPEC-010-Bidirectional-Distillation-and-Organization-Learning.md) defines Base and Guest relative to a transfer episode. A mature mechanical BU may be a Base for a fit-checking method, then become a Guest when an electrical BU supplies a useful calling strategy. Relative maturity does not imply a permanent hierarchy.

A native-to-learned transfer may fit a retrieval representation to qualified local distinctions. A learned-to-native transfer may propose a new branch, alignment or method. Each direction has separate qualification requirements. Transferring a method does not transfer all its original evidence, and a receiving BU must check its local semantics and applicability. Shared supervision must remain visible in lineage.

Federation and merge should also be distinguished. Federation preserves separate identities and interfaces. A merge proposes a new consolidated organization and must account for overlapping capabilities, incompatible perspectives, dependencies, conflicting evidence and long-tail exceptions. An MVP can stage a composite view while retaining all source identities. Retirement of a source is a separate decision. Recovery restores a previous arrangement as a new revision rather than deleting history or automatically reviving expired qualifications.

## 6. Bottom-Up executable fixture

The following deterministic experiment uses four synthetic replacement tasks. Electrical qualification checks voltage and continuous current; mechanical qualification checks width; maintenance checks front accessibility. The fixture assumes all ratings have already been normalized and that the supplied values are the authoritative synthetic observations. It does not implement CCC, actual model training or distributed execution.

The comparison uses identical task obligations and observations. The monolithic baseline performs three domain checks for every task. The federated candidate performs the same checks, charging one dispatch per invoked domain, but can stop on a qualified negative. Each domain check costs one synthetic unit. A flat monolithic short-circuit baseline is also included to isolate the benefit of early stopping from federation itself. The costs are not measured latency.

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Unit:
    name: str
    rev: int
    scope: str

units = {k: Unit(k, 1, k) for k in ('electrical', 'mechanical', 'maintenance')}
order = tuple(units)
rows = {
    'B': (12, 8, 35, True),
    'D': (24, 8, 55, None),
    'E': (24, 8, 40, None),
    'F': (24, 8, 40, True),
}

def check(domain, row):
    v, a, width, front = row
    if domain == 'electrical':
        return v == 24 and a >= 5
    if domain == 'mechanical':
        return width <= 45
    if domain == 'maintenance':
        return front
    raise ValueError(domain)

def integrate(values):
    if False in values:
        return False
    if None in values:
        return None
    return True

def run(row, short=False, dispatch=0):
    visited = {}
    for domain in order:
        visited[domain] = check(domain, row)
        if short and visited[domain] is False:
            break
    leftover = {k: 'unvisited' for k in order if k not in visited}
    leftover.update({k: 'unavailable' for k, v in visited.items() if v is None})
    return integrate(list(visited.values())), leftover, len(visited)*(1+dispatch)

full = {k: run(v) for k, v in rows.items()}
flat = {k: run(v, short=True) for k, v in rows.items()}
fed = {k: run(v, short=True, dispatch=1) for k, v in rows.items()}
assert [v[0] for v in fed.values()] == [False, False, None, True]
assert all(full[k][0] == fed[k][0] == flat[k][0] for k in rows)
assert fed['B'][1] == {'mechanical': 'unvisited', 'maintenance': 'unvisited'}
assert fed['D'][1] == {'maintenance': 'unvisited'}
assert full['D'][1] == {'maintenance': 'unavailable'}
assert fed['E'][1] == {'maintenance': 'unavailable'}
assert fed['F'][1] == {}
assert sum(v[2] for v in full.values()) == 12
assert sum(v[2] for v in flat.values()) == 9
assert sum(v[2] for v in fed.values()) == 18

# Versioned federation view; no source identities are merged.
@dataclass(frozen=True)
class View:
    rev: int
    bindings: tuple
    authority: tuple

base = View(1, tuple((k, u.rev) for k, u in units.items()), order)
candidate = replace(base, rev=2)

def admit(old, new, registry):
    return (new.rev == old.rev + 1 and new.authority == old.authority
            and dict(new.bindings) == {k: u.rev for k, u in registry.items()})

assert admit(base, candidate, units)
assert not admit(base, replace(candidate, authority=('electrical',)), units)
# Repeated evidence is not a second observation.
roots = {'native:inspection-F'}
assert len(roots | {'native:inspection-F'}) == 1
units['mechanical'] = replace(units['mechanical'], rev=2)
stale = [k for k, rev in candidate.bindings if units[k].rev != rev]
assert stale == ['mechanical']
assert not admit(base, candidate, units)
# Restore the old allocation shape with current, separately supplied bindings.
recovered = View(3, tuple((k, units[k].rev) for k in order), base.authority)
assert admit(candidate, recovered, units)
assert recovered.rev == 3 and base.rev == 1
print('decisions:', [v[0] for v in fed.values()])
print('costs:', *(sum(v[2] for v in r.values()) for r in (full, flat, fed)))
print('stale:', stale, 'recovered revision:', recovered.rev)
```

Expected output:

```text
decisions: [False, False, None, True]
costs: 12 9 18
stale: ['mechanical'] recovered revision: 3
```

The admission function checks only a narrow binding and authority invariant. It does not independently qualify a changed mechanical implementation. The fixture assumes the current registry contains separately qualified revisions; a production system must verify those qualifications and their evidence before admission. The recovery is therefore a simulated rebind, not a full CDE transaction.

## 7. Interpretation and cost boundaries

| Organization | Domain checks | Dispatch cost | Total |
|---|---:|---:|---:|
| Monolithic exhaustive | 12 | 0 | 12 |
| Monolithic short-circuit | 9 | 0 | 9 |
| Federated short-circuit | 9 | 9 | 18 |

The federation is more expensive in this fixture. Its early stopping advantage is entirely reproducible by a flat baseline. The result deliberately prevents attributing a generic control-flow optimization to a novel intelligence ecology. The candidate benefit to investigate is instead selective specialization, local growth, reuse across tasks and reduced requalification scope.

If the cost of each specialist check is c, dispatch cost is d, and the comparable flat check costs one, the federated short-circuit cost is 9(c+d). It beats the flat short-circuit baseline only when c+d is below one, under this simplified equal-check model. Real deployments require heterogeneous costs, parallel latency, communication, training, storage, maintenance, validation and failure recovery. A federation that saves execution time may still cost more over its lifecycle.

Selective invalidation in the fixture identifies one changed binding. This is not evidence that monolithic systems cannot implement equally selective dependency tracking. Compare against a monolithic system with the same versioned dependency information before attributing an advantage to BU boundaries.

## 8. Ecology-level Method Learning

The next research step is to learn which BU should exist, what it should specialize in, what it should share, and when its organization should change. This extends the three levels of Method Learning in CICWE-014: computational methods within units, calling methods across units, and organization methods that change the ecology itself.

A candidate ecology method receives a snapshot, task distribution, capability gaps, observed costs and residuals. It proposes a scoped transformation: create a specialist, delegate an operation, replicate a capability, transfer a method, consolidate two services, or retain the current organization. It must declare affected dependencies, expected benefit, validation obligations and recovery. A successful calling trace is only a candidate for this transformation.

For admissible organizations F, a candidate lifecycle objective is

$$J(F)=\mathbb{E}[U_q-\lambda C_q-\mu R_q]-K(F),$$

where U is task utility, C execution cost, R a declared risk or residual penalty, and K migration and lifecycle cost over a declared horizon. Hard semantic, evidence and coverage obligations are eligibility conditions, not penalties that can be traded away. Estimate uncertainty and retain critical long-tail tasks even when their average contribution is small. A growth scheduler should reserve resources for critical capabilities and exploratory alternatives rather than allocating solely by invocation frequency.

## 9. Testable hypotheses and competing baselines

| Hypothesis | Test and falsification condition |
|---|---|
| H1: specialization improves scoped capability | Match data and compute; reject if no held-out benefit over a shared model |
| H2: federation reduces evolution cost | Introduce local changes; reject if total requalification cost is not lower than dependency-aware monolith |
| H3: bidirectional transfer improves coverage | Compare no-transfer, one-way and two-way arms; reject if gains disappear or rare cases regress beyond tolerance |
| H4: ecology preserves useful long-tail distinctions | Hold out rare families; reject if consolidation or routing loses required coverage |
| H5: learned organization improves lifecycle utility | Compare fixed and learned allocation including training and migration; reject if net benefit is absent |
| H6: evidence-aware collaboration reduces false confidence | Inject correlated errors; reject if lineage-aware integration fails to improve calibration or required safety |

Use object-family or temporal separation where related examples would leak across partitions. Record negative results, abstentions, resource failures and coverage. Compare a monolith, flat short-circuit engine, fixed specialist pipeline, learned router, shared-base experts and candidate growing federation under equivalent evidence and task obligations. A held-out evaluation should not be repeatedly used for admission tuning. Independent qualification is not guaranteed merely by splitting synthetic rows.

## 10. MVP and explicit residuals

Begin with two or three local BUs in one process, explicit capability manifests, version-pinned calls, finite budgets and a manually approved allocation registry. Add a shared alignment service and test a single transfer episode before attempting autonomous federation. Inject stale bindings, unavailable providers, conflicting evidence and correlated errors. Require explicit leftovers and bounded fallback. Only after conformance should the experiment move to networked execution and learned organization proposals.

Open residuals include automatic BU boundary discovery, cross-space alignment, evidence independence assessment, transfer qualification, distributed consistency, failure isolation, reversible merge, resource accounting and the governance of competing callers. Network partitions and external side effects require recovery mechanisms beyond local version restoration. Privacy and access control must be separately designed before exchanging real domain data. No universal scaling law, biological mechanism or empirical superiority follows from this proposal.

A useful Relay would compare the same native methods in a dependency-aware monolith and a federation under repeated local changes, measuring total lifecycle cost and rare-case coverage. Another would test Base–Guest transfer in both directions using independently collected domain observations. These experiments should connect to the broader MSCWEA professional-BU and reversible-merge research direction without presuming its implementation or validation.

## 11. Conclusion

A growing intelligence ecology is a candidate organization of complementary, independently addressable capabilities. Its value depends on the quality of specialization, interfaces, evidence, transfer and developmental control, not merely on the number of BUs. The ultimate research object is the method by which the ecology learns its own division of labor.

> Specialize where justified. Cooperate under explicit contracts. Transfer without inventing authority. Learn the ecology, and retain the residuals.
