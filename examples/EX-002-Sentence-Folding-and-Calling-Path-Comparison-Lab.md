# EX-002 — Sentence Folding and Calling Path Comparison Lab

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Executable synthetic laboratory; empirical research validation pending  
**License:** Apache-2.0

## 1. Laboratory objective

This Bottom-Up laboratory compares sentence-level relational realization with explicit Node–Link Calling Paths. It follows [EX-001](EX-001-Shared-Space-Word-Concept-and-CCC-Encoding-Lab.md), moving from shared numerical geometry to the organization of intelligence that interprets and acts on language.

[CICWE-003](../papers/CICWE-003-LLM-Word-Encoding-and-Distributed-Transformation-Intelligence.md) describes Distributed Transformation Intelligence (DTI), while [CICWE-004](../papers/CICWE-004-Word-Nodes-Connection-Folding-and-Language-Mediated-Intelligence.md) distinguishes explicit connections, implicit relational dispositions and contextual reconstruction. This laboratory operationalizes a small subset of those distinctions. It asks whether the same lexical inventory can support different directed relations, whether a compact sentence representation preserves the information needed for a particular operation, and whether a reconstructed relation can become an evidence-bearing structural operation.

Sentence Folding is used here as an experimental specialization of Connection Folding, not as a claim that a Transformer literally folds a sentence graph into a vector. The experiment uses an order-insensitive numerical representation and a hand-written contextual interpreter. Neither is a trained language model. The purpose is to isolate interface boundaries before undertaking model-specific experiments.

## 2. Research questions and prerequisites

Read [SPEC-001](../specs/SPEC-001-Generalized-Encoding-Object-and-Identity-Model.md), [SPEC-004](../specs/SPEC-004-Native-Link-Intelligence-and-Directional-Alignment.md), [SPEC-005](../specs/SPEC-005-Perspective-Granularity-and-Multi-Plane-Calling.md), [SPEC-008](../specs/SPEC-008-Functional-Allocation-and-Redistribution-Contract.md) and [SPEC-009](../specs/SPEC-009-Caller-Context-Evidence-and-Explicit-Leftover.md).

| ID | Question | Observable criterion |
|---|---|---|
| H1 | Can distinct directed sentences collide in a compact representation? | Reversed sentences have identical pooled coordinates. |
| H2 | Can contextual transformation recover the direction in a controlled grammar? | Ordered interpretation distinguishes the two requests. |
| H3 | Does correct interpretation establish operational compatibility? | A correctly parsed request can fail a native check. |
| H4 | Does a successful response identify its evidence source? | A prediction and a qualified result can agree while carrying different authority. |
| H5 | Can a hybrid caller preserve unknowns? | Missing native evidence produces an explicit leftover. |
| H6 | Can a successful Calling Path become a reusable method candidate? | A trace-derived template is evaluated on separate episodes and remains scoped. |

These are constructive checks, not claims about statistical generalization or the superiority of one intelligence architecture.

## 3. Experimental world and task contract

Use the same simplified electrical-module domain as EX-001. The synthetic registry contains A (24 V, 5 A), D (24 V, 8 A), B (12 V, 8 A) and E (unknown voltage, 8 A). Each field has a synthetic observation identifier. All records are pinned to snapshot `lab-v1`.

The controlled sentence `D replaces A` means that D is the proposed replacement and A is the reference requirement. The direction is candidate-to-reference. A replacement must have equal voltage and at least the reference current capacity. This is an intentionally incomplete engineering model; it does not authorize real electrical substitution.

| Sentence | Candidate | Reference | Expected native result |
|---|---|---|---|
| D replaces A | D | A | pass |
| A replaces D | A | D | fail: capacity |
| B replaces A | B | A | fail: voltage |
| E replaces A | E | A | unresolved: voltage |
| D does not replace A | D | A | false under the toy predicate |

The last sentence is a proposition with negative polarity, not an instruction to perform a replacement. The caller evaluates the proposition by negating a determinate positive compatibility result. Unknown remains unknown. The grammar does not cover natural-language modality, temporal conditions, quotations, nested negation or pronoun resolution.

