# EX-005 — Space Holder to Mature Intelligence Lab

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Executable synthetic laboratory; empirical validation pending  
**License:** Apache-2.0

## 1. Laboratory objective

This laboratory operationalizes [CICWE-009](../papers/CICWE-009-Space-Holder-First-and-In-Situ-Intelligence-Co-Growth.md), [CICWE-011](../papers/CICWE-011-Nonuniform-Maturation-and-Residual-Driven-Structural-Evolution.md) and [SPEC-006](../specs/SPEC-006-Space-Holder-Lifecycle-and-In-Situ-Co-Growth.md). Following the node and link experiments in [EX-003](EX-003-Multi-Perspective-Node-Differential-Tree-Lab.md) and [EX-004](EX-004-Native-Link-Metric-Alignment-and-Directional-Transfer-Lab.md), it investigates how a partially specified intelligence structure becomes operationally useful without requiring all its resources to mature together.

A Space Holder reserves an addressable identity, scope and interface, not a verified fact. The central experiment separates structural acceptance from operational qualification, and demonstrates asynchronous Encoding–Node–Link co-growth, dependency-scoped invalidation and recoverable changes. Maturity in this laboratory means qualification for a particular operation and snapshot, not general intelligence, confidence or biological maturity.

## 2. Research questions

| ID | Question | Observable criterion |
|---|---|---|
| H1 | Can structure precede capability? | A holder resolves by identity but cannot satisfy a qualified call. |
| H2 | Can native intelligence mature before encoding? | A local distinction becomes callable while its encoding remains a holder. |
| H3 | Can structural acceptance precede qualification? | An active candidate value is withheld from qualified use. |
| H4 | Can growth remain localized? | Updating a branch invalidates dependent resources but preserves unrelated qualifications. |
| H5 | Can residuals direct rather than dictate growth? | A proposed improvement is rejected when a mandatory regression fails. |
| H6 | Can evolution be recovered? | Restoration creates a new revision without automatically restoring dependent authority. |

Prerequisites: [SPEC-001](../specs/SPEC-001-Generalized-Encoding-Object-and-Identity-Model.md), [SPEC-003](../specs/SPEC-003-Node-Intelligence-and-Differential-Tree-Interface.md), [SPEC-004](../specs/SPEC-004-Native-Link-Intelligence-and-Directional-Alignment.md), [SPEC-007](../specs/SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md), and [SPEC-009](../specs/SPEC-009-Caller-Context-Evidence-and-Explicit-Leftover.md).

## 3. Experimental world and declared scope

Extend the synthetic continuous-duty load family of EX-004 with a new object T. Its identity and continuous-load interface are known, but its load rating is initially unavailable. R has an established requirement of 100 kg. The independent width distinction of T is already qualified at 40 mm. These values are invented, not equipment specifications.

| Resource ID | Family | Initial structural state | Intended operation |
|---|---|---|---|
| T.load | Node branch | holder | Return continuous load in kg |
| T.width | Node branch | active | Return width in mm |
| R.load | Node branch | active | Return reference load in kg |
| T.encoding | Encoding | holder | Return normalized scalar coordinate |
| R-to-T | Link | holder | Evaluate directional continuous-load substitution |
| T.rank | Method | holder | Return distance from reference coordinate |
| T.service | Node branch | holder | Return service-access distinction |

The reference coordinate is 1.0. The deliberately simple encoding adapter maps load in kg to load / 100. It is not a trained embedding or a general CCC encoding. The link adapter computes max(0, R.load - T.load) in kg. A zero shortfall passes the declared load-only task; it does not certify installation, mechanical fit, or real-world safety.

A caller requests either a native load decision or an encoding-based ranking score. These are separate obligations. The native decision requires a qualified link; the ranking requires a qualified method and encoding. Neither result grants authority to the other. The service distinction is outside these task scopes and remains an explicit open developmental obligation, not a failed load check.

## 4. Lifecycle and asynchronous co-growth

The laboratory uses the SPEC-006 logical holder model:

$$H=(id,kind,scope,I,status,v,D,R).$$

Structural states and operational qualifications are separate. A holder has no operational value. A candidate revision may be staged without affecting the accepted snapshot. An active structure may contain an unqualified value. Only a scoped qualification with current dependencies permits a qualified call.

