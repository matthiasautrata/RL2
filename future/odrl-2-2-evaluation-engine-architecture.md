# ODRL 2.2 Evaluation Engine

## Architecture and Decision Proposal

**Status:** Proposed for team review<br>
**Audience:** Engineering, architecture, product, risk, and management<br>
**Scope:** A practical replacement for the existing Python/RDFLib evaluator, supporting a defined ODRL 2.2 profile<br>
**Decision horizon:** Commit now to the semantic boundaries and canonical tuple model; select the production evaluation engine after a bounded comparative prototype

---

## Relationship to Themis-2

This document supersedes [`themis-2.md`](themis-2.md) as the consolidated evaluator architecture. It preserves Themis-2's canonical relational model, identity and occurrence contracts, explicit finite entailment, pure evaluation-instance boundary, immutable evidence history, derived temporal state, and provenance requirements.

This remains non-normative implementation architecture. It does not redefine RL2. When RL2 is an input language, its validated `CompiledPolicyModule`, `Request`, immutable `WorldSnapshot`, `EvaluationConfiguration`, and `EvaluationResult` contracts remain authoritative; policy discovery, prefetch, history storage, transaction handling, and enforcement remain outside the pure semantic kernel.

Two conclusions have intentionally changed:

| Themis-2 position | Superseding position in this document | Reason |
|---|---|---|
| Every evaluator consumes one materialized typed AST | The canonical tuples are authoritative; an AST is an optional deterministic projection for engines that benefit from it | Datalog engines can evaluate the atomic relations directly, so requiring an AST would duplicate structure and compilation work |
| OVAL first; defer native evaluator work until a named correspondence gap exists | Use OVAL as semantic inspiration and a source of test cases—not as a code baseline, adapter target, or product alternative—while directly prototyping MnesticDB, Nemo, SWI-Prolog, and Go over the same tuples | The engine comparison now tests total implementation economy and the architectural value of a persistent Datalog substrate; inherited evaluator-specific assumptions must not shape the canonical model |
| `AmbiguousPermit` plus a proposed “Deny dominates unknown” rule | Final decisions are `Permit | Deny | NotApplicable | Indeterminate`; candidate alternatives remain attributed diagnostics, and enforcement defaults are separate | This matches the current RL2 result and conflict-resolution boundary and avoids collapsing genuine uncertainty into a semantic denial |

These are sequencing and representation-projection changes, not changes to ODRL meaning. Where this document has not yet selected an exact semantic profile—especially conflict defaults, missing-information propagation, and post-failure Duty behavior—the decision remains open and must be resolved in the conformance corpus before implementation.

---

## 1. Executive summary

The existing Python evaluator demonstrated that the overall product shape is viable:

```text
policy + request + state of the world + history
    -> evaluation
    -> decision + obligations + explanation
```

Its main limitation is not Python alone. The deeper problem is that RDFLib objects, RDF graph traversal, identity handling, world-state access, policy semantics, and decision control flow remain entangled during evaluation. Extending that structure to cover prohibitions, top-level duties, action refinements, consequences, remedies, shared duty identities, richer profiles, and temporal state would amplify the same failure mode in any implementation language.

The proposed architecture keeps the useful macro-shape and replaces the representation boundaries:

1. Validate and normalize ODRL input once.
2. Convert compact policies to an atomic, typed, identity-bearing canonical tuple model.
3. Prohibit blank nodes beyond normalization; every semantic object receives a stable IRI, while qualified uses of an object retain distinct occurrence identities.
4. Store policies, world facts, request facts, and history as distinct but compatible tuple families.
5. Resolve profile-specific `leftOperand` values through a versioned registry before evaluation.
6. Construct a finite, replayable evaluation instance from applicable policies, prefetched state-of-the-world facts, immutable observed actions, and an explicit evaluation time.
7. Evaluate that instance with an interchangeable engine adapter.
8. Persist observations and decisions, but derive duty and prohibition state from immutable evidence and time.
9. Produce provenance as the derivation itself, not as a narrative reconstructed afterward.

The primary architectural decision is therefore **the canonical tuple model and its contracts, not the evaluator technology**. Go, Nemo, MnesticDB, SWI-Prolog, and XSB can all consume projections of the same model. Datalog is appealing because the problem naturally becomes **tuples + rules -> answer tuples**; recursion is useful but is not the main justification.

The current evaluation ranking is:

1. **MnesticDB — highest architectural upside**, because persistent relations can also be the Datalog extensional database, potentially eliminating hydration and translation layers.
2. **Nemo — cleanest pure Datalog baseline**, with a strong declarative fit and clear storage/evaluation separation.
3. **SWI-Prolog — strongest Prolog candidate and a first-class product option**, not merely an oracle.
4. **Go — lowest runtime and operational risk**, at the cost of more hand-written semantic and provenance machinery.
5. **XSB — credible specialist Prolog/deductive-database alternative**, but with a less attractive general application ecosystem.

Clingo/ASP is intentionally outside that runtime ranking. It should be retained for offline conflict analysis, satisfiability, obligation planning, and generation of compliant alternatives—workloads in which search over alternatives is the point.

The recommendation is to commit to the architecture now and run a time-boxed vertical prototype over the same canonical tuples and conformance corpus. MnesticDB should receive the first prototype because it may remove an entire system boundary; Nemo is the clean Datalog comparator; SWI must remain a genuine production candidate; and Go supplies the conservative operational baseline.

---

## 2. Problem statement

The current evaluator supports a useful subset of ODRL but is reaching the point where incremental patching is no longer economical. The next implementation must support, within an explicitly versioned ODRL 2.2 profile:

- permissions and prohibitions;
- policy-level obligations and permission duties;
- action, asset-collection, and party-collection refinements;
- ordinary and logical constraints;
- consequences of failed duties;
- remedies for infringed prohibitions;
- identity-sensitive shared duties;
- profile-defined actions, operators, value domains, and left operands;
- temporal evaluation against case history;
- deterministic decisions with defensible provenance and replay.

The backing state-of-the-world data is larger than an evaluator should load wholesale. However, the agreed operating assumption is that upstream services can reliably select applicable policies and prefetch the SOTW facts or exact aggregate results required for a case. The runtime evaluator therefore operates over a finite case, not over the enterprise warehouse.

The design must be practical and economical. It must also avoid a plausible but silently wrong answer—especially a confident permit produced from missing data or ambiguous identity.

### 2.1 Goals

- Implement a defined ODRL 2.2 execution profile correctly and audibly.
- Make evaluator engines replaceable without changing policy meaning.
- Keep RDF/JSON-LD as an interchange concern rather than an execution data structure.
- Preserve semantic identity, source provenance, and temporal replay.
- Make common profile extensions declarative.
- Support exact historical and current evaluation from immutable evidence.
- Provide a conformance corpus that is more authoritative than any implementation.

### 2.2 Non-goals

