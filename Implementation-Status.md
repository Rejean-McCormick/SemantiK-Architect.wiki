# Implementation Status

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Use the exact runtime_set_id and full pipeline lock SHA-256 and locate installed matches first. Candidate packaging is not an automatic RuntimeSet production admission, activation or general language qualification. The published RuntimeSets have bounded admitted operations. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


> **December 7, 2026 update:** SemantiK Architect 1.3.0-alpha.2 retains its typed v6 communication lane. UNESCO candidate probing and Branch 04 handoffs do not establish production multilingual qualification. See [Language Handoff and UNESCO Candidates](Language-Handoff-and-UNESCO-Candidates). Dated evidence below retains its original scope.

## October 27, 2026 — source-verified update

The older sections below are retained for context; read the current code-backed checkpoint: [Source-verified code status — October 27, 2026](Code-Status-2026-10-27).

**Version 1.3.0-alpha.2 adds MathKristal Formula IR projection and Informath integration paths, but has no production Informath RuntimeSet or silent fallback.**


## Implemented in SA v1 core

- canonical semantic graph and typed values;
- semantic statements and communication obligations;
- communication context and presentation constraints;
- request validation and stable error envelope;
- deterministic communication planning;
- target-language planning to `LanguagePlan` / `RealizationUnit`;
- extensible planning-support hints;
- lexical preflight and exact binding;
- semantic/obligation coverage validation;
- strict versioned SA↔GF bridge;
- PGF runtime boundary;
- filesystem RuntimeSet catalog;
- artifact hashing and SA-version compatibility;
- explicit activation when multiple releases coexist;
- capability profile enforcement;
- conformance harness and release validation;
- deterministic result assembly;
- SDK, CLI and minimal HTTP adapter;
- health/readiness and output projections.

## External artifacts required for production language output

SA does not bundle an arbitrary grammar and call it production-ready. A language/profile needs a released RuntimeSet containing:

- a real PGF grammar;
- a compatible bridge artifact;
- lexical/locale artifacts as required;
- capability manifest;
- profile artifact;
- passing hashed conformance evidence.

## Product ACLs

The canonical ACL boundary exists. Product-specific adapters are implemented when the owning system's structured semantic contract is explicit.

## Deliberately outside SA

- raw free-text understanding;
- task/workflow state authority;
- truth/provenance authority;
- independent morphology/syntax engines;
- best-effort language fallback;
- article-generation/editorial planning.