```mermaid
flowchart TD
    H[Space Holder] --> C[Staged Candidate]
    C --> V{Structural validation}
    V -->|Reject| R[Retain accepted state and failure]
    V -->|Accept| A[Active revision]
    A --> Q{Operational qualification}
    Q -->|Pending| U[Explicit Leftover]
    Q -->|Pass| M[Scoped mature capability]
    M --> D[Dependency change]
    D --> S[Stale qualification]
    S --> Q
```

The planned sequence is intentionally asynchronous:

1. Register T and its resource holders; preserve the already qualified width branch.
2. Reject an unsupported load proposal, then accept a structural load revision of 120 kg without operational authority.
3. Qualify that load using a separate synthetic validation record. Realize the directional link while encoding remains absent.
4. Realize and qualify the encoding, then its dependent ranking method.
5. Observe a new load value of 90 kg, accept it after validation and invalidate affected consumers. Requalify the link to return a negative decision; negative results are not immature intelligence.
6. Reject a candidate encoding change that reduces a local residual but violates a mandatory downstream regression. Recover the earlier load content as a new revision and requalify dependent resources separately.

The dependency graph is `T.load -> T.encoding -> T.rank` and `T.load -> R-to-T <- R.load`. T.width and T.service have no dependency on the load in this toy model. Real systems must discover and verify these dependencies rather than assume independence.

## 5. Residuals, maturity and recovery contracts

For the declared normalized scalar dissimilarity, the residual is encoded distance minus native distance:

$$r(R,T)=|1-e(T)|-|100-L_T|/100.$$

This is defined only when both operands are available under the same declared semantics. A missing encoding is an Explicit Leftover, not a zero residual. A stale encoding may be inspected diagnostically but cannot support a current qualified ranking.

The maturity profile follows CICWE-011: qualification, coverage, evidence, freshness, robustness and cost are distinct dimensions. This fixture records qualification and dependency freshness explicitly, but does not estimate statistical robustness or actual runtime cost. It uses a count of qualified resources as a descriptive inventory, never as a universal maturity score.

A structural delta pins a base revision and carries candidate content, validation disposition and recovery history. The toy transaction rejects stale bases and failed regressions. Recovery restores earlier content under a new revision; historical qualification is not inherited. The fixture deliberately uses conservative invalidation of every transitive dependent, even if a more refined dependency analysis might preserve some qualifications.

## 6. Executable laboratory

Save the following block as `ex005.py` and run `python3 ex005.py` (Python 3.9+; standard library only). The validation flags are scripted stand-ins for external evidence checks, not an implementation of independent empirical validation.