- Supporting arbitrary ODRL found on the public web by best effort.
- Making RL2 a prerequisite for the ODRL 2.2 replacement.
- Loading the complete enterprise SOTW into the evaluator.
- Mutating policies or persistent duty-state rows during evaluation.
- Using ASP in the online authorization path.
- Treating a SHACL-valid RDF graph as proof that the policy has executable semantics.

---

## 3. Lessons from the Python/RDFLib implementation

The first implementation should be treated as empirical semantic knowledge, not as a failed experiment to discard. It contains use cases, interpretations, tests, and edge conditions that should seed the new conformance corpus.

The most important lesson is that **the original macro-architecture was largely right; the representation boundaries were wrong**.

| Existing tendency | Consequence | Replacement boundary |
|---|---|---|
| RDF triples remain live during evaluation | Semantic logic becomes graph traversal | RDF ends after validation and normalization |
| RDFLib nodes double as semantic identities | Blank nodes, equality, and reuse become ambiguous | Stable IRIs plus explicit `odrl:uid` and internal IDs |
| Policy structure is rediscovered on each evaluation | Repeated traversal and irregular control flow | Normalize once into typed relations |
| SOTW access is interwoven with evaluation | Evaluation becomes nondeterministic and difficult to replay | Resolve dependencies before evaluation |
| Duty and prohibition handling is embedded in rule traversal | Temporal and shared-identity semantics become fragile | Derive state over immutable observations and time |
| Explanations are assembled after the decision | Plausible narratives can diverge from computation | Provenance is emitted by each derivation step |
| Missing values collapse into ordinary falsehood | A missing fact can silently change a decision | Explicit `present | absent | unresolved` resolution |
| Weakly typed values and profile extensions spread special cases | Each new operand changes evaluator control flow | Typed left-operand and value-domain registry |

Rewriting the same structure in Go, Prolog, or Datalog would reproduce the same defects with different syntax. The architectural refactoring must therefore precede the engine decision.

---

## 4. Architectural principles

### 4.1 The canonical model is normative; engines are projections

The durable policy meaning lives in a versioned canonical tuple model. Every backend consumes an adapter projection of that model. An engine-specific representation is never the semantic authority.

### 4.2 Normalize once

Compact ODRL forms, inherited values, repeated properties, RDF lists, and blank nodes are removed or made explicit during normalization. Evaluation never performs RDF graph discovery.

### 4.3 Preserve identity explicitly

Internal storage identity, canonical semantic IRI, asserted `odrl:uid`, and source-document identity are distinct fields with distinct purposes.

### 4.4 Keep facts, interpretation, and outcomes separate

- **Observed actions** say what happened.
- **Policies** say what those actions mean in a policy context.
- **Derived state** interprets observations under a policy at a time.
- **Decisions** record what the evaluator concluded.

### 4.5 State is derived; history is persisted

Duty fulfillment, violation, consequences, prohibition infringement, and remedy satisfaction are temporal interpretations. They are not authoritative mutable rows.

### 4.6 Profiles declare dependencies

Every left operand declares its type, value domain, permitted operators, data dependencies, and resolver. Dynamic discovery of undeclared facts during evaluation is not allowed.

### 4.7 Entailment is explicit and bounded

No ambient RDFS or OWL entailment occurs inside evaluation. Action inclusion, value hierarchies, membership, aliases, and other closure relations are finite, versioned, profile-selected inputs with their own digests.

### 4.8 Missing is not false

Resolvers distinguish absence from failure to resolve. An unresolved value produces an explicit indeterminate result with diagnostics.

### 4.9 Provenance is computation

Each derived result carries the rule applications and facts that support it. The audit explanation is a rendering of the derivation graph.

### 4.10 Keep the runtime bounded

The evaluation instance is a finite, versioned snapshot. Expensive collection membership, hierarchy closure, counts, spatial calculations, and cross-case aggregates may be computed upstream and supplied as exact facts or results.

### 4.11 Fail closed on unsupported semantics

Unsupported ODRL or profile constructs are rejected with structured diagnostics during compilation. They are not ignored or approximated.

---

## 5. Target architecture

```mermaid
flowchart TD
    A["ODRL 2.2 JSON-LD or RDF"] --> B["Parse and structural validation"]
    B --> C["Profile-aware normalization and atomization"]
    C --> D["Canonical typed tuple model"]

    D --> P["Policy tuples"]
    D --> R["Resolver requirements"]

    Q["Evaluation request"] --> S["Case planner"]
    P --> S
    R --> S
    W["Authoritative SOTW systems"] --> T["Pinned prefetch and exact pushdowns"]
    S --> T
    H["Immutable case history"] --> I["Finite evaluation instance"]
    T --> I
    P --> I
    Q --> I

    I --> E["Interchangeable evaluator adapter"]
    E --> O["Decision tuples"]
    E --> DS["Derived duty and prohibition state"]
    E --> PR["Derivation provenance"]

    O --> H
    PR --> H
```

The normalizer and canonical tuple contract are shared. A backend may evaluate tuples directly, as Datalog naturally can, or materialize a small typed object/AST view when that is useful for Go or Prolog. That materialized view is a mechanical projection, not a second policy model.

---

## 6. Normalization and the atomic policy model

The W3C ODRL 2.2 Information Model defines Policies, Rules, Permissions, Prohibitions, Duties, Assets, Parties, Actions, Constraints, and Logical Constraints, and it explicitly accommodates non-graph implementations. Compact policies must be expanded into a normative atomic equivalent before execution. The canonical model should therefore follow ODRL's semantic classes at the right level without mechanically creating a table for every RDF class or property.

Normalization performs at least the following:

1. Parse RDF/JSON-LD and retain source locations.
2. Validate structural shape, cardinality, datatypes, and profile membership.
3. Expand compact policy forms into atomic rules.
4. Make inherited and implied policy values explicit where the supported profile requires it.
5. Normalize action, party, asset, and constraint references.
6. Assign a canonical IRI to every identity-bearing object.
7. Convert RDF lists and logical constraints to ordered, identity-bearing relations.
8. Canonicalize typed literals and units.
9. Validate semantic links, including referenced duties and supported consequence/remedy shapes.
10. Emit deterministic tuples, a canonical digest, structured diagnostics, and source-provenance mappings.

The result is not a generic RDF triple store. Relations are named for ODRL semantics rather than reduced to `subject, predicate, object`.

### 6.1 Representative canonical relations

