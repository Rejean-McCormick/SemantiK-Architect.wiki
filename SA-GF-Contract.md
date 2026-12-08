# SA ↔ GF Contract

GF/RGL is the grammatical realization authority. SemantiK Architect targets a **thin, versioned bridge contract** instead of manipulating arbitrary grammar internals.

## Qualification is attached to an exact runtime

The bridge binds versioned operation IDs, typed slots and features to the selected GF/PGF grammar. SA's request/plan/lexical checks and grammar realization are separate responsibilities. Missing required operations, unsupported language or missing lexical binding are explicit failures, not permission to substitute another language or invent a grammar inside SA.

The Branch 04 handoff to Orchestrator requires pinned grammar artifacts, SA version range, conformance suite and evidence. A RuntimeSet inspector or byte-identical contract fixture demonstrates source/pack compatibility only; actual compiled PGF and language-specific semantic conformance are additional gates. No independently compiled production multilingual RuntimeSet is established by the supplied Branch 04 note. The mathematical realization extension retains its own typed boundary.

**Source basis (7 December snapshot):** `SemantiK_Architect/docs/06_SA_GF_CONTRACT_LOCK.md`; `SemantiK_Architect/docs/26_BRANCH04_LANGUAGE_HANDOFF.md`; `SemantiK_Architect/src/semantik_architect/adapters/realization/gf/bridge.py`; `SemantiK_Architect/src/semantik_architect/adapters/realization/gf/pgf_runtime.py`. Source inspection only; no fresh test run.

## Why a bridge contract exists

Without a stable bridge, every language could require bespoke SA code. The bridge turns SA's planned grammatical intent into expressions accepted by the exact PGF artifact.

```text
LanguagePlan
   │
   ▼
RealizationUnit
   │ operation_id + slots + features
   ▼
SA↔GF bridge spec
   │
   ▼
GF expression
   │
   ▼
PGF concrete language
   │
   ▼
surface text
```

## v1 operation families

The initial registry includes:

- `discourse.greeting`
- `discourse.closing`
- `clause.intransitive_event`
- `clause.transitive_event`
- `clause.ditransitive_event`
- `clause.copular_classification`
- `clause.copular_attribute`
- `clause.existential`
- `clause.locative`
- `clause.possession`
- `clause.passive_event`
- `question.polar`
- `question.content`
- `directive.action`
- `coordination.clause`
- `relative.subject`
- `relative.object`
- `nominal.apposition`
- `comparison.comparative`
- `comparison.superlative`

A capability profile defines the exact subset a language must support.

## Strict consumption rule

A bridge variant succeeds only if it faithfully consumes all required semantic material in the `RealizationUnit`.

The adapter verifies that:

1. required slots are available;
2. every bridge placeholder is bound;
3. every lexical slot is consumed;
4. every communicatively relevant feature is consumed or explicitly acknowledged;
5. variant conditions match.

If, for example, an obligation contains action + machine + deadline and the bridge would realize only action + machine, realization fails instead of returning partial text.

## Versioning

- patch — clarification/tests only;
- minor — additive operation/features with old behavior preserved;
- major — incompatible operation semantics or role/feature changes.

Runtime artifacts declare their exact compatible contract version.
