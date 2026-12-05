# EX-008 — Structural Distillation back to Encoding Lab

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Executable synthetic laboratory; empirical validation pending  
**License:** Apache-2.0

## 1. Laboratory objective

This Bottom-Up laboratory investigates the transfer of qualified native structural knowledge into a cheaper Euclidean representation. It operationalizes [CICWE-013](../papers/CICWE-013-Dynamic-Functional-Redistribution-and-Bidirectional-Distillation.md) and [SPEC-010](../specs/SPEC-010-Bidirectional-Distillation-and-Organization-Learning.md). Whereas [EX-007](EX-007-Functional-Redistribution-under-Encoding-Distortion-Lab.md) changes the calling organization without changing coordinates, this experiment changes the representation while preserving the native acceptance contract.

Structural distillation here means a controlled transfer of a declared capability, not necessarily neural teacher–student training. The experiment actually fits a small numerical model to native pairwise supervision. It does not train a Transformer or implement the complete CCC algorithm. The phrase “back to Encoding” denotes a return from explicit native computation to a compact representation; under SPEC-010 this is the native-to-encoding direction. The subsequent encoding-to-native proposal is a separate episode, not its mathematical inverse.

## 2. Research questions

| ID | Question | Observable |
|---|---|---|
| H1 | Can native scalar relations supervise a compact representation? | Fitted scale and held-out distance residuals. |
| H2 | Does lower scalar error improve every downstream task? | Compare scalar error and replacement ranking. |
| H3 | Can symmetric geometry preserve directional qualification? | Opposite ordered outcomes at identical distance. |
| H4 | Can rare distinctions disappear from an accurate projection? | Zero distance between operationally different objects. |
| H5 | Can a learned capability receive execution responsibility without authority? | Ranking-only allocation with native fallback. |
| H6 | Can folded distinctions motivate structural growth? | Candidate reverse proposal, independent probe, scoped acceptance. |

These are contract demonstrations, not statistical evidence for generalization across real domains. Read [SPEC-002](../specs/SPEC-002-Shared-Euclidean-Encoding-and-Cross-Space-Alignment.md), [SPEC-004](../specs/SPEC-004-Native-Link-Intelligence-and-Directional-Alignment.md), [SPEC-008](../specs/SPEC-008-Functional-Allocation-and-Redistribution-Contract.md), and [SPEC-009](../specs/SPEC-009-Caller-Context-Evidence-and-Explicit-Leftover.md).

## 3. Experimental world and supervision contract

Use an independent synthetic inventory of 24 V modules. Each object has a stable identity, a dimensionless feature z, a native capacity in amperes and a duty classification. The feature is available to the student without a native capacity lookup. Its correlation with capacity is deliberately constructed; this is a low-difficulty transfer fixture, not evidence that language embeddings naturally contain capacity.

| Object | Partition | z | Native capacity (A) | Duty |
|---|---|---:|---:|---|
| A | Fit | 0 | 2 | continuous |
| B | Fit | 1 | 4 | continuous |
| C | Fit | 2 | 6 | continuous |
| R | Evaluation | 3 | 8 | continuous |
| S | Evaluation | 4 | 10 | continuous |
| T | Evaluation | 3 | 8 | peak |
| U | Evaluation | 5 | unknown | continuous |

The teacher supplies scalar capacity dissimilarity D(x,y)=abs(I(x)-I(y))/10 under a declared numerical rating perspective. This compares rating magnitudes, not continuous-duty equivalence. Unknown capacity produces no scalar target. The fitting pairs are A–B, A–C and B–C. Evaluation uses R–S, R–T and S–T; neither evaluation endpoint occurs in fitting. The synthetic evidence roots are partitioned by object. A separate duty observation is reserved for the reverse proposal episode.

The operational task is to replace R with a candidate providing at least 8 A of continuous capacity. S qualifies, T fails the duty obligation, and U remains unresolved. Voltage is fixed by construction. No real electrical safety claim is made. Scalar dissimilarity and operational compatibility are distinct target types, and the latter must not be silently used as a symmetric metric.

## 4. Native-to-Encoding distillation

Fit a nonnegative scale alpha for e(z)=alpha*z. The initial scale is 0.05. For the training pairs define h=abs(z_x-z_y), and minimize the unregularized squared error:

