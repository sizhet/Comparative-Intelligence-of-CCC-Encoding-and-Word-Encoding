# CICWE Implementation — Specification-First Engineering Entry

**Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0 | **Research date:** 2026-12-04 | **License:** Apache-2.0  
**Status:** Proposed implementation plan. No integrated runtime is supplied by this directory.

## 1. Engineering objective

Build small, independently testable computational closures that preserve the distinction between geometric proximity, native structural relations, qualified decisions and learned organization. The objective is not to replace native computation with embeddings, nor to require every task to invoke every intelligence locus. It is to make the allocation of computation among Encoding, Node, Link and Caller Intelligence explicit, testable and evolvable.

Start with [START-HERE](../START-HERE.md), the [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md), and the [Claims and Evidence ledger](../research/CLAIMS-AND-EVIDENCE.md). The roadmap is the governing validation sequence; this document translates it into proposed engineering deliverables.

## 2. First bottom-up closure

Use the finite electrical replacement inventory in [EX-001](../examples/EX-001-Shared-Space-Word-Concept-and-CCC-Encoding-Lab.md). Implement the flat native comparator before adding a vector index or a hierarchical node interface. Preserve the requirement-to-supplier direction, continuous-duty rating, units, missing observations and stable identities. Extend to mechanical and service perspectives using [EX-009](../examples/EX-009-Caller-Dependent-Semantic-and-Perspective-Resolution-Lab.md).

A nearby vector is a candidate localization signal, not compatibility evidence. A missing voltage is not zero. A certified rejection can close a conjunction without evaluating every remaining obligation, but unvisited obligations must remain explicit. An existential search can close on a qualified witness without establishing exhaustive coverage or optimality.

The initial implementation should use a single process, deterministic fixtures and a serial revision log. Python and its standard library are a suggested starting point, not a normative language requirement. Separate logical roles from physical deployment.

## 3. Logical components

| Component | Minimum responsibility | Governing specification |
|---|---|---|
| Identity registry | Stable typed identity, immutable revisions, dependencies | SPEC-001 |
| Encoding registry | Space and revision contracts, exact L2 retrieval, scoped alignment | SPEC-002 |
| Node service | Local distinctions, perspective-specific branch invocation | SPEC-003 |
| Link service | Ordered endpoints, native comparison and measurement alignment | SPEC-004 |
| Caller | Task contract, bounded calls, coverage, fallback and leftover | SPEC-005, 009 |
| Evidence ledger | Provenance, qualification scope, trace and conflict | SPEC-009 |
| Delta controller | Holder lifecycle, invalidation, staged change and recovery | SPEC-006, 007 |
| Method registry | Versioned allocation, transfer and method admission records | SPEC-008, 010 |

These are logical interfaces. They may share storage, methods and execution resources. Do not materialize every possible ordered link. Do not require an encoding for every GEO. Do not treat a Space Holder as an already qualified capability.

## 4. Proposed implementation layout

The following paths are a proposal, not a listing of existing code.

```text
implementation/
  README.md
  pyproject.toml
  src/cicwe/
    identity.py
    encoding.py
    node.py
    link.py
    caller.py
    evidence.py
    delta.py
    methods.py
  baselines/
  fixtures/
  tests/
    conformance/
    regression/
    fault_injection/
  benchmarks/
  reports/
```

Keep baseline implementations independently callable. Store fixtures separately from implementation logic. Generated reports should identify the exact source revision and configuration. Do not add an empty module merely to imply implementation coverage.

## 5. Work packages and conformance

| Package | Specification links | First acceptance checks |
|---|---|---|
| W1 | [SPEC-001](../specs/SPEC-001-Generalized-Encoding-Object-and-Identity-Model.md), [SPEC-002](../specs/SPEC-002-Shared-Euclidean-Encoding-and-Cross-Space-Alignment.md) | Equal coordinates do not merge identities; incompatible spaces, nonfinite coordinates and stale adapters are rejected. |
| W2 | [SPEC-003](../specs/SPEC-003-Node-Intelligence-and-Differential-Tree-Interface.md), [SPEC-004](../specs/SPEC-004-Native-Link-Intelligence-and-Directional-Alignment.md) | Preserve direction, perspective, units, evidence and unknowns. |
| W3 | [SPEC-005](../specs/SPEC-005-Perspective-Granularity-and-Multi-Plane-Calling.md), [SPEC-009](../specs/SPEC-009-Caller-Context-Evidence-and-Explicit-Leftover.md) | Bounded invocation, explicit budget exhaustion, certified exclusions and native fallback. |
| W4 | [SPEC-006](../specs/SPEC-006-Space-Holder-Lifecycle-and-In-Situ-Co-Growth.md), [SPEC-007](../specs/SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md) | Holder admission, dependency-scoped invalidation, rejected delta isolation and recovery as a new revision. |
| W5 | [SPEC-008](../specs/SPEC-008-Functional-Allocation-and-Redistribution-Contract.md), [SPEC-010](../specs/SPEC-010-Bidirectional-Distillation-and-Organization-Learning.md) | Execution allocation does not silently alter evidence authority; transferred methods require target qualification. |

