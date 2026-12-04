# EX-001 — Shared-Space Word, Concept, and CCC Encoding Lab

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Executable synthetic laboratory; empirical research validation pending  
**License:** Apache-2.0

## 1. Laboratory objective

This first Bottom-Up laboratory demonstrates a common Euclidean interface for words, concepts and objects represented through native CCC-oriented comparisons. It operationalizes the central proposition of [CICWE-002](../papers/CICWE-002-Shared-Euclidean-Representation-and-Distinct-Intelligence.md): shared Euclidean representation does not imply shared intelligence.

The experiment deliberately separates numerical geometry, object identity, native distinctions, directional qualification, evidence and coverage. It asks whether a caller can reuse a geometric retrieval method while preserving the distinct resources behind each representation. It also asks what is lost when a native relationship is reduced to a scalar and subsequently folded into a Euclidean space.

The laboratory uses deterministic synthetic coordinates, not embeddings extracted from a trained LLM. Its CCC-oriented scalar targets are illustrative native dissimilarities, not outputs of a complete CCC engine. These restrictions make the experiment reproducible without dependencies while preventing unsupported claims about either encoding family.

## 2. Research questions and prerequisites

Read [SPEC-001](../specs/SPEC-001-Generalized-Encoding-Object-and-Identity-Model.md), [SPEC-002](../specs/SPEC-002-Shared-Euclidean-Encoding-and-Cross-Space-Alignment.md), [SPEC-003](../specs/SPEC-003-Node-Intelligence-and-Differential-Tree-Interface.md) and [SPEC-004](../specs/SPEC-004-Native-Link-Intelligence-and-Directional-Alignment.md).

The laboratory tests the following limited propositions:

| ID | Question | Observable result |
|---|---|---|
| H1 | Can different object kinds reuse one numerical interface? | One distance function accepts all eligible records in a declared space. |
| H2 | Does identical geometry establish identical identity or capability? | Distinct records at the same coordinates have different native qualifications. |
| H3 | Does nearest-neighbor retrieval establish task eligibility? | A geometrically closer candidate fails a mandatory native check. |
| H4 | Can one symmetric distance preserve arbitrary directional requirements? | Forward and reverse shortfalls differ despite equal geometric distances. |
| H5 | Can residuals guide evidence drilldown? | A calibrated scalar discrepancy points to a versioned native pair record. |
| H6 | Can equal-dimensional spaces be compared without alignment? | An unqualified cross-space operation is rejected. |

These are constructive demonstrations and contract checks, not statistical tests of real-world superiority.

## 3. Experimental world and declared perspective

Consider a synthetic laboratory inventory of interchangeable DC modules. The task is to locate a replacement for module A under a declared 24 V requirement and a minimum current capacity of 5 A. All values are invented. This is not an electrical engineering safety certification; real substitution requires additional checks.

| GEO ID | Kind | Label | Coordinates in S@1 | Native voltage | Native capacity |
|---|---|---|---|---|---|
| w | word | module | (0,0) | unknown | unknown |
| c | concept | DC module | (0,0) | unknown | unknown |
| a | composite | module A | (0,0) | 24 V | 5 A |
| b | composite | module B | (0.1,0) | 12 V | 8 A |
| d | composite | module D | (0.4,0) | 24 V | 8 A |
| e | composite | module E | (0.2,0) | unknown | 8 A |

S@1 is a deliberately shared, synthetic two-dimensional comparison space. Its coordinate convention is assigned by the fixture; it is not a claim that independently trained word and CCC encoders naturally share axes. All records use Euclidean L2 with identity preprocessing. The word and concept records stand for different kinds of GEO, not for complete lexical or conceptual intelligence. The inventory records stand for CCC-oriented objects with separate native evidence. The coordinates are intentionally folded to expose limitations of geometry.

A second space W@1 contains a synthetic word representation with a rotated coordinate convention. Equal dimension is insufficient for comparison. A declared one-way rotation adapter maps W@1 into S@1. The adapter is exact by construction for the fixture only; real mappings require anchor and held-out evaluation as specified in SPEC-002.

## 4. Native intelligence and evidence

The native perspective `dc-substitution@1` exposes voltage and current-capacity distinctions. A flat dictionary implements the minimal node interface for this laboratory. It does not implement a Subject-SOS role tree. Each available value is associated with a synthetic evidence identifier; missing values remain unknown.

A candidate passes the task only if both voltage equality and minimum capacity are established. A known mismatch is sufficient to fail this conjunction, even when another distinction remains unknown. If no mismatch is established but a required value is missing, the result is unresolved. The caller must not convert unresolved into false or pass.

For directional comparison between two compatible modules, define a local illustrative shortfall:

$$s(x\rightarrow y)=\max(0,I_x-I_y).$$

The arrow means that y is proposed to meet x's capacity requirement. The function is directional, not a Euclidean metric. A and D have shortfalls 0 A and 3 A in opposite directions. This is a minimal Two-Ways CCC adapter illustration, not a canonical definition of CCC.

## 5. Scalar reduction and encoding residual

