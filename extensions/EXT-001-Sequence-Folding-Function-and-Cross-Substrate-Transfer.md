# EXT-001 — Sequence Folding Function and Cross-Substrate Transfer

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

*From Sequential Realization to Compact Callable Capability and Reversible Intelligence Transfer*

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Exploratory extension; specification-first research; empirical validation pending  
**License:** Apache-2.0

## Abstract

An intelligence system may realize a function through an explicit sequence of operations, a compact learned transformation, a shared executable method, or a combination of these mechanisms. This extension introduces Sequence Folding Function (SFF) as a comparative research construct for investigating the transformation of sequentially realized capability into a more compact callable realization. It extends Connection Folding from relational addressability to the organization of computational and calling paths. The central hypothesis is that a qualified function, rather than its original execution sequence, can serve as a unit of transfer across heterogeneous intelligence substrates. Such transfer may preserve selected operational behavior while losing intermediate distinctions, evidence lineage, or the ability to adapt individual steps. Consequently, functional equivalence must be scoped, tested, and distinguished from structural equivalence. A small executable experiment contrasts explicit execution, exact algebraic folding, and context-dependent reuse, including a counterexample in which an intermediate constraint invalidates an otherwise exact endpoint transformation. The extension proposes a research relay connecting SFF, distributed transformation intelligence, native CCC computation, bidirectional structural distillation, and intelligence organization method learning.

**Keywords:** Sequence Folding Function; Connection Folding; Calling Path; Cross-Substrate Transfer; Distributed Transformation Intelligence; CCC Encoding; Method Learning; Functional Redistribution; Explicit Leftover.

## 1. Motivation and research boundary

[CICWE-003](../papers/CICWE-003-LLM-Word-Encoding-and-Distributed-Transformation-Intelligence.md) treats LLM capability as distributed across representations and transformations rather than residing entirely in an embedding. [CICWE-004](../papers/CICWE-004-Word-Nodes-Connection-Folding-and-Language-Mediated-Intelligence.md) distinguishes geometric folding, parametric folding, and contextual realization. The present extension asks a complementary question: what happens when the object being compressed or reorganized is not a single relation, but a sequence of operations that realizes a function?

A native system might retrieve an object, resolve a perspective, align measurement units, evaluate directional constraints, and integrate evidence. A learned system might approximate part of the resulting behavior through a shared transformation. A compiler might fuse several exact operations into one kernel. A caller might encapsulate an established calling path behind a stable interface. These are different mechanisms, but they motivate a common comparative question about which capabilities and distinctions survive a change in realization.

> A sequence may cease to be individually visible at the invocation interface without ceasing to contribute to the realized function.

This proposition does not imply that every function has a shorter implementation, that every LLM response was learned from an explicit source sequence, or that a biological neural circuit literally implements a CCC structure. SFF is a proposed analytical umbrella, not a claim of priority over composition, compilation, program synthesis, skill learning, or model distillation.

## 2. Three meanings of sequence folding

| Folding family | Object being reorganized | Example | Principal residual |
|---|---|---|---|
| Representational | Ordered observations or symbols | Contextual sequence representation | Order or role distinctions may become inaccessible |
| Computational | Sequence of state transformations | Exact affine composition or learned surrogate | Intermediate states and side effects may be lost |
| Organizational | Sequence of capability invocations | Shared callable method replacing repeated dispatch | Internal evidence and failure boundaries may be hidden |

These families can interact but must not be conflated. A contextual sentence representation is not an executable program merely because it supports prediction. Encapsulating a calling path can reduce external dispatch without reducing the internal computational work. Exact operator fusion can reduce arithmetic without learning anything. A learned surrogate may reduce latency while introducing approximation error.

The appropriate unit of comparison is a declared capability under a declared task contract, not the apparent number of steps in a user-visible trace.

## 3. Candidate formalization

Let a source realization be a sequence of typed operations $P=(f_1,\ldots,f_n)$, acting on an initial state $x$ under context $c$. For pure, deterministic operations, the endpoint function is

$$F_P(x,c)=f_n\circ\cdots\circ f_1(x;c).$$

For effectful or conditional operations, the source realization also produces a trace, evidence references, effects, and a termination status. A candidate folded realization $G$ is evaluated under a contract

$$K=(X,C,Y,\epsilon,I,E,B,V),$$

