# Glossary and Conceptual Boundaries

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**License:** Apache-2.0  
**Status:** Research terminology and candidate interface guide.

## 1. Reading this glossary

This glossary consolidates the terminology used in the CICWE research collection. It is a navigation aid, not a new normative specification. The corresponding specifications govern candidate implementation requirements; the research evidence ledger governs the scope of demonstrated results. Existing Structural Intelligence terminology, particularly CCC, UTN, Subject-SOS and CDE, retains its upstream meaning. CICWE adapters do not redefine those systems.

The four research levels are **Representation, Structure, Development and Organization**. They are complementary analytical perspectives, not mandatory runtime layers. The four intelligence loci, E, N, L and C, describe functional responsibilities rather than physical processors or exclusive ownership.

See [README](README.md), [Contents](CONTENTS.md), [Claims and Evidence](research/CLAIMS-AND-EVIDENCE.md) and [Structural Claims Registry](research/STRUCTURAL-CLAIMS-REGISTRY.md).

## 2. Representation and language intelligence

| Term | Meaning and boundary |
|---|---|
| CICWE | Comparative Intelligence of CCC Encoding and Word Encoding. A research program comparing intelligence construction, invocation, development and organization around shared numerical representations. |
| CCC | Inherited Structural Intelligence comparison construct. CICWE uses CCC-derived relationships as possible sources of encoding targets and native evaluation. The canonical expansion and full algorithm are not redefined here. |
| CCC Encoding | Numerical representation derived from selected CCC relationships, under a declared perspective and scalar reduction contract. It does not preserve every native relationship by construction. |
| Word Encoding | Numerical representation of linguistic units; distinguish static input embeddings from contextual representations produced by a model. |
| Shared Euclidean Representation | A compatible numerical interface for geometric operations. Equal dimensionality alone does not establish a shared coordinate system. |
| Coordinate Space | A versioned convention specifying dimensions, coordinate semantics, metric and construction or extraction context. |
| Cross-Space Alignment | A declared, directed mapping between coordinate spaces. A qualified forward mapping does not imply an inverse. |
| Metric | A nonnegative, symmetric distance satisfying identity of indiscernibles and the triangle inequality on its declared domain. |
| Pseudometric | A metric-like distance allowing distinct objects to have zero distance. Zero distance does not establish object identity. |
| Native Scalar Target | A scalar reduction of a native relationship suitable for calibration under a declared perspective, units and scope. Not every native relationship admits such a reduction. |
| Encoding Residual | Encoded distance minus comparable native scalar target, using the SPEC-002 convention. A discrepancy signal, not a diagnosis. |
| Geometric Folding | Multiple distinctions or objects represented by the same or nearby coordinates, potentially losing task-relevant information. |
| Parametric Folding | Implicit representation of relational dispositions in learned parameters; not necessarily explicit storage of addressable native links. |
| Contextual Realization | Runtime construction of context-dependent representations or relationships from inputs and learned transformations. |
| Connection Folding | Research umbrella for geometric folding, parametric folding and contextual realization. These mechanisms need not be invertible. |
| Distributed Transformation Intelligence (DTI) | Descriptive account of intelligence distributed across encoding, attention, feed-forward transformations and other model computations; not a newly established Transformer mechanism. |
| Q, K, V | Query, key and value representations used in attention. They are not automatically equivalent to CICWE caller, node and link records. |
| Language-Mediated Intelligence | Intelligence accessed, expressed or coordinated through language, including its interaction with native structures and caller context. |
| Language Scaling | Expansion of expressive and operational language interfaces, including structured or artificial languages; distinct from parameter count or vocabulary growth alone. |
| Sequence Folding Function (SFF) | Candidate encapsulation of a sequence into a representation, computation or callable method. Endpoint equivalence alone does not preserve intermediate obligations. |