```python
from dataclasses import dataclass, replace
from math import isclose

@dataclass(frozen=True)
class Resource:
    id: str
    kind: str
    scope: str
    version: int = 1
    status: str = 'holder'
    value: object = None
    qualification: str = 'candidate'
    evidence: str = ''
    deps: tuple = ()

class Lab:
    def __init__(self):
        self.current = {}
        self.history = {}
        self.events = []

    def register(self, id, kind, scope, value=None):
        assert id not in self.current
        r = Resource(id, kind, scope)
        self.current[id] = r
        self.history[id, 1] = r
        if value is not None:
            assert self.commit(id, 1, value, True)
            self.qualify(id, 'seed:' + id)

    def ready(self, id):
        r = self.current[id]
        return (r.status == 'active' and r.qualification == 'qualified'
                and all(self.current[d].version == v and self.ready(d)
                        for d, v in r.deps))

    def call(self, id):
        return self.current[id].value if self.ready(id) else None

    def invalidate(self, changed):
        affected = {changed}
        while True:
            more = {r.id for r in self.current.values()
                    if any(d in affected for d, _ in r.deps)} - affected
            if not more:
                break
            affected |= more
        for id in affected - {changed}:
            r = self.current[id]
            if r.qualification == 'qualified':
                self.current[id] = replace(r, qualification='stale')
                self.events.append(('stale', id, r.version))

    def commit(self, id, base, value, structural_ok, deps=(), regression_ok=True):
        old = self.current[id]
        if (old.version != base or not structural_ok or not regression_ok
                or any(not self.ready(d) for d in deps)):
            self.events.append(('rejected', id, base, value))
            return False
        # Fixed acyclic dependency graph in this fixture.
        r = replace(old, version=base+1, status='active', value=value,
                    qualification='candidate', evidence='',
                    deps=tuple((d, self.current[d].version) for d in deps))
        self.current[id] = r
        self.history[id, r.version] = r
        self.events.append(('commit', id, r.version))
        self.invalidate(id)
        return True

    def qualify(self, id, evidence):
        r = self.current[id]
        if (r.status != 'active' or not evidence
                or not all(self.current[d].version == v and self.ready(d)
                           for d, v in r.deps)):
            return False
        self.current[id] = replace(r, qualification='qualified', evidence=evidence)
        self.events.append(('qualified', id, r.version, evidence))
        return True

    def recover(self, id, historical_version):
        old = self.history[id, historical_version]
        assert old.status == 'active' and not old.deps
        return self.commit(id, self.current[id].version, old.value, True)

    def inventory(self):
        return sum(self.ready(id) for id in self.current)

lab = Lab()
for id, kind, scope, value in [
    ('T.load', 'branch', 'continuous kg', None),
    ('T.width', 'branch', 'width mm', 40),
    ('R.load', 'branch', 'continuous kg', 100),
    ('T.encoding', 'encoding', 'normalized load', None),
    ('R-to-T', 'link', 'R requirement to T supply', None),
    ('T.rank', 'method', 'reference distance', None),
    ('T.service', 'branch', 'service access', None),
]:
    lab.register(id, kind, scope, value)

def stage(id, value, deps=()):
    assert lab.commit(id, lab.current[id].version, value, True, deps)

def realize_link():
    a, b = lab.call('R.load'), lab.call('T.load')
    assert a is not None and b is not None
    stage('R-to-T', max(0, a-b), ('R.load', 'T.load'))
    assert lab.qualify('R-to-T', 'synthetic-link-check')

def realize_encoding():
    stage('T.encoding', lab.call('T.load')/100, ('T.load',))
    assert lab.qualify('T.encoding', 'synthetic-calibration')
    stage('T.rank', abs(1-lab.call('T.encoding')), ('T.encoding',))
    assert lab.qualify('T.rank', 'synthetic-ranking-check')

assert lab.inventory() == 2
assert lab.call('T.load') is None
assert not lab.qualify('T.load', 'unsupported')
assert not lab.commit('T.load', 1, 999, False)
assert lab.current['T.load'].version == 1
stage('T.load', 120)
assert lab.current['T.load'].status == 'active'
assert lab.call('T.load') is None
assert lab.qualify('T.load', 'synthetic-observation-120')
realize_link()
assert lab.call('R-to-T') == 0
assert lab.call('T.encoding') is None
assert lab.inventory() == 4
realize_encoding()
assert isclose(lab.call('T.rank'), .2)
assert lab.inventory() == 6
assert lab.call('T.service') is None

stage('T.load', 90)
assert lab.qualify('T.load', 'synthetic-observation-90')
assert all(lab.current[id].qualification == 'stale'
           for id in ('R-to-T', 'T.encoding', 'T.rank'))
assert lab.call('T.rank') is None
assert lab.call('T.width') == 40
assert not lab.qualify('T.encoding', 'old-dependency-check')
realize_link()
assert lab.call('R-to-T') == 10
# Deliberately approximate candidate, accepted only for coarse ranking.
stage('T.encoding', .85, ('T.load',))
assert lab.qualify('T.encoding', 'synthetic-coarse-tolerance-0.06')
stage('T.rank', abs(1-lab.call('T.encoding')), ('T.encoding',))
assert lab.qualify('T.rank', 'synthetic-ranking-check')
old = lab.current['T.encoding']
old_residual = abs(1-old.value)-.1
new_residual = abs(1-.9)-.1
assert abs(new_residual) < abs(old_residual)
# Frozen consumer contract requires score >= .12 for this synthetic route.
# This intentionally brittle rule is a diagnostic counterexample, not a
# recommended safety rule. Changing it needs separate qualification.
regression_ok = abs(1-.9) >= .12
assert not lab.commit('T.encoding', old.version, .9, True,
                      ('T.load',), regression_ok)
assert lab.current['T.encoding'] == old
assert not lab.commit('T.load', 1, 120, True)
assert lab.recover('T.load', 2)
assert lab.current['T.load'].version == 4
assert lab.call('T.load') is None
assert lab.call('R-to-T') is None
assert lab.qualify('T.load', 'synthetic-recovery-check')
realize_link()
assert lab.call('R-to-T') == 0
assert lab.call('T.encoding') is None
assert lab.history['T.load', 3].value == 90
assert lab.inventory() == 4
print('Recovered load:', lab.call('T.load'), 'kg')
print('Native shortfall:', lab.call('R-to-T'), 'kg')
print('Qualified resources:', lab.inventory(), '/', len(lab.current))
print('Unresolved:', [id for id in lab.current if not lab.ready(id)])
```

