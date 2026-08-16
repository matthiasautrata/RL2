# Themis-2 — Canonical ODRL Policy Architecture

An evaluator-independent architecture for representing, normalizing, reasoning over, and evaluating
ODRL 2.2 / RL2 policies. The primary deliverable is a canonical finite relational model. SQL tables,
a hypergraph view, Datalog facts, and evaluator inputs are projections of that one model rather than
independent semantic specifications.

## 1. Architectural thesis

```
              AUTHORING / INTERCHANGE
                      │
              ODRL 2.2 → validate → normalize
                      │
                      ▼
       CANONICAL RELATIONAL POLICY MODEL
       identity-bearing, atomic, finite, source-mapped
                      │
          ┌───────────┼────────────┬──────────────┐
          ▼           ▼            ▼              ▼
       SQL view   hypergraph    Datalog EDB   evaluator adapter
                                  + closure      (OVAL first)
                                                   │
                                                   ▼
                                          EVALUATION INSTANCE
                                        request + facts + history
                                                   │
                                                   ▼
                                  decision + provenance + derived state


               OFFLINE / OPTIONAL
                      │
                      ▼
                ASP / Clingo
       conflicts, alternatives, analysis
```

The architectural commitment is the canonical model, normalization contract, explicit entailment
profiles, source mapping, and conformance corpus. An evaluator is a replaceable consumer. A new
general-purpose evaluator is justified only if existing implementations cannot realize a required
semantic profile.

## 2. Four separate representations

**A. ODRL graph** — JSON-LD/RDF interchange, SHACL validation, profile processing.
Ends at normalization. No evaluator walks `rdflib` triples looking for `odrl:rightOperand`.

**B. Canonical relational** — The durable semantic policy model. It is a finite many-sorted
relational structure. At minimum:

| Relation family | Purpose |
|---|---|
| `Term` | IRIs and canonical literals, including datatype and language |
| `Policy` | Policy identity, kind, profile, conflict strategy, and revision |
| `Rule` | Permission, Prohibition, or Duty identity |
| `PolicyRule` | Identity-bearing attachment of a Rule to a Policy in a role |
| `ComponentUse` | Identity-bearing target, action, party, or other component occurrence |
| `ConstraintExpr` | Atomic or logical constraint-expression node |
| `ExprOperand` | Ordered logical-expression child |
| `AtomicConstraint` | Left operand, operator, right operand, datatype, and unit |
| `DutyLink` | Duty, consequence, remedy, and failure relationships |
| `HierarchyEdge` | Asserted action, class, purpose, or profile hierarchy edge |
| `MembershipEdge` | Asserted collection, group, or organization membership edge |
| `ProfileModule` | Versioned vocabulary, operator, resolution, and entailment contract |
| `SourceMap` | Canonical occurrence to source RDF terms and triples |
| `Annotation` | Retained non-operative RDF and profile metadata |

ODRL atomicization happens here. The canonical model is queryable, indexable, versionable, and
diffable, but storage technology is not part of its semantics.

`ComponentUse(use_id, rule_id, role_iri, value_id)` is the central hypergraph relation. Refinements
attach to `use_id`, not merely to `value_id`. This preserves two distinct occurrences with the same
value and prevents Datalog set semantics or relational keys from silently collapsing them. The same
identity-bearing pattern applies to `PolicyRule` and `DutyLink`.

**C. Evaluation AST** — Materialized once from the relational rows into a typed tree:
```
Permission { id, target, assignee, action, constraints: ConstraintExpr, duties }
ConstraintExpr = AtomicConstraint | And[] | Or[] | Xone[] | AndSequence[]
```
Evaluators consume this, not RDF.

**D. Evaluation instance** — Pure-function boundary:
```
EvaluationInstance { request, policy_ast, sotw, history, at_time,
                     policy_snapshot, sotw_snapshot, semantics_version }
```
`evaluate(Instance) → Result` with no database calls from inside the semantic kernel.

### 2.1 Completeness boundary

“Complete ODRL 2.2” has two levels:

