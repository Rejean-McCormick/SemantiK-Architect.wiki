<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Connaissance vers langage : structure CommunicationRequest, planification et liaison lexicale, délégation GF/MathCore/Informath. Ne possède pas la compréhension SenTient. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# Lexicon

Lexical resolution is split into two phases because construction choice may depend on lexical properties, while morphology remains GF's responsibility.

## Federated diK registry: read-only companion

> Source: `docs/22_DIK_FEDERATED_REGISTRY_READONLY.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

<!-- kOA-dik-v6-cible-20261128:begin -->
> **Architecture cible kOA / diK V6 — 28 novembre 2026.** Lire la cible de ce dépôt (`docs/ARCHITECTURE_CIBLE_DIK_V6.md`). Wikidata exhaustif est le socle de diK ; les 14 langues de référence et l’alignement namespacé constituent la cible, non une activation. Les états de version et contrats ci-dessous restent applicables à l’exécution jusqu’à leur révision explicite.
<!-- kOA-dik-v6-cible-20261128:end -->

# SemantiK Architect ↔ diK — précontrôle sémantique candidat

**Statut : contrat d'ingénierie à qualifier, pas un changement des locks existants.**

L'ADR-0013 *Wikidata primary generic lexical authority* reste applicable au
lexique générique : Wikidata L/S/F ≠ Wikidata Q/P ≠ KQ/KP des Kristals.
Le nouveau registre diK référence des `Q/P` exacts et revus en provenance du
Framework ; il ne sert ni de grammaire, ni de réalisation textuelle, ni de
preuve d'acceptation de candidat lexical.

`python tools/dik_federation_preflight.py --dir <dossier diK>` vérifie le
manifeste et la base dérivée **en lecture seule**. Une réponse
`validation=INTEGRITY_ONLY` n'équivaut pas à une disponibilité dans
`LexicalKnowledgePort`, ne crée pas de LexicalBinding, ne contourne pas le
policy order `demande > domaine > projet > Wikidata > GF générique`, ne valide
aucun RuntimeSet et n'active aucun fallback linguistique.

Le périmètre diK cible 13 langues (`en fr es de nl sv da nn fi et af it pt`),
mais les anciens artefacts 14 langues (y compris `no`) demeurent historiques.
Le domaine de SemantiK ne doit ni remplacer `no` par `nb`, ni déclarer une
langue supportée sur la simple présence d'une entrée de registre.

Une intégration ultérieure exige contrat propriétaire de port, conformance,
sens lexical vérifié, provenance/licence et tests d'intégration explicites.

## Phase A — lexical knowledge preflight

Before final language planning, SA may resolve:

- candidate lexical sense IDs;
- lexical category;
- valency/argument structure;
- grammatical gender/class;
- governed complement/adposition information;
- countability/classifier metadata;
- register/domain terminology tags;
- lexical availability.

This information informs planning. It does not inflect words.

## Phase B — exact lexical binding

After the `LanguagePlan` selects operations, the binder maps every lexical slot to an exact runtime lexical reference.

```text
(unit_id, slot_id) → lexical_ref
```

Bindings are immutable and tied to the lexical artifact identity.

## Sources

Adapters may use local copies of:

- Wikidata/Wikidata Lexeme data;
- Kristal-derived lexical projections;
- GF dictionaries;
- project-owned lexicons;
- terminology packs;
- domain dictionaries.

No live service is required by the canonical runtime.

## Precedence

Lexical precedence must be explicit and versioned. A typical policy is:

```text
request terminology override
  > active domain terminology pack
  > admitted project lexicon
  > admitted Wikidata/Lexeme projection
  > admitted generic GF lexicon
```

## Fail closed

If a required semantic concept has no admitted lexicalization for the released language/profile, generation fails. SA does not guess a synonym or silently switch languages.
