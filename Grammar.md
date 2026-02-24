# Grammar

The **Grammar** layer is the rule system that turns structured meaning into well-formed text in a target language.

In SemantiK Architect, “grammar” covers two things:
- **Morphology** (inflection): how words change form (e.g., agreement, conjugation, declension).
- **Syntax** (structure + word order): how parts combine into phrases/clauses and how they are ordered.

This is the “rules” layer of the overall architecture: it defines morphology and syntax/word order, and it supports a hybrid approach mixing high-quality grammars with a fallback factory strategy. :contentReference[oaicite:0]{index=0}

---

## Why this layer exists

SemantiK Architect aims for:
- **Determinism** (same input → same output),
- **Broad language coverage** (including the long tail),
- **Reasonable grammatical quality** even when a language does not have a full expert grammar.

The grammar layer is where those tradeoffs are managed: correctness when we have rich resources, graceful degradation when we don’t. :contentReference[oaicite:1]{index=1}

---

## The hybrid strategy (tiers)

SemantiK Architect uses a tiered approach to grammar resources:

- **Tier 1 (High Road): Generative grammar quality**  
  For high-resource languages, use expert-grade grammar resources (GF/RGL-class) to handle complex morphology and produce “verifiably correct” linearizations. L31-L37:contentReference[oaicite:3]{index=3}

- **Tier 2: Manual/curated overrides**  
  When a community or project-maintained grammar is available, it can override both Tier 1 and Tier 3 for that language. :contentReference[oaicite:4]{index=4}

- **Tier 3 (Factory): Weighted Topology fallback**  
  For under-resourced languages, use a configuration-driven fallback based on **weighted topology / dependency-role ordering**, adapted from Udiron-style ideas. This exists to avoid “missing language” dead ends and ensure something grammatical-enough can be produced. L38-L45:contentReference[oaicite:6]{index=6}

See also: [[Language Coverage Strategy (Tiers)|Language-Coverage-Strategy-Tiers]]

---

## Grammar matrices and language cards

To scale efficiently, grammar knowledge is organized at two levels:

- **Family grammar matrices**: reusable defaults and paradigm spaces shared across related languages (e.g., Romance, Slavic). :contentReference[oaicite:7]{index=7}  
- **Language cards**: language-specific overrides for quirks that shouldn’t live in the shared family matrix (e.g., special elision or clitic behavior). :contentReference[oaicite:8]{index=8}

This keeps the system modular: broad coverage from shared structure, with targeted exceptions where needed.

---

## Relationship to other layers

- **Lexicon → Grammar**: the lexicon supplies lemma + features (e.g., gender/number) that the grammar needs to inflect and agree.  
  See: [[Lexicon]]

- **Grammar → Renderer**: the renderer selects a grammar strategy (tier) and uses it to realize a sentence plan into text. :contentReference[oaicite:9]{index=9}  
  See: [[Renderer]]

- **Context ↔ Grammar**: context can change what gets expressed (e.g., pronoun vs name); grammar ensures the chosen form agrees correctly in the sentence. :contentReference[oaicite:10]{index=10}  
  See: [[Context]]

---

## What this page is (and is not)

This page explains **what “Grammar” means** in SemantiK Architect and how it supports coverage and quality.

It is **not** a build guide or an API reference.
- Setup/build: [[Setup]]
- API surface: [[API Overview|API-Overview]]