1. complete representation of the ODRL 2.2 Information Model and Common Vocabulary; and
2. lossless accommodation of arbitrary profile terms and descriptive RDF.

The fixed relations cover the operative information model. `Annotation`, `ProfileModule`, and the
source graph sidecar provide the extension and round-trip boundary. A fixed closed SQL schema alone
cannot losslessly represent every future ODRL profile. Unsupported operative profile constructs must
fail with structured diagnostics; they must not survive only as annotations and then be ignored.

### 2.2 Identity contract

The model distinguishes:

1. **RDF identity** — an IRI or dataset-scoped blank node;
2. **authored ODRL identity** — including `uid`, which the standard JSON-LD context maps to `@id`;
3. **canonical identity** — deterministic and scoped to a module revision or snapshot;
4. **semantic occurrence identity** — rule attachment, component use, Duty link, or constraint use;
5. **operational identity** — request, event, evidence item, policy snapshot, and Duty occurrence.

Shared Duty identity is preserved: several Permissions referring to the same Duty refer to one Duty,
not copied obligations. Structurally identical blank nodes remain distinct. Policy IRI, policy
revision, and content digest are different identifiers. A Duty with the same IRI across two policy
revisions does not share fulfillment by default; an explicit migration/equivalence assertion is
required. `owl:sameAs` and other aliases affect identity only under a declared entailment profile.

Every generated identity and normalization step is recorded in `SourceMap` so that a canonical row,
derived fact, decision, or diagnostic can be traced to its source RDF.

### 2.3 Entailment contract

There is no ambient RDFS or OWL entailment. Compilation selects finite, versioned, digest-addressed
profile modules and materializes only their declared closure rules:

- **Actions:** `odrl:includedIn` is a transitive action-inclusion relation. `odrl:implies` is a
  distinct enabling-action relation, not another subsumption edge. Matching direction is explicit:
  a requested specialized action may match a rule stated for an included broader action.
- **Purpose:** ODRL provides the `purpose` left operand but no general purpose taxonomy. Resolution
  of the request value is separate from comparison. `eq` uses identity; `isA` or `isPartOf` consults
  only the selected finite profile knowledge base, such as a declared DPV version.
- **Parties and organizations:** `odrl:Party` is a role-capable entity, not an equality synonym for
  `schema:Organization`, `foaf:Organization`, or every organization instance. Assigning a Rule to
  an organization does not automatically assign it to all members.
- **Membership:** `odrl:partOf`, W3C ORG membership, collection membership, delegation, and
  profile-specific organizational roles remain distinct relations unless a profile declares an
  adapter. Direct asserted membership is the baseline. Transitive, role-based, or time-qualified
  membership is profile-gated.
- **Convenience properties:** compact Policy values, inheritance, `hasPolicy`, `assigneeOf`, and
  `assignerOf` are handled by named normalization/linking rules, not generic inference.

Closure relations retain their source module, version, and derivation. Missing or unmapped hierarchy
facts remain Unknown/Indeterminate where the selected semantics is three-valued; they do not silently
become negative facts.

## 3. State-of-the-world is a separate subsystem

The evaluator assumes two capabilities: complete applicable-policy retrieval, and
reliable SOTW prefetch. Federation, query planning, RDF stores, Iceberg, Postgres
belong upstream.

SOTW resolver supports two operations:
- **Fetch:** `party.industry`, `asset.owner`, `request.purpose`
- **Pushdown:** `count(events where …)`, `spatial_contains(…)`, `lineage_exists(…)`

Both resolve before semantic evaluation. Missing information is semantically
significant — `unresolved` must never silently become `false`.

Result algebra: `Satisfied | Unsatisfied | Indeterminate(reason)`.

## 4. Case history is evidence, not mutable policy state

Two fundamentally different things are persisted:

**Observations** (extensional facts — what happened):
```
ObservedAction { actor, action, asset, parameters, timestamp, evidence }
```

**Decisions** (intensional conclusions — what the evaluator concluded):
```
DecisionRecord { request, result, applicable_rules, provenance,
                 policy_snapshot, sotw_snapshot, semantics_version, evaluator_version }
```

