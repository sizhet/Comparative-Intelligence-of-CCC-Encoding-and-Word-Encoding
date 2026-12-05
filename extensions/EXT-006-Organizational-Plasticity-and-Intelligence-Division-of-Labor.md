# EXT-006 — Organizational Plasticity and Intelligence Division of Labor

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

*From Complementary Intelligence Carriers to Qualified, Adaptive and Learnable Division of Labor*

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Candidate research extension; empirical validation pending  
**License:** Apache-2.0

## 1. Motivation and research boundary

[CICWE-012](../papers/CICWE-012-Functional-Division-of-Encoding-Node-Link-and-Caller-Intelligence.md) distinguishes Encoding, Node, Link and Caller Intelligence as complementary logical responsibilities. [CICWE-013](../papers/CICWE-013-Dynamic-Functional-Redistribution-and-Bidirectional-Distillation.md) investigates redistribution and bidirectional distillation. [CICWE-014](../papers/CICWE-014-Intelligence-Organization-Method-Learning-and-Growing-Hybrid-Intelligence.md) makes the organization of those responsibilities an object of Method Learning. This extension asks how much organizational change is desirable, when it should occur, and how it can be made recoverable.

> Intelligence can grow through improvements within its components and through improvements in their division of labor.

Organizational plasticity denotes the capacity to change the persistent allocation, composition and specialization of intelligent functions while preserving the obligations of the tasks served. It is not simply the ability to route requests differently. A system can exhibit runtime flexibility without changing its persistent organization; conversely, a persistent change may deliberately reduce runtime flexibility to improve reliability.

The term is an engineering abstraction. Biological plasticity motivates questions about specialization, adaptation and stability, but does not establish a mechanism for digital intelligence. Existing adaptive routing, mixture-of-experts, modular software, continual learning and service orchestration provide relevant comparison families. The research contribution sought here is their integration with explicit native distinctions, directional relations, evidence authority, residual localization and reversible structural evolution, not a claim to have invented adaptive division of labor.

## 2. Functional responsibility is not carrier identity

| Responsibility | Initial carrier | Candidate redistribution | Preserved obligation |
|---|---|---|---|
| Candidate localization | Encoding | Node-local index or shared retrieval service | Coverage and approximation contract |
| Local distinction | Node | Qualified shared method or scoped predictor | Meaning, units, evidence and freshness |
| Relational alignment | Link | Reusable alignment service | Endpoint identity, direction and perspective |
| Task interpretation | Caller | Language-mediated interpreter or local caller | Confirmed task semantics |
| Evidence integration | Caller | Qualified composite decision method | Lineage, uncertainty and explicit leftover |

These are logical roles, not hardware partitions. A node can contain a local encoding; a link can invoke several nodes; a caller can be a recursively organized object. [EXT-005](EXT-005-Recursive-Node-Link-Role-Transformation.md) describes such role changes without conflating identity and role.

The division of labor must distinguish the operation, the carrier executing it, and the acceptance contract governing its result. A predictor may take over ranking without acquiring the right to certify compatibility. A shared comparator may execute a native relation without becoming an independent source of observations. A caller may choose a perspective without changing the meaning of that perspective.

Three forms of redundancy are useful to distinguish: duplicated execution, independent evidential support, and recoverable alternative capability. Only the second can potentially increase evidential independence, and even then lineage and common causes must be examined. The third can be valuable even when rarely invoked. Eliminating all redundancy may therefore reduce organizational resilience.

## 3. Plasticity mechanisms and timescales

| Mechanism | Organizational effect | Qualification question |
|---|---|---|
| Runtime routing | Select an existing qualified binding | Is it eligible for this task? |
| Replication | Add another realization of a capability | Does it preserve the contract? |
| Specialization | Narrow a provider's scope | Are boundary cases and fallback covered? |
| Encapsulation | Expose a repeated calling path as a method | Are hidden obligations preserved? |
| Distillation | Transfer scoped behavior or candidate structure | What was actually transferred? |
| Redistribution | Persistently change execution bindings | Is the new organization admissible and beneficial? |
| Consolidation or retirement | Remove redundant active responsibilities | Can dependent tasks still be served and recovered? |

These mechanisms operate at different timescales. Runtime routing may occur per task. Qualification and promotion may occur after a batch of observations. Structural retirement may require a longer monitoring window and explicit recovery planning. A rapidly changing workload does not necessarily justify equally rapid structural changes.