$$L(\alpha)=\sum_{(x,y)\in Q}(\alpha h_{xy}-D(x,y))^2.$$

The exact least-squares solution is alpha=sum(hD)/sum(h²), provided the denominator is positive. This is a genuine fitted scalar parameter, not a manually substituted target coordinate. It is a restricted instance of the objective in CICWE-013. The fitting process consumes native pair labels; inference consumes only z and the fitted scale. The model does not retain a native capacity lookup table.

Use the signed residual convention encoded distance minus native target. Report mean absolute error and maximum absolute error on the held-out pairs. A zero scalar residual is not a certificate of semantic equivalence. In particular, R and T have the same z and rating magnitude but different duty classifications. This is operational folding even when the chosen scalar target is perfectly represented.

Positive scaling also preserves the order of all geometric distances. Consequently, the improved fit cannot repair the top-1 omission in this fixture. This deliberately separates calibration from ranking improvement.

For directional shortfall, restrict comparisons to continuous-duty objects with known capacities. Define L(x,y)=max(0,I(x)-I(y))/10, where x is the requirement and y the provider. R to S has zero shortfall; S to R has 0.2. Their Euclidean distance is 0.2 in either direction. A single symmetric distance cannot equal both ordered shortfalls. A separate directional predictor could be investigated, but it would require its own interface and qualification.

## 5. Transfer, allocation and reverse proposal contracts

| Episode | Base | Guest | Capability |
|---|---|---|---|
| F1 | Native scalar comparator | Encoding model | Approximate rating distance |
| R1 | Encoding collision observation | Native branch registry | Candidate duty distinction |

Base and Guest are episode-relative roles. F1 does not transfer duty evidence or directional authority. The candidate model is accepted only for the declared scalar comparison and ranking scope, after held-out checks. Allocation is a separate revision: the caller may use the fitted model for ordering but must recover omitted candidates when complete eligibility is required. The native acceptance contract remains unchanged. A candidate geometry-only certification policy must be rejected even if scalar error is zero.

R1 begins with a collision and an operational discrepancy. The collision alone cannot identify the missing distinction. In this fixture a human-authored proposal names duty as a candidate explanation; a separate synthetic inspection confirms the distinction. The branch registry initially exposes only capacity, so this episode promotes a previously unexposed distinction from the native evidence source into an addressable branch. It does not discover a new physical fact from geometry. A proposal without inspection evidence is rejected. The same inspection could support a native-only development baseline; the experiment does not attribute its value to the representation alone.

The original encoding and policy revisions remain archived. Recovery restores previous bindings as a new revision, not by deleting history. A source revision change marks the fitted capability stale until requalified. A stale model cannot be used as a qualified ranking provider; the caller can still use native enumeration.

## 6. Executable laboratory

Save the following as `ex008.py` and run `python3 ex008.py` (Python 3.9+, standard library only). The fixture separates training, evaluation, native qualification and policy revision. Assertions are local conformance checks, not a complete SPEC-010 implementation.

