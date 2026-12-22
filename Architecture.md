<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Connaissance vers langage : structure CommunicationRequest, planification et liaison lexicale, délégation GF/MathCore/Informath. Ne possède pas la compréhension SenTient. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# Architecture

SemantiK Architect is a **hexagonal modular monolith**.

The architecture is intentionally simple: one canonical render path, strict ports/adapters boundaries, immutable runtime artifacts, and explicit failures when semantic or linguistic correctness cannot be guaranteed.

## Code map of the canonical runtime

The architectural lock specifies a single render path. The following modules are present in the snapshot under `src/semantik_architect/`; their existence does not qualify a language RuntimeSet.

| Stage | Owner / source module | Invariant |
|---|---|---|
| Input ACL | `adapters/ecosystem/canonical.py`, `kristal_v6.py` | Accept a typed communication request, not arbitrary raw graph |
| Validation | `application/validation/request_validation.py` | Reject invalid request/obligations before planning |
| Communication planning | `application/planning/communication_planner.py` | Preserve selected meanings and source obligations |
| Lexical preflight and language planning | `application/planning/language_planner.py`; `application/ports/lexical_knowledge.py` | Check lexical/capability constraints before binding |
| Grammar execution | `adapters/realization/gf/bridge.py`, `pgf_runtime.py` | Pinned bridge and RuntimeSet; no second grammar in SA |
| Output / coverage | `application/use_cases/render_communication.py`, `application/validation/coverage.py` | Preserve source trace and required coverage |

Runtime selection, linguistic planning and output correctness are separate. Math realization is a typed specialization, not a generic fallback to unconstrained natural-language generation. UNESCO v11 candidate adaptation is explicit and bounded, not adoption of a generic canonical v11 ACL. See [SA-GF Contract](SA-GF-Contract), [Integrations](Integrations).

**Source basis (7 December snapshot):** `SemantiK_Architect/docs/02_ARCHITECTURE_LOCK.md`; `SemantiK_Architect/docs/26_BRANCH04_LANGUAGE_HANDOFF.md`; `SemantiK_Architect/src/semantik_architect/adapters/ecosystem/canonical.py`; `SemantiK_Architect/src/semantik_architect/adapters/ecosystem/kristal_v6.py`; `SemantiK_Architect/src/semantik_architect/application/validation/request_validation.py`; `SemantiK_Architect/src/semantik_architect/application/planning/communication_planner.py`; `SemantiK_Architect/src/semantik_architect/application/planning/language_planner.py`; `SemantiK_Architect/src/semantik_architect/application/ports/lexical_knowledge.py`; `SemantiK_Architect/src/semantik_architect/adapters/realization/gf/bridge.py`; `SemantiK_Architect/src/semantik_architect/adapters/realization/gf/pgf_runtime.py`; `SemantiK_Architect/src/semantik_architect/application/use_cases/render_communication.py`; `SemantiK_Architect/src/semantik_architect/application/validation/coverage.py`. Source inspection only; no fresh test run.

## Canonical runtime path

```text
Driving adapter
   │
   ▼
ACL / canonical request mapper
   │
   ▼
CommunicationRequest
   │
   ├── request validation
   ▼
CommunicationPlanner
   │
   ▼
CommunicationPlan
   │
   ├── lexical knowledge preflight
   ▼
LanguagePlanner
   │
   ▼
LanguagePlan
   │
   ├── lexical binding
   ▼
RealizerPort
   │
   ▼
GF bridge adapter
   │
   ▼
GF / PGF runtime
   │
   ▼
Output assembly
   │
   ├── coverage validation
   ▼
CommunicationResult
```

## Dependency rule

```text
adapters  →  application  →  domain
              ↑      │
              │      ▼
            ports  pure policies
```

The domain/application core does not import PGF, HTTP frameworks, databases, Wikidata protocols or product-specific models.

## One canonical path

There is no parallel grammar engine, family renderer, emergency template engine or automatic fallback language.

If a requested released language/profile cannot realize the request correctly, generation fails.

## Anti-Corruption Layers

External systems end at explicit adapters:

```text
Kristal      ─┐
Orgo         ─┤
eThikos      ─┼─→ ACL → CommunicationRequest
KeenKonnect  ─┤
other systems ─┘
```

The core never needs to know an Orgo task schema or a Kristal wire format.

## Runtime immutability

A request is pinned to one immutable RuntimeSet. Grammar, lexical data, bridge contract and conformance identity cannot change mid-request.

See [[RuntimeSets]].
