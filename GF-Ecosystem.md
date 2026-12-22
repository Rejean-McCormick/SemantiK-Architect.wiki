<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Connaissance vers langage : structure CommunicationRequest, planification et liaison lexicale, délégation GF/MathCore/Informath. Ne possède pas la compréhension SenTient. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# GF Ecosystem

SemantiK Architect consumes released grammatical artifacts; it does not replace the GF language-development ecosystem.

## Responsibility map

```text
GF/RGL language repository
        │
        │ language source, morphology, syntax
        ▼
GF Wordbench
        │ build, diagnostics, validation, release workflow
        ▼
immutable grammar artifact / PGF
        │
        ├──────────────→ GF Observatory
        │                 read-only observation / evidence / maturity views
        │
        └──────────────→ SemantiK Architect conformance
                          │
                          ▼
                    RuntimeSet RELEASED
                          │
                          ▼
                    production rendering
```

The **GF RGL AI Compendium** is a development/reference knowledge source for RGL engineering patterns and language-specific reasoning. It is not a production realizer dependency.

## Language repositories

A language repository owns the actual linguistic implementation. For example, an Albanian RGL repository can contain morphology, paradigms, syntax, constructions, dictionaries and tests.

If a required Albanian construction fails in SA conformance, the fix belongs in the Albanian/GF development source (or its admitted bridge/lexical artifact), followed by rebuild and reconformance. SA core does not patch Albanian at runtime.

## GF Wordbench

Wordbench belongs on the development side of the boundary. It can support:

- language source discovery;
- GF compilation/PGF build;
- diagnostics;
- test/golden workflows;
- release artifact production.

SA consumes the resulting immutable artifacts; it does not embed the language-development workbench into its runtime path.

## GF Observatory

Observatory is an evidence/observation system, not the grammar authority used by a render request.

Its views can help answer questions such as readiness, maturity, diagnostics and evidence history. The production authority inside SA remains the exact immutable RuntimeSet and its pinned conformance evidence.

## GF RGL AI Compendium

The Compendium captures engineering knowledge such as reusable morphology/morphosyntax patterns, diagnostics and language-family evidence.

It can guide human/AI language development, but it does not replace:

- the source language implementation;
- GF compilation;
- SA profile conformance;
- immutable release evidence.

## SA boundary

SA expects a finished, validated grammatical capability:

```text
PGF + bridge + lexicon + profile + evidence
```

Once those artifacts are released, the runtime does not need Wordbench, Observatory or the Compendium to generate text.

See [[Add a Language|Add-a-Language]], [[RuntimeSets]], and [[Language Profiles & Conformance|Language-Profiles-and-Conformance]].

## Référence propriétaire — snapshot du 7 décembre 2026

Scoped language handoff, not universal language qualification.

### SemantiK Architect language realization authority — Branch 04 final-system integration

**Scope:** `TARGET_DESIGN` plus named local tests; not a public release, current Git HEAD or production assertion.

SemantiK Architect 1.3.0-alpha.2 is a deterministic typed communication planner/realizer that consumes `CommunicationRequest/1.0` and delegates grammar execution to **qualified external GF/PGF RuntimeSets**. It is **not** a canonical Kristal v11 read-view importer, source harvester, Context Pack manager, editor or public publisher. Its documented portable Kristal v6 communication boundary is a separate adopted input lane; a Framework v11 → SA generic adapter must **not** be inferred without an approved ACL.

**Existing real interface:** `tools/verify_spek_handoff.py` checks `spek.private-editorial-handoff/1.0` request package integrity; it cannot turn a Spek text into certified output. `integrations/konstellation_light/contract.py` and `contract.schema.json` are present with identical bytes in the three supplied SA, Orchestrator and Spek snapshots (checked independently by the LevelUpDiag read-only tool in this branch). This establishes **source compatibility only**, not runtime qualification.

**Handoff to Orchestrator:** pinned grammar artifacts, SA version range, conformance suite and evidence. Orchestrator owns release sequence; SA owns communication correctness. **Handoff to Spek:** explicit typed requests, deterministic `CommunicationResult`, declared language and RuntimeSet, with no invented facts or silent fallback.

**Blockers:** no independently compiled and semantically qualified GF/PGF RuntimeSet in this branch establishes production-level multilingual output; the observed RuntimeSet inspector is explicitly not a publication grant.

Source du dépôt : `docs/26_BRANCH04_LANGUAGE_HANDOFF.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