Sources: [CICWE-002](papers/CICWE-002-Shared-Euclidean-Representation-and-Distinct-Intelligence.md), [CICWE-003](papers/CICWE-003-LLM-Word-Encoding-and-Distributed-Transformation-Intelligence.md), [CICWE-004](papers/CICWE-004-Word-Nodes-Connection-Folding-and-Language-Mediated-Intelligence.md), [SPEC-002](specs/SPEC-002-Shared-Euclidean-Encoding-and-Cross-Space-Alignment.md), [EXT-001](extensions/EXT-001-Sequence-Folding-Function-and-Cross-Substrate-Transfer.md), [EXT-004](extensions/EXT-004-Language-Mediated-Intelligence-and-Caller-Grounding.md).

## 3. Native structure and recursive intelligence

| Term | Meaning and boundary |
|---|---|
| Generalized Encoding Object (GEO) | Stable typed identity with versioned interfaces and optional encoding, node, link and other resources. A GEO need not have a qualified vector. |
| UTN | Universal Type and Name. Existing identity organization to which CICWE may connect through adapters. A local opaque identifier is not a completed UTN integration. |
| Subject-SOS | Inherited role organization. Its canonical role trees remain authoritative; CICWE refinement trees and resource kinds are not substitutes. |
| Node Intelligence (N) | Addressable local distinctions, knowledge, methods, evidence and qualification associated with an object. Logical ownership does not require a private processor. |
| Per-Node Intelligence (PNI) | Emphasis on individually addressable, callable and evolving node intelligence. It does not imply consciousness or autonomous agency. |
| Hierarchical Differential Tree | Organization of local distinctions and selective refinement at declared scopes. Role, perspective and refinement depth are separate dimensions. |
| Branch | Addressable scoped refinement or distinction within a node structure. Branch existence does not establish truth or exhaustive coverage. |
| Perspective | Declared interpretation and comparison scope governing relevant attributes, metrics and operations. |
| Granularity | Resolution or extent at which an object, distinction or method is addressed. Finer granularity is not necessarily greater maturity. |
| Native Link Intelligence (L) | Addressable relational intelligence retaining endpoint alignment, directional conditions, methods, evidence and unresolved differences. |
| Metric Alignment | Establishment of compatible comparison semantics, including identity, semantic, measurement, operational and evidential alignment as applicable. Unit conversion alone is insufficient. |
| Two-Ways CCC | Inherited directional comparison framework. Forward and reverse evaluations require their own applicable conditions; a symmetric encoding distance does not replace them. |
| Directional Qualification | Evaluation of an ordered relationship under declared task obligations. A qualified result in one direction does not authorize the reverse. |
| Sparse Link Realization | Selective, on-demand or shared-method realization of relationships instead of mandatory materialization of all ordered pairs. |
| Link Reification | Making a relationship an addressable object while preserving its endpoint semantics, provenance and dependencies. |
| Recursive Node–Link Roles | A composite may be treated as a node at one granularity and expanded into a network at another; a link may itself be addressable. Contextual role change does not automatically change identity, kind or qualification. |
| Containment versus Reference | Containment expresses structural inclusion; references express associations or dependencies. The MVP containment profile is acyclic, while semantic references may cycle. Invocation must remain bounded. |

Sources: [CICWE-005](papers/CICWE-005-CCC-Encoding-and-Per-Node-Intelligence.md), [CICWE-006](papers/CICWE-006-Node-Hierarchical-Differential-Tree-Intelligence.md), [CICWE-007](papers/CICWE-007-Native-Link-Intelligence-and-Metric-Alignment.md), [CICWE-010](papers/CICWE-010-Generalized-Encoding-Objects-and-Recursive-Node-Link-Intelligence.md), [SPEC-001](specs/SPEC-001-Generalized-Encoding-Object-and-Identity-Model.md), [SPEC-003](specs/SPEC-003-Node-Intelligence-and-Differential-Tree-Interface.md), [SPEC-004](specs/SPEC-004-Native-Link-Intelligence-and-Directional-Alignment.md).

