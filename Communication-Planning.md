# Communication Planning

`CommunicationPlanner` organizes all submitted obligations into a language-neutral `CommunicationPlan`.

It answers **how the supplied content should be organized**, not how a particular language spells or inflects it.

## Planner freedoms

When permitted by constraints, the planner may:

- group compatible obligations;
- preserve or apply supplied ordering constraints;
- split dense material into several communication units;
- identify list-worthy collections;
- add an authorized greeting or closing;
- preserve discourse sequence relationships.

## Planner prohibitions

The planner must not:

- delete an obligation because it seems unimportant;
- rank content unless an upstream ordering policy exists;
- infer business urgency from linguistic wording;
- summarize by silently dropping meaning;
- invent missing facts.

## Ordering states

- `FIXED` — supplied order is meaningful and must be preserved;
- `POLICY` — a supplied ordering policy/result is authoritative;
- `FREE` — presentation order may change for communicative naturalness.

`FREE` permits presentation order, not a new business ranking.

## CommunicationPlan

A `CommunicationPlan` contains obligation grouping, sequencing and presentation intent.

It does **not** contain:

- PGF objects;
- language-specific morphology;
- arbitrary GF functions;
- final language-specific sentence structure.

Those decisions belong to [[Language Planning|Language-Planning]].

## Référence propriétaire — snapshot du 7 décembre 2026

Canonical planning contract.

### Forbidden planning decisions

SA MUST NOT:

- rank tasks unless ranking is supplied;
- infer urgency from wording;
- omit “less important” content;
- convert uncertain content into fact;
- decide which side of an ethical argument is better;
- fabricate a missing deadline/contact/value;
- use external hidden knowledge to enrich domain facts;
- summarize by deletion unless the caller explicitly supplies a different obligation set for a summarization use case.

### Bounded communication vs. long-form authorship

SA may create several sentences and lists needed to discharge a bounded request. It does not perform open-ended editorial selection, chapter planning, article synthesis or narrative research.

Source du dépôt : `docs/04_COMMUNICATION_SEMANTICS_LOCK.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
