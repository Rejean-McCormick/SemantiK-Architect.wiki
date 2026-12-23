# RuntimeSets

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The GF candidate prerelease includes 41 distinct existing candidates and 246 original locked files, with manifest/registry/checksums. The owner inventory counted 44 locked compositions across 52 locations: 41 packaged, two already distributed-input candidates and one simulated fixture excluded. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


A `RuntimeSet` is the immutable artifact composition used for one render request.

It exists to make multilingual generation reproducible, offline-capable and scalable without duplicating shared resources for every language.

## Candidate runtime interface

> Source: `docs/reference/MULTILINGUAL_CANDIDATE_MATRIX.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### API

```python
from semantik_architect.conformance import CandidateMatrixConformance

report = CandidateMatrixConformance().run([
    {
        "candidate_root": "state/candidates/Fre/semantik-core-fr-lab-1",
        "runtime_set_id": "semantik-core-fr-lab-1",
        "metadata": {"rgl_code": "Fre"},
    },
    {
        "candidate_root": "state/candidates/Eng/semantik-core-en-lab-1",
        "runtime_set_id": "semantik-core-en-lab-1",
        "metadata": {"rgl_code": "Eng"},
    },
])
```

For each suite case the matrix records:

- pass/fail;
- realized `plain_text`;
- the SA↔GF operation IDs selected by the validated `LanguagePlan`;
- a deterministic error string when the case fails.

### Release semantics

A matrix `PASS` is development evidence only. It is **not** equivalent to `RELEASED` under the Language Conformance Lock. Production release still requires all release gates, immutable evidence pinning and an admitted RuntimeSet.

## Composition

```text
RuntimeSet
  runtime manifest
  SA compatible version range
  SA↔GF contract version
  GrammarArtifact(s)
  LexicalArtifact(s)
  LocaleDataArtifact(s)
  bridge/profile artifacts
  CapabilityManifest
  ConformanceEvidence
```

Each artifact is content-addressed by SHA-256.

## Runtime manifest

A released manifest pins:

- RuntimeSet ID;
- compatible SA version range;
- SA↔GF contract version;
- grammar artifact hash;
- lexical artifact hashes;
- locale-data hashes;
- bridge/profile artifact hashes;
- capability manifest hash;
- conformance evidence hashes;
- release status.

## Request pinning

A request executes against exactly one RuntimeSet.

If only one released RuntimeSet can serve a language/profile, it can be resolved automatically. If multiple released sets coexist, selection must be explicit through:

- `runtime_selector.runtime_set_id`, or
- `activation.json` mapping `language|profile → runtime_set_id`.

Ambiguity fails closed.

## Readiness

A RuntimeSet is ready only when:

- required files are present;
- every hash matches;
- SA/bridge versions are compatible;
- language/profile is `RELEASED`;
- profile artifacts are present;
- conformance evidence is pinned and passing.

## Immutability

Artifacts are never patched in place. A change creates a new artifact identity and new conformance evidence.

Rollback means activating a previous known-good RuntimeSet.
