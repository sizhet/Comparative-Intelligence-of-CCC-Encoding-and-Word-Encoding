# SPEC-001 — Generalized Encoding Object and Identity Model

## Comparative Intelligence of CCC Encoding and Word Encoding (CICWE)

**Authors:** Sizhe Tan & GPT-Obot  
**Version:** v0.1.0  
**Date:** 2026-12-04  
**Status:** Candidate normative specification; implementation and empirical validation pending  
**License:** Apache-2.0

## 1. Purpose and scope

This specification establishes a minimal interoperable identity and reference contract for Generalized Encoding Objects (GEOs). It operationalizes the candidate model in [CICWE-010](../papers/CICWE-010-Generalized-Encoding-Objects-and-Recursive-Node-Link-Intelligence.md) and the developmental commitments in [CICWE-009](../papers/CICWE-009-Space-Holder-First-and-In-Situ-Intelligence-Co-Growth.md).

A GEO is an identifiable computational subject that can expose native intelligence and optional encoded representations. Words, concepts, composite objects, reified links, methods and organized intelligence units can all participate. Registration is not evidence of correctness, metric comparability, or executable capability.

The keywords MUST, MUST NOT, SHOULD and MAY describe requirements of this candidate profile, not established properties of existing systems. This document does not redefine UTN (Universal Type and Name), Subject-SOS, CCC or their canonical schemas. An adapter to an existing UTN registry is preferred where available. The wire fields below are proposed CICWE integration fields, not a replacement UTN standard.

![Fig-001-CICWE-Research-Framework-and-Core-Principles.png](../figures/Fig-001-CICWE-Research-Framework-and-Core-Principles.png)

---

![Fig-002-Shared-Euclidean-Space-and-Distinct-Intelligence-Origins.png](../figures/Fig-002-Shared-Euclidean-Space-and-Distinct-Intelligence-Origins.png)

---

![Fig-009-Generalized-Encoding-Objects-and-Recursive-Node-Link-Roles.png](../figures/Fig-009-Generalized-Encoding-Objects-and-Recursive-Node-Link-Roles.png)

---

## 2. Architectural invariants

- **Identity–Encoding Decoupling:** identity MUST survive changes of coordinates, projection, dimension and representation version.
- **Representation–Intelligence Decoupling:** an encoding MUST NOT be treated as a complete native object or proof of capability.
- **Qualification Before Operational Authority:** registration MUST NOT confer authority to execute a qualified operation.
- **Explicit Residual:** missing, stale, contradictory and unresolved information MUST remain distinguishable from zero, false and verified negative results.
- **Recursive Addressability:** a composite or reified relationship MAY be addressed as a single object without mandatory expansion of its internal graph.
- **Versioned Evidence:** qualification MUST be scoped to relevant versions, task, perspective and evidence.

## 3. Logical record model

Following CICWE-010, the logical record is

$$G=(id,kind,v,I,N,L,E,D,Q,R).$$

The following table defines a candidate serialization profile. Arrays may be empty; empty arrays mean no entries are declared, not that the corresponding intelligence is absent in the world.

| Field | Type | Requirement | Meaning |
|---|---|---|---|
| id | opaque nonempty string | MUST | Stable registry identity |
| kind | registered string | MUST | Declared object family |
| version | positive integer | MUST | Immutable revision within this identity |
| status | enum | MUST | Structural lifecycle status |
| scope | nonempty string | MUST | Declared structural commitment |
| interfaces | array | MUST | Declared operation contracts |
| nodes | array of references | MUST | Native node resources |
| links | array of references | MUST | Native link resources |
| encodings | array | MUST | Optional representation records |
| dependencies | array | MUST | Typed versioned references |
| qualifications | array | MUST | Scoped qualification records |
| residuals | array | MUST | Explicit unresolved issues |
| utn_ref | string or null | MAY | External UTN identity reference |
| provenance | object | MUST | Origin and revision lineage |

Candidate kinds include `word`, `concept`, `composite`, `link`, `method`, and `intelligence_unit`. Implementations MAY register additional kinds. Unknown kinds MUST be rejected or handled as opaque records, never silently coerced to an existing kind. The kind vocabulary is illustrative and is not a Subject-SOS role taxonomy.

