# Add a Language

Adding a production language is primarily a **GF/RGL + RuntimeSet release workflow**, not a new SA core implementation.

## Language candidate acceptance

> Source: `docs/reference/MULTILINGUAL_CANDIDATE_MATRIX.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Identity checks

Before running a candidate, the matrix requires the suite language, capability profile and runtime-set identity to match `pipeline.lock.json`. Candidate artifact integrity remains enforced by `CandidateConformance`.

### Release semantics

A matrix `PASS` is development evidence only. It is **not** equivalent to `RELEASED` under the Language Conformance Lock. Production release still requires all release gates, immutable evidence pinning and an admitted RuntimeSet.

### Candidate extension capabilities (SA 1.2.1)

A candidate `pipeline.lock.json` may declare an additive `extension_capabilities` array.
Each entry must be a known SA↔GF operation ID. The operations are admitted in addition
to the selected profile's `required_operations` for **candidate conformance only**.

This mirrors the production capability-manifest model already consumed by
`ManifestCapabilityAdapter.require_plan`: a stable common profile plus explicit
per-language extensions. It does not weaken the binary release semantics of the base profile.

Example:

```json
{
  "profile_id": "semantik-multilingual-core-1",
  "extension_capabilities": ["clause.passive_event"]
}
```

Rules are fail-closed:

- the field, when present, must be an array;
- every operation ID must exist in the SA↔GF v1 operation catalog;
- duplicates are rejected;
- the matrix report exposes the admitted extensions for each language;
- absence of the field remains backward compatible and means no extensions.

The field never releases or activates an operation. It only lets an immutable candidate
prove that operation through the existing SA planning, lexical binding and GF bridge path.

## Target flow

```text
GF language development
      ↓
build + test
      ↓
PGF grammar artifact
      ↓
SA↔GF bridge artifact
      ↓
lexical/locale artifacts
      ↓
capability profile
      ↓
SA conformance suite
      ↓
immutable evidence
      ↓
RuntimeSet RELEASED
      ↓
activation
```

## 1. Develop the language in GF

Morphology, agreement, syntax and language-specific grammar belong in the GF language repository/RGL work.

GF Wordbench can be used for build, diagnostics and language-development workflows. SA does not patch grammar gaps at runtime. See [[GF Ecosystem|GF-Ecosystem]].

## 2. Build the PGF

Produce an immutable PGF artifact for the concrete language.

## 3. Implement the SA↔GF bridge

Map the SA operations required by the profile to the grammar's admitted GF functions/expressions.

The bridge must consume all semantic slots/features for a unit or fail.

## 4. Build lexical artifacts

Provide exact bindings for semantic concepts required by the profile/workload.

## 5. Define the capability profile

Declare the operation/block/register requirements applications may rely on.

## 6. Run conformance

The exact grammar + bridge + lexicon composition must pass the profile suite completely.

## 7. Release a RuntimeSet

Hash all artifacts, pin conformance evidence and mark the language/profile `RELEASED` only after the gate passes.

## 8. Activate

If more than one released RuntimeSet exists for the same language/profile, explicitly activate one or pin it in the request.

## Scaling rule

The 300th language should require new validated artifacts and conformance evidence, **not a new branch in SA core**.