```text
term(term_id, term_kind, lexical_form, datatype_term_id?, language?)

policy(policy_id, canonical_iri_term_id, policy_kind, authored_uid_term_id?,
       profile_id, revision_id, content_digest)
rule(rule_id, canonical_iri_term_id, rule_kind, authored_uid_term_id?)
policy_rule(policy_rule_id, policy_id, role_iri_term_id, rule_id, ordinal)

component_use(use_id, rule_id, role_iri_term_id, value_kind, value_id, ordinal)
use_refinement(use_id, constraint_or_logical_id, ordinal)
constraint_use(constraint_use_id, owner_kind, owner_id, role_iri_term_id,
               constraint_expr_id, ordinal)

duty_link(duty_link_id, parent_rule_id, relation_iri_term_id,
          duty_rule_id, ordinal)

constraint_expr(expr_id, canonical_iri_term_id, expression_kind)
expr_operand(expr_id, ordinal, operand_expr_id)
atomic_constraint(expr_id, left_operand_term_id, operator_term_id,
                  right_term_id, unit_term_id?, data_type_term_id?)

action(action_id, canonical_iri_term_id)
asset(asset_id, canonical_iri_term_id, source_iri_term_id?)
party(party_id, canonical_iri_term_id, source_iri_term_id?)

hierarchy_edge(edge_id, relation_iri_term_id, narrower_id, broader_id,
               profile_id, closure_version)
membership_edge(edge_id, relation_iri_term_id, member_id, collection_id,
                valid_from?, valid_to?, profile_id)

profile_module(profile_id, profile_iri_term_id, version, content_digest)
source_map(occurrence_kind, occurrence_id, source_graph_id,
           source_subject_id, source_predicate_id?, source_object_id?)
annotation(owner_kind, owner_id, predicate_term_id, object_term_id)
```

`Permission`, `Prohibition`, and `Duty` are values of `rule_kind`. `policy_rule`, `component_use`, `constraint_use`, and `duty_link` are identity-bearing attachments: the occurrence itself has meaning and provenance. Specialized relations such as `permission_duty`, `prohibition_remedy`, `duty_consequence`, or `rule_action` may be exposed as derived views, but they are not allowed to erase attachment identity.

`component_use` is the central hypergraph relation. Two action, target, or party-role occurrences may refer to the same vocabulary value while carrying different refinements or source provenance. A plain set-valued relation such as `rule_action(rule, action)` can collapse those distinct hyperedges under SQL or Datalog set semantics. `use_id` preserves the qualified occurrence.

### 6.2 Atomic does not mean structure-free

Atomization removes compact-syntax conveniences and ambiguous graph structure. It does not flatten away ordered logical constraints or lifecycle relationships. The canonical model retains:

- ordered operands for `andSequence`;
- the exact membership of `and`, `or`, and `xone` groups;
- action and collection refinements;
- shared duty references;
- consequence and remedy edges;
- source provenance for every emitted tuple.

Some engines can evaluate these relations directly. Other engines may materialize a small typed expression structure. Both are acceptable if the transformation is deterministic and tested once.

### 6.3 Completeness and round-trip boundary

The fixed operative relations cover the supported ODRL Information Model. Arbitrary profile terms and descriptive RDF require three additional mechanisms:

- `ProfileModule` defines the versioned operative vocabulary, operators, resolver contracts, and entailment rules;
- `Annotation` preserves non-operative RDF and profile metadata without allowing it to affect evaluation accidentally;
- the source graph sidecar plus `SourceMap` provides traceability and, where required, round-trip reconstruction.

An unsupported operative profile construct must fail compilation with a structured diagnostic. Preserving it only as an annotation and then ignoring it is not lossless support and is not allowed.

---

## 7. Identity and the no-blank-node boundary

No blank node may cross the normalization boundary.

Every normalized Policy, Rule, Duty, Constraint, Logical Constraint, Asset, Party, and Action receives a canonical IRI. A source blank node may be retained only as source metadata for diagnostics; it is never an executable identity.

### 7.1 Five identity layers

| Identity | Required | Purpose |
|---|---:|---|
| Source RDF identity | In source provenance | Distinguish authored IRIs and separate blank-node occurrences during normalization |
| Asserted `odrl:uid` | Where present or required by ODRL/profile | ODRL-level semantic reference and intentional sharing |
| Canonical semantic IRI | Always after normalization | Stable identity across tuple relations and engine projections |
| Semantic occurrence ID (`use_id`) | For qualified component uses | Preserve distinct target, action, and party-role occurrences that refer to the same value |
| Internal numeric or compact ID | Always in physical storage | Efficient joins, indexing, and runtime lookup |

These must not be collapsed into one field. In particular, `odrl:uid` is not universally present, some ODRL collection forms use `source` rather than `uid` as the relevant external identifier, and two structurally identical authored blank nodes remain distinct occurrences unless the source explicitly identifies them as the same object.

### 7.2 Minting unnamed identities

The minting scheme must be deterministic within a policy snapshot and collision-resistant across snapshots. A recommended form is:

```text
urn:odrl-eval:<policy-digest>:<entity-kind>:<canonical-occurrence-path>:<content-digest>
```

For example:

```text
_:b17
  -> urn:odrl-eval:sha256-abc123:duty:sha256-def456
```

The exact syntax is an implementation decision, but the following invariants are mandatory:

- the same canonical input and occurrence path yield the same IRI;
- semantically distinct objects never share an IRI accidentally;
- structurally identical but separately authored blank nodes remain distinct;
- source-document labels are not treated as globally stable;
- a policy snapshot and its normalized digest are recorded together;
- the mapping from source node to canonical IRI is preserved for diagnostics.

### 7.3 Shared duty identity

Duty identity can affect evaluation. If several permissions reference the same identified duty, one qualifying fulfillment may satisfy all of those references. The canonical model must therefore reference a single duty identity rather than copying duty content into each permission.

Policy IRI, policy revision, and canonical digest are also distinct. Shared-duty fulfillment does not carry across policy revisions by default; any continuity must be declared by an explicit migration or equivalence rule.

---

## 8. Canonical tuple families

The evaluator consumes four compatible tuple families.

### 8.1 Policy tuples

Normalized ODRL meaning: policies, rules, targets, parties, actions, constraints, logical constraints, duties, consequences, remedies, profiles, and value-domain metadata.

### 8.2 World tuples

Resolved SOTW facts and exact computed results for one pinned evaluation instance:

```text
operand_value(case_id, left_operand_id, typed_value_id)
membership(case_id, relation_id, member_id, collection_id)
aggregate_value(case_id, aggregate_key, typed_value_id)
predicate_result(case_id, predicate_key, truth_value)
resolution_status(case_id, requirement_id, present | absent | unresolved)
```

### 8.3 History tuples

Immutable observations and prior decisions, kept semantically distinct:

```text
observed_action(event_id, case_id, actor_id, action_id, asset_id?, occurred_at)
observed_attribute(event_id, attribute_id, typed_value_id)

decision(decision_id, case_id, request_id, decision_kind, decided_at,
         policy_snapshot_id, sotw_snapshot_id, semantics_version,
         evaluator_id, evaluator_version, derivation_id)
```

### 8.4 Request tuples

```text
request(request_id, case_id, evaluated_at)
request_party(request_id, role_id, party_id)
request_action(request_id, action_id)
request_asset(request_id, asset_id)
request_attribute(request_id, attribute_id, typed_value_id)
```