where $X$ is the input domain, $C$ the admissible contexts, $Y$ the output semantics, $\epsilon$ the numerical tolerance where meaningful, $I$ the required intermediate invariants and effects, $E$ the evidence obligations, $B$ the resource bounds, and $V$ the dependency snapshot.

Endpoint agreement on $X$ and $C$ is necessary for a transfer claiming endpoint equivalence. It is insufficient for a transfer claiming full operational equivalence. A candidate must additionally satisfy every mandatory invariant and evidence obligation. Missing evidence remains unresolved; it is not a numerical zero.

For a finite qualification set $Q$, an illustrative residual profile is

$$R_K(P,G)=(r_{output},r_{invariant},r_{effect},r_{evidence},r_{coverage},r_{cost}).$$

Components may be Boolean, numerical, categorical, or unknown. No universal scalar aggregation is assumed. Hard obligations are checked before cost optimization. A finite qualification set establishes only its declared scope unless a sound proof or additional evidence supports broader generalization.

## 4. Folding, unfolding, and functional identity

The forward direction transforms a sequence into a candidate compact capability. The reverse direction may recover a usable explicit method, but it need not recover the original sequence. For example, the transformations $x\mapsto 2x\mapsto 2x+3$ and $x\mapsto x+1\mapsto 2(x+1)+1$ have identical endpoint functions and different intermediate states. No endpoint observation alone identifies which sequence was used.

Three reverse operations must therefore remain separate:

- **Trace retrieval:** recover a retained historical execution record.
- **Functional reconstruction:** synthesize a candidate sequence that realizes a specified function.
- **Mechanistic explanation:** establish how a particular implementation actually produces its result.

The second operation is not evidence for the first or third. A language model's explanation may provide a useful candidate reconstruction without being a faithful record of its internal computation. A native system should qualify the proposed method independently before promoting it to a Method Object.

## 5. Cross-substrate transfer

Here substrate means the realization medium of a capability: explicit native structures, numerical encodings, learned transformations, executable services, or biological systems considered as a research analogy. These are not necessarily separate physical devices.

| Source | Candidate destination | Transfer object | Required qualification |
|---|---|---|---|
| Native CCC / Node–Link | Numerical Encoding | Compatible scalar approximation | Perspective, residual, coverage |
| Explicit Calling Path | Shared executable method | Scoped sequence behavior | Preconditions, effects, lineage |
| Learned transformation | Native Method Object | Proposed explicit algorithm | Independent execution and counterexamples |
| Native method | Learned predictor | Input-output regularity | Held-out behavior and uncertainty |
| Biological skill | Digital control method | Hypothesized functional organization | Independent task and mechanistic tests |

Cross-substrate transfer does not require identical internal representations. It does require a qualified correspondence between interfaces and obligations. The Base–Guest roles of [CICWE-013](../papers/CICWE-013-Dynamic-Functional-Redistribution-and-Bidirectional-Distillation.md) are episode-relative. The source may provide supervision in one episode and receive a candidate structural improvement in another. Reverse transfer is not mathematical inversion.

A particularly useful research direction is to compare learned sequence compression with native method encapsulation. The former may generalize across contexts; the latter may preserve inspectable steps and evidence. Neither advantage is guaranteed. A hybrid may retain a fast candidate predictor alongside an explicit verification path.

## 6. Bottom-up executable fixture

Consider a synthetic two-step calibration method: multiply by two, then add three. Its exact folded endpoint is $2x+3$. In a second perspective, the intermediate value must not exceed 10. This models a declared intermediate constraint, not a real equipment safety procedure. The endpoint-only realization cannot establish that constraint simply by returning the correct endpoint.

The fixture below uses integer arithmetic, a finite declared domain, and a synthetic evidence policy. It compares a source trace, an endpoint-only fold, and a guarded fold that explicitly reconstructs the intermediate distinction. The guarded fold does not claim to have executed the original sequence.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Result:
    status: str
    value: int | None
    evidence: tuple[str, ...]
    leftover: tuple[str, ...] = ()

DOMAIN = tuple(range(9))

def source(x, guarded=False):
    if x not in DOMAIN:
        return Result('unresolved', None, (), ('out_of_scope',))
    intermediate = 2 * x
    evidence = ('multiply@1',)
    if guarded and intermediate > 10:
        return Result('fail', None, evidence + ('guard@1',))
    if guarded:
        evidence += ('guard@1',)
    return Result('pass', intermediate + 3, evidence + ('add@1',))