## 4. Identity, names and revisions

The registry MUST resolve an identity independently of any embedding index. Names and aliases are lookup aids; a name collision MUST return ambiguity rather than an arbitrary match. Distinct objects with identical vectors remain distinct. Multiple vectors for one object do not create multiple identities.

The pair `(id, version)` identifies an immutable revision. An update MUST produce a new revision and preserve provenance. An implementation MUST NOT reuse a retired identity for an unrelated subject. A change that violates the declared identity semantics (for example, replacing a method with an unrelated method) SHOULD create a new identity and a typed lineage reference rather than overwriting the old subject.

The registry MUST distinguish exact revision resolution from current revision resolution. A pinned historical reference remains resolvable if retained; it does not automatically authorize use as the current object. A merge MUST preserve original identities or explicit redirects with provenance and must not imply semantic equivalence without evidence. A split MUST preserve parent lineage and must not silently redirect all old references to one child.

The MVP uses opaque local identifiers. Namespace federation, alias reconciliation and canonical UTN mapping are deferred; an adapter MUST report unresolved mappings explicitly.

## 5. Representation records

An encoding record MUST identify its owner, source revision, perspective, encoding model/version, coordinate-space identifier, dimension, status and provenance. Coordinates MAY be absent. When present they MUST be finite numeric values of the declared dimension. A provisional vector MUST NOT enter a qualified-only index.

A geometric comparison is eligible only when both representations satisfy the requested space and version compatibility contract. A cross-space mapping requires a separate qualified mapping. Equal dimension is insufficient. The Euclidean distance is

$$d^E_p(a,b)=\|e_p(a)-e_p(b)\|_2.$$

It is not automatically a native CCC metric, a directional qualification, or a proof of identity. Native comparison and geometric comparison MUST have distinct operation identifiers. A scalar residual is permitted only when the two quantities are calibrated and comparable; otherwise a typed discrepancy MUST be retained.

An encoding may remain useful for approximate retrieval after a native update only under an explicit freshness policy. A stale encoding MUST NOT be presented as freshly qualified. The MVP conservatively invalidates qualifications that pin a changed source revision.

## 6. Native resources and typed references

A reference has `target_id`, `target_version` and `relation`. Candidate relations are `contains`, `references`, `depends_on`, `invokes`, `endpoint`, and `derived_from`. A reference MUST resolve to a registered revision or be explicitly unresolved. An unresolved reference MUST NOT authorize a dependent operation.

Containment describes ownership or composition; semantic reference does not imply ownership. Containment MUST be acyclic in the MVP. Semantic references MAY cycle. Invocation cycles MUST be bounded by a declared budget or a separately justified termination contract. Dependency cycles require a separately specified validation strategy; the MVP does not support them.

A link object MUST declare endpoint identities and relationship scope before it can be qualified for a relationship operation. Endpoint order MUST be preserved for directional operations. Reification is optional: transient links MAY remain computed relationships without separate GEO identity. Method objects MUST declare an invocation signature and preconditions before executable qualification. A method encoding MUST NOT be interpreted as executable code.

## 7. Lifecycle and qualification

```mermaid
flowchart TD
    H[Registered holder] --> C[Candidate revision]
    C --> V{Scoped qualification}
    V -->|Pass| Q[Qualified operation]
    V -->|Insufficient evidence| C
    Q -->|Dependency change| S[Stale qualification]
    S --> C
    H --> T[Retired identity]
    C --> T
```

Structural status is `holder`, `candidate`, `active`, or `retired`. Operational qualification is a separate record with status `candidate`, `qualified`, `stale`, `rejected`, or `revoked`. An active object may have no qualified operations. A holder may participate in explicitly exploratory operations but MUST NOT satisfy a qualified-only request.

A qualification MUST contain operation, task scope, perspective, owner revision, dependency revision pins, evidence references, validation policy identifier and status. A qualification MUST NOT be inferred from a confidence score alone. Evidence references MUST be resolvable and their provenance retained. Independent validation is required where the task contract demands it; a derived encoding and its source observation MUST NOT be counted as independent evidence merely because they occupy different planes.