## 4. Development and structural evolution

| Term | Meaning and boundary |
|---|---|
| Space Holder | Reserved identity, scope and interface for a prospective resource, possibly without content or coordinates. Registration is not operational qualification. |
| Space Holder First | Developmental principle of reserving an addressable place before requiring mature intelligence. Not every holder must mature. |
| In-Situ Co-Growth | Incremental, mutually influencing development of encoding, node, link and organizational resources in their existing identity and dependency context. |
| Nonuniform Maturation | Different resources and scopes develop at different rates. Qualification, coverage, evidence, freshness, robustness and cost need not move together. |
| Structural Lifecycle | Candidate profile states: holder, candidate, active, retired. Structural acceptance is independent of operational authority. |
| Operational Qualification | Evidence-supported permission to use a particular capability for a declared operation and scope. Candidate profile states: candidate, qualified, stale, rejected, revoked. |
| Freshness | Compatibility of evidence, dependencies and validity conditions with the current operation and snapshot. |
| Residual | Observed discrepancy or failure signal, potentially representational, structural, organizational or evidential. |
| Residual Localization | Investigation of competing explanations and affected resources, using discriminative probes where appropriate. A residual does not uniquely identify its cause. |
| Structural Delta | Proposed change to a versioned structure, method, relationship or organization. |
| CDE | Constrained Delta Evolution. Candidate governance direction for staged changes, validation, dependency handling and recoverable evolution. CICWE local transactions do not constitute a complete CDE engine. |
| Dependency-Scoped Invalidation | Marking affected qualifications stale when relevant dependencies change, without assuming all unrelated resources must be invalidated. |
| Coherent Snapshot | Compatible set of resource revisions and dependencies used for an operation or validation. |
| Recovery / Rollback | Restoration of a coherent prior configuration through a recorded recovery operation; history is retained. External irreversible effects require separate handling. |
| Biological–Digital Developmental Analogy | Research motivation connecting provisional structures, asynchronous maturation and functional plasticity. It is not evidence of identical biological and digital mechanisms. |

Sources: [CICWE-009](papers/CICWE-009-Space-Holder-First-and-In-Situ-Intelligence-Co-Growth.md), [CICWE-011](papers/CICWE-011-Nonuniform-Maturation-and-Residual-Driven-Structural-Evolution.md), [SPEC-006](specs/SPEC-006-Space-Holder-Lifecycle-and-In-Situ-Co-Growth.md), [SPEC-007](specs/SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md), [EXT-002](extensions/EXT-002-Biological-Development-and-Digital-Intelligence-Co-Growth.md).

## 5. Functional organization and Method Learning

