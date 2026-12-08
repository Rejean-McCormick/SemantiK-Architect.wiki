# Development Guardrails

These rules keep implementation work aligned with the architecture, including AI-assisted work.

## Mandatory

- preserve the dependency direction `adapters → application → domain`;
- preserve every communication obligation;
- keep PGF/GF types inside the GF adapter;
- keep product-specific models behind ACLs;
- keep language-specific behavior out of shared core branches;
- pin realization to immutable RuntimeSet identity;
- add/update tests when contracts change;
- change public/locked contracts explicitly and version them.

## Do not

- add a language-specific `if language == ...` branch to shared core;
- add a silent fallback language;
- add a template grammar to hide a GF gap;
- guess a missing lexeme in the deterministic production path;
- silently drop content to satisfy a style/length constraint;
- turn supporting metadata into a new factual obligation;
- make a remote service mandatory for canonical rendering;
- introduce distributed architecture patterns without a concrete requirement.

## Ambiguity rule

When the architecture does not resolve a choice, prefer the smallest implementation that preserves all existing contracts. Do not invent a new architectural layer solely to make one local change easier.

## Référence propriétaire — snapshot du 7 décembre 2026

Repository guardrails, not runtime features.

### AI Implementation Guardrails

Status: **LOCKED / normative for AI-assisted development**

This file exists specifically to keep coding agents aligned with the architecture.

### Authority

An AI agent MUST treat the architecture locks and accepted ADRs as constraints, not suggestions.

If code and a lock conflict, the agent MUST assume the code is wrong unless an accepted newer ADR changes the lock.

Source du dépôt : `docs/16_AI_IMPLEMENTATION_GUARDRAILS.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
