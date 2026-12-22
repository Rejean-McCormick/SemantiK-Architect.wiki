<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Connaissance vers langage : structure CommunicationRequest, planification et liaison lexicale, délégation GF/MathCore/Informath. Ne possède pas la compréhension SenTient. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# Translation & Multilingual Use

SemantiK Architect is not a canonical string-to-string machine translation engine.

Its multilingual strength comes from separating meaning from language.

## Candidate capability versus released realization

> Source: `docs/reference/MULTILINGUAL_CANDIDATE_MATRIX.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Boundary

The matrix **consumes** candidate bundles that already contain:

- `grammar.pgf`;
- `bridge.json`;
- `lexicon.json`;
- `profile.json`;
- `conformance.suite.json`;
- `pipeline.lock.json`.

It does **not** compile a GF language, edit RGL sources, create a production RuntimeSet, write release evidence, or activate a runtime.

The authority flow therefore remains:

```text
GF/RGL language source
  -> external build
  -> immutable SA candidate bundle
  -> CandidateMatrixConformance
  -> review result
  -> normal release gate (separate)
```

### Release semantics

A matrix `PASS` is development evidence only. It is **not** equivalent to `RELEASED` under the Language Conformance Lock. Production release still requires all release gates, immutable evidence pinning and an admitted RuntimeSet.

## Canonical translation flow

```text
source human text
       │
       ▼
semantic ingestion / formalization
       │
       ▼
structured meaning
       │
       ├──────────────┐
       ▼              ▼
 target language A   target language B
       │              │
       ▼              ▼
      SA             SA
       │              │
       ▼              ▼
      GF             GF
       │              │
       ▼              ▼
   communication A  communication B
```

In the kOA ecosystem, SenTient/Kristal can perform the ingestion/formalization step. SA then realizes the same structured semantics in any released target language/profile.

## Why this matters

A semantic pivot makes it possible to:

- preserve entity identity;
- preserve polarity/modality;
- inspect exactly what was communicated;
- produce different natural structures in different languages;
- avoid an English pivot;
- validate semantic coverage across languages.

## What SA does not do

SA does not take arbitrary source prose and infer the intended semantic graph by itself. If structured meaning is missing, semantic ingestion belongs upstream.
