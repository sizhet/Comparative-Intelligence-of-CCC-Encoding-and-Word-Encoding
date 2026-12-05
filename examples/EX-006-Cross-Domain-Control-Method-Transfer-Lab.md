# EX-006 — Cross-Domain Control Method Transfer Lab

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Executable synthetic laboratory; empirical validation pending  
**License:** Apache-2.0

## 1. Laboratory objective

This laboratory investigates whether a control method can be transferred between objects that are neither identical nor geometrically equivalent. It operationalizes the distinction between computational, calling and organization method learning in [CICWE-014](../papers/CICWE-014-Intelligence-Organization-Method-Learning-and-Growing-Hybrid-Intelligence.md), and the scoped transfer and independent qualification contracts of [CICWE-013](../papers/CICWE-013-Dynamic-Functional-Redistribution-and-Bidirectional-Distillation.md) and [SPEC-010](../specs/SPEC-010-Bidirectional-Distillation-and-Organization-Learning.md).

Following [EX-004](EX-004-Native-Link-Metric-Alignment-and-Directional-Transfer-Lab.md) and [EX-005](EX-005-Space-Holder-to-Mature-Intelligence-Lab.md), the experiment moves from aligning object distinctions to aligning executable control roles. The transferable object is a bounded feedback calling path, not the source plant, its numerical parameters or its evidence authority.

> Transfer the method skeleton; qualify its target-domain realization independently.

## 2. Research questions

| ID | Question | Observable criterion |
|---|---|---|
| H1 | Can different objects share a method skeleton? | Two distinct simulated domains execute the same feedback path through adapters. |
| H2 | Does parameter copying preserve control behavior? | A source gain fails a target-domain episode. |
| H3 | Can a residual localize an adaptation need? | A gain-response probe distinguishes two candidate response models. |
| H4 | Does a plausible structural match establish qualification? | Missing or reversed actuator correspondence prevents promotion. |
| H5 | Can target evidence support scoped transfer? | A frozen adapted method passes separate held-out episodes. |
| H6 | Can the organization learn from transfer? | A versioned method and its failed alternatives are retained, with stale dependencies detected. |

## 3. Experimental world and perspective

Use two idealized discrete-time plants: a position servo (source) and a liquid-level regulator (target). Neither represents real equipment. The target is a mathematical integrator, not a hydraulic model with outflow, delays or pressure effects. Both use a normalized error perspective, but the physical meanings and actuator response coefficients differ.

| Role | Source: position | Target: level |
|---|---|---|
| Observation | Position in mm | Level in cm |
| Reference scale | 100 mm | 20 cm |
| Normalized state x | position / 100 | level / 20 |
| Normalized target r | requested position / 100 | requested level / 20 |
| Action u | signed normalized servo command | signed normalized net-flow command |
| Response coefficient a | 0.5 | 2.0 |
| State update | x + a u | x + a u |

The plant response coefficient is exposed to the simulator but not to the candidate controller. Signed net flow is an explicit assumption: a fill-only actuator would not implement the same action contract. The experiment bounds commands to [-1,1], permits normalized states only in [0,1], and uses a tolerance of 0.01 and a horizon of 12 updates. These are illustrative design choices, not safety standards.

The candidate method uses the following skeleton:

1. Observe the state and verify the observation contract.
2. Normalize the state and reference under the target perspective.
3. Compute the signed error e = r - x.
4. If within tolerance, return scoped success.
5. Otherwise compute a bounded action, check the predicted or simulated effect, and apply it only within the laboratory constraints.
6. Record the response, error, evidence and remaining obligations; repeat within the horizon.

A production controller would need independent safety interlocks and uncertainty bounds before applying a command. Here the simulator can preview an exact next state; that privilege is not assumed to exist in real systems.

## 4. Structural correspondence and native link intelligence

A candidate method alignment relates roles rather than names or raw values. See [SPEC-004](../specs/SPEC-004-Native-Link-Intelligence-and-Directional-Alignment.md) and [SPEC-005](../specs/SPEC-005-Perspective-Granularity-and-Multi-Plane-Calling.md).

| Alignment obligation | Qualification question |
|---|---|
| Identity | Are the source and target resources correctly addressed? |
| Semantic | Do observations, references and actions play corresponding roles? |
| Measurement | Are scale and units declared and compatible with normalization? |
| Operational | Does the target actuator support the required signed action and bounded response? |
| Evidential | Is the target response independently observed rather than inferred from source success? |

The link is directional: position-to-level transfer does not certify level-to-position transfer. A CCC-oriented discovery service could propose this role correspondence using native distinctions and a learned representation could rank it. The fixture uses a manually declared correspondence and does not implement CCC or train an embedding. No distance threshold is used as a transfer certificate.

```mermaid
flowchart TD
 S[Source method and trace] --> P[Candidate role correspondence]
 P --> T[Target adapters and response probe]
 T --> R[Residual localization]
 R --> D[Candidate gain adaptation]
 D --> V[Separate held-out validation]
 V -->|Pass| M[Scoped Method Object]
 V -->|Fail| L[Counterexample and Explicit Leftover]
 M --> C[Caller allocation candidate]
```