For pairs of inventory objects with known voltage, define a synthetic scalar dissimilarity under a separate voltage-only perspective:

$$D_V(x,y)=|V_x-V_y|/(24\ \mathrm{V}).$$

This dimensionless pseudometric deliberately ignores capacity and identity. It is not the directional substitution function. The fixture declares its coordinates as a candidate surrogate for this scalar on inventory pairs, so the signed residual is meaningful within that artificial calibration contract:

$$r_V(x,y)=\|e_S(x)-e_S(y)\|_2-D_V(x,y).$$

For A and B, the target is 0.5 and the encoded distance is 0.1, yielding -0.4. For A and D, the target is zero and the encoded distance is 0.4, yielding +0.4. Neither discrepancy proves the cause of distortion. The fixture uses assigned coordinates rather than an optimized fitting procedure; no claim is made about unavoidable fitting error. For A and E, the target is unknown and no numerical residual is computed.

The pair record retains perspective, endpoint revisions, native evidence references and the signed residual. A caller can inspect the voltage observations without interpreting the vector as a native explanation. Directional shortfall in amperes must not be subtracted from a dimensionless geometric distance.

## 6. Executable laboratory

Requirements: Python 3.9 or later, standard library only. Copy the following block into `ex001.py` and run `python3 ex001.py`. The program uses exact exhaustive ranking over the small declared inventory, not an approximate index.

```python
from dataclasses import dataclass
from math import dist, isclose, isfinite

@dataclass(frozen=True)
class GEO:
    id: str
    kind: str
    space: str
    xy: tuple
    voltage: object = None
    capacity: object = None
    version: int = 1

w = GEO('w', 'word', 'S@1', (0., 0.))
c = GEO('c', 'concept', 'S@1', (0., 0.))
a = GEO('a', 'composite', 'S@1', (0., 0.), 24, 5)
b = GEO('b', 'composite', 'S@1', (.1, 0.), 12, 8)
d = GEO('d', 'composite', 'S@1', (.4, 0.), 24, 8)
e = GEO('e', 'composite', 'S@1', (.2, 0.), None, 8)
w2 = GEO('w', 'word', 'W@1', (0., -.3))

def distance(x, y):
    if x.space != y.space:
        raise ValueError('incompatible space revisions')
    if x.space not in {'S@1', 'W@1'}:
        raise ValueError('unknown space')
    for z in (x, y):
        if len(z.xy) != 2 or not all(map(isfinite, z.xy)):
            raise ValueError('invalid coordinates')
    return dist(x.xy, y.xy)

def map_w_to_s(z):
    if z.space != 'W@1':
        raise ValueError('unsupported mapping direction')
    distance(z, z)  # validate source coordinates
    x, y = z.xy
    return GEO(z.id, z.kind, 'S@1', (-y, x), version=z.version)

def qualify(z, voltage=24, capacity=5):
    checks = [None if z.voltage is None else z.voltage == voltage,
              None if z.capacity is None else z.capacity >= capacity]
    return 'fail' if False in checks else ('unresolved' if None in checks else 'pass')

def shortfall(x, y):
    if None in (x.voltage, y.voltage, x.capacity, y.capacity):
        return None
    if x.voltage != y.voltage:
        return None  # incompatible scope for this capacity comparison
    return max(0, x.capacity - y.capacity)

def residual(x, y):
    if x.space != 'S@1' or y.space != 'S@1':
        raise ValueError('no scalar calibration for this space')
    if x.kind != 'composite' or y.kind != 'composite':
        raise ValueError('outside inventory calibration domain')
    if None in (x.voltage, y.voltage):
        return None
    target = abs(x.voltage - y.voltage) / 24
    return {'pair': ((x.id, x.version), (y.id, y.version)),
            'perspective': 'voltage-only@1', 'target': target,
            'distance': distance(x, y), 'residual': distance(x, y)-target,
            'evidence': [f'{z.id}@{z.version}:voltage' for z in (x,y)]}

inventory = [b, d, e]
ranked = sorted(inventory, key=lambda z: (distance(a,z), z.id))
results = {z.id: qualify(z) for z in ranked}
selected = next((z.id for z in ranked if results[z.id] == 'pass'), None)
leftover = [z.id for z in ranked if results[z.id] == 'unresolved']
assert distance(w,c) == distance(c,a) == 0
assert len({w.id,c.id,a.id}) == 3
assert qualify(w) == qualify(c) == 'unresolved'
assert qualify(a) == 'pass'
assert [z.id for z in ranked] == ['b','e','d']
assert results == {'b':'fail','e':'unresolved','d':'pass'}
assert selected == 'd'
assert leftover == ['e']
assert shortfall(a,d) == 0 and shortfall(d,a) == 3
assert distance(a,d) == distance(d,a)
assert isclose(residual(a,b)['residual'], -.4)
assert isclose(residual(a,d)['residual'], .4)
assert residual(a,e) is None
try:
    distance(w2,a)
except ValueError:
    pass
else:
    raise AssertionError('cross-space comparison accepted')
assert isclose(distance(map_w_to_s(w2),a), .3)
assert map_w_to_s(w2).id == w2.id
assert qualify(map_w_to_s(w2)) == 'unresolved'
print('rank:', [z.id for z in ranked])
print('native:', results)
print('selected:', selected, 'leftover:', leftover)
print('shortfalls:', shortfall(a,d), shortfall(d,a))
print('residuals:', round(residual(a,b)['residual'], 3),
      round(residual(a,d)['residual'], 3))
print('EX-001: all fixture checks passed')
```

