<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Connaissance vers langage : structure CommunicationRequest, planification et liaison lexicale, délégation GF/MathCore/Informath. Ne possède pas la compréhension SenTient. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# Canonical Semantic Model

The canonical model is designed to remain stable across many products and hundreds of languages without becoming a universal ontology.

It locks the **structure** of meaning while keeping semantic vocabularies extensible.

## SemanticGraph

A `SemanticGraph` contains:

- typed nodes;
- predicate-role statements;
- optional qualifiers;
- source references.

### Structural node kinds

- `EntityRef` — entity identity plus optional labels;
- `ConceptRef` — concept/lexicalizable identity;
- `LiteralValue` — string, boolean or identifier-like value;
- `QuantityValue` — number plus optional unit;
- `TemporalValue` — instant, date, time, interval or duration;
- `CollectionValue` — explicit collection with ordering semantics.

Domain-specific classes such as `TaskDeadline` do not belong in the SA core. They are mapped at the ACL boundary into generic semantic statements.

## SemanticStatement

A statement has the conceptual shape:

```text
SemanticStatement
  id
  predicate_ref
  arguments[]
    role_ref
    value_id
  polarity
  qualifiers[]
  source_refs[]
```

Predicate and role identifiers are namespace-qualified and extensible.

Example:

```text
statement: repair_event
  agent   → Marcel
  patient → machine_4356
  event_type → repair
```

## CommunicationObligation

A `CommunicationObligation` means **this content must be communicated**.

Baseline communicative forces:

- `ASSERT`
- `ASK`
- `DIRECT`
- `PRESENT`

A successful result must discharge every obligation.

There is no `required=false` escape hatch. If content should not be communicated, the caller does not submit it as an obligation.

## SupportingSemanticContext

Some information is needed to realize meaning correctly without itself becoming a claim. Examples:

- lexical sense hints;
- grammatical gender/class;
- valency/government data;
- terminology profile information;
- planning hints for extensible predicates.

Supporting context must never be silently promoted to a new factual claim.

## Semantic identity

SA accepts namespace-qualified identities such as:

```text
wikidata:Q123
wikidata-lexeme:L456
kristal:claim/abc
orgo:task/123
local-concept:repair
```

Wikidata is important, but it is not the only identity namespace.

## Référence propriétaire — snapshot du 7 décembre 2026

Architecture lock, not implementation certification.

### Canonical aggregate: CommunicationRequest

A request contains exactly these conceptual components:

```text
CommunicationRequest
  request_schema_version
  semantic_graph
  obligations
  communication_context
  presentation_constraints
  requested_capability_profile
  runtime_selector (optional/policy-controlled)
  operational metadata (deadline/request id; non-semantic)
```

### SupportingSemanticContext

Some information is needed to communicate correctly but is not itself required to appear as a surface claim.

Examples:

- grammatical gender/class metadata;
- lexical sense hints;
- valency/government metadata;
- pronunciation/transliteration preferences;
- entity type/class information used for lexical choice;
- discourse history supplied for anaphora;
- epistemic metadata not designated for explicit verbalization.

This supporting context MUST be distinguishable from obligations. SA MUST NOT silently promote supporting metadata into a new domain claim.

For Kristal v6 projections, `record_role`, `valuations[]`, `applicability`, and `actionability` are supporting context by default. Their presence or magnitude MUST NOT change the obligation set. An upstream ACL/projection must explicitly select the assertion and map the communicative force.

Source du dépôt : `docs/03_DOMAIN_MODEL_LOCK.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