## 5. Parameter adaptation and residual localization

The controller uses u = clip(k(r-x), -1, 1). In the unsaturated region, the error recurrence is e_next = (1-a k)e. For this ideal scalar plant, asymptotic contraction requires 0 < a k < 2. This analytical condition is not a general nonlinear stability theorem and does not establish bounded-state feasibility or finite-horizon success.

The source gain k=1 produces a contraction factor of 0.5. Directly copying that gain to the target yields a factor of -1: an oscillation with unchanged error magnitude. A target probe starts at x=0.4 and applies u=0.1, observing x_next=0.6. The source-response prediction would be 0.45; its signed observation residual is +0.15. The target coefficient estimate is (0.6-0.4)/0.1=2. A candidate gain of 0.5/a=0.25 restores the desired contraction factor of 0.5.

The probe supports this adaptation only under the declared linear, delay-free model. A single observation cannot exclude nonlinear response, sensor bias, disturbances or hidden state. These alternatives remain explicit research residuals. The calibration episode is not part of the held-out qualification set.

## 6. Executable laboratory

Save the following block as `ex006.py` and run `python3 ex006.py`. It uses only the Python standard library. All observations and qualification records are synthetic.

```python
from dataclasses import dataclass, replace
from math import isclose

@dataclass(frozen=True)
class Plant:
    name: str
    revision: int
    scale: float
    response: float
    signed: bool = True

@dataclass(frozen=True)
class Method:
    revision: int
    gain: float
    target: str
    dependency: int
    qualified: bool = False

source = Plant('position', 1, 100, 0.5)
target = Plant('level', 1, 20, 2.0)

def aligned(p):
    return p.scale > 0 and p.signed and p.response > 0

def run(p, gain, start, goal, horizon=12):
    if not aligned(p):
        return 'unresolved', [], ['actuator correspondence']
    x, r = start / p.scale, goal / p.scale
    if not (0 <= x <= 1 and 0 <= r <= 1):
        return 'out_of_scope', [], ['state/reference bounds']
    trace = []
    for i in range(horizon + 1):
        e = r - x
        if abs(e) <= 0.01:
            return 'pass', trace, []
        if i == horizon:
            break
        u = max(-1.0, min(1.0, gain * e))
        next_x = x + p.response * u
        if not 0 <= next_x <= 1:
            return 'blocked', trace, ['state bound']
        trace.append((x, e, u, next_x))
        x = next_x
    return 'unresolved', trace, ['convergence within horizon']

# Source demonstration and direct-copy counterexample.
s = run(source, 1, 25, 75)
c = run(target, 1, 8, 12)
assert s[0] == 'pass' and len(s[1]) == 6
assert c[0] == 'unresolved' and len(c[1]) == 12
assert all(isclose(abs(row[1]), 0.2) for row in c[1])

# Separate target calibration observation, not a held-out episode.
x, u = 0.4, 0.1
observed = x + target.response * u
residual = observed - (x + source.response * u)
a_hat = (observed - x) / u
assert isclose(residual, 0.15)
assert isclose(a_hat, 2)
candidate = Method(1, 0.5 / a_hat, target.name, target.revision)
assert not candidate.qualified

# Freeze candidate before evaluation on distinct initial/reference pairs.
held_out = [(5, 15), (15, 5), (4, 16), (10, 10)]
results = [run(target, candidate.gain, *ep) for ep in held_out]
assert all(r[0] == 'pass' for r in results)
assert [len(r[1]) for r in results] == [6, 6, 6, 0]
assert all(0 <= row[3] <= 1 for r in results for row in r[1])
accepted = replace(candidate, qualified=True)

def invoke(method, p, start, goal):
    if method.target != p.name or method.dependency != p.revision:
        return 'stale_or_incompatible', [], ['requalification']
    if not method.qualified:
        return 'unresolved', [], ['method qualification']
    return run(p, method.gain, start, goal)

assert invoke(candidate, target, 5, 15)[0] == 'unresolved'
assert invoke(accepted, target, 5, 15)[0] == 'pass'
assert invoke(accepted, source, 25, 75)[0] == 'stale_or_incompatible'
assert run(replace(target, signed=False), .25, 15, 5)[0] == 'unresolved'
assert run(replace(target, response=-2), .25, 5, 15)[0] == 'unresolved'
assert run(target, .25, -1, 15)[0] == 'out_of_scope'
assert run(target, 1, 0, 20)[0] == 'blocked'

# Dependency change invalidates the old method, not its historical trace.
changed = replace(target, revision=2, response=3)
assert invoke(accepted, changed, 5, 15)[0] == 'stale_or_incompatible'
# Recovery of content is a new candidate, not inherited qualification.
restored = replace(accepted, revision=2, dependency=2, qualified=False)
assert invoke(restored, changed, 5, 15)[0] == 'unresolved'
assert accepted.qualified and accepted.dependency == 1

print('source:', s[0], len(s[1]))
print('direct copy:', c[0], len(c[1]))
print('probe residual:', round(residual, 6))
print('adapted gain:', round(candidate.gain, 6))
print('held-out:', [(r[0], len(r[1])) for r in results])
print('dependency change: stale; recovery candidate: unqualified')
```

