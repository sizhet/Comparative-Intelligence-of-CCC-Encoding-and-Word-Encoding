# CICWE Relay Workspace

**Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)**  
**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Research version date:** 2026-12-04  
**License:** Apache-2.0

## 1. Purpose and status

This directory is the entry point for incremental research on CICWE through independently addressable Relay Pieces. It complements the public [Relay Invitation](../RELAY-INVITATION.md) by describing how contributions can be organized, qualified, versioned and connected to the originating research.

A Relay Piece may refine a theoretical claim, propose a method, implement a specification, introduce a competitive baseline, report a counterexample or open a new research direction. It need not reproduce the entire CICWE architecture. Its value lies in reducing uncertainty and making the next research step easier to locate.

The initial release reserves this workspace for future contributions. No formal CICWE Relay Piece number is assigned here, and the candidate packages below do not imply completed research or accepted implementations.

## 2. Research entry points

Use the [Open Residuals and Relay registry](../research/OPEN-RESIDUALS-AND-RELAY.md) as the primary source of research opportunities.

| Candidate package | Residual references | Suggested first closure |
|---|---|---|
| A — Native Structural Intelligence | R-005–R-009 | A typed identity, node, link or lifecycle conformance case. |
| B — Representation and Grounding | R-001–R-004, R-010 | An information-matched representation or grounding experiment with explicit coverage. |
| C — Transfer and Method Encapsulation | R-011–R-012 | A scoped transfer or guard-preserving folding experiment. |
| D — Growing Intelligence Organization | R-013–R-015 | A comparison of fixed allocation, adaptive calling and persistent redistribution under workload shift. |
| E — Cross-Substrate Intelligence | R-016 | A bounded developmental correspondence or critical review supported by appropriate evidence. |

These packages are suggested entry points, not mandatory research partitions. A contribution may address several residuals or identify a previously unregistered one. Record the connection explicitly rather than silently redefining an existing identifier.

## 3. Relay Piece organization

A substantial contribution may use the following optional modular pattern:

```text
relay/
├── README.md
└── RP-<assigned-number>-<short-title>/
    ├── README.md
    ├── papers/
    ├── specs/
    ├── examples/
    ├── extensions/
    ├── research/
    ├── figures/
    └── implementation/
```

The Relay Piece README should identify its question, scope, originating version, dependencies, contribution, evidence, limitations and next research opportunities. Include only the directories needed for the contribution. A single Markdown file containing a reproducible counterexample may be sufficient for a Minimum Viable Relay.

Use stable local identifiers within a Relay Piece. Assign formal RP numbers only when a contribution is registered; do not treat the package letters as RP numbers. Preserve the original contribution and record subsequent revisions rather than silently overwriting its evidence history.

## 4. Minimum contribution record

The following illustrative YAML record can be embedded in a contribution README. It is a documentation convention, not an executable schema or a qualification certificate.

```yaml
relay_id: null
status: proposed
source_version: v0.1.0
source_commit: null
residual_refs: []
claim_refs: []
spec_refs: []
question: null
scope: null
assumptions: []
method: null
baselines: []
evidence_refs: []
reproduction_instructions: null
results: null
limitations: []
remaining_residuals: []
disposition: pending_review
contributors: []
```

Replace placeholders with actual values when submitting a contribution. Record the exact source revision and distinguish analytical arguments, synthetic fixtures, empirical observations and proposed mechanisms. Do not label a candidate as qualified merely because it has a complete record.

## 5. Qualification and feedback

The proposed research cycle is:

`Residual → localized question → candidate Relay → independent qualification → disposition → remaining residual → next Relay`

Use the [Structural Claims Registry](../research/STRUCTURAL-CLAIMS-REGISTRY.md) and [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md) to identify affected claims. Use the [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md), [Baselines](../research/BASELINES-AND-RELATED-WORK.md) and [Falsification and Failure Modes](../research/FALSIFICATION-AND-FAILURE-MODES.md) to design discriminative tests.

A contribution should preserve the applicable identity, perspective, direction, coverage, evidence and recovery obligations. Distinguish a research review decision from operational qualification of a method or runtime capability. Evidence inherited through an encoding, caller or derived record does not become independent merely because it is presented in another form.

Possible research dispositions include retain, revise, branch, defer and reject. A negative result or a simpler competitive method can be a successful Relay. If a contribution proposes a specification change, identify affected contracts and dependent examples, supply regression cases, and retain the prior version for comparison. A proposed change is not automatically incorporated into the parent specification.

For engineering contributions, consult the [Implementation Guide](../implementation/README.md) and [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md). Progress from local reproducibility to conformance and matched comparative benchmarks before making broader performance claims.

## 6. From local methods to organization learning

CICWE distinguishes computational method learning, calling method learning and Intelligence Organization Method Learning (IOML). A Relay may operate at any of these levels. An improved local method need not require a new organization, and an improved calling policy need not imply persistent structural evolution.

For organization-level contributions, compare competent fixed and adaptive alternatives. Include migration, qualification, maintenance, coordination and recovery costs. Preserve the distinction between execution allocation and evidential authority. In bidirectional distillation, treat Base and Guest as episode-relative roles and independently qualify transferred capabilities. The [Functional Allocation and Ablation Matrix](../research/FUNCTIONAL-ALLOCATION-AND-ABLATION-MATRIX.md) provides a starting point for such comparisons.

A professional Brain Unit ecology is a candidate research direction, not a requirement for every Relay. A monolithic or simpler modular alternative may be preferable for a particular workload. Cross-substrate developmental analogies likewise require independent domain evidence.

## 7. Participation and navigation

Start with the [repository README](../README.md), [START-HERE](../START-HERE.md) or [CONTENTS](../CONTENTS.md). Read the [Relay Invitation](../RELAY-INVITATION.md) for participation guidance and the [citation metadata](../CITATION.cff) for attribution.

When repository contribution channels are available, a proposal may be introduced through an issue or pull request with its research question, residual references and reproducibility information. Independent repositories and research reports are equally legitimate starting points. Preserve contributor attribution, disclose relevant AI assistance and respect the applicable licenses of third-party assets.

## 8. Relay index

| Formal Relay Piece | Status |
|---|---|
| None registered in this initial index | Open for future contributions |

Update this index when a formal Relay Piece is registered. Record its title, path, source version, residual references and current research disposition. Keep unqualified proposals distinguishable from reviewed contributions.

> A Relay should leave not only a result, but also the evidence, boundaries and explicit residuals needed for the next contributor to proceed.