An authorization decision ≠ performance of the authorized action.
Evaluating the same request twice must not affect `odrl:count`.

## 5. Duty state is derived, not stored

Policy space is immutable. History records performance. Therefore:
```
state(policy, history, at_time) → not_active | outstanding | fulfilled | violated
                                     + activated consequences
```

A duty with deadline 2026-08-31 transitions from `outstanding` to `violated` at
midnight with no event — if state were stored, schedulers would be needed. Derived
state solves this. Shared duty UID: one qualifying performance satisfies every rule
referencing that UID.

## 6. Three semantic operations

All three use the same primitives (target/party/action matching, constraint
evaluation, logical constraints). No three subtly different interpretations.

| Operation | Signature | Question |
|-----------|-----------|----------|
| `authorize` | `(policy, request, sotw, history, at_time) → Decision + Provenance` | May this action take place? |
| `state` | `(policy, history, sotw, at_time) → PolicyState + Provenance` | Which duties satisfied/violated? Active consequences? |
| `classify` | `(policy, observed_action, sotw) → Matches + Provenance` | Does this action fulfill duty D? Infringe prohibition P? |

## 7. Semantic kernel

Deliberately small. Every operation returns provenance with its result:
```
result, derivation = evaluate(...)   // not: result = evaluate(...); explanation = explain(result)
```

Core primitives:
```
match_target, match_party, match_action
evaluate_constraint, evaluate_constraint_expression
evaluate_permission, evaluate_prohibition, evaluate_duty
derive_duty_state, derive_prohibition_state
activate_consequence, activate_remedy
resolve_decision
```

## 8. Decision algebra

Return type:
`Deny | Permit(Duties) | AmbiguousPermit(Set<(PolicyId, Duties)>) | Indeterminate(Reasons)`.

Recommended rule: **Indeterminate is absorbing except where dominated by Deny.** A fired
prohibition is decisive regardless of unknowns elsewhere; otherwise an Indeterminate applicable
rule lifts to Indeterminate overall. This is the proposed RL2/Themis profile, not a claim that every
ODRL evaluator uses three-valued semantics. Write the complete truth table before implementing a
native kernel or an evaluator adapter.

## 9. Provenance must cover failure, not just success

The question compliance asks is *why was this denied?* — which usually means
absence of a successful derivation (no tree). Need first-class failure witnesses:

```
NotApplicable(rule22, TargetMismatch(asset41 ∉ collection7))
ConstraintFailed(c9, purpose=analytics ⊄ {research})
DutyOutstanding(d31, no qualifying performance before 2026-08-31)
```

Implication: evaluate candidate rules to completion (or short-circuit with recorded
reason). Decide before writing `match_target` — retrofitting is a rewrite.

## 10. Existing evaluators before a native kernel

The first evaluator target is **OVAL**, the evaluator in the DIPS ODRL Engine described by Salas et
al. Its Python functions and HTTP API accept ODRL policies plus a tabular State of the World and
support batch and streaming modes. It covers permissions, prohibitions, obligations, Duties,
consequences, remedies, logical constraints, counts, temporal comparisons, and IRI-valued terms.

OVAL is not treated as universal ODRL semantics. The published evaluator profile includes binary
truth, closed-world/prohibited-by-default monitoring, a unique-name assumption, no ontology
reasoning during evaluation, and reusable existential Duty fulfillment. Its incremental streaming
implementation also carries mutable summary state. These choices are legitimate for its profile but
differ from this document's three-valued immutable-snapshot contract. Knowledge-based and some set
operator support also remain outside the published implementation boundary.

Therefore the first integration is an adapter and correspondence suite:

```text
canonical relations + profile manifest + finite SOTW
    -> OVAL policy/SOTW input
    -> OVAL result
    -> canonical result envelope
```