## 7. Expected observations and interpretation

| Episode | Outcome | Applied updates |
|---|---|---:|
| Source, gain 1 | Pass | 6 |
| Target, copied gain 1, 8 to 12 cm | Unresolved: oscillation | 12 |
| Target, adapted gain 0.25, 5 to 15 cm | Pass | 6 |
| Target, adapted gain 0.25, 15 to 5 cm | Pass | 6 |
| Target, adapted gain 0.25, 4 to 16 cm | Pass | 6 |
| Target, adapted gain 0.25, 10 to 10 cm | Pass | 0 |
| Target, copied gain 1, 0 to 20 cm | Blocked by simulated state bound | 0 |

The direct copy is a useful counterexample: matching the control roles does not justify copying the numerical gain. The adapted controller demonstrates a reusable skeleton with target-specific parameters. The successful decreasing-level episode is not a qualification for reverse cross-domain transfer; it tests the negative-action branch within the target domain.

The fixture's qualification flag records passing the finite synthetic suite only. It is not proof of correctness over a continuous state space. The same deterministic simulator supplies calibration and test observations, so the split is episode-level separation, not independent physical evidence. A changed response coefficient invalidates the accepted method dependency even if the old gain might still work. This conservative rule follows [SPEC-006](../specs/SPEC-006-Space-Holder-Lifecycle-and-In-Situ-Co-Growth.md).

## 8. Method Object and organizational learning

The retained candidate Method Object contains the source method reference, target identity and revision, role correspondence, normalization adapter, bounded feedback skeleton, adapted gain, calibration lineage, held-out results, scope, termination conditions and unresolved obligations. Failed copied-gain traces are retained alongside successful traces. A Caller can propose using this method for future target episodes, but allocation and evidence authority remain separate under [SPEC-008](../specs/SPEC-008-Functional-Allocation-and-Redistribution-Contract.md).

The target adaptation can contribute a new candidate shared method: probe response, estimate local gain, then qualify a contraction policy. This is a possible reverse structural contribution from the Guest to the Base or shared method library, not a demonstrated bidirectional neural distillation. It must be tested in new domains before promotion. The current fixture does not automatically discover that method; its skeleton and adaptation rule are authored in advance.

| Baseline | Purpose |
|---|---|
| Direct parameter copy | Executed negative control |
| Adapted shared skeleton | Executed candidate transfer |
| Target-only analytical design | Competing baseline with the same response observation; can derive the same gain |
| Target-only gain search | Proposed baseline with matched probe budget |
| Learned proposal plus native qualification | Proposed comparison for actual method discovery |

A target-only designer can derive the same controller without source transfer. Therefore this experiment does not establish transfer efficiency. Future comparisons must count proposal, alignment, calibration, validation, fallback and maintenance costs, not only applied control updates.

## 9. Extension experiments

1. **Nonlinear response:** introduce saturation and state-dependent coefficients; compare local probes against held-out regions.
2. **Delay and disturbance:** introduce observation delay and outflow; retain counterexamples rather than silently extending the scope.
3. **Asymmetric actuation:** use a fill-only plant; test whether a specialized one-direction method is admissible.
4. **Competing alignments:** compare geometry-ranked and native role-ranked method candidates under identical evidence budgets.
5. **Reversible adaptation:** stage gain changes with [SPEC-007](../specs/SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md), including downstream regression and recovery.
6. **Organization learning:** learn when to transfer, probe, specialize or design locally; evaluate on unseen plant families and report failures and explicit leftovers.

## 10. Acceptance checklist and explicit residuals

- [x] Distinct source and target identities and physical units.
- [x] Explicit normalized role correspondence and bounded calling path.
- [x] Direct-copy counterexample and separate calibration observation.
- [x] Frozen adapted gain tested on a finite held-out suite.
- [x] Missing/reversed action correspondence and out-of-scope inputs rejected or unresolved.
- [x] Dependency change and unqualified recovery demonstrated.
- [ ] Independent physical validation, robust stability and real safety interlocks.
- [ ] Automatic CCC alignment, learned method discovery, full CDE and organization learning.

Unknowns and failed obligations must remain visible under [SPEC-009](../specs/SPEC-009-Caller-Context-Evidence-and-Explicit-Leftover.md). The synthetic preview guard is not a real safety controller. No hardware experiment, neural training, autonomous discovery or comparative performance advantage is claimed. The laboratory is a reproducible starting point for Collective Learning and Relay, not a validated universal control method.

> Preserve the method skeleton. Adapt the target realization. Qualify the correspondence. Learn from the counterexample.