This design makes the engine interface conceptually simple:

```text
policy tuples
+ world tuples
+ history tuples
+ request tuples
+ semantic rules
-> answer tuples + derivation tuples
```

---

## 9. Left operands and profile extensibility

Profile-defined left operands are the principal executable extension boundary. New actions, purposes, industries, jurisdictions, asset types, and party types are often vocabulary or hierarchy extensions. A new left operand can instead introduce a new way of obtaining a comparison value.

The architecture separates four questions:

```text
left operand  = how is the left-side value obtained?
operator      = how are values compared?
right operand = what is the comparison target?
value domain  = what do the values mean and how are they related?
```

### 9.1 Semantic registry

```text
left_operand(
    iri,
    value_type,
    cardinality,
    value_domain_id?,
    missing_value_semantics,
    description,
    profile_id,
    profile_version
)

left_operand_operator(left_operand_iri, operator_iri)

value_domain(domain_id, value_type, hierarchy_relation_id?, version)
```

This registry belongs to the canonical semantic model.

### 9.2 Execution binding registry

```text
left_operand_binding(
    left_operand_iri,
    resolver_kind,
    dependency_spec,
    resolver_id,
    resolver_version,
    result_shape
)
```

Bindings belong to an execution environment and may differ by backend. For example:

```text
ex:riskRating
  -> request field in one deployment
  -> prefetched SOTW attribute in another
  -> registered aggregate query in a third
```

The canonical constraint is unchanged.

### 9.3 Three resolver levels

1. **Declarative lookup — preferred.** Read a request, SOTW, or history field and return a typed scalar or set.
2. **Declarative query or aggregate.** Execute an exact, registered query such as `count`, elapsed time, or organizational membership.
3. **Registered executable resolver — escape hatch.** Use versioned code for geospatial, business-calendar, or other specialized semantics.

Arbitrary callbacks are not the default extension mechanism. Most profile operands should require configuration, not evaluator changes.

### 9.4 Hierarchies are value-domain semantics

Purpose should not be special-cased in the evaluator. A generic value domain can declare a relation such as broader/narrower, containment, or organizational inclusion:

```text
operand_value(req1, ex:processingPurpose, ex:AcademicResearch)
broader(ex:AcademicResearch, ex:Research)
constraint(c1, ex:processingPurpose, ex:isA, ex:Research)
```

The same comparison machinery can serve purpose, industry, jurisdiction, and other profile vocabularies.

Hierarchy and membership semantics are never inferred from whatever ontology happens to be loaded. The selected profile supplies a finite, versioned, digest-addressed closure or an exact resolver. Action inclusion, purpose taxonomy, organization membership, delegation, aliases, and time-qualified membership remain separate relations unless the profile explicitly connects them.

The baseline entailment contract preserves the distinctions already established in Themis-2:

- `odrl:includedIn` is a transitive action-inclusion relation; `odrl:implies` is a distinct enabling-action relation and is not another subsumption edge;
- `purpose` resolution is separate from value comparison, and `eq` does not consult an undeclared taxonomy;
- `odrl:Party` is a role-capable entity, not an automatic synonym for every external person or organization class;
- `odrl:partOf`, collection membership, W3C ORG membership, delegation, role inheritance, and time-qualified membership remain distinct relations;
- policy inheritance, `hasPolicy`, `assigneeOf`, `assignerOf`, and compact policy values are handled by named projection rules rather than generic RDFS/OWL inference.

Every materialized closure edge retains its profile module, version, and derivation. An unmapped relation remains unknown or indeterminate under the selected three-valued profile; it does not silently become a negative fact.

---

## 10. SOTW planning and prefetch assumptions

This architecture assumes two upstream capabilities:

1. applicable policies can be selected correctly;
2. required SOTW facts and exact aggregate results can be prefetched reliably.

These assumptions remove the enterprise data volume from the evaluator-engine decision. They do not remove the need for a precise boundary contract.

### 10.1 Planner obligations

The case planner is derived mechanically from normalized rules and the left-operand registry. It declares:

- required request fields;
- required SOTW keys and collection memberships;
- exact aggregate or spatial queries;
- required history scope;
- completeness and freshness requirements;
- expected value type and cardinality for each result.

The evaluator never discovers a new database dependency while running.

### 10.2 Resolution algebra

Each requirement resolves to one of:

```text
present(value or values)
absent
unresolved(reason)
```

`absent` is an asserted result under the resolver's defined closure. `unresolved` means the evaluator lacks a trustworthy answer. Unresolved values propagate to an indeterminate constraint or decision according to the explicit result algebra; they never silently become `false`.

### 10.3 Exact pushdowns

Large history counts, spatial containment, and cross-case aggregates may remain in their authoritative stores. The prefetch layer returns an exact scalar, set, or predicate result with:

- query/resolver identity and version;
- input parameters;
- source snapshot or as-of time;
- result and datatype;
- resolution status;
- evidence reference sufficient for audit.

Sampling or best-effort approximation is not acceptable for normative evaluation.

---

## 11. The evaluation-instance boundary

An evaluation instance is the complete, finite, serialized input to an evaluator. It should be possible to move the bundle to an isolated environment and reproduce the same semantic result.

```text
EvaluationInstance {
    instance_id
    request_tuples
    policy_snapshot_id
    policy_digest
    policy_tuples
    profile_modules[]
    sotw_snapshot_id
    resolved_world_tuples
    observed_history_tuples
    evaluated_at
    semantics_version
    normalization_version
    resolver_versions[]
}
```

The engine contract is:

```text
evaluate(EvaluationInstance)
    -> EvaluationResult
```

```text
EvaluationResult {
    decision
    candidate_permissions[]
    matched_prohibitions[]
    prerequisite_duties[]
    derived_policy_state
    diagnostics[]
    derivation_graph
    engine_metadata
}
```

Evaluation does not mutate policies, observations, or derived state. The application may append the returned decision and derivation to case history transactionally after evaluation.

### 11.1 Result algebra

Themis-2's earlier `AmbiguousPermit` and “Deny dominates unknown” proposal is superseded. The evaluator distinguishes rule truth, final semantic verdict, and enforcement behavior:

```text
ConditionResult =
    Satisfied
  | Unsatisfied
  | Indeterminate(Causes)

Decision =
    Permit
  | Deny
  | NotApplicable
  | Indeterminate(Reasons)
```

Applicable rules, alternative candidate sets, prerequisite Duties, determining norms, and derivations are attributed fields of `EvaluationResult`; they do not create extra final-decision values. If competing or unknown candidates permit more than one reachable decision, the semantic result is `Indeterminate` with the alternatives preserved in diagnostics and provenance.

`NotApplicable` means that no rule contributes a decision under the selected policy universe. A configured `defaultDecision` may replace only `NotApplicable`; it never replaces `Indeterminate`. Likewise, a fail-closed enforcement point may map `Indeterminate` to denial, but that is an enforcement action rather than the evaluator's semantic verdict.