Each conformance vector is classified as `exact`, `profile-configurable`, `unsupported`, or
`semantic-mismatch`. OVAL may be an executable oracle for the exact intersection, but neither OVAL
nor its simplified internal JSON becomes the canonical model. Its repository currently has no
published release. A repository review on 2026-08-16 found no visible license file; licensing must
be clarified before embedding, forking, or redistributing it.

The SolidLab ODRL Evaluator is a second useful oracle because it exposes a Compliance Report model
and makes different Duty and incomplete-information choices. FORCE and other implementations may be
added when they provide independent behavior for a required vector.

A native evaluator is deferred until the correspondence suite demonstrates a required semantic gap.
If needed, implementation choices remain replaceable:

| Consumer | Best role |
|---|---|
| Go interpreter | Small production kernel for the RL2/Themis-only semantic difference |
| Datalog (Nemo) | Closure, normalization, and an independent derived-envelope oracle |
| Prolog (SWI) | Goal/proof-oriented differential model |
| OVAL | First external evaluation target for its declared binary profile |
| SolidLab evaluator | External Compliance Report and incomplete-information comparison |

Recursive closure does exist before the small evaluation kernel: action inclusion, policy
inheritance, selected purpose/class hierarchies, and profile-gated membership may require fixpoint
materialization. Datalog is therefore useful even if no Datalog evaluator is built.

## 11. ASP / Clingo — analysis only

Not for request evaluation. ASP earns its keep when the question changes from
*what follows?* to *what possible consistent solutions exist?* (conflict analysis,
policy satisfiability, compliant alternative generation, obligation planning,
default reasoning). Same canonical policy model; analytical sibling, not evaluator rewrite.

## 12. SQL's role

Critical but not a peer semantic engine. Use for: policy retrieval, atomic storage,
candidate selection, SOTW/history retrieval, aggregates, reporting. Could an
evaluator compile to SQL? Yes — but that's a compiler project justified by bulk
evaluation workload, not the starting architecture.

## 13. Provenance model

Designed at the beginning, not added later:

```
Derivation
├── RuleApplicable(rule17)
│   ├── TargetMatched(…)
│   ├── ActionMatched(…)
│   └── ConstraintSatisfied(c4)
│       └── Fact(…)
├── DutySatisfied(d31)
│   └── ObservedAction(e71)
└── ConflictResolution(…)
```

Decision references the derivation root. Gives: decision, why, which policy,
which observations, which SOTW, which competing rules, which duties — without
reverse-engineering explanations after evaluation.

## 14. Roadmap (model and evidence first)

Take hard constructs one at a time: decide the semantic profile, define canonical relations, add
positive and negative projection vectors, add evaluation vectors, and run every available oracle.

| Phase | What | Exit condition |
|---|---|---|
| **1. Decision register** | Resolve identity, occurrence, entailment, missing-information, Duty reuse, and policy-version questions | Every choice has a named profile parameter or one canonical answer |
| **2. Canonical schema** | Specify relations, keys, bounds, source mapping, and profile extensions | SQL, hypergraph, and Datalog projections are information-equivalent |
| **3. ODRL projection** | RDF/JSON-LD validation, normalization, atomicization, inheritance, and diagnostics | Round-trip/source-map and rejection corpus passes |
| **4. Entailment modules** | Action, class, purpose, and membership closure with versions and digests | Closure corpus agrees across declarative and procedural implementations |
| **5. Evaluator adapters** | OVAL first, SolidLab second | Every hard vector is classified and reproducible |
| **6. Gap decision** | Determine whether required RL2 semantics remain unimplemented | Native evaluator is either justified by named gaps or explicitly deferred |
| **7. Native kernel, if justified** | Implement only the uncovered pure semantic kernel | Differential corpus, algebraic properties, replay, and provenance pass |
| **8. Analysis tools** | Policy comparison, conflict, and alternative generation | Added only for a concrete analytical use case |

Begin with 20–30 hard vectors covering shared Duty identity, qualified actions, `includedIn` versus
`implies`, purpose hierarchies, organization membership, missing facts, inheritance, remedies,
`count`, logical constraints, policy revisions, and provenance of failure.

## 15. Technology summary