The task contract pins the perspective `dc-compatibility-v1`, snapshot, direction, operation, polarity and mandatory obligations. The caller must distinguish interpretation success from native qualification. An unsupported sentence is not a false proposition; it is an unresolved interpretation obligation.

## 4. Sentence folding and contextual realization

### 4.1 Geometric folding

Let each lexical form have a fixed two-dimensional vector $e(w)$. Define the intentionally lossy sentence representation

$$f(s)=\frac{1}{|s|}\sum_{w\in s}e(w).$$

Because addition is commutative, the sentences `D replaces A` and `A replaces D` have exactly the same representation. Their directed native compatibility results differ. No deterministic function receiving only this pooled vector can return both correct answers for this pair under the same task contract.

This is a counterexample for this particular pooling operation, not a theorem about contextual embeddings in general. A position-sensitive representation can distinguish the sentences. The laboratory therefore separates geometric folding from contextual realization rather than treating all numerical representations as order-insensitive.

### 4.2 Contextual transformation

The contextual interpreter reads the ordered sentence and produces a typed relation proposal `(candidate, reference, predicate, polarity)`. It uses a small shared grammar rather than storing one complete sentence-to-relation entry for each possible pair. This illustrates reusable transformation behavior but does not demonstrate learned parametric folding. Real parametric folding requires trained models and controlled interventions.

The interpreter does not inspect the native voltage or capacity registry. Its success establishes a syntactic interpretation in the controlled grammar, not a compatibility decision. Conversely, a native relation evaluator cannot decide which direction a caller intended unless it receives a sufficiently specified request.

### 4.3 Connection-level residuals

Following CICWE-004, record separate identity, relation-type, metric, scope and evidence discrepancies. For the reversed pair, a pooled representation cannot recover ordered endpoint roles without additional information. A contextual proposal can recover those roles but still lack native evidence. Metric discrepancy is not applicable to the categorical compatibility predicate; do not manufacture a Euclidean residual for it.

A zero distance between sentences therefore does not imply a zero connection-level residual. Nor does correct contextual reconstruction imply recovery of an original observation or training record.

## 5. Calling Path comparison

Compare three primary routes and two controls.

| Route | Input | Operations | Authority boundary |
|---|---|---|---|
| Pooled lookup | Sentence vector | pool → lookup | Approximate prediction only |
| Contextual proposal | Ordered sentence | interpret → propose relation | Interpretation only |
| Native-only | Typed task | resolve → voltage → capacity → integrate | Scoped native evidence |
| Hybrid | Sentence | interpret → native calls → integrate | Same native contract |
| Exhaustive native | Typed task | evaluate both checks regardless of early failure | Reference control |

The native-only route receives a typed task, so its operation count excludes language interpretation. A fair end-to-end comparison must charge for the external production of that task. The fixture reports trace lengths only as logical operation counts, not measured latency or compute cost.

The selective native route uses three-valued conjunction. A reliable false voltage check permits decision closure without computing capacity. The unvisited capacity obligation remains visible as a factual leftover. If voltage is unknown, capacity must still be evaluated because a false capacity result could settle the conjunction. If both checks are true, the positive predicate passes. Negative polarity reverses only a determinate predicate result.

The explicit path is a trace of actual fixture operations. It is not a model's hidden chain of thought, an attention graph or a claim about the internal causal path of a neural network.

## 6. Executable laboratory

Save the following block as `ex002.py` and run `python3 ex002.py`. Python 3.9 or later and the standard library are sufficient. The data and all observations are synthetic.