The complete truth table—including priority, prohibit/permit/invalid conflict strategies, unknown applicable rules, incomparable permission-duty sets, and default behavior—must be approved before implementation. Conflict behavior must never be inherited accidentally from rule order or engine defaults.

---

## 12. Immutable case history

The case history records evidence and decisions, not mutable policy truth.

### 12.1 Observed actions are extensional

An observed action records what happened in the world:

```text
party P performed action A
on asset X
with attributes V...
at time T
```

It does not authoritatively assert that the action fulfilled a duty or infringed a prohibition. Those are policy-relative classifications that may change when semantics or policy versions change.

### 12.2 Decisions are intensional

A decision records what an evaluator answered. It must not be treated as an observed use or performance. Otherwise repeated evaluation can incorrectly change `count` or other history-derived values.

Every persisted decision should carry at least:

- policy snapshot and canonical digest;
- SOTW snapshot or evidence bundle ID;
- semantics and profile versions;
- normalizer, resolver, and evaluator versions;
- evaluation time and decision time;
- request identity;
- derivation identity;
- input bundle hash.

### 12.3 Classification is derived or cached

The mapping `observed action E fulfills duty D` may be computed and cached, but it is not the authoritative event. Any cache must be keyed by policy snapshot, semantics version, and resolver context and must be safely discardable.

---

## 13. Derived duty and prohibition state over time

Duty and prohibition state is a function of policy, immutable observations, resolved context, and an explicit time:

```text
classify(policy, observed_action, sotw)
    -> matches[]

state(policy, observed_actions, sotw, at_time)
    -> derived policy state

authorize(policy, observed_actions, sotw, request, at_time)
    -> decision + derivation
```

The same constraint and action-refinement semantics are reused across these operations.

### 13.1 Why state must be derived

A deadline can move a duty from outstanding to failed or violated without a new event. Persisting a mutable enum would require a scheduler to update rows at every deadline and would introduce race, outage, and audit-reconstruction risks. Derivation makes historical evaluation the same operation with a different `at_time`.

### 13.2 Structural state, not a single enum

A richer representation is required:

```text
DutyEvaluation {
    duty_id
    activation_state
    satisfaction_state
    satisfying_event_ids[]
    failure_time?
    triggered_consequence_ids[]
    derivation_id
}

ProhibitionEvaluation {
    prohibition_id
    applicability_state
    infringement_state
    infringing_event_ids[]
    required_remedy_ids[]
    satisfied_remedy_ids[]
    derivation_id
}
```

This supports the ODRL distinction between an original duty and additional consequences, as well as infringement and remedy behavior, without overwriting history.

### 13.3 Reporting views

Operational queries such as “show all currently violated duties” may use materialized or cached reporting views. Those views are explicitly non-normative and can always be rebuilt from policy snapshots, observations, resolver evidence, and time.

### 13.4 Shared semantic primitives

`classify`, `state`, and `authorize` use one semantic kernel rather than three subtly different interpretations. Its conceptual primitives remain deliberately small:

```text
match_target
match_party
match_action
evaluate_constraint
evaluate_constraint_expression
evaluate_permission
evaluate_prohibition
evaluate_duty
derive_duty_state
derive_prohibition_state
activate_consequence
activate_remedy
resolve_decision
```

An engine may express these as functions, predicates, or rules, but their inputs, outputs, truth algebra, and derivation obligations are shared conformance contracts.

---

## 14. Provenance as derivation

Provenance is a first-class semantic output. It is not a list of nearby facts and not a human-readable explanation generated after the decision.

### 14.1 Derivation graph

Each result node records:

- the semantic rule applied;
- its input derivation nodes;
- policy and constraint identities;
- resolved facts and exact aggregate results;
- observations and temporal comparisons;
- intermediate truth values;
- candidate decisions and conflict-resolution steps;
- source references back to normalized ODRL.

Alternative independent derivations remain distinct. Removing support for one derivation must remove that derivation, although the final decision may remain unchanged if another derivation still supports it.

### 14.2 Failure witnesses

Provenance must explain failure and non-applicability, not only successful proofs. The evaluator therefore emits structured witnesses such as:

```text
NotApplicable(rule22, TargetMismatch(asset41, collection7))
ConstraintUnsatisfied(c9, observed=analytics, required=research)
ConstraintIndeterminate(c10, MissingOperand(ex:riskRating))
DutyOutstanding(d31, NoQualifyingObservation(before=2026-08-31T00:00:00Z))
```

If a conclusion depends on asserted absence, the witness must cite the resolver's declared closure and snapshot. “No proof was found” is not sufficient evidence of absence.

### 14.3 Provenance layers

1. **Source provenance:** source graph/document location -> normalized tuple.
2. **Resolution provenance:** resolver/query invocation -> world tuple.
3. **Semantic provenance:** input tuples + semantic rule -> derived tuple.
4. **Decision provenance:** candidate derivations + conflict algebra -> final decision.
5. **Operational metadata:** engine/version/timing; useful for audit but not part of semantic proof.

### 14.4 Acceptance criterion

For every cited fact, the provenance system must identify an actual derivation in which it participates. The rendered explanation must be generated from that derivation graph. A manually reconstructed explanation that can drift from computation is not conformant.

---

## 15. Evaluator alternatives

All candidates must consume the same canonical model and satisfy the same conformance corpus. No candidate may redefine policy identity, missing-value behavior, temporal semantics, or decision resolution.

### 15.1 MnesticDB

**Position:** Highest architectural upside; prototype first.

MnesticDB is a maintained CozoDB fork that presents a transactional relational/graph database with a native Datalog query language and persistent backends. Its architecture creates the possibility that the canonical relational store is also the Datalog extensional database.

```text
canonical persistent relations
    + Datalog semantic rules
    -> answers and derivations
```

That can remove the otherwise separate steps of extracting, serializing, hydrating, and evaluating a request-scoped EDB. The user's preliminary comparison on a similar four-layer tuple schema found approximately 40% less query code than Postgres and, in many cases, materially better performance. That result is local evidence, not yet an ODRL benchmark, but it is strong enough to justify a dedicated vertical prototype.

Potential deployment stages:

1. evaluator cache hydrated from Postgres;
2. policy and case-history store with enterprise SOTW prefetched from elsewhere;
3. complete policy-subsystem database and evaluator.

Key risks are maturity, fork sustainability, operational support, backup/recovery, transaction behavior under concurrency, security review, and whether its provenance and bitemporal features match the evaluator's exact semantic needs rather than merely appearing adjacent.

### 15.2 Nemo

**Position:** Cleanest pure Datalog evaluator and comparator.

Nemo is an in-memory Datalog-based rule engine with stratified negation, datatypes, aggregates, and RDF-compatible input options. It keeps storage and evaluation visibly separate:

```text
canonical store -> case EDB -> Nemo -> answer tuples
```

