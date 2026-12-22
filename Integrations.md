<!-- koa-sentient-linguistic-20261221:begin -->
> **Orientation linguistique (21 décembre 2026, candidate).** Connaissance vers langage : structure CommunicationRequest, planification et liaison lexicale, délégation GF/MathCore/Informath. Ne possède pas la compréhension SenTient. Voir [[SenTient-et-ressources-linguistiques]] pour la cible, les limites et les routes vers les sources propriétaires.
<!-- koa-sentient-linguistic-20261221:end -->

# Integrations

## Communication contract pin — verified against owner bytes (V11)

The supplied Konstellation `contracts/upstream/communication_request.schema.json` and `communication_result.schema.json` match the corresponding SemantiK Architect `schemas/` files **byte for byte (2/2 SHA-256 matches)**. Both are version 1.0 communication schemas. This confirms the two declared schema copies, not the execution of a live realization service, validation of all payloads, language coverage, or a generic v11 ACL. Keep native semantic identity and derived communication separate; recheck the exact upstream files when updating a pin.

> **December 7, 2026 update:** SemantiK Architect 1.3.0-alpha.2 retains its typed v6 communication lane. UNESCO candidate probing and Branch 04 handoffs do not establish production multilingual qualification. See [Language Handoff and UNESCO Candidates](Language-Handoff-and-UNESCO-Candidates). Dated evidence below retains its original scope.

SemantiK Architect is designed as a transversal communication component. Integration does not transfer domain ownership to SA.

## Spek / Orchestrator / diK handoff boundaries

- Spek sends the explicit `spek.private-editorial-handoff/1.0` package with typed existing `CommunicationRequest/1.0` files. `tools/verify_spek_handoff.py` uses `CommunicationRequest.from_dict` and `RequestValidator` to check file SHA-256, obligation sources, communicative force, block forms and language. It does not certify GF operation availability or publish a wiki.
- SA owns communication correctness; Orchestrator owns release sequencing. The shared Konstellation Light contract was reported byte-identical across three snapshots in the Branch 04 source check, not runtime-qualified.
- The established v6 portable ACL is separate from the strict v11 canonical graph. A new generic v11 adapter requires explicit owner adoption; UNESCO candidate probing is not that adoption.

A failed verification must remain a failed handoff; the editor, not SA, owns the choice of facts and rhetorical relationships.

**Source basis (7 December snapshot):** `SemantiK_Architect/docs/24_SPEK_HANDOFF_PRIVATE_CONTRACT.md`; `SemantiK_Architect/docs/26_BRANCH04_LANGUAGE_HANDOFF.md`; `SemantiK_Architect/tools/verify_spek_handoff.py`. Source inspection only; no fresh test run.

## Kristal

Kristal owns structured epistemic state, provenance, certainty/status/authority and canonical knowledge artifacts.

SA may verbalize those distinctions when they are obligations, but it does not create a competing truth ledger.

```text
Kristal projection → Kristal ACL → CommunicationRequest → SA
```

## SenTient

SenTient owns free-text ingestion/resolution/formalization in the ecosystem flow.

SA does not parse arbitrary prose as its canonical input.

```text
human/free text → SenTient → structured semantics/Kristal → SA
```

## Orgo

Orgo owns tasks, cases, assignments, urgency, deadlines, priority and ordering policy.

SA turns the selected Orgo semantics into communication without re-prioritizing them.

## eThikos

eThikos owns structured questions, propositions, argument graphs and interaction semantics.

SA articulates the graph in natural language so a person can confirm or refine the intended meaning. It does not decide which ethical position is correct.

## KeenKonnect / Konnaxion

These systems own exchange, matching and community state. SA can render structured prompts, notices, explanations and exchanges in participant languages.

## Wikidata / Wikimedia ecosystem

SA may use:

- Wikidata identifiers;
- local Wikidata mirrors;
- Wikidata Lexeme data;
- useful open-source offline components.

Live Wikimedia infrastructure is not required by the canonical runtime. Wikimedia-specific protocols remain behind adapters.

External structured-meaning protocols such as Ninai or ZObject-based representations may be supported through optional ACL/adapters when useful. They are interchange formats, not the canonical internal model.

## Integration rule

The preferred sequence is:

```text
reuse → wrap → extend → replace → rewrite
```

Move right only when there is a concrete technical benefit such as determinism, offline capability, semantic fidelity, performance or maintainability.