```python
from dataclasses import dataclass, replace
from itertools import combinations
from math import isclose

@dataclass(frozen=True)
class Module:
    id: str
    z: float
    amps: object
    duty: str

rows = {m.id: m for m in [
    Module('A', 0, 2, 'continuous'),
    Module('B', 1, 4, 'continuous'),
    Module('C', 2, 6, 'continuous'),
    Module('R', 3, 8, 'continuous'),
    Module('S', 4, 10, 'continuous'),
    Module('T', 3, 8, 'peak'),
    Module('U', 5, None, 'continuous'),
]}
train = list(combinations('ABC', 2))
test = list(combinations('RST', 2))
assert set('ABC').isdisjoint('RSTU')

def native_distance(x, y):
    a, b = rows[x].amps, rows[y].amps
    return None if a is None or b is None else abs(a-b)/10

def feature_distance(x, y):
    return abs(rows[x].z-rows[y].z)

@dataclass(frozen=True)
class Encoding:
    revision: int
    scale: float
    source_revision: int

    def distance(self, x, y):
        return self.scale * feature_distance(x, y)

old = Encoding(1, .05, 1)
labels = [(feature_distance(x,y), native_distance(x,y))
          for x,y in train]
alpha = sum(h*d for h,d in labels)/sum(h*h for h,d in labels)
new = Encoding(2, alpha, 1)

def errors(model, pairs):
    r = [abs(model.distance(x,y)-native_distance(x,y))
         for x,y in pairs]
    return sum(r)/len(r), max(r)

assert isclose(alpha, .2)
assert isclose(errors(old,test)[0], .1)
assert isclose(errors(old,test)[1], .15)
assert errors(new,test)[1] < 1e-12
assert native_distance('R','U') is None
assert new.distance('R','T') == 0
assert rows['R'].id != rows['T'].id

def shortfall(x,y):
    a,b = rows[x],rows[y]
    if (a.duty != 'continuous' or b.duty != 'continuous'
            or a.amps is None or b.amps is None):
        return None
    return max(0,a.amps-b.amps)/10

assert shortfall('R','S') == 0
assert isclose(shortfall('S','R'), .2)
assert new.distance('R','S') == new.distance('S','R')
assert shortfall('R','T') is None

def qualify(candidate):
    m = rows[candidate]
    if m.duty != 'continuous':
        return 'FAIL', 'duty-evidence:'+candidate
    if m.amps is None:
        return 'UNKNOWN', 'missing-capacity:'+candidate
    return ('PASS' if m.amps >= rows['R'].amps else 'FAIL',
            'capacity-and-duty-evidence:'+candidate)

population = ('S','T','U')
def rank(model):
    return sorted(population,key=lambda x:(model.distance('R',x),x))

assert rank(old) == rank(new) == ['T','S','U']
assert qualify(rank(new)[0])[0] == 'FAIL'
reference = {x:qualify(x) for x in population}
assert {x:r[0] for x,r in reference.items()} == {
    'S':'PASS','T':'FAIL','U':'UNKNOWN'}

@dataclass(frozen=True)
class Policy:
    revision: int
    ranking: str
    authority: str = 'native'
    fallback: bool = True

p1 = Policy(1,'enumerate')

def admissible(p, model, source_revision):
    return (p.authority == 'native' and p.fallback and
            (p.ranking == 'enumerate' or
             (p.ranking == 'encoding' and
              model.source_revision == source_revision and
              errors(model,test)[1] <= .01)))

p2 = Policy(2,'encoding')
assert admissible(p2,new,1)
assert not admissible(p2,old,1)
assert not admissible(replace(p2,authority='geometry'),new,1)
assert not admissible(replace(p2,fallback=False),new,1)
assert not admissible(p2,new,2)

def execute(p,model,source_revision):
    use_encoding = p.ranking == 'encoding' and admissible(
        p,model,source_revision)
    order = rank(model) if use_encoding else list(population)
    # Complete coverage: the ranking cannot exclude any object.
    return {x:qualify(x) for x in order}, use_encoding

assert execute(p2,new,1) == (reference,True)
assert execute(p2,new,2) == (reference,False)
p3 = replace(p1,revision=3)
assert execute(p3,new,1) == (reference,False)
assert (p1.revision,p2.revision,p3.revision) == (1,2,3)

# Reverse proposal: independent synthetic inspection, not inversion.
branches = frozenset({'capacity'})
inspection = {'root':'inspection-T-2','object':'T','duty':'peak'}
def promote(current,proposal,evidence):
    if (proposal != 'duty' or evidence is None or
        evidence.get('root') != 'inspection-T-2' or
        evidence.get('object') != 'T' or
        evidence.get('duty') != rows['T'].duty):
        return current
    return current | {proposal}

assert promote(branches,'duty',None) == branches
assert promote(branches,'temperature',inspection) == branches
assert promote(branches,'duty',inspection) == {'capacity','duty'}
assert branches == {'capacity'}
print('scale:',round(alpha,3))
print('held-out MAE/max before:',tuple(round(x,3) for x in errors(old,test)))
print('held-out MAE/max after:',tuple(round(x,3) for x in errors(new,test)))
print('rank before/after:',rank(old),rank(new))
print('directional shortfall:',shortfall('R','S'),shortfall('S','R'))
print('native outcomes:',{x:r[0] for x,r in reference.items()})
print('stale fallback:',execute(p2,new,2)[1] is False)
print('recovered policy revision:',p3.revision)
print('reverse branch:',sorted(promote(branches,'duty',inspection)))
```