| Layer | Default | Alternatives |
|-------|---------|-------------|
| ODRL handling | RDF/JSON-LD + validation | — |
| Semantic source of truth | Finite canonical relational model | — |
| Alternate views | Hypergraph + Datalog EDB | Canonical JSON |
| Policy storage | RDBMS | — |
| Evaluation representation | Typed AST | — |
| SOTW / history | Prefetched finite instance | Federated upstream |
| First evaluator | OVAL adapter under an explicit profile | SolidLab evaluator |
| Native evaluator | None until a named gap requires one | Go, Datalog, Prolog |
| Entailment and closure | Datalog or equivalent finite fixpoint | Procedural materialization |
| Independent assurance | Differential corpus + algebraic laws | SWI-Prolog or second Datalog engine |
| Conflict/alternative analysis | ASP/Clingo | SMT |
| Persistence / querying | SQL | — |
| Policy evolution | ODRL now | RL2 lowering later |

## 16. Datalog execution substrates

**Nemo** (Rust Datalog engine): conservative choice for deterministic closure, transformation, and
an independent derived-envelope oracle. It can consume canonical relations as EDB without owning
their persistence or becoming the semantic source of truth.

**Mnestic** (Cozo-derived database with Datalog): could collapse storage and closure execution. Its
bitemporality and provenance-semiring support are relevant to audit queries and derivation chains,
but create higher architectural coupling to a younger database. Treat it as an experiment, not as
the canonical-model definition.

Run the same projection and closure vectors through procedural code, Nemo, and Mnestic. Measure
semantic clarity, preservation of identity and provenance, retraction/replay behavior, and ease of
versioning—not raw throughput. The canonical model must remain portable across them.

## 17. Conformance artifacts

The specification is incomplete without machine-readable evidence. Each construct needs:

- accepted source RDF/JSON-LD and its canonical relations;
- rejected source input and a stable diagnostic;
- closure inputs and expected materialized relations;
- request, finite SOTW/history, evaluation configuration, and expected result envelope;
- source and derivation provenance;
- expected result from each applicable external evaluator; and
- the evaluator correspondence classification and semantic-profile identifier.

Structural validity, canonical projection, entailment, and evaluation are separate test layers. A
SHACL-valid policy is not thereby compilable or semantically supported. Likewise, agreement with one
external evaluator proves correspondence only for the declared intersection profile.

## 18. References

The references below are inputs to this architecture, not automatically normative authorities. W3C
Recommendations define ODRL 2.2 syntax and information-model vocabulary. Academic semantics and
software implementations define candidate interpretations that must be named when adopted.

### 18.1 Standards and community drafts