| Term | Meaning and boundary |
|---|---|
| Encoding Intelligence (E) | Capabilities associated with representation, numerical computation, approximation and candidate localization. Not restricted to passive vector storage. |
| Caller Intelligence (C) | Task interpretation, perspective selection, capability invocation, coverage, stopping and decision coordination. It need not be a centralized processor or fourth representation plane. |
| Multi-Plane Intelligence | Complementary computational or organizational views and capabilities. E, N and L need not execute in a fixed sequence. Organizational planes are not automatically identical to computational loci. |
| Calling Path | Scoped sequence or graph of capability invocations, including conditions, intermediate obligations, stopping and fallback. |
| Functional Division | Candidate distribution of responsibilities among intelligence loci. Primary responsibilities are neither exclusive nor permanent. |
| Functional Allocation | Assignment of execution responsibility to a capability or provider under a declared task contract. |
| Evidence Authority | Contract governing which evidence and qualifications can support acceptance. Execution delegation does not automatically change authority. |
| Dynamic Functional Redistribution | Controlled change of responsibility placement, potentially through specialization, shared methods, delegation or qualified approximation. Persistent changes require qualification. |
| Runtime Routing | Selection among available capabilities for a particular episode. Distinct from changing the persistent organization. |
| Organizational Plasticity | Capacity to revise the persistent organization of intelligence under changing evidence, costs and task distributions. |
| Method Object | Addressable, versioned reusable capability with interface, applicability, dependencies and qualification. |
| Computational Method Learning | Learning how to perform an operation. |
| Calling Method Learning | Learning which capabilities to invoke, their ordering, conditions and stopping rules. |
| Intelligence Organization Method Learning (IOML) | Learning how capabilities and responsibilities should be constituted, allocated, composed and evolved. Not merely parameter learning or runtime routing. |
| Bidirectional Distillation | Native-to-encoding approximation and encoding-to-native structural proposals. The two directions are not mathematical inverses and require independent qualification. |
| Native-to-Encoding Distillation | Learning a bounded surrogate from qualified native targets while retaining scope, residual and provenance information. |
| Encoding-to-Native Structural Distillation | Proposing native distinctions, relationships or methods from learned patterns or contextual outputs. Proposal is not native evidence or authority. |
| Base–Guest | Episode-relative transfer roles: Base supplies receiving context or reference interface; Guest contributes a candidate capability or organization. Neither role implies permanent rank or maturity. |
| Brain Unit (BU) | Candidate modular intelligence organization, potentially containing E, N, L, local callers and method resources. Not necessarily a separate model or machine. |
| Professional BU Ecology | Specialized units cooperating through qualified interfaces, calling and transfer. Its comparative value must include communication, duplication and lifecycle costs. |
| Hybrid Intelligence | Cooperation of learned representations, native structural capabilities and caller organization. No universal superiority or autonomous maturity is assumed. |

Sources: [CICWE-008](papers/CICWE-008-Encoding-Node-Link-Multi-Plane-Intelligence.md), [CICWE-012](papers/CICWE-012-Functional-Division-of-Encoding-Node-Link-and-Caller-Intelligence.md), [CICWE-013](papers/CICWE-013-Dynamic-Functional-Redistribution-and-Bidirectional-Distillation.md), [CICWE-014](papers/CICWE-014-Intelligence-Organization-Method-Learning-and-Growing-Hybrid-Intelligence.md), [SPEC-005](specs/SPEC-005-Perspective-Granularity-and-Multi-Plane-Calling.md), [SPEC-008](specs/SPEC-008-Functional-Allocation-and-Redistribution-Contract.md), [SPEC-010](specs/SPEC-010-Bidirectional-Distillation-and-Organization-Learning.md).

## 6. Evidence, coverage and research governance

| Term | Meaning and boundary |
|---|---|
| Task Contract | Declared goal, perspective, direction, tolerance, coverage, evidence requirements, budget and snapshot. |
| Caller Context | Task-bound interpretation and invocation information; identical words can require different operations in different contexts. |
| Evidence Lineage | Trace of observations, derivations, sources and dependencies. Repeated renderings of one root do not create independent observations. |
| Independent Qualification | Validation against applicable evidence and acceptance criteria independent of the proposal mechanism as required by the contract. Disjoint roots alone are insufficient to establish independence. |
| Explicit Leftover | Obligations or scope fragments not established at a decision boundary. Distinct from a measured residual. |
| Certified Exclusion | Exclusion supported by a sound rule and applicable evidence. Approximate ranking alone does not certify exclusion. |
| Coverage | Accounting of evaluated, certified excluded and unresolved portions of the declared task scope. |
| Decision Closure | Sufficient support for the declared decision. An existential success need not establish exhaustive factual coverage or global optimality. |
| Conformance | Satisfaction of a declared candidate interface or invariant on the tested scope. Not proof of comparative advantage. |
| Bottom-Up Fixture | Small executable synthetic example testing a narrow mechanism or contract. Not an integrated runtime or real-system benchmark. |
| Baseline | Competing method evaluated under matched information, task obligations and accounting. |
| Ablation | Controlled removal or alteration of a component or functional capability to investigate its contribution. |
| Falsification | Evidence challenging a claim under its declared assumptions. A negative benchmark may narrow a benefit claim without invalidating every interface contract. |
| Open Residual | Explicit unresolved research question or limitation, with a possible next investigation. |
| Relay | Incremental research contribution preserving evidence, scope, lineage and remaining uncertainty. |
| Collective Learning | Research organization in which independent contributions, including counterexamples, support subsequent investigation. |
| MVP | Minimum viable product or implementation profile; here a bounded engineering target, not a claim of deployed software. |