A change to a relevant dependency MUST trigger invalidation or revalidation before further qualified use. Unrelated qualifications SHOULD remain valid where their dependency scope is demonstrably unaffected. Unknown impact MUST result in conservative suspension rather than silent continued authority.

## 8. Registry operations and response contracts

| Operation | Preconditions | Result |
|---|---|---|
| register | unique identity, declared kind and scope | holder or candidate revision |
| resolve | identity and optional revision | exact record, unknown, or ambiguity |
| add_encoding | owner revision and space contract | candidate representation |
| revise | expected current version, proposed delta | new candidate revision or conflict |
| qualify | evidence and dependency checks | scoped qualification or explicit rejection |
| invoke | task, perspective, version, budget, qualification policy | result, unknown, stale, or exhausted |
| retire | dependency impact reviewed | retired revision and retained lineage |

A request MUST specify the operation and relevant identity, task scope, perspective and version policy. Recursive requests MUST specify a resource bound. A response MUST distinguish successful computation from `unknown`, `ambiguous`, `stale`, `rejected`, `conflict`, and `budget_exhausted`. It MUST expose relevant evidence, coverage and residuals. Partial traversal MUST NOT be certified as exhaustive unless justified by the operation contract.

A revision transaction SHOULD stage a candidate delta, inspect affected dependencies, validate, then commit atomically or reject. Rollback MUST restore coherent references and qualification semantics; simply restoring old coordinates is insufficient. Concurrent updates MUST use an expected-version check or an equivalent conflict control mechanism.

## 9. Illustrative wire record

The following JSON is a proposed local profile example, not a validated production object. It deliberately has no encoding or qualified operation.

```json
{
  "id": "geo:alignment-001",
  "kind": "link",
  "version": 1,
  "status": "holder",
  "scope": "Candidate temperature measurement alignment",
  "interfaces": [],
  "nodes": [],
  "links": [],
  "encodings": [],
  "dependencies": [],
  "qualifications": [],
  "residuals": [
    {"code": "ENDPOINTS_UNRESOLVED", "status": "open"}
  ],
  "utn_ref": null,
  "provenance": {"origin": "illustrative-fixture", "parent": null}
}
```

The missing endpoints are permissible for registration of a holder but prohibit qualified relationship computation. This distinction is essential to Space Holder First.

## 10. Executable bottom-up conformance fixture

The following standard-library fixture exercises a narrow subset of the contract: stable identity, immutable revisions, geometry collisions, absent representations, scoped qualification and dependency freshness. It is not a complete registry, UTN adapter, CCC engine, evidence validator or concurrent transaction manager.

```python
from dataclasses import dataclass, replace
from math import dist

@dataclass(frozen=True)
class GEO:
    id: str
    version: int
    status: str
    vector: tuple | None = None

history = {}
current = {}

def register(obj):
    if obj.id in current or obj.version != 1:
        raise ValueError('identity conflict')
    history[obj.id, obj.version] = obj
    current[obj.id] = obj.version

def revise(key, expected, **delta):
    if current[key] != expected:
        raise ValueError('version conflict')
    if set(delta) - {'status', 'vector'}:
        raise ValueError('unsupported delta')
    obj = replace(history[key, expected], version=expected + 1, **delta)
    history[key, obj.version] = obj
    current[key] = obj.version
    return obj

def eligible(q, operation, scope, perspective):
    return (q['status'] == 'qualified'
            and q['operation'] == operation
            and q['scope'] == scope
            and q['perspective'] == perspective
            and bool(q['evidence'])
            and all(current.get(k) == v for k, v in q['pins'].items())
            and all(history[k, v].status == 'active'
                    for k, v in q['pins'].items()))

register(GEO('A', 1, 'active', (0., 0.)))
register(GEO('B', 1, 'active', (0., 0.)))
register(GEO('H', 1, 'holder'))
assert dist(history['A', 1].vector, history['B', 1].vector) == 0
assert history['A', 1].id != history['B', 1].id
assert history['H', 1].vector is None
q = dict(status='qualified', operation='compare', scope='lab',
         perspective='temperature', evidence=['synthetic-test'],
         pins={'A': 1, 'B': 1})
assert eligible(q, 'compare', 'lab', 'temperature')
assert not eligible(q, 'compare', 'field', 'temperature')
assert not eligible(dict(q, pins={'H': 1}), 'compare', 'lab', 'temperature')
revise('A', 1, vector=(1., 0.))
assert history['A', 1].vector == (0., 0.)
assert current['A'] == 2 and history['A', 2].id == 'A'
assert not eligible(q, 'compare', 'lab', 'temperature')
try:
    revise('A', 1, vector=(2., 0.))
except ValueError:
    pass
else:
    raise AssertionError('stale update accepted')
print('Fixture passed')
```