That boundary simplifies reasoning about purity and makes Nemo a strong baseline for the semantic program. The costs are extraction/hydration code, an external persistence layer, and current project maturity: Nemo's own repository describes current releases as unstable.

Nemo should be evaluated on total system complexity, not just rule-execution latency.

### 15.3 SWI-Prolog

**Position:** First-class production candidate and strongest Prolog option.

SWI-Prolog offers goal-directed evaluation, tabling, well-founded semantics, constraints, modules, foreign-language integration, and a mature general application environment. It can express ODRL semantics and derivation trees compactly while avoiding Datalog's full bottom-up materialization when a goal-directed path is useful.

The architecture should still pass a finite evaluation instance to SWI rather than allow arbitrary live database access during proof search. Tabled predicates require careful lifecycle and memory management, and side effects, cut, assertion/retraction, and predicate ordering must be constrained by project conventions and tests.

SWI is not merely an “oracle.” It should be compared as a shippable evaluator. An independent implementation is valuable for differential testing, but normative authority remains the semantic specification, expected derivations, and conformance corpus—not the implementation language.

### 15.4 XSB Prolog

**Position:** Credible specialist alternative; lower initial priority.

XSB is explicitly a logic-programming and deductive-database system built around tabled evaluation. It remains attractive if tabled well-founded reasoning or tight deductive-database integration proves load-bearing. Its trade-off is engineering economics: a smaller and more specialized ecosystem, older stable releases, and less general application-platform convenience than SWI.

### 15.5 Go interpreter

**Position:** Lowest runtime/platform risk and operational baseline.

A typed Go implementation would hydrate indexes or a small typed evaluation view from canonical tuples and execute an explicit semantic algebra. Its strengths are static typing, deployment simplicity, predictable resource use, common operational skills, and straightforward service integration.

Its costs are semantic code volume and the risk of recreating logic-engine behavior by hand. Provenance, alternative derivations, three-valued results, logical constraints, temporal state, and conflict resolution must all be implemented explicitly and tested aggressively.

Go is strongest if the supported ODRL profile remains bounded and stable. It is weakest if engine-independent semantic relations repeatedly need to be re-expressed as imperative control flow.

### 15.6 Datalog's actual appeal

Datalog is not attractive here primarily because ODRL requires deep recursion. Most ODRL 2.2 evaluation is bounded, and collection or hierarchy closure can be resolved upstream.

Its real appeal is representational:

```text
typed relations + semantic rules -> answer relations
```

The canonical tuples already resemble Datalog facts. Matching, constraint activation, shared-duty state, consequences, remedies, candidate decisions, and provenance can be expressed without rebuilding a large object graph. MnesticDB adds the possibility that these relations are persistent; Nemo provides the cleaner pure-engine version of the same idea.

Datalog has two separable roles:

1. **projection and finite closure**, including action inclusion, selected hierarchies, membership, and other profile-gated entailment; and
2. **policy evaluation**, deriving rule applicability, temporal state, candidates, and decisions from the complete case instance.

The first role remains useful even if Go or Prolog is selected as the product evaluator. The prototype must measure the second role without allowing its engine-specific syntax to redefine the canonical model.

### 15.7 Existing evaluators as inspiration

OVAL and the SolidLab evaluator remain valuable sources of semantic ideas, examples, and expected-behavior comparisons. They are not implementation baselines and their internal models do not define the canonical tuples.

For OVAL specifically:

- study its access-control and monitoring distinction, coverage of all ODRL rule types, tabular SOTW model, and static/streaming test cases;
- extract hard conformance vectors and compare published behavior where useful;
- classify each borrowed or compared behavior as `exact`, `profile-configurable`, `unsupported`, or `semantic-mismatch`;
- do not fork, embed, adapt to its internal JSON, or defer the native prototype pending an OVAL integration.

Themis-2's review identified binary truth, closed-world/prohibited-by-default monitoring, unique-name assumptions, no ontology reasoning during evaluation, reusable existential Duty fulfillment, and mutable streaming summaries as profile choices that may differ from this architecture. Those differences are design evidence, not defects to copy or automatically reject.

SolidLab's Compliance Report model and incomplete-information choices can likewise inform result and explanation design. Black-box comparison is optional assurance; neither external evaluator is a normative oracle.

### 15.8 Clingo/ASP

**Position:** Offline analytical sibling, not online evaluator.

Clingo combines grounding and answer-set solving. That is valuable when the question asks for alternatives or globally consistent models:

- find compliant execution alternatives;
- explore competing obligation plans;
- analyze conflicts, defaults, and exceptions;
- test satisfiability and reachability;
- identify policy combinations with no admissible outcome.

Routine evaluation asks for the decision over one finite case, not a search across stable models. ASP should consume the same canonical policy tuples but should not sit in the authorization request path.

---

## 16. SQL's role

SQL remains essential but should not be confused with the normative evaluator.

Recommended uses:

- durable policy and registry storage where Postgres remains authoritative;
- candidate-policy selection;
- SOTW prefetch and exact aggregate pushdown;
- snapshot and evidence metadata;
- immutable history persistence;
- reporting, operational dashboards, and rebuildable materialized state views;
- corpus setup and result comparison.

A generated SQL evaluator is possible when all required SOTW data is co-resident and bulk or reverse queries are a primary requirement. Otherwise, nested logical constraints, profile-dispatched operands, provenance, and temporal lifecycle rules turn the SQL layer into a policy compiler with no clear advantage over the dedicated evaluators.

SQL may optimize discovery and reporting even when it is not authorized to issue the normative decision.

---

## 17. Comparative recommendation and decision rule

### 17.1 Current ranking

| Candidate | Primary advantage | Principal risk | Current position |
|---|---|---|---:|
| MnesticDB | Persistent tuple store and Datalog may collapse layers | Maturity and operational confidence | 1 |
| Nemo | Clean, declarative, in-memory Datalog baseline | Hydration plus unstable releases | 2 |
| SWI-Prolog | Compact goal-directed semantics; mature environment | Governance of purity and operational acceptance | 3 |
| Go | Typed, predictable, familiar production service | Most hand-written semantic/provenance machinery | 4 |
| XSB | Strong tabled deductive-database semantics | Ecosystem and engineering economics | 5 |
| Clingo | Search over conflicts and alternatives | Wrong execution model for routine requests | Offline only |

This is not a universal technology ranking. It reflects the architectural upside of this specific tuple model and the evidence available today.

### 17.2 Recommendation

Commit now to:

- the normalized atomic policy contract;
- stable IRI identity and no blank nodes after normalization;
- the four tuple families;
- the resolver registry;
- the finite evaluation instance;
- immutable observations and decisions;
- derived temporal state;
- derivation provenance;
- a versioned conformance corpus.

Do not commit the product to an evaluator engine until the vertical prototype is complete.

Prototype in this order:

1. **MnesticDB**, to test whether persistence plus Datalog removes meaningful layers.
2. **Nemo**, using the same Datalog semantics and case tuples as the clean-engine comparator.
3. **SWI-Prolog**, as a full candidate with an independently expressed semantic kernel.
4. **Go**, as the operationally conservative baseline.

The production decision should minimize total semantic and operational complexity—not merely maximize microbenchmark speed or minimize rule count.

---

## 18. Prototype strategy

### 18.1 One vertical slice

Begin with 20–30 hard semantic vectors shared by every candidate. After semantic agreement, run the same vectors inside scale workloads containing 100–1,000 normalized atomic policies. This separates correctness evidence from performance volume. The slice must include:

- permission and prohibition interaction;
- top-level obligation;
- action refinement;
- ordinary and logical constraints;
- profile-defined hierarchical left operand;
- derived or aggregate left operand;
- shared duty UID;
- deadline-driven state transition;
- consequence and remedy;
- three-valued resolution;
- multiple independent decision derivations;
- full provenance and replay.

Where OVAL or SolidLab already contains a relevant example, use it as input to the project corpus only after translating the expected behavior into the project's explicit semantic profile. External behavior is comparative evidence, not the expected result by default.

### 18.2 Shared artifacts

No backend writes its own policy loader. The prototype produces:

- one normalizer;
- one canonical tuple schema;
- one serialized evaluation-instance format;
- one expected-result and expected-derivation corpus;
- one differential runner;
- thin backend adapters only.

Any backend-specific data structure is a generated projection. A candidate that requires changes to canonical semantics has failed the interchangeability requirement.

### 18.3 Measures

Measure:

1. semantic rule or code volume;
2. adapter, hydration, and data-preparation code;
3. total deployable system complexity;
4. correctness against the conformance corpus;
5. derivation quality and rendering effort;
6. cold and warm latency;
7. memory use and behavior under concurrency;
8. incremental history behavior;
9. deterministic replay from a serialized instance;
10. startup, shutdown, backup, restore, crash recovery, and upgrade behavior;
11. observability, packaging, vulnerability management, and staffing fit.

For MnesticDB and Nemo, compare these paths directly:

```text
Postgres -> extract -> hydrate Nemo -> evaluate
```

```text
Postgres -> hydrate/upsert MnesticDB -> evaluate over persistent relations
```

Repeat identical and incrementally changed cases to determine whether persistence provides an operational advantage rather than only a warm-cache benchmark gain.

### 18.4 Decision gates

- **Semantic gate:** all required corpus cases and derivations pass.
- **Boundary gate:** the engine consumes the canonical instance without semantic exceptions.
- **Audit gate:** a decision can be reproduced and explained from stored evidence.
- **Operational gate:** recovery, concurrency, upgrade, and packaging meet platform requirements.
- **Economy gate:** total code and maintenance burden improve materially over the Python/RDFLib system.

---

## 19. Conformance corpus

The semantic specification and corpus are normative; implementations are not. A disagreement between two engines is a specification or implementation defect to investigate, not a reason to declare one language the oracle.

### 19.1 Corpus structure

Each case should contain:

```text
source ODRL
expected normalization diagnostics
expected canonical tuples or digest
profile module and resolver declarations
request tuples
resolved SOTW tuples and statuses
observed-action history
evaluation time
expected intermediate derivations
expected decision and derived state
external behavior observations?          # inspiration/comparison only
correspondence classification?           # exact | profile-configurable |
                                       # unsupported | semantic-mismatch
```

Structural validation, canonical projection, finite entailment, evaluation, provenance, and external-behavior comparison are separate test layers. A SHACL-valid policy is not thereby compilable or evaluable, and agreement with OVAL or another implementation establishes only the declared intersection profile.

### 19.2 Required case families

1. Permissions, prohibitions, and policy-level duties.
2. Permission duties, shared duty UID, and repeated references.
3. Consequences and prohibition remedies.
4. Action, asset-collection, and party-collection refinements.
5. `and`, `or`, `xone`, and ordered `andSequence` semantics.
6. Action and profile vocabulary hierarchies.
7. Direct, aggregate, and custom left-operand resolution.
8. Typed literals, units, incompatible types, and unsupported operators.
9. Present, absent, and unresolved operands.
10. Deadline boundaries at `t-epsilon`, `t`, and `t+epsilon`.
11. Historical replay at arbitrary `at_time` values.
12. One observation satisfying multiple references to the same duty.
13. Repeated authorization not increasing observed-use counts.
14. Multiple independent proofs of the same decision.
15. Conflict, ambiguity, and not-applicable behavior.
16. Blank-node normalization and deterministic identity.
17. Distinct qualified component uses that share the same action, asset, or party value.
18. Explicit hierarchy and membership closure with no ambient ontology inference.
19. Invalid cardinalities, unsupported profile terms, and malformed links.
20. Policy, profile, resolver, and semantics version changes.

### 19.3 Provenance tests

- Every final decision links to one or more actual derivations.
- Every derivation terminates in normalized policy tuples and resolved evidence.
- Removing support for a derivation removes that derivation.
- Alternative surviving derivations may preserve the final result.
- Rendered explanations contain no uncited semantic assertions.
- Source references identify the original ODRL element for each policy tuple.

### 19.4 Migration testing

Run the existing Python evaluator and the replacement side by side wherever their supported subsets overlap. Classify disagreements as:

```text
old implementation defect
new implementation defect
ambiguous or missing project semantics
intentional semantic change
unsupported comparison
```

The old implementation supplies evidence and candidate tests. It is not the normative authority.

---

## 20. Phased roadmap

### Phase 0 — Approve the boundary decisions

Agree on the supported ODRL profile, non-goals, canonical identity distinctions, history model, result algebra, and engine-interchangeability requirement.

**Exit:** signed architecture decision record and named semantic owners.

### Phase 1 — Extract the semantic corpus

Inventory the Python implementation's supported cases, production examples, known defects, and unresolved interpretations. Mine OVAL, SolidLab, and the academic semantics for hard examples and semantic choices without adopting their code or internal models. Add new cases for prohibitions, top-level duties, refinements, consequences, remedies, missing values, identity, occurrence preservation, and failure provenance.

**Exit:** versioned corpus with expected results and derivations for the first vertical slice.

### Phase 2 — Define the canonical schema and profile modules

Specify tuple arities, datatypes, keys, cardinalities, identity rules, source references, profile vocabulary membership, allowed operators, value domains, and resolver declarations.

**Exit:** engine-neutral schema and machine-readable profile contract.

### Phase 3 — Implement normalization

Build RDF/JSON-LD parsing, validation, atomization, deterministic IRI minting, canonical serialization, and structured diagnostics.

**Exit:** all source cases compile to stable canonical tuples; invalid or unsupported cases fail loudly.

### Phase 4 — Implement the case planner and resolver registry

Derive required SOTW inputs from normalized rules and profile declarations. Produce exact values, predicate results, snapshot metadata, and explicit resolution statuses.

