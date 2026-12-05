# Relay Invitation

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**License:** Apache-2.0  
**Status:** Open invitation to Collective Learning; candidate research program.

> You do not need to complete the whole architecture to contribute intelligence to its evolution. A small, well-qualified contribution can become the starting point of another Relay.

## 1. An invitation to independent research

CICWE begins with a comparison between CCC encoding and word encoding and extends that comparison to the organization, development and redistribution of intelligence. A shared Euclidean representation can support common computational operations without establishing equivalence of native semantics, evidence or operational capabilities. Encoding, Node, Link and Caller Intelligence may cooperate, specialize and redistribute functions as task requirements and available methods evolve.

Our longer-term question is whether intelligence can learn not only representations and computational methods, but also how to organize the intelligence that performs computation. We call the third level **Intelligence Organization Method Learning (IOML)**, distinguishing it from computational method learning and calling method learning.

The initial research assets are intended as starting points, not as a finished system. They include candidate specifications, analytical boundaries, synthetic executable laboratories, competitive baselines and explicit open residuals. An integrated runtime and general empirical superiority remain unestablished.

We invite researchers, engineers, independent investigators and human–AI research collaborations to examine, challenge, implement and extend individual parts of this program. Agreement with the entire framework is neither necessary nor sufficient for a contribution.

Start with [START-HERE](START-HERE.md), the [research framework](papers/CICWE-001-Introduction-and-Research-Framework.md), or the [complete contents](CONTENTS.md).

## 2. What Relay means

Relay is a proposed organization of Collective Learning in which a research contribution leaves an addressable result and an explicit remaining question for another contributor. The receiving contributor need not reconstruct every step of the originating research, but must be able to recover the relevant assumptions, interfaces, evidence and limits.

A Relay may improve a method, expose an impossibility, replace an expensive structure with a simpler one, refine a specification or identify an unrecognized research residual. It may be independent of the original implementation or proceed through a compatible alternative architecture.

The essential distinction is between transmitting a conclusion and transmitting a qualified research object. A qualified research object carries its scope, provenance, dependencies, test conditions and remaining uncertainty. A successful demonstration is not automatically a qualified general method.

The proposed cycle is:

`Explicit residual → localized question → candidate contribution → discriminative experiment → review and disposition → remaining residual → next Relay`

The cycle is iterative, not a promise that every proposal will be integrated. Rejection, deferral and retention of the existing baseline are legitimate outcomes.

## 3. Choose a research entry point

The authoritative opportunity registry is [OPEN-RESIDUALS-AND-RELAY](research/OPEN-RESIDUALS-AND-RELAY.md). The following packages reuse its existing identifiers; they do not assign new formal Relay Piece numbers.

| Candidate package | Existing residuals | Possible first contribution |
|---|---|---|
| A — Native Structural Intelligence | R-005–R-009 | Implement one typed registry, directional alignment interface, lifecycle transition or reproducible fault-injection case. |
| B — Representation and Grounding | R-001–R-004, R-010 | Compare a real embedding or grounding method against matched native evidence, including ambiguity and missed candidates. |
| C — Transfer and Method Encapsulation | R-011–R-012 | Demonstrate one scoped transfer or guard-preserving folding method with independently checked obligations. |
| D — Growing Intelligence Organization | R-013–R-015 | Compare fixed allocation, adaptive calling and persistent redistribution under a changed workload. |
| E — Cross-Substrate Intelligence | R-016 | Develop a bounded developmental correspondence or critical review with appropriate domain evidence. |

### A. Native structural intelligence

Implement a small part of the GEO identity model, perspective-specific differential trees, native links or dependency-scoped invalidation. Compare against flat indexed records, typed graphs and shared relational services. A simpler implementation satisfying the same obligations is a useful result. Preserve existing UTN and Subject-SOS semantics; do not introduce substitute definitions merely to simplify a prototype.

### B. Representation and grounding

