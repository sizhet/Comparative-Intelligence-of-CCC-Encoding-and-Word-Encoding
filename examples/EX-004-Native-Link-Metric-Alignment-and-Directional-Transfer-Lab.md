# EX-004 — Native Link, Metric Alignment and Directional Transfer Lab

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Executable synthetic laboratory; empirical validation pending  
**License:** Apache-2.0

## 1. Laboratory objective

Following [EX-003](EX-003-Multi-Perspective-Node-Differential-Tree-Lab.md), this laboratory moves from object-local distinctions to relationship-specific intelligence. It operationalizes [CICWE-007](../papers/CICWE-007-Native-Link-Intelligence-and-Metric-Alignment.md) and [SPEC-004](../specs/SPEC-004-Native-Link-Intelligence-and-Directional-Alignment.md). A native link is an addressable computational relationship, not merely a scalar edge weight. Its responsibilities include correspondence, measurement transformation, directional evaluation, evidence and dependency management.

The central experiment separates symmetric Euclidean distance from directional transfer qualification. It also distinguishes a successful unit conversion from a successful semantic alignment. Neither a nearby encoding nor a matching unit establishes that two measurements describe the same operating regime.

This is a deliberately small laboratory, not a complete CCC or Two-Ways CCC implementation. It uses a directional capacity adapter with explicit source and target roles. The broader engineering hypothesis is that selectively constructed links can preserve useful native distinctions while cooperating with economical geometric localization.

## 2. Research questions

| ID | Question | Observable criterion |
|---|---|---|
| H1 | Can geometry and directional transfer differ? | Equal forward and reverse distances coexist with different transfer decisions. |
| H2 | Can different local branch structures cooperate? | Explicit correspondence connects distinct branch addresses and converts units. |
| H3 | Is measurement alignment sufficient? | A peak rating remains unresolved for a continuous-duty task despite valid units. |
| H4 | Can missing evidence remain explicit? | Unknown capacity returns unresolved, not zero or verified failure. |
| H5 | Can link intelligence grow selectively? | Only requested ordered links are materialized; a changed endpoint invalidates dependent links. |
| H6 | Can an alignment method be reused? | A shared conversion method serves several links without transferring pair-specific authority. |

Prerequisites: [SPEC-001](../specs/SPEC-001-Generalized-Encoding-Object-and-Identity-Model.md), [SPEC-002](../specs/SPEC-002-Shared-Euclidean-Encoding-and-Cross-Space-Alignment.md), [SPEC-003](../specs/SPEC-003-Node-Intelligence-and-Differential-Tree-Interface.md), [SPEC-006](../specs/SPEC-006-Space-Holder-Lifecycle-and-In-Situ-Co-Growth.md), [SPEC-007](../specs/SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md), and [SPEC-009](../specs/SPEC-009-Caller-Context-Evidence-and-Explicit-Leftover.md).

## 3. Experimental world and task contract

To isolate alignment from the electrical distinctions in EX-003, this laboratory introduces a separate synthetic load-handling family. All ratings and coordinates are invented. They are not engineering recommendations or real equipment certifications.

| Node | Local branch address | Rating | Regime | Coordinate |
|---|---|---:|---|---|
| R | duty/continuous/load | 100 kg | continuous | (0,0) |
| S | ratings/working/payload | 250 lb | continuous | (0.4,0) |
| P | limits/peak | 300 lb | peak | (0.1,0) |
| U | capacity/holder | unknown | continuous | (0.2,0) |
| W | working/load | 90 kg | continuous | (0.3,0) |

The declared perspective is continuous-duty capacity. Source denotes the requirement carrier; target denotes the proposed supplier, consistent with SPEC-004. Thus R→S asks whether S can supply R's capacity. This arrow convention is not a claim that every transfer problem uses the same roles.

The task requires known, current, synthetic evidence for compatible continuous-duty ratings. All known observations are stipulated exact for the fixture. Real applications require uncertainty, operating conditions, safety factors and other mandatory constraints. A pass here means only that the declared scalar capacity condition is satisfied.