## 7. Expected observations and interpretation

```text
scale: 0.2
held-out MAE/max before: (0.1, 0.15)
held-out MAE/max after: (0.0, 0.0)
rank before/after: ['T', 'S', 'U'] ['T', 'S', 'U']
directional shortfall: 0.0 0.2
native outcomes: {'S': 'PASS', 'T': 'FAIL', 'U': 'UNKNOWN'}
stale fallback: True
recovered policy revision: 3
reverse branch: ['capacity', 'duty']
```

The fitted model recovers the synthetic scalar relationship exactly, but its nearest candidate remains operationally unsuitable. The complete hybrid policy and native-only enumeration both perform three native qualifications. No end-to-end speedup is demonstrated. The extra ranking operation could increase cost. U can receive a predicted distance even though its native capacity is unknown; that prediction is not evidence of capacity.

The duty collision illustrates a long-tail risk: a rare distinction may be absent from a scalar objective even if every measured residual is zero. This fixture contains one such case, not a statistically representative rare group. A separate operational error or coverage residual is needed to expose it.

## 8. Competing baselines and organization method learning

| Baseline | Purpose |
|---|---|
| Original encoding | Isolate calibration improvement. |
| Native-only enumeration | Establish complete operational reference. |
| Fitted encoding without fallback | Expose candidate omission. |
| Fitted encoding with native fallback | Test admissible delegation. |
| Direct feature regression | Test whether pairwise supervision adds value over scalar labels. |
| Native-only branch promotion with same inspection | Isolate the value of the reverse proposal. |

The last two baselines are proposed, not executed. A direct feature regression can reproduce the same scale under this constructed linear relationship. The laboratory therefore does not establish a unique benefit of structural distillation over ordinary regression.

A reusable Method Object may record the transfer sequence: select a compatible target, extract supervision, partition evidence, fit, evaluate, qualify the capability, propose allocation, retain fallback, and monitor dependencies. Learning which target to transfer, when to retain native computation, and when to request new evidence constitutes a candidate organizational learning problem under [CICWE-014](../papers/CICWE-014-Intelligence-Organization-Method-Learning-and-Growing-Hybrid-Intelligence.md). The sequence is manually authored here, not autonomously learned.

## 9. Extension experiments

1. Fit multidimensional embeddings to qualified CCC scalar observations; compare stress, recall and held-out family error with ordinary metric learning.
2. Introduce separate ordered predictors and evaluate forward and reverse qualification independently.
3. Add rare duty regimes and compare weighted training, worst-group error and explicit native fallback.
4. Compare feature acquisition, training, storage, inference and native recovery costs under cold and warm workloads.
5. Change source evidence and test dependency-scoped invalidation, requalification and reversible CDE transactions under [SPEC-007](../specs/SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md).
6. Compare learned reverse proposals with human and native-only proposals receiving identical evidence and probe budgets. Record rejected hypotheses and unresolved distinctions.

## 10. Acceptance checklist and explicit residuals

- [x] Fit the scalar model from declared native supervision.
- [x] Keep fitting and evaluation object identities disjoint.
- [x] Measure held-out scalar residuals before and after fitting.
- [x] Preserve distinct identities and directional native outcomes despite geometric folding.
- [x] Preserve unknown native evidence and recover omitted candidates.
- [x] Reject authority changes, missing fallback and stale dependencies.
- [x] Restore prior policy bindings as a new revision.
- [x] Require independent synthetic inspection for reverse branch promotion.

These checks apply only to the executable fixture. Its qualification threshold is illustrative; the same evaluation set is used for reporting and acceptance, so a further untouched test set would be required for claims about generalization after model selection. Evidence identifiers and inspection checks are synthetic, not a production provenance system. Policy admission is a small predicate, not a complete CDE transaction. The model is a one-dimensional least-squares fit; real CCC extraction, neural training, learned feature construction, autonomous reverse discovery, distributed execution, long-tail statistics and actual cost advantages remain Explicit Residuals. The reverse proposal is manually supplied and the branch registry is a set, not a differential tree engine.

> Distill compatible capabilities, not assumed equivalence.  
> Preserve directional distinctions and evidence lineage.  
> Qualify allocation separately from representation.  
> Let the untransferred intelligence remain explicit.