Use explicit unsupported-operation results until a capability conforms. Test cyclic invocation, wrong-direction calls, missing measurements, stale snapshots, conflicting evidence, incomplete top-k retrieval and interrupted deltas. Distinct evidence identifiers alone do not establish independence. A restored revision must not automatically inherit obsolete qualification.

## 6. Evidence-bearing execution

Each task must declare its goal, population, perspective, direction, granularity, tolerance, coverage requirement, evidence policy, budget and snapshot. Return the decision and its scope, evaluated obligations, certified exclusions, leftover, evidence references, cost and residuals. Use the exact specification contracts when defining executable schemas; this overview is not a replacement schema.

For a finite exhaustive search, partition the declared population into evaluated, certified excluded and leftover objects. Preserve unresolved obligations within evaluated objects as well. For a comparable scalar encoding residual, use the SPEC-002 convention: encoded distance minus native target dissimilarity. Convert other producer conventions explicitly. Do not subtract incompatible units or interpret a directional relation as a symmetric Euclidean metric.

## 7. Validation gates

| Gate | Engineering deliverable |
|---|---|
| P0 | Isolated fixture replay, source hashes, interpreter and outcome manifest, discrepancy report |
| P1 | Frozen integrated conformance suite, unsupported-operation inventory, fault-injection report |
| P2 | Information-matched comparative benchmarks, cost and coverage measurements, uncertainty |
| P3 | Versioned real representations, independently qualified transfer, professional BU integration experiments |
| P4 | Organization-method comparisons, persistent delta admission and workload-shift evaluation |

P0 is not integrated conformance. P1 is not empirical superiority. A finite suite with no observed hard-contract violation does not prove absence of defects. P2–P4 must preserve negative and inconclusive results. Consult [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md) and [Falsification and Failure Modes](../research/FALSIFICATION-AND-FAILURE-MODES.md).

## 8. Baselines and cost accounting

Follow the [baseline registry](../research/BASELINES-AND-RELATED-WORK.md) and [ablation matrix](../research/FUNCTIONAL-ALLOCATION-AND-ABLATION-MATRIX.md). Compare native exhaustive, native indexed short-circuit, geometry-only, typed relational, fixed hybrid and adaptive calling where applicable. Match information, obligations and evidence budgets. Do not claim superiority over native computation solely from a comparison against exhaustive enumeration.

Measure eligible-object recall, qualified decision correctness, unresolved coverage, native predicate attempts, dispatches, internal computation, latency, storage and fallback. Include training, proposal generation, qualification, migration, maintenance and recovery costs when evaluating persistent organization changes. Freeze development, qualification and untouched test partitions; separate related object families where leakage is possible. Report rare critical obligations separately.

## 9. From growth to method learning

First implement holder admission and dependency invalidation using [EX-005](../examples/EX-005-Space-Holder-to-Mature-Intelligence-Lab.md). Then introduce allocation changes under encoding distortion using [EX-007](../examples/EX-007-Functional-Redistribution-under-Encoding-Distortion-Lab.md). Preserve the option to retain or restore the native baseline.

Use [EX-008](../examples/EX-008-Structural-Distillation-back-to-Encoding-Lab.md) for the two distinct transfer directions: native evidence can supervise a compatible scalar surrogate; encoding patterns can propose native distinctions or methods. Neither direction implies an inverse mapping. Reverse proposals need independent target qualification. Base and Guest are episode-specific roles, not permanent maturity rankings.

Finally use [EX-010](../examples/EX-010-Growing-Hybrid-Intelligence-and-Organization-Learning-Lab.md) to distinguish computational method learning, calling method learning and Intelligence Organization Method Learning (IOML). Begin with a finite transformation library, including call reordering and method encapsulation. Stage proposed persistent changes outside active execution, validate affected obligations and dependencies, and admit or reject explicitly. Retain workload-shift regressions. Selection among manually supplied alternatives is not evidence of autonomous method invention.

## 10. Reproducibility and contribution

A minimal engineering contribution should identify its specification revision, supported subset, task contract, baseline, fixture provenance, environment, commands, observed results, cost model, limitations and remaining residuals. Include a failing test when reporting a contract defect. Preserve source hashes and raw outputs; do not silently repair a fixture during replay. A useful negative result is a valid Relay contribution.

No installation or test command is advertised here because the proposed package and integrated test suite have not been created. Existing executable Markdown fixtures are the initial research assets, not an installable CICWE library. Follow the [Relay Invitation](../RELAY-INVITATION.md) and [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md) for further work.

**Engineering principle:** qualify a small closure before expanding its organization; preserve explicit leftover before claiming closure; learn the organization only when the underlying evidence and recovery contracts remain intact.
