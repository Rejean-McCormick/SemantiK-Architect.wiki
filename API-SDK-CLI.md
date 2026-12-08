# API, SDK & CLI — SemantiK Architect

All driving adapters delegate to the same application boundary. A successful render is a communication result, not validation of the source assertion or permission to publish it. See [HTTP API](HTTP-API) for the deliberately smaller HTTP surface.

## Python SDK

The SDK class `SemantikArchitect` supports construction with `from_runtime_root`, validation, planning diagnostics, realization, capabilities and RuntimeSet validation. The CLI also calls `project_mathkristal` and `render_mathkristal` for explicit formula projections. A raw domain object is not a communication request.

## Installed CLI

Use `semantik-architect --runtime-root runtime COMMAND ...` or the source entrypoint `python -m semantik_architect.adapters.inbound.cli.main` with its package on the Python path. Global `--runtime-root` defaults to `runtime`.

| Command | Arguments | Meaning |
|---|---|---|
| `validate-request` | `REQUEST` | Validate canonical request |
| `explain` | `REQUEST` | Planning/runtime diagnostic |
| `render` | `REQUEST` | Run declared realization pipeline |
| `capabilities` | — | List admitted runtime capabilities |
| `validate-runtime` | `RUNTIME_SET_ID` | Validate one runtime identity |
| `conformance` | `SUITE` or `--suite SUITE`; optional `--runtime-set-id`, `--output`, `--candidate-dir` | Test exact suite; reject inconsistent runtime IDs; candidate suite must be locked |
| `serve` | `--host 127.0.0.1 --port 8765` | Local reference HTTP adapter |
| `project-math` | `FORMULA --language TAG`; optional `--locale`, `--mode PURE/NATURAL`, `--profile` | Structure-first formula projection |
| `render-math` | same | Realize through explicit math profile |

For `REQUEST`, `FORMULA`, recipes and batch inputs passed through `_load`, `-` reads JSON from stdin. Math mode defaults to `PURE`. Math candidates do not parse LaTeX to invent formula semantics.

## Development-only candidate operations

| Command | Inputs |
|---|---|
| `preview-candidate` | `REQUEST --candidate-dir DIR --runtime-set-id ID` |
| `preview-candidate-batch` | `BATCH --candidate-dir DIR --runtime-set-id ID` |
| `defluens-attribute-request` | `--subject --attribute --polarity --tense` |
| `defluens-core-catalog` | — |
| `defluens-core-request` | `RECIPE` |
| `defluens-core-batch` | `BATCH` |
| `defluens-intents` | — |
| `inspect-dik-lexicon` | `--bundle FILE` |

The single-candidate preview rejects a missing `pipeline.lock.json` and reports `CANDIDATE_PREVIEW`, `DEVELOPMENT_ONLY_REAL_GF`, `released: false`, `activated: false`, `linguistically_certified: false`. Compiling a PGF and previewing a candidate are separate from releasing a RuntimeSet. The typed Defluens operations are bounded development surfaces, not a production language certification.

## Diagnostics and output

`explain` describes choices; `validate-runtime` or `conformance` can fail without a successful realization. CLI JSON and error envelopes remain machine-readable. Do not interpret a process start or a parseable result as a qualified output.

Source: `src/semantik_architect/adapters/inbound/cli/main.py`, `pyproject.toml`, `README.md`. Parser and dispatch inspected, not executed. See [Errors & Troubleshooting](Errors-and-Troubleshooting).
