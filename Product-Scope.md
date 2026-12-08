# Product Scope

## Implemented core and deliberate exclusions

> Source: `docs/22_IMPLEMENTATION_STATUS.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Implemented canonical pipeline

The repository contains executable implementations for:

- immutable canonical semantic graph values, statements, obligations, context and constraints;
- `CommunicationRequest` parsing/validation and stable application errors;
- language-neutral `CommunicationPlanner`;
- lexical knowledge preflight and exact lexical binding;
- target-language `LanguagePlan` / `RealizationUnit` planning with no language-code branches in core;
- explicit planner-support hints for extensible predicates;
- obligation and semantic-reference coverage validation;
- strict SA↔GF bridge realization through immutable bridge specifications;
- strict consumption of semantic lexical slots and communicatively relevant features at the bridge boundary;
- PGF runtime loading/linearization;
- immutable filesystem RuntimeSet catalog, artifact hashes, SA-version compatibility and explicit activation;
- released language/profile gates and hashed capability-profile artifacts;
- conformance-evidence hashing and release validation;
- deterministic output assembly and result identity;
- required opening/closing discourse operations;
- local deterministic lexical artifacts plus offline Wikidata Lexeme parsing utilities;
- explicit fail-closed lexical-source precedence with Wikidata as generic lexical knowledge authority and GF generic lexicons as binding fallback;
- source/sense provenance carried through lexical preflight and exact binding;
- Python SDK, CLI, minimal HTTP adapter, health/readiness and output projections;
- conformance harness, reusable multilingual candidate-matrix runner with fail-closed per-language candidate `extension_capabilities`, and release validator;
- architecture, contract, integration and failure-path tests.

### Deliberately absent

The repository contains no family grammar engine, safe-mode renderer, alternate pseudo-grammar, language fallback, raw-text understanding engine, business-state store, or article-generation pipeline.

## Product definition

SemantiK Architect transforms **structured semantic information selected by an upstream authority** into faithful, context-appropriate, multilingual human communication.

Its unit of work is a **bounded communication**, not necessarily one sentence. A result may contain several utterances, a question, a list, labels, notices, or a conventional greeting/closing.

## The ownership boundary

The central distinction is:

```text
content authority                 articulation authority
(upstream)                        (SemantiK Architect)

what is true                      how it is phrased
what must be communicated         how it is grouped
priority/order policy             sentence segmentation
workflow state                    register/politeness
epistemic status                  target-language construction
```

### SA may

- split dense meaning across several sentences;
- fuse compatible obligations into one utterance;
- render a homogeneous collection as a list;
- choose formal/informal forms;
- choose language-appropriate construction and word packaging;
- add non-factual discourse framing such as an authorized greeting;
- derive deterministic values such as a count when the derivation is explicit and traceable.

### SA must not

- invent missing facts;
- silently omit an obligation;
- decide which supplied fact is more important;
- rank tasks unless the ranking/order policy was supplied;
- convert uncertainty into fact;
- decide which ethical argument is better;
- use a hidden language fallback;
- duplicate GF morphology/syntax inside SA.

## Core use cases

### Operational systems

Orgo can provide ordered tasks, deadlines, machines, contacts and communication context. SA turns the supplied semantics into a natural operational communication without changing the task set.

### Structured thought

eThikos can provide a concept/argument graph. SA verbalizes that structure so a person can confirm whether the sentence matches the intended meaning.

### Multilingual exchange

KeenKonnect/Konnaxion can pass structured exchange semantics to SA for presentation in each participant's language.

### Semantic translation

Free text is first interpreted/formalized upstream. SA then re-realizes the resulting structured meaning in the target language. See [[Translation & Multilingual Use|Translation-and-Multilingual-Use]].

## Non-goals

SA is not:

- a truth engine;
- a knowledge base;
- a raw-text NLP parser;
- a workflow engine;
- an article generator;
- a recommendation/ranking engine;
- a second RGL;
- a best-effort grammar fallback system.