Investigate actual word or concept representations, CCC-derived scalar targets, non-Euclidean alternatives, contextual transformation and caller-dependent interpretation. Separate input embeddings from contextual states and distinguish representation probes from causal interventions. A failed probe is not proof that the model lacks the information. Preserve direction, perspective, evidence and coverage in every comparison.

### C. Transfer and encapsulation

Study native-to-encoding approximation and encoding-to-native proposals. The two directions need not be inverses. Base and Guest are episode-relative roles. Preserve evidence lineage and separate transfer qualification from execution allocation and evidential authority. Compare against target-only design, conventional distillation, explicit execution and ordinary compiler optimization where applicable.

### D. Organization method learning

Study the learning of functional allocation, calling policies, method encapsulation and professional Brain Unit (BU) combinations. Compare against competent modular monoliths, fixed routing, adaptive routing and existing architecture-search or synthesis methods. Distinguish runtime routing from persistent organizational evolution. Include migration, coordination, validation and recovery costs. Learning when not to reorganize is a valuable capability.

### E. Cross-substrate research

Investigate measurable correspondences between developmental processes in biological and digital systems, such as provisional structure, asynchronous maturation and resource redistribution. Treat these as research questions, not established mechanistic equivalences. Biological claims require appropriate biological evidence; software fixtures alone cannot validate them.

## 4. Minimum Viable Relay

A contribution can begin with a single counterexample or a small reproducible experiment. It need not include a full paper, an integrated system or a new DOI. The minimum useful record identifies the target residual and source revision, states a bounded question, presents inspectable evidence, records its disposition and exposes what remains unresolved.

Examples of useful small contributions:

- A case where an encoding shortlist misses a qualified candidate despite apparently good average distance error.
- A flat indexed implementation that matches a differential-tree result at lower total cost.
- A directional link whose reverse qualification fails despite symmetric geometric proximity.
- A stale dependency that invalidates an apparently mature method.
- A folded calling path that preserves the endpoint but violates an intermediate guard.
- A workload shift that makes a previously qualified allocation more expensive than its baseline.
- A reproducible correction to a specification, figure, terminology definition or experimental protocol.

The contribution is valuable because it reduces uncertainty, not because it confirms the authors' expectations.

## 5. Candidate Relay Piece organization

For larger contributions, the following modular directory pattern is recommended. It is optional and should be scaled to the contribution.

```text
relay/
  RP-<assigned-number>-<short-title>/
    README.md
    papers/           # research argument and scope
    specs/            # proposed interfaces or contract deltas
    examples/         # executable minimal cases
    research/         # evidence, baselines, failures, residuals
    figures/          # optional explanatory diagrams
    implementation/   # optional code and reproducibility manifests
```

The placeholder is not an allocated identifier. Coordinate numbering before integrating a contribution; independent forks may use their own local identifiers and provide a mapping. A single Markdown file with reproducible evidence is sufficient for a small Relay.

### Suggested contribution record

```yaml
relay_id: proposed
source_revision: <commit-or-release>
target_residuals: [CICWE-R-xxx]
claim_revisions: []
hypotheses: []
question: <bounded research question>
contribution_type: <counterexample|implementation|experiment|review|spec-delta>
assumptions: []
non_goals: []
baseline: <configuration and information access>
evaluation_protocol: <partitions, metrics, stopping rule>
evidence: []
provenance: <contributors, models, data, code, licenses>
observed_result: <including negative or inconclusive results>
proposed_disposition: <retain|revise|branch|defer|reject>
remaining_residuals: []
```

This is an illustrative submission record, not a normative runtime schema. Use actual claim revisions and source identifiers from the repository. Do not use placeholder values as evidence.

## 6. Qualification and integration

Use the [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md), [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md), [Baselines and Related Work](research/BASELINES-AND-RELATED-WORK.md), and [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md) to locate the proposition being examined. Freeze the task obligations and evaluation protocol before confirmatory testing. Preserve the strongest feasible comparator.

