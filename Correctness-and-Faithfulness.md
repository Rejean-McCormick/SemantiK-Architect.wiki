# Correctness & Faithfulness

Faithfulness is a hard correctness property in SemantiK Architect.

## Bounded Defluens candidate evidence

> Source: `docs/22_IMPLEMENTATION_STATUS.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

### Defluens v0.10 candidate acceptance (2026-11-04)

The public `defluens-core-batch` CLI validates bounded batches of canonical
FR/EN requests through the pre-existing core mapper and RequestValidator.
It does not realize GF, emit language certification, or release a RuntimeSet.
The corresponding 36-vector matrix and optional real-GF candidate recipe are
owned by Defluens. See `docs/reference/DEFLUENS_CORE_ACCEPTANCE_v010.md`.

### Extension candidate v0.11 — qualification FR/EN

Ajout du CLI `preview-candidate-batch` (lot borné de demandes canoniques),
réutilisant exclusivement le moteur `CandidateConformance` et le réalisateur
GF existant. Aucune publication. La recette Defluens v0.11 contrôle parité,
empreintes, blocs et obligations; la conformité linguistique réelle reste à
qualifier sur le poste Windows GF 3.12. Voir
`docs/reference/DEFLUENS_CORE_QUALIFICATION_v011.md`.

## Core invariants

### No invention

Every output domain claim must come from submitted semantics or an explicitly declared deterministic derivation.

### No silent omission

Every communication obligation must be discharged or the request fails.

### Role preservation

Agent, patient, recipient, location, time, quantity and other roles must not be swapped.

### Polarity and modality preservation

Negation, uncertainty, obligation, permission, hypotheticality and other relevant modalities must remain intact.

### Identity preservation

Entities, identifiers, names, numbers and references must not be silently substituted.

### No status elevation

Uncertain or hypothetical meaning must not be rendered as unqualified fact.

## Coverage

A successful result records coverage at least as:

```text
obligation_id
  → block_id
  → realization_unit_id(s)
```

The planner also preserves the semantic references associated with each unit so that an obligation cannot be declared covered while one of its required semantic statements vanished during planning.

## Determinism

For identical:

- canonical semantic request;
- presentation/profile versions;
- SA version;
- RuntimeSet identity;
- SA↔GF contract version;

SA produces the same deterministic structured result.

Operational values such as latency or trace IDs are excluded from deterministic result identity.

## Runtime AI policy

Probabilistic models are not required by the canonical production path. AI may assist development of grammars, lexicons, mappings, tests and documentation, but release authority comes from conformance evidence against immutable artifacts.