- W3C. [ODRL Information Model 2.2](https://www.w3.org/TR/odrl-model/), Recommendation,
  15 February 2018.
- W3C. [ODRL Vocabulary & Expression 2.2](https://www.w3.org/TR/odrl-vocab/), Recommendation,
  15 February 2018.
- W3C. [ODRL 2.2 ontology](https://www.w3.org/ns/odrl/2/ODRL22.ttl), Turtle serialization.
- W3C. [ODRL JSON-LD context](https://www.w3.org/ns/odrl.jsonld).
- W3C ODRL Community Group. [ODRL Formal Semantics](https://w3c.github.io/odrl/formal-semantics/),
  evolving editor's draft. It is informative and incomplete; adoption requires a pinned revision.
- W3C. [The Organization Ontology](https://www.w3.org/TR/vocab-org/), Recommendation,
  16 January 2014. Used only through an explicit membership adapter.
- W3C Data Privacy Vocabularies and Controls Community Group.
  [Data Privacy Vocabulary](https://w3c.github.io/dpv/). A candidate purpose/class knowledge base;
  every use must pin the profile and version.

### 18.2 Academic work

- Piero Andrea Bonatti, Nicoletta Fornara, and Andreas Harth.
  [“Towards a Formal Semantics of the Open Digital Rights Language (ODRL 2.2)”](https://ceur-ws.org/Vol-3977/OPAL2025-4.pdf).
  Joint Proceedings of the ESWC 2025 Workshops and Tutorials, CEUR-WS Vol. 3977, 2025. Provides a
  partial trace-oriented semantics and exposes ambiguities around Duty activation and fulfillment.
- Wout Slabbinck, Julián Andrés Rojas Meléndez, Beatriz Esteves, Pieter Colpaert, and Ruben Verborgh.
  [“Interoperable Interpretation and Evaluation of ODRL Policies”](https://doi.org/10.1007/978-3-031-94578-6_11).
  *The Semantic Web: ESWC 2025*, pp. 192–209, 2025. Defines a Compliance Report model, test cases,
  and the SolidLab evaluator.
- Jaime Osvaldo Salas, Paolo Pareti, Semih Yumuşak, Soulmaz Gheisari, Luis-Daniel Ibáñez, and
  George Konstantinidis.
  [“Evaluation and Comparison Semantics for ODRL”](https://arxiv.org/abs/2509.05139).
  IJCKG 2025, pp. 252–267. Defines query-answering semantics over a relational State of the World
  and policy comparison; it is the semantic basis for OVAL.
- Daham Mustafa, Diego Collarana, Yixin Peng, Rafiqul Haque, Christoph Lange-Bever, Christoph Quix,
  and Stephan Decker.
  [“Denotational Semantics for ODRL: Knowledge-Based Constraint Conflict Detection”](https://arxiv.org/abs/2602.19883),
  2026. Defines finite knowledge-base semantics for taxonomic, mereological, and nominal operators
  with a three-valued conflict verdict.
- Jaime Osvaldo Salas, Paolo Pareti, and George Konstantinidis.
  [“ODRL Policy Comparison Through Normalisation”](https://arxiv.org/abs/2603.12926), 2026.
  Provides semantics-preserving normalization algorithms and identifies exponential growth in the
  number of normalized attribute combinations.
- Daham M. Mustafa, Christoph Lange, Giancarlo Guizzardi, Diego Collarana, Christoph Quix, and
  Stephan Decker.
  [“What Does ODRL Mean? A Cross-Level Ontological Grounding of Permissions, Prohibitions, and Duties in UFO-L”](https://arxiv.org/abs/2606.24344),
  FOIS 2026. Separates evaluator verdicts from legal/normative positions, authority, and powers.
- Jaime Osvaldo Salas, Paolo Pareti, Adeel Aslam, Christopher Maidens, and George Konstantinidis.
  [“A Formally Grounded ODRL Evaluator: Implementation and Comparison”](https://arxiv.org/abs/2607.15987),
  2026. Specifies OVAL's static and streaming evaluation problems, algorithm, implementation, and
  comparison with other evaluators.

### 18.3 Software

- DIPS-Tools. [ODRL Engine / OVAL](https://github.com/DIPS-Tools/ODRL-Engine). Python evaluator,
  validator, generator, HTTP API, demonstrations, and evaluation corpus; associated archival record
  [Zenodo 10.5281/zenodo.21415300](https://doi.org/10.5281/zenodo.21415300). Adoption gate: obtain
  or verify a software license before embedding, forking, or redistribution.
- SolidLab Research. [ODRL Evaluator](https://github.com/SolidLabResearch/ODRL-Evaluator), MIT
  licensed; also published as the `odrl-evaluator` npm package. Produces Compliance Reports and
  supplies an independent semantic comparison target.
- Knowledge-Based Systems Group, TU Dresden. [Nemo](https://github.com/knowsys/nemo), a Datalog
  rule engine considered for closure, transformation, and differential derivation.
- [Mnestic](https://github.com/shuruheel/mnestic), a maintained CozoDB fork with Datalog,
  bitemporality, and provenance-semiring facilities; considered only as an experimental combined
  persistence/closure substrate.
- [SWI-Prolog](https://www.swi-prolog.org/), considered for an independent goal/proof-oriented
  semantic model.
- [Clingo](https://potassco.org/clingo/), considered for offline conflict, satisfiability, and
  alternative-generation analysis rather than request evaluation.