The common conversion is 1 lb = 0.45359237 kg. Branch correspondence is manually declared; no automatic semantic matching is assumed. A local branch name is not a canonical Subject-SOS role definition.

## 4. Metric alignment and directional evaluation

The five alignment obligations of SPEC-004 are projected into the fixture:

| Obligation | Laboratory check |
|---|---|
| Identity | Ordered endpoint identities and pinned revisions resolve. |
| Semantic | Both ratings describe continuous-duty capacity. |
| Measurement | Known nonnegative values use supported units and a declared conversion. |
| Operational | Target capacity must meet source requirement. |
| Evidential | Both observations have evidence references. |

A general conversion method may be shared, while correspondence between specific branches remains relationship-specific. Different tree depths do not prevent alignment. Conversely, identical units do not guarantee alignment.

For aligned capacities a and b in kilograms, define a symmetric native scalar dissimilarity D(a,b)=|a-b| and directional shortfall L(a,b)=max(0,a-b). D is a metric on scalar values, not necessarily on node identities. L is not a mathematical metric: it is asymmetric and may be zero for unequal values. A pass requires L=0 under the fixture's exact-value convention.

For R→S, b=113.3980925 kg, so L=0. For S→R, L=13.3980925 kg. Both directions have Euclidean distance 0.4. The native scalar dissimilarity is in kilograms, while the synthetic encoding distance has no declared physical unit. Subtracting them would not be a valid calibrated Encoding Residual. A later experiment may establish a common scale under SPEC-002.

```mermaid
flowchart LR
    E[Encoding: candidate ranking] --> C[Caller: ordered task]
    R[Requirement node] --> L[Native link alignment]
    S[Supplier node] --> L
    C --> L
    M[Shared conversion method] --> L
    L --> Q[Scoped decision and evidence]
    L --> U[Explicit Leftover]
```

## 5. Sparse realization and versioned growth

A link discovery key in this fixture consists of ordered endpoints and one fixed perspective and operation. A production registry requires explicit link identity, relationship type, versions and qualifications; the simplified key is not a universal identity rule.

The fixture creates links on demand, pins endpoint revisions and retains historical link records. An endpoint update does not silently rewrite a link's evidence. A current call using an old link returns stale. A fresh link is constructed from the new revision and evaluated again. This models conservative dependency invalidation without implementing a full CDE transaction engine.

A missing capacity is a node-local leftover. A missing semantic correspondence is a link-local leftover. The caller must preserve both categories instead of converting them to a single numerical distance. A failed task predicate is distinct from a failed attempt to establish alignment.

## 6. Executable laboratory

Save the following block as `ex004.py` and run `python3 ex004.py`. Only the Python standard library is required. Decimal arithmetic preserves the declared conversion exactly. The fixture's evidence strings and semantic regime labels are stipulated laboratory inputs, not independently acquired evidence.

