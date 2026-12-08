# Errors & Troubleshooting

SA fails closed on semantic, language and runtime correctness.

## Stable v1 machine codes

> Source: `docs/reference/ERROR_CODE_REGISTRY.md`. The scope, version and qualification limits of the cited source apply; no tests were rerun for this wiki update.

Status: **normative registry**

Stable v1 machine codes:

| Code | Category | Retryable by same input/runtime? |
|---|---|---|
| SA-REQ-001 | REQUEST_INVALID | No |
| SA-SEM-001 | SEMANTIC_UNMAPPABLE | No |
| SA-SEM-002 | OBLIGATION_UNCOVERED | No |
| SA-CON-001 | CONSTRAINT_UNSATISFIABLE | No |
| SA-LANG-001 | LANGUAGE_UNAVAILABLE | No |
| SA-LANG-002 | PROFILE_UNAVAILABLE | No |
| SA-LANG-003 | LANGUAGE_PLANNING_FAILED | No |
| SA-LEX-001 | LEXICAL_KNOWLEDGE_MISSING | No |
| SA-LEX-002 | LEXICAL_BINDING_FAILED | No |
| SA-LEX-003 | LEXICAL_SOURCE_CONFLICT | No |
| SA-GF-001 | GF_CONTRACT_INCOMPATIBLE | No |
| SA-GF-002 | REALIZATION_FAILED | Usually no; artifact/input must change |
| SA-RUN-001 | RUNTIME_MISSING | Operationally possible after deployment fix |
| SA-RUN-002 | RUNTIME_INTEGRITY_FAILED | No until artifact replaced |
| SA-RUN-003 | RUNTIME_NOT_READY | Operationally possible |
| SA-ADP-001 | ADAPTER_CONTRACT_FAILED | Depends on upstream/input |
| SA-OPS-001 | DEADLINE_EXCEEDED | Yes only with new deadline/resource state |
| SA-OPS-002 | CANCELLED | Yes with new request |
| SA-INT-001 | INTERNAL_INVARIANT_BROKEN | No; software defect |

Codes are not reused for different meanings within major version 1.

## Error envelope

```json
{
  "schema_version": "1.0",
  "code": "SA-LEX-002",
  "category": "LEXICAL_BINDING_FAILED",
  "stage": "lexical_binding",
  "message_safe": "...",
  "retryable": false,
  "request_id": "...",
  "runtime_set_id": "...",
  "details": {}
}
```

## Stable v1 codes

| Code | Meaning |
|---|---|
| `SA-REQ-001` | invalid request |
| `SA-SEM-001` | semantic content cannot be mapped |
| `SA-SEM-002` | obligation/semantic coverage failure |
| `SA-CON-001` | unsatisfiable presentation constraint |
| `SA-LANG-001` | language unavailable |
| `SA-LANG-002` | capability profile unavailable/not admitted |
| `SA-LANG-003` | language planning failed |
| `SA-LEX-001` | lexical knowledge missing/invalid |
| `SA-LEX-002` | exact lexical binding failed |
| `SA-GF-001` | SA↔GF contract/bridge incompatibility |
| `SA-GF-002` | GF realization failed |
| `SA-RUN-001` | RuntimeSet missing |
| `SA-RUN-002` | runtime integrity failed |
| `SA-RUN-003` | runtime not ready/ambiguous |
| `SA-ADP-001` | adapter contract failed |
| `SA-OPS-001` | deadline exceeded |
| `SA-OPS-002` | request cancelled |
| `SA-INT-001` | internal invariant broken |

## Common diagnosis path

### Language/profile unavailable

Check the capability manifest and release state. Production calls require `RELEASED`.

### Runtime integrity failed

Recompute/check artifact hashes. Do not patch a released runtime in place.

### Lexical binding failed

The semantic concept has no exact admitted lexical binding for the requested runtime/language. Fix the lexical artifact and release a new RuntimeSet.

### GF contract failure

The bridge does not support the selected operation or does not consume all semantic slots/features. Fix the bridge/grammar and reconform.

### Constraint unsatisfiable

The requested format/length cannot be honored without semantic loss. Change the request constraints; SA will not truncate required meaning silently.
