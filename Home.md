<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Connaissance vers langage : structure CommunicationRequest, planification et liaison lexicale, délégation GF/MathCore/Informath. Ne possède pas la compréhension SenTient. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# SemantiK Architect

<!-- koa-wiki-source-review-20261223:begin -->
> **Source review — 23 December 2026.** The 23 December owner documentation records two separate public distributions: 41 candidate GF compositions and three existing RELEASED French Konstellation RuntimeSets.
>
> **Version/scope: ** 1.3.0-alpha.2; distinct published RuntimeSets and GF candidates. See [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23) for sources, limitations and dated evidence.
<!-- koa-wiki-source-review-20261223:end -->

> **December 7, 2026 snapshot update.** SemantiK Architect 1.3.0-alpha.2 retains its typed v6 communication lane. UNESCO candidate probing and Branch 04 handoffs do not establish production multilingual qualification.

- [Language Handoff and UNESCO Candidates](Language-Handoff-and-UNESCO-Candidates)
- [Architecture multilingue cible](Architecture-multilingue-cible)

**Historical source-verified baseline (October 27, 2026):** Version 1.3.0-alpha.2 adds MathKristal Formula IR projection and Informath integration paths, but has no production Informath RuntimeSet or silent fallback. See [Source-verified code status — October 27, 2026](Code-Status-2026-10-27) for source evidence and limitations.


**SemantiK Architect (SA)** is a deterministic multilingual **semantic-to-human communication engine**.

It receives **structured meaning** selected by an upstream system and turns that meaning into faithful, context-appropriate communication in a requested language.

> **Core rule:** upstream systems decide **what must be communicated**; SemantiK Architect decides **how all of it is communicated**.

## Architecture reading path

[Runtime architecture](Architecture) · [SA–GF contract](SA-GF-Contract) · [Integrations](Integrations)

## Canonical flow

```text
Upstream domain / Kristal / semantic source
                  │
                  ▼
          CommunicationRequest
     ┌────────────┼─────────────┐
     │            │             │
SemanticGraph  Obligations  CommunicationContext
     └────────────┼─────────────┘
                  ▼
        CommunicationPlanner
                  ▼
          CommunicationPlan
                  ▼
      Lexical knowledge preflight
                  ▼
           LanguagePlanner
                  ▼
             LanguagePlan
                  ▼
          Exact lexical binding
                  ▼
       versioned SA ↔ GF bridge
                  ▼
              GF / PGF
                  ▼
        CommunicationResult
         + coverage + runtime ID
```

## What SA owns

SA owns articulation:

- grouping and segmentation;
- bounded multi-sentence communication;
- lists when appropriate;
- register, formality, politeness and audience adaptation;
- target-language construction choice;
- lexical orchestration;
- lowering to GF through a versioned contract;
- semantic coverage validation;
- deterministic runtime identity.

SA does **not** decide truth, relevance, priority, ethical correctness, workflow state, or which supplied facts may be discarded.

## Current implementation status

The v1 core is implemented: canonical semantic model, planners, lexical preflight/binding, RuntimeSets, capability profiles, strict SA↔GF bridge, PGF boundary, coverage, SDK/CLI/HTTP surfaces, conformance tooling and release validation.

A production language is available only when its own immutable RuntimeSet is released with a real PGF grammar, bridge, lexical artifacts, capability profile and passing conformance evidence.

## Start here

1. [[Product Scope|Product-Scope]]
2. [[Architecture]]
3. [[Canonical Semantic Model|Canonical-Semantic-Model]]
4. [[Communication Request|Communication-Request]]
5. [[Communication Planning|Communication-Planning]]
6. [[Language Planning|Language-Planning]]
7. [[SA ↔ GF Contract|SA-GF-Contract]]
8. [[RuntimeSets]]
9. [[Correctness & Faithfulness|Correctness-and-Faithfulness]]
10. [[API, SDK & CLI|API-SDK-CLI]]

For language work, go directly to [[Add a Language|Add-a-Language]] and [[Language Profiles & Conformance|Language-Profiles-and-Conformance]].

## Contrôle des intégrations (27 octobre 2026)

Voir [[Integration-Verification-2026-10-27]] pour les versions et frontières des dépôts satellites, avec preuves et limites.