Expected output:

```text
rank: ['b', 'e', 'd']
native: {'b': 'fail', 'e': 'unresolved', 'd': 'pass'}
selected: d leftover: ['e']
shortfalls: 0 3
residuals: -0.4 0.4
EX-001: all fixture checks passed
```

## 7. Interpretation and comparative baselines

| Policy | Result on this fixture | Limitation |
|---|---|---|
| Geometry-only top-1 | B | Violates mandatory voltage condition if treated as a decision. |
| Geometry-only top-2 | B, E | Omits D; neither returned candidate is established eligible. |
| Native-only exhaustive | D passes; B fails; E unresolved | No geometric acceleration; correct within declared synthetic checks. |
| Geometry plus native top-2 | No qualified replacement found within shortlist | Must expand search or report incomplete coverage. |
| Geometry plus native exhaustive fallback | D passes; E remains unresolved | Same decision as native-only exhaustive; no demonstrated speed advantage here. |

The existence task can close with D as a qualified candidate under the toy contract. The task of proving that D is globally optimal cannot close without an objective and adequate treatment of E. This distinction follows [SPEC-009](../specs/SPEC-009-Caller-Context-Evidence-and-Explicit-Leftover.md). Word and concept objects are not inventory candidates: the caller applies a kind filter before ranking. Geometry does not decide which objects belong to the task domain.

The fixture shows that an encoding can be useful for localization without being authoritative for qualification. A flat native dictionary is sufficient to reproduce the result. Consequently, this example does not establish the incremental benefit of hierarchical differential trees or specialized Link Intelligence over simple metadata and rules.

## 8. Extension experiments and measurements

1. **Controlled fitting:** replace assigned inventory coordinates with a fitted Euclidean surrogate using the objective in CICWE-002. Separate fitting and evaluation pairs; include object-family holdouts. Report MAE and RMSE of scalar distances and the number of missing targets. Do not fit directional shortfall as though it were symmetric.
2. **Real word encoding:** extract representations from a declared model, layer, context and pooling policy. Keep the learned space separate until a mapping has been qualified. Evaluate on held-out anchors and report mapping direction and error.
3. **Candidate budget sweep:** vary k and measure recall of native-qualified candidates, false acceptance, unresolved rate, native calls and elapsed time. Compare against native-only and random-order baselines. Include fallback cost and index construction cost.
4. **Folding and evidence drilldown:** construct identical or near-identical coordinates with different native distinctions. Compare geometric ambiguity with the cost and correctness of evidence-linked disambiguation.
5. **In-situ growth:** add a new observation for E as a new node revision; invalidate dependent qualifications and evaluate again. Do not silently modify the historical record. Follow [SPEC-006](../specs/SPEC-006-Space-Holder-Lifecycle-and-In-Situ-Co-Growth.md) and [SPEC-007](../specs/SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md).
6. **Functional redistribution:** evaluate whether a qualified learned ranker can reduce native calls without changing the evidence contract. Compare fixed and adaptive calling policies under matched budgets, following [SPEC-008](../specs/SPEC-008-Functional-Allocation-and-Redistribution-Contract.md).

Report results per task, perspective and version. A retrieval recall denominator must exclude unresolved eligibility or explicitly report bounds for it. Measure latency on repeated runs with declared hardware and include preprocessing. Preserve failed trials and avoid choosing thresholds on the evaluation set.

## 9. Acceptance checklist and explicit residuals

| Check | Required observation |
|---|---|
| EX001-01 | Common interface works across declared GEO kinds. |
| EX001-02 | Coordinate equality does not merge identities. |
| EX001-03 | Cross-space operation requires a declared mapping. |
| EX001-04 | Geometry and native qualification are distinct. |
| EX001-05 | Directional asymmetry is preserved. |
| EX001-06 | Scalar residual retains native evidence references. |
| EX001-07 | Unknown targets and unresolved candidates remain explicit. |
| EX001-08 | Claims remain limited to the synthetic fixture. |

Open residuals include real LLM extraction, empirical CCC fitting, calibrated cross-space mapping, full UTN integration, native differential-tree and link execution, uncertainty propagation, scalable indexing, dependency invalidation and measured comparative performance. The fixture has no persistent registry or independent qualification service; its records and mapping are stipulated for demonstration. It is not a complete SPEC-001 or SPEC-002 conformance implementation.

The next research step is to replace synthetic components one at a time while retaining the same task, evidence and coverage contracts. This allows Collective Learning to distinguish improvements in representation, native computation and intelligence organization rather than attributing every improvement to encoding alone.

**Common geometry is an interface. Native intelligence is a capability. Evidence is a qualification resource. Their cooperation is a learnable organizational method.**