**Exit:** every corpus case can be serialized as a complete offline evaluation instance.

### Phase 5 — Implement derived history semantics

Define observed actions, decision records, classification, shared-duty fulfillment, deadlines, consequences, infringement, and remedies as versioned rules over history and time.

**Exit:** time sweeps and historical replay are deterministic; no normative mutable duty-state table exists.

### Phase 6 — Run the evaluator prototype

Implement the bounded vertical slice in MnesticDB, Nemo, SWI-Prolog, and Go over the same instances. Keep backend work intentionally thin and comparable.

**Exit:** evidence-based engine recommendation across semantic, operational, and economy gates.

### Phase 7 — Productize the selected engine

Add service APIs, transaction handling, concurrency controls, packaging, observability, resource limits, security review, backup/recovery, and operational runbooks.

**Exit:** production-readiness review and full corpus pass.

### Phase 8 — Differential migration

Shadow the Python evaluator on the shared subset. Review disagreements, record accepted semantic changes, and retire old paths construct by construct.

**Exit:** replacement coverage reaches the agreed production profile with no unexplained divergences.

### Phase 9 — Add offline analysis where justified

Feed the canonical tuples to Clingo or another analysis engine for conflict exploration, satisfiability, unreachable rules, and compliant alternatives.

**Exit:** separate analytical use cases with their own acceptance criteria; no coupling to online authorization.

### Phase 10 — Revisit RL2 as a front end

Lower bounded RL2 constructs into the same canonical model where possible. Extend the model only for demonstrated second-order semantics such as delegation, powers, liabilities, revocation, or policy-changing effects.

**Exit:** a documented lowering contract or an explicit list of genuinely non-lowerable constructs.

---

## 21. Risks and mitigations

| Risk | Consequence | Mitigation |
|---|---|---|
| Canonical model drifts toward generic triples | RDF complexity returns | Require named semantic relations and typed values |
| Engine-specific features become normative | Interchangeability is lost | Put semantics and expected derivations in the corpus |
| Blank-node identity leaks through | Shared duties and references become unstable | Mint deterministic IRIs during normalization |
| Missing data becomes false | Silent incorrect permits or denials | Three-valued resolution and explicit indeterminate results |
| Profile callbacks proliferate | Semantic kernel becomes ungovernable | Declarative lookup/query first; registered code only as an escape hatch |
| Mutable duty-state rows diverge from history | Incorrect temporal and audit results | Derive state from observations and `at_time` |
| Decisions are counted as performances | Re-evaluation changes usage totals | Separate extensional observations from intensional decisions |
| Provenance becomes decorative | Audit explanation can be wrong | Emit derivation nodes during evaluation |
| MnesticDB maturity is insufficient | Operational or support risk | Stage adoption; test recovery and concurrency before authority migration |
| Multiple engines become multiple products | Cost and divergence increase | Use multiple thin prototypes; ship one normative runtime unless a separate use case justifies another |
| RL2 expands the delivery scope | Core evaluator schedule slips | Keep ODRL 2.2 on the critical path; lower RL2 later |

---

## 22. Decisions required from the team

1. Approve a narrow, versioned ODRL 2.2 execution profile rather than best-effort general ODRL.
2. Approve the canonical tuple model as the normative implementation contract.
3. Approve the no-blank-node boundary and the distinction among source identity, canonical IRI, `odrl:uid`, occurrence identity, and internal ID.
4. Approve immutable observations and decisions with derived duty/prohibition state.
5. Approve resolver declarations as part of profile governance.
6. Define the exact decision, conflict, ambiguity, and missing-value algebras.
7. Approve a time-boxed four-engine vertical prototype with MnesticDB first.
8. Define the operational evidence required before MnesticDB could become authoritative.
9. Keep Clingo/ASP and RL2 outside the initial production critical path.

---

## 23. Final recommendation

Build the **policy model once** and let evaluator engines compete over it.

The decisive asset is an atomic, typed, identity-bearing, provenance-preserving tuple model with a finite evaluation-instance contract. That model removes RDF from runtime semantics, makes profile extension governable, keeps history auditable, and turns the engine choice from an architectural commitment into a reversible implementation decision.

The most promising immediate experiment is MnesticDB because it may combine the persistent tuple substrate and the Datalog evaluator in one coherent layer. Nemo provides the cleanest independent Datalog baseline. SWI-Prolog remains a first-class candidate because of its compact goal-directed semantics and mature environment. Go remains the safest operational fallback when minimizing runtime novelty outweighs the cost of hand-written semantics.

The project should not choose among them by intuition. It should choose by asking which candidate, over the same tuples and corpus, produces the smallest complete system that is correct, replayable, explainable, operable, and maintainable.

---

## References

### Standards

- [W3C ODRL Information Model 2.2](https://www.w3.org/TR/odrl-model/) — normative ODRL classes, atomic policy rules, duties, consequences, remedies, profiles, and conformance.
- [W3C ODRL Vocabulary and Expression 2.2](https://www.w3.org/TR/odrl-vocab/) — normative vocabulary terms and serializations.

### Relevant research

- [Evaluation and Comparison Semantics for ODRL](https://arxiv.org/abs/2509.05139) — query-answering semantics for ODRL evaluation and policy comparison.
- [Denotational Semantics for ODRL: Knowledge-Based Constraint Conflict Detection](https://arxiv.org/abs/2602.19883) — three-valued, knowledge-dependent treatment of set-based constraint operators.
- [ODRL Policy Comparison Through Normalisation](https://arxiv.org/abs/2603.12926) — semantics-preserving normalization and its complexity.
- [A Formally Grounded ODRL Evaluator: Implementation and Comparison](https://arxiv.org/abs/2607.15987) — access-control and monitoring evaluation semantics, implementation, and evaluator comparison.

### Software

- [DIPS-Tools ODRL Engine / OVAL](https://github.com/DIPS-Tools/ODRL-Engine) — semantic inspiration and source of evaluation examples; not a code baseline, canonical model, or product candidate.
- [SolidLab ODRL Evaluator](https://github.com/SolidLabResearch/ODRL-Evaluator) — inspiration for Compliance Reports and an optional external behavior comparison.
- [Nemo repository and documentation](https://github.com/knowsys/nemo) — current Datalog engine capabilities and project maturity statement.
- [MnesticDB project](https://www.mnesticdb.com/) — maintained CozoDB fork, persistent backends, Datalog query model, bitemporal and provenance-related capabilities.
- [SWI-Prolog tabled execution](https://www.swi-prolog.org/pldoc/man?section=tabling) — goal-directed tabling, well-founded, incremental, monotonic, and shared tabling facilities.
- [XSB project](https://xsb.sourceforge.net/) — tabled logic-programming and deductive-database system.
- [Clingo project](https://potassco.org/clingo/) — grounding and answer-set solving, including incremental grounding and solving.