```python
from dataclasses import dataclass, replace
from decimal import Decimal as D
from math import dist

@dataclass(frozen=True)
class Node:
    id: str
    version: int
    branch: str
    value: D | None
    unit: str
    regime: str
    evidence: str | None
    xy: tuple

nodes = {
    'R': Node('R',1,'duty/continuous/load',D('100'),'kg','continuous','obs:R:1',(0,0)),
    'S': Node('S',1,'ratings/working/payload',D('250'),'lb','continuous','obs:S:1',(.4,0)),
    'P': Node('P',1,'limits/peak',D('300'),'lb','peak','obs:P:1',(.1,0)),
    'U': Node('U',1,'capacity/holder',None,'kg','continuous',None,(.2,0)),
    'W': Node('W',1,'working/load',D('90'),'kg','continuous','obs:W:1',(.3,0)),
}

# Shared measurement method, not pair-specific qualification.
def kg(n):
    if n.value is None or not n.value.is_finite() or n.value < 0:
        return None
    factor = {'kg': D('1'), 'lb': D('0.45359237')}.get(n.unit)
    return None if factor is None else n.value * factor

@dataclass(frozen=True)
class Link:
    id: str
    version: int
    source: Node
    target: Node
    perspective: str = 'continuous-duty'
    method: str = 'capacity-alignment:v1'

links = {}
history = []

def resolve(a,b):
    key = (a,b)
    old = links.get(key)
    if old and (old.source,old.target) == (nodes[a],nodes[b]):
        return old
    link = Link(f'{a}->{b}',1 if old is None else old.version+1,
                nodes[a],nodes[b])
    links[key] = link
    history.append(link)
    return link

def evaluate(link):
    a,b = link.source,link.target
    def unresolved(reason):
        return {'status':'unresolved','shortfall':None,
                'leftover':[reason],'evidence':[]}
    if (nodes[a.id],nodes[b.id]) != (a,b):
        return unresolved('stale_endpoint')
    if link.perspective != 'continuous-duty':
        return unresolved('perspective_mismatch')
    if a.regime != 'continuous' or b.regime != 'continuous':
        return unresolved('semantic_alignment')
    x,y = kg(a),kg(b)
    if x is None or y is None:
        return unresolved('measurement_unavailable')
    if not a.evidence or not b.evidence:
        return unresolved('insufficient_evidence')
    loss = max(D(0),x-y)
    return {'status':'pass' if loss == 0 else 'fail',
            'shortfall':loss,'leftover':[],
            'evidence':[a.evidence,b.evidence],
            'correspondence':(a.branch,b.branch),
            'link_revision':(link.id,link.version)}

assert not links
assert dist(nodes['R'].xy,nodes['S'].xy) == dist(nodes['S'].xy,nodes['R'].xy)
rs = resolve('R','S')
sr = resolve('S','R')
assert rs.id != sr.id
assert kg(nodes['S']) == D('113.39809250')
assert evaluate(rs)['status'] == 'pass'
assert evaluate(sr)['shortfall'] == D('13.39809250')
assert evaluate(sr)['status'] == 'fail'
assert evaluate(rs)['correspondence'][0] != evaluate(rs)['correspondence'][1]
assert kg(nodes['P']) is not None
assert evaluate(resolve('R','P'))['leftover'] == ['semantic_alignment']
assert evaluate(resolve('R','U'))['shortfall'] is None
assert evaluate(resolve('R','W'))['shortfall'] == D('10')
assert len(links) == 5 < len(nodes)*(len(nodes)-1)
assert resolve('R','S') is rs

# Compare candidate retrieval and native qualification.
ranked = sorted((k for k in nodes if k != 'R'),
                key=lambda k: dist(nodes['R'].xy,nodes[k].xy))
assert ranked == ['P','U','W','S']
assert not any(evaluate(resolve('R',k))['status']=='pass' for k in ranked[:2])
assert [k for k in ranked if evaluate(resolve('R',k))['status']=='pass'] == ['S']
for k in ranked:
    print('R ->', k, evaluate(resolve('R',k)))
print('S -> R', evaluate(sr))

# Simulated independently approved endpoint revision; not a CDE engine.
old_w = resolve('R','W')
nodes['S'] = replace(nodes['S'],version=2,value=D('200'),evidence='obs:S:2')
assert evaluate(rs)['leftover'] == ['stale_endpoint']
assert evaluate(sr)['leftover'] == ['stale_endpoint']
assert evaluate(old_w)['status'] == 'fail'
new_rs = resolve('R','S')
assert new_rs.version == 2 and new_rs.id == rs.id
assert evaluate(new_rs)['shortfall'] == D('9.28152600')
assert evaluate(new_rs)['status'] == 'fail'
assert rs in history and rs.target.value == D('250')
print('R -> S after revision', evaluate(new_rs))
print('All laboratory assertions passed.')
```

## 7. Expected observations and interpretation

| Ordered link | Initial result | Shortfall (kg) | Explicit Leftover |
|---|---|---:|---|
| R→S | pass | 0 | none |
| S→R | fail | 13.3980925 | none |
| R→P | unresolved | not computed | semantic alignment |
| R→U | unresolved | not computed | missing measurement |
| R→W | fail | 10 | none |