## 7. Expected observations and interpretation

| Episode | Qualified resources | Native shortfall | Ranking score |
|---|---:|---:|---:|
| Initial registration | 2/7 | unresolved | unresolved |
| Native load and link qualified | 4/7 | 0 kg | unresolved |
| Encoding and ranking qualified | 6/7 | 0 kg | 0.2 |
| Load revised and qualified | 3/7 | stale | stale |
| Link requalified | 4/7 | 10 kg | stale |
| Coarse encoding and rank requalified | 6/7 | 10 kg | 0.15 |
| Candidate regression rejected | 6/7 | 10 kg | 0.15 |
| Recovery and native requalification | 4/7 | 0 kg | stale |

The rejected encoding change would reduce absolute residual from 0.05 to approximately zero, but would violate the frozen synthetic downstream threshold. This demonstrates the transaction guard, not the desirability of that threshold. A follow-up localization experiment should investigate whether the consumer policy itself is defective. Residual magnitude is not a causal diagnosis.

The final unresolved resources are T.encoding, T.rank and T.service. The first two have stale qualifications; the third remains a holder. The native load decision is nevertheless available. Historical structural revisions remain addressable. Operational events are recorded separately; this small fixture is not a complete immutable qualification ledger.

## 8. Comparative baselines and organization method learning

| Baseline | Comparison question |
|---|---|
| Eager complete construction | What is the cost of qualifying all resources before any task? |
| Lazy initialization | Does explicit holder registration improve traceability beyond ordinary lazy evaluation? |
| Flat records with versioned dependencies | Does the proposed organization add value beyond conventional dependency management? |
| Periodic full rebuild | What are the costs and risks of rebuilding all dependent and unrelated resources? |
| Independent plane updates | How often do stale cross-plane decisions escape detection? |

These are proposed controls, not measured results. Compare equal task populations, evidence availability, acceptance obligations and resource budgets. Record time to first qualified result, validation cost, stale-use rate, unresolved coverage, recovery cost and long-tail starvation. Include bookkeeping overhead and unsuccessful proposals. A simple lazy registry may match or outperform the proposed architecture.

A future growth policy could learn which holder to mature next, which probe discriminates competing explanations, which dependencies require requalification and when to defer. Candidate policies should be tested on held-out episodes, including rare mandatory obligations. The current sequence is scripted and does not establish autonomous Method Learning.

## 9. Extension experiments

1. **Evidence acquisition:** replace scripted flags with independently generated measurement records and explicit validity intervals.
2. **Competing localization hypotheses:** compare encoding drift, node measurement error and consumer-policy error using discriminative probes.
3. **Nonuniform scheduling:** compare uniform, frequency-based and residual-guided allocation under equal budgets; reserve resources for rare mandatory tasks.
4. **Recursive holders:** register a composite node with partially mature children; test whether interface-level qualification can be justified without exhaustive internal maturation.
5. **Dependency granularity:** compare conservative transitive invalidation with verified branch-specific dependency contracts.
6. **Recovery and concurrency:** test competing deltas, stale snapshots, interrupted commits and external effects with a full CDE implementation.

## 10. Acceptance checklist and explicit residuals

- Holder registration does not grant operational authority.
- Structural acceptance and operational qualification remain separate.
- Native link operation can mature before encoding and ranking.
- Dependency changes invalidate affected resources transitively.
- Unrelated qualified resources remain callable.
- A locally improved residual cannot override a mandatory regression.
- Recovery preserves history and requires fresh qualification.
- Unknown and stale resources remain explicit; a negative qualified decision is not an unknown.

The fixture uses a fixed acyclic graph, synthetic observations, serial commits, manually declared scope and deterministic adapters. It does not implement canonical CCC, UTN resolution, Subject-SOS role parsing, automatic dependency discovery, actual embedding training, statistical evidence independence, distributed transactions or autonomous growth policies. Its history stores structural snapshots and event records rather than a complete versioned evidence registry. The acceptance checklist describes this narrow laboratory, not full SPEC-006 conformance.

> Reserve structure before claiming capability. Grow intelligence where evidence permits. Requalify what depends on change. Preserve what remains unknown.