For implementation proposals, consult the [MVP Validation Roadmap](research/MVP-VALIDATION-ROADMAP.md). P0 concerns replay and evidence integrity; P1 integrated contract conformance; P2 matched comparative benchmarks; P3 real representations and transfer; P4 organization method learning. Independent research can proceed in parallel, but deployment qualification must respect its dependencies.

A proposed structural delta should identify its base revision, affected dependencies, evidence and recovery path. Follow [SPEC-007](specs/SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md) for reversible structural evolution and [SPEC-008](specs/SPEC-008-Functional-Allocation-and-Redistribution-Contract.md) for allocation and authority separation. Recovery is a new revision requiring applicable requalification, not deletion of history.

Evaluate semantic correctness, coverage, evidence and hard constraints before optimizing cost. Report full lifecycle costs, not merely the number of calls saved. Keep unknown, unvisited, stale and unsupported obligations explicit under [SPEC-009](specs/SPEC-009-Caller-Context-Evidence-and-Explicit-Leftover.md). A faster incomplete computation is not a fair replacement for a complete one.

Use [Falsification and Failure Modes](research/FALSIFICATION-AND-FAILURE-MODES.md) and the [Functional Allocation and Ablation Matrix](research/FUNCTIONAL-ALLOCATION-AND-ABLATION-MATRIX.md) to design negative controls and interventions. Removing a carrier is different from removing a function. A substitute carrier must preserve the declared task obligations before a cost comparison can justify redistribution.

A review may retain the baseline, admit a scoped candidate, request additional evidence, branch an alternative, defer a decision or reject a proposal. No contribution receives operational authority merely by being published, merged or cited.

## 7. Evidence, reproducibility and attribution

Provide source revisions, runnable instructions, dependency versions, relevant random seeds, evaluation partitions, raw results and the limitations of the experiment. Report unsuccessful attempts where they affect interpretation. Distinguish analytical proofs, synthetic fixtures, actual model experiments and independent replication.

Independent evidence is not established by distinct filenames, separate repositories or different model-generated summaries. Record shared datasets, code, model checkpoints and observation roots. Disclose AI assistance where relevant to reproducibility and attribution. Human and AI collaborators should be credited accurately without implying that generated text constitutes independent empirical evidence.

Use public, synthetic or appropriately authorized data. Do not include secrets, personal records or restricted datasets in a public contribution. Respect third-party licenses and attribution requirements. Apache-2.0 is the intended license for original repository material; it does not automatically relicense external assets. Preserve the provenance of imported code and data.

## 8. How to participate

Once the repository is published and the relevant contribution channels are enabled, contributors may use a GitHub issue to propose a bounded question, a pull request for a reviewable change, or an independent repository or research publication for a larger Relay. Link the source revision and target residual when submitting or cross-referencing a result. Independent publication does not require integration into the originating repository.

A useful first message can be as simple as:

> I would like to investigate CICWE-R-010. I propose comparing native indexed short-circuit execution with a fixed hybrid caller on a finite eligibility task, preserving the same coverage and evidence obligations. My first deliverable will be a reproducible missed-candidate case and a cost ledger.

This example is an invitation template, not an existing contributor commitment. No review deadline, funding, integration guarantee or formal contributor assignment is implied.

## 9. A shared research ethic

The purpose of Collective Learning is not to accumulate agreement or maximize the number of documents. It is to make research progress transferable, inspectable and corrigible. A strong alternative to CICWE may teach the program more than a favorable demonstration. A local result can remain useful even when a broader hypothesis fails.

CICWE invites contributions that help intelligence learn how to represent, compute, call, transfer and organize itself, while preserving the evidence needed to determine whether those changes are genuinely useful.

**Expose the residual. Localize the question. Qualify the contribution. Relay the remaining intelligence.**