```python
from dataclasses import dataclass
from collections import Counter
from fractions import Fraction

VECTORS = {'A': (0, 2), 'D': (2, 0), 'B': (1, 1),
           'E': (3, 1), 'replaces': (1, 0),
           'does': (0, 1), 'not': (-1, 0), 'replace': (1, 0)}
WORLD = {'A': (24, 5), 'D': (24, 8), 'B': (12, 8),
         'E': (None, 8)}
SNAPSHOT = 'lab-v1'

@dataclass(frozen=True)
class Task:
    candidate: str
    reference: str
    negative: bool = False
    snapshot: str = SNAPSHOT
    perspective: str = 'dc-compatibility-v1'


def pool(sentence):
    words = sentence.split()
    return tuple(Fraction(sum(VECTORS[w][i] for w in words),
                          len(words)) for i in range(2))


def interpret(sentence):
    w = sentence.split()
    if len(w) == 3 and w[1] == 'replaces':
        a, b, neg = w[0], w[2], False
    elif len(w) == 5 and w[1:4] == ['does', 'not', 'replace']:
        a, b, neg = w[0], w[4], True
    else:
        return None
    if a not in WORLD or b not in WORLD:
        return None
    return Task(a, b, neg)


def native(task, exhaustive=False):
    trace, evidence, leftover = ['resolve'], [], []
    if (task.snapshot != SNAPSHOT or
            task.perspective != 'dc-compatibility-v1' or
            task.candidate not in WORLD or task.reference not in WORLD):
        return dict(result=None, trace=trace, evidence=[],
                    leftover=['task_contract'], authority='none')
    a, b = WORLD[task.candidate], WORLD[task.reference]
    checks = []
    for i, field in enumerate(('voltage', 'capacity')):
        if False in checks and not exhaustive:
            leftover.append((field, 'unvisited'))
            continue
        trace.append(field)
        if a[i] is None or b[i] is None:
            checks.append(None)
            leftover.append((field, 'insufficient_evidence'))
        else:
            checks.append(a[i] == b[i] if i == 0 else a[i] >= b[i])
            evidence.extend((f'{SNAPSHOT}:{task.candidate}:{field}',
                             f'{SNAPSHOT}:{task.reference}:{field}'))
    result = False if False in checks else (None if None in checks else True)
    if task.negative and result is not None:
        result = not result
    trace.append('integrate')
    return dict(result=result, trace=trace, evidence=sorted(set(evidence)),
                leftover=leftover,
                authority='native-scoped' if result is not None else 'none')


def hybrid(sentence, exhaustive=False):
    task = interpret(sentence)
    if task is None:
        return dict(result=None, trace=['interpret'], evidence=[],
                    leftover=['interpretation'], authority='none')
    out = native(task, exhaustive)
    out['trace'].insert(0, 'interpret')
    return out

# One memorized prediction, deliberately without native evidence.
lookup = {pool('D replaces A'): True}

def pooled_predict(sentence):
    return dict(result=lookup.get(pool(sentence)), evidence=[],
                authority='approximate-only', trace=['pool', 'lookup'])

sentences = ['D replaces A', 'A replaces D', 'B replaces A',
             'E replaces A', 'D does not replace A']
expected = [True, False, False, None, False]
assert Counter(sentences[0].split()) == Counter(sentences[1].split())
assert pool(sentences[0]) == pool(sentences[1])
assert interpret(sentences[0]) != interpret(sentences[1])
assert pooled_predict(sentences[0])['result'] == pooled_predict(sentences[1])['result']
assert pooled_predict(sentences[0])['authority'] != hybrid(sentences[0])['authority']
assert pooled_predict(sentences[0])['evidence'] == []
assert [hybrid(s)['result'] for s in sentences] == expected
assert [hybrid(s, True)['result'] for s in sentences] == expected
assert ('capacity', 'unvisited') in hybrid(sentences[2])['leftover']
assert 'capacity' not in hybrid(sentences[2])['trace']
assert 'capacity' in hybrid(sentences[2], True)['trace']
assert ('voltage', 'insufficient_evidence') in hybrid(sentences[3])['leftover']
assert hybrid('E does not replace A')['result'] is None
assert hybrid('A may replace D')['leftover'] == ['interpretation']
assert native(Task('D', 'A', snapshot='old'))['result'] is None
assert native(Task('D', 'A', perspective='other'))['result'] is None

# Trace-derived candidate template: use selective evaluation for new pairs.
# Separate episodes are not independent physical observations or a statistical holdout.
for s in ('D replaces B', 'B replaces D', 'A replaces E'):
    assert hybrid(s)['result'] == hybrid(s, True)['result']

for s in sentences:
    out = hybrid(s)
    print(s, '|', out['result'], '|', ' -> '.join(out['trace']),
          '| leftover:', out['leftover'])
print('All laboratory checks passed.')
```

## 7. Expected observations and interpretation

