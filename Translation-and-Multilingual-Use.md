# Translation & Multilingual Use

SemantiK Architect is not a canonical string-to-string machine translation engine.

Its multilingual strength comes from separating meaning from language.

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