Bidirectional distillation can support plasticity: native comparisons can supervise an approximate encoded capability; learned patterns can propose a new native distinction or calling method. Neither direction guarantees the inverse of the other. Base and Guest roles belong to a transfer episode, not a permanent hierarchy of intelligence carriers. A successful transfer is a candidate capability, not automatic permission to redistribute execution or authority.

## 4. Candidate organizational state and decision criterion

Let the organizational state be

$$S_t=(E_t,N_t,L_t,C_t,M_t,A_t,H_t,D_t,Q_t,R_t),$$

where E, N, L and C denote logical intelligence resources, M denotes method objects, A denotes execution allocation, H denotes acceptance authority, D denotes dependencies, Q denotes scoped qualifications and R denotes residuals. This is an illustrative extension of the existing CICWE state models, not a replacement for their normative records.

For a task contract q, A(q,o) binds an obligation o to an eligible provider or bounded calling path. H(q,o) specifies the acceptance contract. Ordinary redistribution in the MVP changes A while preserving H, following [SPEC-008](../specs/SPEC-008-Functional-Allocation-and-Redistribution-Contract.md). Changes in authority require a separate governance and qualification process outside this profile.

For an admissible candidate allocation A', define a planning score

$$J(A'|A)=\mathbb{E}_{q\sim P}[U(q,A')-\lambda C(q,A')-\mu R(q,A')]-K(A,A'),$$

where P is a declared workload distribution, U is utility, C is execution and coordination cost, R is a calibrated risk penalty and K is migration cost. This scalar is a candidate decision aid, not a universal intelligence measure. Incompatible units must be normalized or evaluated separately. Hard semantic, evidence, coverage and safety obligations are checked before optimization, not traded against cost.

Plasticity itself has costs: training, validation, routing, duplicated resources, synchronization, invalidation and recovery. A candidate that saves one unit per task but costs a thousand units to deploy may be undesirable for a short-lived workload. An organization that changes too often may spend more effort adapting than executing useful tasks.

A candidate hysteresis policy requires a minimum expected net benefit and a minimum dwell interval before noncritical redistribution. Neither may delay mandatory invalidation of a stale or unsafe capability. The threshold and dwell interval are themselves candidates for learning; they must not become excuses to preserve an inadmissible organization.

## 5. Stability, residuals and controlled evolution

The plasticity–stability problem is not solved by freezing every component. Stability means maintaining task semantics, evidential obligations and recoverability while allowing qualified changes in realization. The following sequence is proposed:

1. Observe task traces, cost, coverage and unresolved obligations under a pinned revision.
2. Localize competing explanations for residuals: poor encoding, missing distinction, misaligned link, inappropriate routing, coordination overhead or workload shift.
3. Propose a bounded allocation delta, with affected dependencies and an explicit recovery path.
4. Stage the candidate without silently replacing the active organization.
5. Qualify mandatory obligations and compare costs against the incumbent on separate episodes.
6. Commit a new revision only within the validated scope; monitor independent test and operational traces.
7. Invalidate affected bindings when dependencies change; invoke qualified fallback or return unresolved.
8. Recover or branch as appropriate, preserving history and requalifying affected capabilities.

[SPEC-007](../specs/SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md) supplies the candidate CDE contract. Recovery of prior content is a new revision, not erasure of history or automatic restoration of qualification. A low-frequency critical branch should not be retired merely because average cost improves. [EXT-002](EXT-002-Biological-Development-and-Digital-Intelligence-Co-Growth.md) motivates selective developmental resource allocation; the same concern applies to preserving alternative capabilities.

## 6. Bottom-Up executable fixture

The following Python 3.10+ standard-library fixture isolates organizational costs from computational correctness. A native comparison checks whether a supplier meets a requirement, both expressed in amperes under a preconfirmed continuous-duty perspective. Missing supplier data is unresolved. The synthetic shared provider invokes the same native comparison; it does not generate independent evidence. Direct execution costs 4 units per task. Shared execution costs 2 units for a supported common task and falls back at cost 5 for a rare task or stale provider. A context router costs 1 unit per task and chooses direct execution for rare tasks. Costs are stipulated, not measured. All task IDs are distinct across splits, but the splits share the same simulator and do not constitute independent real-world evidence.

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Task:
    id: str
    group: str
    required: int
    supplied: int | None

@dataclass(frozen=True)
class Organization:
    revision: int
    mode: str
    authority: str = "native-current"
    fallback: bool = True
    dependency: int = 1


def native(t):
    return None if t.supplied is None else t.supplied >= t.required


def run(o, t, current_dependency=1):
    if o.authority != "native-current":
        raise ValueError("authority change")
    if o.mode == "direct":
        return native(t), 4, "native"
    if o.mode not in {"shared", "context"}:
        raise ValueError("unknown mode")
    routing = int(o.mode == "context")
    if routing and t.group == "rare":
        return native(t), 4 + routing, "native"
    if t.group == "common" and o.dependency == current_dependency:
        return native(t), 2 + routing, "shared/native"
    if not o.fallback:
        return None, 1 + routing, "unresolved"
    return native(t), 5 + routing, "fallback/native"


def batch(o, tasks):
    rows = [run(o, t) for t in tasks]
    return [r[0] for r in rows], sum(r[1] for r in rows)


def tasks(prefix, groups):
    values = [(5, 8), (5, 3), (5, None), (8, 8)]
    return [Task(f"{prefix}-{i}", g, *values[i])
            for i, g in enumerate(groups)]

train = tasks("train", ["common"] * 4)
qual = tasks("qual", ["common"] * 3 + ["rare"])
test = tasks("test", ["common"] + ["rare"] * 3)
base = Organization(1, "direct")
shared = Organization(2, "shared")
context = Organization(2, "context")
assert len({t.id for t in train + qual + test}) == 12
assert batch(base, train)[1] == 16
assert batch(shared, train)[1] == 8
assert batch(context, train)[1] == 12
winner = min([base, shared, context], key=lambda o: batch(o, train)[1])
assert winner == shared


def admit(active, candidate, base_revision, suite, dependency,
          migration=2, minimum_gain=1):
    if base_revision != active.revision:
        return False
    if candidate.revision != active.revision + 1:
        return False
    if candidate.authority != active.authority or not candidate.fallback:
        return False
    if candidate.dependency != dependency:
        return False
    expected = [native(t) for t in suite]
    answers, cost = batch(candidate, suite)
    if answers != expected:
        return False
    # A toy one-window cost comparison, not a lifetime forecast.
    return batch(active, suite)[1] - cost - migration >= minimum_gain

assert batch(shared, qual)[1] == 11
assert batch(context, qual)[1] == 14
assert admit(base, shared, 1, qual, 1)
assert not admit(base, context, 1, qual, 1)
assert not admit(base, shared, 0, qual, 1)
assert not admit(base, replace(shared, fallback=False), 1, qual, 1)
assert not admit(base, replace(shared, authority="encoding"), 1, qual, 1)
assert not admit(base, shared, 1, qual, 2)
active = shared
assert batch(active, test)[0] == batch(base, test)[0]
assert batch(active, test)[1] == 17
assert batch(context, test)[1] == 18
assert batch(base, test)[1] == 16
assert run(active, test[0], 2) == (True, 5, "fallback/native")
assert run(active, test[2])[0] is None
# Recovery is explicitly authorized here; full CDE is not implemented.
recovered = replace(base, revision=3, dependency=2)
history = (base, active, recovered)
assert [o.revision for o in history] == [1, 2, 3]
assert batch(recovered, test) == batch(base, test)
for name, suite in [("training", train), ("qualification", qual), ("test", test)]:
    print(name, *(batch(o, suite)[1] for o in (base, shared, context)))
print("recovered revision", recovered.revision)
```

Expected output:

```text
training 16 8 12
qualification 16 11 14
test 16 17 18
recovered revision 3
```

## 7. Interpretation: specialization, shift and negative results

The shared organization wins the training comparison. On the qualification window it saves five execution units, or three after the stipulated migration cost. The context router saves only two execution units on that window and does not meet the minimum net benefit. Both preserve the reference outcomes. On the held-out test window, the accepted shared organization costs one unit more than the incumbent, and the context router costs two more. The change in workload composition is deliberate. It exposes the danger of interpreting qualification as universal superiority.

For common-task proportion p, the expected per-task costs are 4 for direct, 5-3p for shared, and 5-2p for context. Under these particular assumptions shared beats direct only when p exceeds one third, before migration cost. Context routing is never cheaper than shared for positive p in this fixture. It is a genuine negative result for the proposed router, not a reason to change the cost model after observing the test. A future router might avoid more expensive fallback or use cheaper context features, but that would be a different experiment.

The test regression becomes an organizational residual. The test set must not be reused as an untouched evaluation set after adapting to it. A new qualification and test suite is needed for the next proposal. The stale dependency example separately illustrates that a correct past result does not authorize a current shared invocation. Native fallback is available by construction; real deployments must verify that fallback is current, affordable and reachable.

The fixture selects among manually supplied organizations, not autonomously discovered ones. It compares costs without simulating actual network dispatch, model training, concurrency, evidence revocation or real CCC computation. Its acceptance function is deliberately narrow and does not implement the full scope and evidence checks required by SPEC-008. The synthetic reference predicate is shared by all implementations, so agreement establishes contract behavior in this toy world rather than independent empirical correctness.

## 8. From organizational plasticity to Method Learning

Three levels of learning should remain separate. Computational Method Learning improves the realization of an operation. Calling Method Learning selects and composes existing qualified operations. Intelligence Organization Method Learning discovers or selects transformations of persistent responsibility, including when to specialize, replicate, encapsulate, transfer, consolidate or recover. [EX-010](../examples/EX-010-Growing-Hybrid-Intelligence-and-Organization-Learning-Lab.md) demonstrates a related finite calling-policy selection experiment.

A reusable organization method should record triggering conditions, applicable workload and capability profiles, required qualifications, candidate delta construction, migration costs, validation plan, fallback and known counterexamples. It can itself be a generalized object with a Space Holder before qualification. Successful traces provide proposals, not automatic admission. Repeated failure can motivate refinement, narrower scope or retirement.

The developmental question is not merely which carrier performs best today. It is which division of labor creates useful opportunities for tomorrow's learning without imposing excessive coordination costs. A professional Brain Unit may develop deeper local intelligence while a shared service improves transfer across domains. Conversely, excessive specialization can fragment evidence and duplicate effort. Neither a single all-in-one system nor a federation is presumed optimal.

## 9. Testable hypotheses and competing baselines

| Hypothesis | Test and falsification condition |
|---|---|
| H1: Scoped redistribution reduces total cost | Include training, migration and fallback; reject if net benefit disappears. |
| H2: Context-sensitive routing improves robustness | Test workload shifts; reject if routing overhead offsets gains. |
| H3: Hysteresis reduces unnecessary reorganization | Compare switching counts and regret; reject if delayed adaptation dominates savings. |
| H4: Retained alternatives improve recovery | Inject dependency failures; reject if fallback is unavailable or too expensive. |
| H5: Bidirectional transfer supports specialization | Compare with one-way and no-transfer baselines using independent evidence; reject if transfer adds no qualified capability. |
| H6: Organization methods generalize | Hold out task families and temporal windows; reject if gains require task-specific retuning. |

Compare fixed native execution, fixed hybrid allocation, conventional context-aware routing, learned expert selection, manual redistribution and the proposed residual-driven organization learner. Match evidence access, compute budgets and task obligations. Report per-group correctness, unresolved rate, coverage, latency, total cost, switching frequency and recovery time, not merely average speed. An oracle allocation may provide a lower-bound reference for a specified cost model but is not a deployable competitor. The fixture executes only the first three simplified allocation families.

## 10. Explicit residuals and Relay invitation

- Learn allocation transformations rather than enumerate a manually supplied family.
- Estimate workload drift and uncertainty without leaking future observations.
- Quantify migration, coordination, training and maintenance costs in real systems.
- Explore hysteresis and critical-capability retention under changing resource budgets.
- Integrate [SPEC-010](../specs/SPEC-010-Bidirectional-Distillation-and-Organization-Learning.md) transfer qualification with persistent allocation changes and independent evidence checks.
- Implement transactional CDE, distributed dependency tracking and scoped recovery.
- Compare against conventional orchestration and expert routing using real CCC and language-mediated workloads.

The proposed Relay should begin with a small reproducible workload generator, versioned capability registry and measured dispatch costs. Only after conformance should autonomous proposals be enabled. Negative results, rejected transformations and unresolved tasks should remain first-class research outputs.

## 11. Conclusion

Organizational plasticity is a candidate property of growing hybrid intelligence: the ability to change its division of labor without losing the meaning, evidence or recoverability of its functions. It complements in-situ growth of individual nodes, links and encodings. Its value is conditional on the task distribution, costs, qualifications and available alternatives. Learning how to reorganize intelligence is a research objective distinct from merely executing an adaptive workflow.

> Preserve the task contract.  
> Redistribute execution where justified.  
> Retain qualified alternatives and explicit residuals.  
> Learn when to change the organization — and when not to.
