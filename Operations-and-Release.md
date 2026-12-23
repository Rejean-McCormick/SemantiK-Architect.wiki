# Operations & Release

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The separate RuntimeSet release contains konstellation-fr-1, konstellation-fr-2 and konstellation-fr-3 (all RELEASED manifests, KonstellationFre), preserving original locked PGFs; no grammar rebuild was performed. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Snapshot verification — 2026-12-08

`PYTHONPATH=src python -m pytest -q` in an isolated Linux copy passed **144 tests**. This is the supplied source suite, not proof of a deployed GF/PGF service, all target-language coverage or a complete producer/consumer chain. Keep runtime and linguistic qualification separate.

## Release inputs and deliberate non-goals

> Source: `docs/22_IMPLEMENTATION_STATUS.md`. The scope, version and qualification limits of the cited source apply; the cited section reports prior owner evidence; the independent rerun, where applicable, is described separately.

### External release inputs

A production render requires an admitted RuntimeSet containing real release artifacts:

1. a PGF grammar artifact exposing the functions referenced by its bridge specification;
2. an `sa-gf-bridge-*` artifact for the exact SA↔GF contract version;
3. one or more lexical artifacts;
4. a capability manifest;
5. one hashed capability-profile artifact for every released profile;
6. passing, hashed conformance evidence.

Language development remains outside SA. A language becomes callable only after its exact artifacts pass the SA profile release gate.

### Deliberately absent

The repository contains no family grammar engine, safe-mode renderer, alternate pseudo-grammar, language fallback, raw-text understanding engine, business-state store, or article-generation pipeline.

## Repository validation

The repository includes validation tooling for:

- Python compilation;
- test suite execution;
- JSON Schema validation;
- architecture boundaries;
- contract/integration/failure-path tests.

## Build a RuntimeSet manifest

A release helper can construct a manifest from artifact paths, calculate SHA-256 hashes and pin capability/conformance artifacts.

The release process must never edit an already released artifact in place.

## Runtime validation

`validate-runtime` checks, among other things:

- artifact presence;
- hashes;
- SA version compatibility;
- bridge contract version;
- capability manifest identity;
- capability profile artifacts;
- conformance evidence;
- grammar/bridge completeness for released profiles.

## Activation

`activation.json` resolves ambiguity when several released RuntimeSets serve the same language/profile.

Example shape:

```json
{
  "schema_version": "1.0",
  "bindings": {
    "sq|sa-core-1": "runtime:sq:2026-09"
  }
}
```

## Health model

- **liveness**: process/event loop is alive;
- **readiness**: at least one configured RuntimeSet is integrity-valid and usable.

Optional telemetry failures do not make semantic generation succeed incorrectly or alter output.

## Rollback

Rollback is activation of a previous immutable known-good RuntimeSet/application version, not an in-place repair of the released files.