After S changes to 200 lb (90.718474 kg), the old R→S and S→R links become stale. The refreshed R→S link fails with a shortfall of 9.281526 kg. R→W remains unaffected. Historical records retain the earlier 250 lb rating; they are not current qualifications.

Only five ordered links are initially realized out of twenty possible distinct ordered pairs. This is a count of records in a toy example, not a demonstrated asymptotic speedup. An on-demand system may eventually materialize many links. Shared methods, eviction and dependency maintenance have their own costs.

## 8. Comparative baselines and method learning

| Strategy | Initial result | Limitation |
|---|---|---|
| Geometry-only top-1 | P | Peak rating cannot establish continuous capacity. |
| Geometry plus native top-2 | No pass | S omitted; incomplete coverage. |
| Native exhaustive | S passes | P and U remain unresolved. |
| Geometry plus native fallback | S passes | Same coverage as exhaustive in this small example. |
| Flat records plus shared conversion | Can reproduce native decisions | No inherent need for a materialized link graph. |

The flat baseline is particularly important. The research claim is not that link objects make arithmetic possible. It is that independently addressable correspondence, evidence, exceptions and evolution may improve reuse and governance in heterogeneous systems. That advantage must be measured.

The shared conversion is a manually authored method, not a learned method. A future learning loop may collect successful and failed alignment traces, propose a reusable correspondence or conversion method, validate it on held-out endpoint families and retain unresolved conditions. A successful transfer of the method does not transfer the qualification of any particular pair. The caller can learn which link to invoke, while the link can learn how to align distinctions. These are separate candidate learning responsibilities.

## 9. Extension experiments and measurements

| Experiment | Intervention | Measurement / falsification |
|---|---|---|
| E1 | Add continuous and peak ratings with identical units. | Count false passes from unit-only matching. |
| E2 | Introduce measurement intervals. | Compare conservative qualification against point estimates; preserve overlap uncertainty. |
| E3 | Add many-to-one branch correspondences. | Check coverage and prevent double counting. |
| E4 | Vary retrieval shortlist size. | Measure recall of qualified candidates and native call cost. |
| E5 | Change a shared conversion revision. | Compare dependency invalidation with full rebuild; test missed stale links. |
| E6 | Train a candidate alignment selector on separate episodes. | Compare held-out error, coverage, cost and counterexamples against manual and flat baselines. |

Report denominators, unknown counts, task perspective, version and evidence policy. Separate alignment failures from negative task outcomes. Include construction, retrieval, validation and maintenance costs when comparing architectures. Do not report an unresolved pair as a true negative. For uncertain measurements, qualify only if the entire relevant interval satisfies the acceptance contract; otherwise retain unresolved overlap unless a valid failure certificate exists.

## 10. Acceptance checklist and explicit residuals

- [ ] Preserve ordered source and target roles.
- [ ] Demonstrate equal geometric distances and unequal directional shortfalls.
- [ ] Resolve distinct branch addresses through declared correspondence.
- [ ] Reject unit conversion as sufficient proof of semantic alignment.
- [ ] Preserve missing evidence and uncomputed shortfall explicitly.
- [ ] Preserve shortlist coverage limitations.
- [ ] Detect stale endpoint dependencies and retain historical revisions.
- [ ] Keep flat and exhaustive baselines available.

The executable fixture exercises a subset of SPEC-004 requirements. It does not implement canonical CCC, Two-Ways CCC, full differential trees, independent evidence acquisition, automatic semantic correspondence, uncertainty propagation, distributed transactions or learned alignment methods. Its endpoint revision is a simulated approved change, not proof of independent validation. Method-version invalidation and multiple relationship types are extension work. No empirical performance advantage is claimed.

The next research step is to combine Encoding, Node, Link and Caller capabilities while preserving their distinct evidence and coverage obligations, rather than forcing every relationship into a common geometric score.

> Geometry locates candidates. Native alignment establishes comparability. Directional computation answers a scoped transfer question. Link evolution preserves the history of how that question becomes answerable.