def folded(x, guarded=False):
    if x not in DOMAIN:
        return Result('unresolved', None, (), ('out_of_scope',))
    if guarded:
        return Result('unresolved', None, (), ('intermediate_guard',))
    return Result('pass', 2*x+3, ('affine_proof@1',))

def guarded_fold(x):
    if x not in DOMAIN:
        return Result('unresolved', None, (), ('out_of_scope',))
    # Explicitly reconstructed distinction, not historical trace.
    if 2*x > 10:
        return Result('fail', None, ('derived_guard@1',))
    return Result('pass', 2*x+3,
                  ('derived_guard@1', 'affine_proof@1'))

def outcome(r):
    return r.status, r.value

assert all(outcome(source(x)) == outcome(folded(x)) for x in DOMAIN)
assert all(outcome(source(x, True)) == outcome(guarded_fold(x))
           for x in DOMAIN)
assert source(6).value == folded(6).value == 15
assert source(6, True).status == 'fail'
assert folded(6, True).status == 'unresolved'
assert guarded_fold(6).status == 'fail'
assert source(5, True).status == 'pass'
assert guarded_fold(5).status == 'pass'
assert source(9).status == folded(9).status == 'unresolved'
assert guarded_fold(9).status == 'unresolved'
assert source(4).evidence != folded(4).evidence
assert 'intermediate_guard' in folded(4, True).leftover
assert all(2*x+3 == 2*(x+1)+1 for x in DOMAIN)
assert 2*4 != 4+1

# Runtime selection is not persistent redistribution.
def caller(x, guarded, revision):
    if revision != 1:
        return source(x, guarded), 'native_fallback'
    if guarded:
        return guarded_fold(x), 'guarded_fold'
    return folded(x), 'endpoint_fold'

assert caller(4, False, 1)[1] == 'endpoint_fold'
assert caller(4, True, 1)[1] == 'guarded_fold'
assert caller(4, True, 2)[1] == 'native_fallback'
assert outcome(caller(6, True, 2)[0]) == ('fail', None)
print('Endpoint agreement: 9/9')
print('Guarded agreement: 9/9')
print('Endpoint-only guarded coverage: 0/9')
print('Distinct source sequences: same endpoint, different intermediate')
print('Stale folded dependency: native fallback')
```

Python 3.10 or later is required. The fixture demonstrates exact endpoint composition and a manually supplied guard; it does not train a model or establish a performance improvement. The proof references are synthetic labels, not an implemented proof checker. Algebraic substitution establishes the endpoint identity in this pure arithmetic example. The guard is independently specified, and the finite-domain comparisons check its operational realization. A contract requiring the original historical trace would still reject the folded implementations as substitutes for trace retrieval.

## 7. Functional redistribution and organization learning

A qualified folded capability may be registered as a Method Object with stable identity, version, scope, input and output contracts, source dependencies, qualification evidence, fallback, and explicit residuals. Registration does not automatically change active allocation. Following [SPEC-008](../specs/SPEC-008-Functional-Allocation-and-Redistribution-Contract.md), execution binding and evidential authority are separate maps.

A candidate organizational loop is:

```text
Repeated native sequence or learned behavior
  -> identify a candidate transferable function
  -> declare the preservation contract
  -> construct a folded realization
  -> qualify against independent tasks and counterexamples
  -> propose a versioned allocation delta
  -> retain fallback and monitor residuals
  -> revise, specialize, defer, or recover
