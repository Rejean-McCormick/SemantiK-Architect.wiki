# Contract shapes in the snapshot

**Snapshot / référence : 2026-12-07.** Shapes do not prove linguistic correctness, runtime coverage or actual availability of a language.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](Communication-Request) · [Home](Home)

## `schemas/communication_request.schema.json`

SHA-256: `0a9f6510ccaa889aaeef84b220f6c10b0f79b80c3453395e49ea04c5b8314292`

- `$id`: `"urn:semantik-architect:schema:communication-request:1.0"`
- `title`: `"SemantiK Architect CommunicationRequest v1.0"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schema_version` | yes | const="1.0" |
| `request_id` | no | type="string"; minLength=1 |
| `semantic_graph` | yes | $ref="#/$defs/semanticGraph" |
| `obligations` | yes | type="array"; minItems=1; items: $ref="#/$defs/obligation" |
| `supporting_context` | no | type="array"; items: $ref="#/$defs/supportEntry" |
| `context` | yes | $ref="#/$defs/context" |
| `constraints` | yes | $ref="#/$defs/constraints" |
| `capability_profile` | yes | type="string"; pattern="^[a-z][a-z0-9-]*-[0-9]+$" |
| `runtime_selector` | no | type="object"; additionalProperties=false |
| `deadline` | no | type="string"; format="date-time" |

Named definitions: `semanticRef`, `localId`, `node`, `argument`, `statement`, `semanticGraph`, `obligation`, `supportEntry`, `context`, `constraints`.

## `schemas/communication_result.schema.json`

SHA-256: `c9964d4a0f57712ab36600173b717473bef0ff2e6c4fa5413bd7ebe91f3d0454`

- `$id`: `"urn:semantik-architect:schema:communication-result:1.0"`
- `title`: `"CommunicationResult v1.0"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schema_version` | yes | const="1.0" |
| `language` | yes | type="string" |
| `locale` | no | type="string" |
| `blocks` | yes | type="array"; items: $ref="#/$defs/block" |
| `plain_text` | no | type="string" |
| `coverage` | yes | type="array"; items: type="object" |
| `source_refs` | no | type="array"; items: type="string" |
| `runtime` | yes | type="object"; additionalProperties=false |
| `deterministic_result_id` | yes | type="string"; minLength=1 |
| `operational` | no | type="object"; additionalProperties=true |

Named definitions: `block`.

## `schemas/capability_profile.schema.json`

SHA-256: `57a104d772a632c8b9e02e00f227e6e24508d13ec393962912b4d355ae1a3897`

- `$id`: `"urn:semantik-architect:schema:capability-profile:1.0"`
- `title`: `"Capability Profile v1.0"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schema_version` | yes | const="1.0" |
| `profile_id` | yes | type="string"; pattern="^[a-z][a-z0-9-]*$" |
| `profile_version` | yes | type="integer"; minimum=1 |
| `extends` | no | type="array"; items: type="string" |
| `required_operations` | yes | type="array"; uniqueItems=true; items: type="string" |
| `required_features` | yes | type="array"; uniqueItems=true; items: type="string" |
| `required_block_kinds` | yes | type="array"; uniqueItems=true; items: enum=["utterance","question","list","label_value","notice","heading"] |
| `register_requirements` | no | type="array"; uniqueItems=true; items: type="string" |
| `locale_requirements` | no | type="array"; uniqueItems=true; items: type="string" |
| `test_suite_ref` | yes | type="string" |
| `notes` | no | type="string" |

## `schemas/error_envelope.schema.json`

SHA-256: `eff986fcb33a6c1ea4d705f8136539879b6ad530c92de297e66d3e3b7887ef40`

- `$id`: `"urn:semantik-architect:schema:error-envelope:1.0"`
- `title`: `"Error Envelope v1.0"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schema_version` | yes | const="1.0" |
| `code` | yes | type="string"; pattern="^SA-[A-Z]{2,4}-[0-9]{3}$" |
| `category` | yes | type="string" |
| `stage` | yes | type="string" |
| `message_safe` | yes | type="string" |
| `retryable` | yes | type="boolean" |
| `request_id` | no | type="string" |
| `runtime_set_id` | no | type="string" |
| `details` | no | type="object"; additionalProperties=true |