Sources: [SPEC-009](specs/SPEC-009-Caller-Context-Evidence-and-Explicit-Leftover.md), [Testable Hypotheses](research/TESTABLE-HYPOTHESES.md), [Open Residuals](research/OPEN-RESIDUALS-AND-RELAY.md), [MVP Validation Roadmap](research/MVP-VALIDATION-ROADMAP.md), [Relay Invitation](RELAY-INVITATION.md).

## 7. Critical distinctions for readers and implementers

| Do not conflate | Reason |
|---|---|
| Equal coordinates and equal identity | Distinct objects can collide in an encoding. |
| Geometric, semantic, evidential, operational and developmental equivalence | Each requires its own justification. |
| Symmetric distance and directional eligibility | Ordered substitution conditions can differ. |
| Role, perspective and refinement depth | Independent organization dimensions. |
| Active structure and qualified operation | Structural acceptance does not confer authority. |
| Unknown, false and execution failure | Missing information or a timeout is not a verified negative predicate. |
| Residual and leftover | Observed discrepancy versus unestablished obligation. |
| Execution allocation and evidence authority | Moving computation need not move acceptance rights. |
| Transfer and deployment | A proposed capability must qualify before use in a new scope. |
| Runtime adaptation and persistent evolution | Successful invocation alone does not authorize organizational change. |
| Parameter learning and IOML | Complementary learning objects, not mutually exclusive approaches. |
| Synthetic replay and empirical validation | Reproducible fixtures establish only their tested behavior. |

## 8. Notation and editorial conventions

- E, N, L and C denote Encoding, Node, Link and Caller intelligence loci respectively. Local symbols in individual papers retain their declared meanings.
- For a comparable scalar target, the SPEC-002 residual convention is `r = encoded_distance - native_target`. Some conceptual discussions may use the opposite sign. Producers must declare their convention; conversion is required before combining signed residuals. Incompatible quantities require typed discrepancies, not subtraction.
- SPEC-009 distinguishes eight leftover kinds: `unvisited`, `unavailable`, `insufficient_evidence`, `conflict`, `stale`, `out_of_scope`, `budget_exhausted`, and `deferred`.
- MUST, MUST NOT, SHOULD and MAY in the specifications describe candidate profile requirements, not verified properties of existing implementations.
- CICWE-SC-001 through CICWE-SC-016 identify structural claims; CE-01 through CE-16 identify corresponding evidence records. Their identifiers do not imply equal evidence strength.
- P0–P4 denote validation gates, not intelligence maturity scores. Formal Relay Piece numbers are assigned only when a contribution is registered.

## 9. Maintenance and scope

Definitions should evolve through explicit revisions when their operational meaning changes. Preserve upstream terminology and document adapters rather than silently redefining inherited concepts. Where a paper, diagram and specification differ, record the discrepancy and resolve it explicitly before release; this glossary does not silently amend the source documents.

For implementation requirements, consult the [specification index](CONTENTS.md). For research support and limits, consult the [evidence ledger](research/CLAIMS-AND-EVIDENCE.md) and [falsification register](research/FALSIFICATION-AND-FAILURE-MODES.md). Contributions that clarify a term, identify an inconsistency or supply a counterexample are welcome through the [Relay workspace](relay/README.md).