The synthetic evidence label only exercises presence checking. It does not establish actual evidential validity. The fixture uses a single implicit coordinate space and does not test cross-space compatibility.

## 11. Conformance matrix

| ID | Required test | Expected outcome |
|---|---|---|
| GEO-01 | Register distinct IDs with identical vectors | Both remain distinct |
| GEO-02 | Change encoding | Identity preserved; revision recorded |
| GEO-03 | Register holder without coordinates | Accepted; no fabricated vector |
| GEO-04 | Invoke holder under qualified-only policy | Denied or unknown |
| GEO-05 | Compare incompatible spaces | Rejected or explicit unknown |
| GEO-06 | Resolve ambiguous alias | Ambiguity returned |
| GEO-07 | Update with stale expected revision | Conflict; no mutation |
| GEO-08 | Change pinned dependency | Qualification stale or revalidated |
| GEO-09 | Change demonstrably unrelated dependency | Unaffected qualification retained |
| GEO-10 | Create containment cycle | Rejected |
| GEO-11 | Traverse cyclic references within budget | Terminates with coverage status |
| GEO-12 | Reify directional link | Endpoint order and scope retained |
| GEO-13 | Merge or split identities | Explicit lineage; no silent equivalence |
| GEO-14 | Roll back accepted delta | Coherent references and qualification restored |
| GEO-15 | Attempt qualification without evidence | Rejected or candidate only |
| GEO-16 | Retrieve method by geometric similarity | Candidate only; applicability checked natively |

Full profile conformance requires all applicable tests, with explicit declarations for unsupported optional capabilities. Passing the small fixture does not constitute full profile conformance.

## 12. MVP implementation order and open residuals

1. Implement an immutable local registry, exact revision lookup and holder registration.
2. Add optional representation records, typed references and separate scoped qualifications.
3. Add dependency-scoped invalidation, bounded traversal and transaction tests.
4. Integrate native CCC/Node/Link adapters and compare against a flat typed registry and conventional property graph under equal task and evidence requirements.

Open residuals include canonical UTN integration, identity equivalence across federated registries, schema migration, dependency granularity, concurrent evolution, safe merge and split, evidence independence, cross-space calibration, and cost of retaining historical revisions. These are research and implementation questions, not resolved claims. Future specifications should refine the interfaces without breaking identity semantics or silently changing the qualification contract.

## 13. Related CICWE papers

- [CICWE-001 — Introduction and Research Framework](../papers/CICWE-001-Introduction-and-Research-Framework.md)
- [CICWE-005 — CCC Encoding and Per-Node Intelligence](../papers/CICWE-005-CCC-Encoding-and-Per-Node-Intelligence.md)
- [CICWE-007 — Native Link Intelligence and Metric Alignment](../papers/CICWE-007-Native-Link-Intelligence-and-Metric-Alignment.md)
- [CICWE-008 — Encoding–Node–Link Multi-Plane Intelligence](../papers/CICWE-008-Encoding-Node-Link-Multi-Plane-Intelligence.md)
- [CICWE-012 — Functional Division](../papers/CICWE-012-Functional-Division-of-Encoding-Node-Link-and-Caller-Intelligence.md)
- [CICWE-014 — Intelligence Organization Method Learning](../papers/CICWE-014-Intelligence-Organization-Method-Learning-and-Growing-Hybrid-Intelligence.md)

**Conformance before runtime. Identity before encoding. Qualification before authority.**