```

The first learning level concerns the computational method. The second concerns when and how to invoke it. The third concerns whether to encapsulate, specialize, replicate, redistribute, or retire it. The third level must account for migration, validation, maintenance, and recovery costs, not only execution latency. [CICWE-014](../papers/CICWE-014-Intelligence-Organization-Method-Learning-and-Growing-Hybrid-Intelligence.md) provides the broader organization-learning framework.

A Space Holder may reserve a future folded capability before a qualified implementation exists. In-situ growth can then proceed asynchronously: the native method may mature first, a numerical approximation later, and the caller's selection policy later still. Qualification of one component does not imply qualification of its dependents. Changes require dependency-scoped invalidation and, where applicable, reversible structural deltas.

## 8. Biological and digital intelligence: a cautious relay

Repeated practice can lead to more fluent skilled behavior in animals and humans. This motivates investigating whether explicit or exploratory action sequences can become more compactly organized functional capabilities. The analogy is useful for research design but does not establish a particular neural encoding, circuit mechanism, or developmental ordering. Behavioral fluency alone cannot distinguish fewer computational steps from parallel execution, improved prediction, changed motor control, or more efficient retrieval.

The digital research opportunity is to test these alternatives in systems with instrumentable execution paths. A native CCC system can retain explicit distinctions and methods while learned representations supply proposals or approximations. Conversely, language-mediated intelligence can express candidate procedures for native execution. Language Scaling may expand the vocabulary of callable methods and their contracts, but adding names alone does not establish new qualified capability.

The cross-substrate hypothesis should be tested at the level of function, interface, learning conditions, and measurable outcomes, without requiring biological and digital mechanisms to be identical.

## 9. Competitive evaluation and falsification

| Baseline | Comparison purpose |
|---|---|
| Explicit sequential execution | Reference behavior, trace, and cost |
| Ordinary function composition / compiler fusion | Determine whether conventional optimization suffices |
| Memoization or lookup table | Separate reuse from learned generalization |
| Learned input-output surrogate | Measure approximation and held-out coverage |
| Fixed hybrid with native fallback | Isolate the benefit of adaptive organization |
| Context-aware rule engine | Compare against explicit conditional routing |

Candidate hypotheses:

1. Exact folding can preserve endpoint behavior while losing intermediate observability. Falsify a particular claimed equivalence by finding a mandatory intermediate obligation it violates.
2. Learned folding may reduce total task cost within a declared scope. Reject the advantage if matched baselines are cheaper after training, fallback, and maintenance costs are included.
3. Native qualification can reduce unsafe or unsupported transfer acceptance. Test against matched evidence and counterexamples; reject the claimed improvement if error rates do not improve.
4. Context-aware allocation may outperform a fixed folded realization across heterogeneous tasks. Reject the advantage if routing and maintenance overhead offset savings.
5. Reverse structural proposals may accelerate method discovery. Compare against target-only synthesis and human-authored methods using equal evidence and budgets.

Report endpoint accuracy, intermediate constraint violations, evidence completeness, abstention, coverage, cold and warm latency, total lifecycle cost, and rare-case outcomes separately. For learned variants, split data by object family or task family where leakage is plausible, and reserve an independent test set after qualification. Do not infer mechanistic equivalence from behavioral agreement.

## 10. Explicit residuals and relay invitation

The present extension leaves open the automatic identification of foldable subsequences, the discovery of required intermediate invariants, the learning of approximate realizations, and the construction of trustworthy reverse proposals. It does not implement a Transformer, CCC engine, full CDE transaction system, or biological model. The example is a deliberately small deterministic entry point. No empirical cross-substrate performance claim follows from it.

Suggested relays include [EX-002](../examples/EX-002-Sentence-Folding-and-Calling-Path-Comparison-Lab.md) for order-sensitive interpretation, [EX-006](../examples/EX-006-Cross-Domain-Control-Method-Transfer-Lab.md) for method correspondence, [EX-008](../examples/EX-008-Structural-Distillation-back-to-Encoding-Lab.md) for numerical supervision, and [EX-010](../examples/EX-010-Growing-Hybrid-Intelligence-and-Organization-Learning-Lab.md) for organizational qualification. [SPEC-010](../specs/SPEC-010-Bidirectional-Distillation-and-Organization-Learning.md) supplies the candidate transfer contract.

The next MVP should compare exact fusion, learned approximation, and native fallback on a common task family with explicit intermediate obligations. Preserve failed transfers and counterexamples as first-class research assets. A later relay may investigate whether the choice of folding mechanism itself can be learned.

## 11. Conclusion

Sequence Folding Function provides a candidate bridge between sequential execution, distributed learned transformations, explicit method encapsulation, and cross-substrate capability transfer. Its central value is not the assertion that shorter sequences are inherently more intelligent, but the opportunity to study which functional responsibilities can be reorganized without silently losing their necessary distinctions.

> Fold the realization where justified. Preserve the contract. Qualify the transferred function. Keep the untransferred intelligence explicit.

The longer-term research question is whether a growing hybrid intelligence system can learn not only sequences and their functions, but also when to fold, unfold, transfer, and reorganize those functions.