| Sentence | Hybrid result | Native checks invoked | Explicit leftover |
|---|---|---:|---|
| D replaces A | True | 2 | None |
| A replaces D | False | 2 | None |
| B replaces A | False | 1 | Capacity unvisited |
| E replaces A | Unknown | 2 | Voltage evidence missing |
| D does not replace A | False | 2 | None |

The pooled lookup returns True for both reversed sentences. This demonstrates a collision-induced decision error, not a general failure of language models. The contextual interpreter distinguishes the two but produces no compatibility evidence. The hybrid route returns the same decisions as the exhaustive native route for these episodes while avoiding one native check on the voltage-failure episode. This saving follows from Boolean short-circuit semantics; it is not evidence that a novel learned method has been discovered.

The E episode demonstrates that absence of evidence is neither negative evidence nor a zero-valued distinction. The B episode demonstrates that decision closure is not factual completeness. The negative sentence demonstrates that polarity must be part of the task contract rather than an informal post-processing convention.

## 8. From sentence to Calling Path to method candidate

A reusable path template can be expressed as `interpret → resolve → check mandatory distinctions → integrate → report leftover`. Its method record should include a stable identity, version, input grammar, perspective, direction, qualification scope, dependencies, termination rule and evidence policy. A successful trace is an observation about one execution, not a qualified general method.

The fixture compares selective and exhaustive evaluation on three additional ordered pairs. These checks provide limited regression evidence for the template; the template itself is manually authored, not autonomously learned. To promote a learned method, separate proposal episodes from evaluation episodes, include counterexamples and unknowns, and test resource and coverage obligations. See [SPEC-010](../specs/SPEC-010-Bidirectional-Distillation-and-Organization-Learning.md).

A future LLM may propose a new interpretation, relation type or path. The proposal must remain distinguishable from native observations. If it proposes a persistent Link or revised Caller policy, apply [SPEC-007](../specs/SPEC-007-Residual-Localization-and-Reversible-Structural-Delta.md) before committing the change. A failed proposal can be archived as a residual rather than silently removed from the research record.

## 9. Extension experiments and evaluation

| Extension | Intervention | Measurement and falsification |
|---|---|---|
| E1 | Replace mean pooling with position-sensitive encoding | Measure reversed-pair discrimination; successful discrimination refutes a claim that this collision is unavoidable. |
| E2 | Use a frozen trained language model with declared tokenizer and extraction layer | Measure role, relation and polarity accuracy on held-out paraphrases; compare to lexical and grammar baselines. |
| E3 | Vary context, ambiguity and negation | Measure interpretation errors and abstention; do not count unsupported grammar as native incompatibility. |
| E4 | Remove or stale native evidence | Measure unsupported acceptance, lineage retention and leftover coverage. |
| E5 | Compare fixed and adaptive check order | Measure native calls, latency and mandatory-obligation violations under identical workloads. |
| E6 | Learn path proposals from traces | Compare held-out performance to manually authored short-circuit and fixed hybrid policies; reject promotion on hard-constraint regression. |

For trained-model experiments, pin model revision, prompt, extraction policy, decoding settings and task distribution. Do not infer causal responsibility from attention weights alone. Record independent observations separately from model-generated summaries and shared evidence roots. Report interpretation accuracy, decision accuracy, abstention, false acceptance, coverage, cost and trace reproducibility separately. A method that improves average accuracy while hiding unknowns fails the relevant evidence contract.

## 10. Acceptance checklist and explicit residuals

The synthetic laboratory is accepted when reversed sentences collide under the declared pooling rule, ordered interpretation separates their roles, native and hybrid decisions match the reference cases, unknowns survive negation, short-circuiting preserves unvisited obligations, unsupported contexts remain unresolved, stale snapshots are rejected, and predictions are not promoted to native evidence authority.

Explicit residuals include real Transformer representation extraction, learned parametric folding, causal localization of distributed transformations, broad natural-language understanding, complete CCC and differential-tree computation, automatic Calling Path induction, independent empirical evidence and scalable performance evaluation. No claim of model superiority or autonomous organization learning follows from this fixture.

> Sentence geometry can compress distinctions. Contextual transformation can recover task-relevant roles. Native Calling Paths can establish scoped operational evidence. Learning how to combine these capabilities is an organizational research problem.
