# Setup & Quickstart

## Requirements

- Python 3.12+
- the SemantiK Architect package/repository
- for real rendering: a released language RuntimeSet and the GF Python binding compatible with its PGF artifact

The core can validate requests and inspect configuration without a language RuntimeSet.

## Install from source

```bash
python -m pip install -e . --no-build-isolation
```

Or build and install a wheel for the **actual version declared by this snapshot** (`pyproject.toml`: `1.3.0a2`):

```bash
python -m pip wheel . --no-deps --wheel-dir dist
python -m pip install dist/semantik_architect-1.3.0a2-py3-none-any.whl
```

Use the wheel filename that was actually generated. The old `1.0.0` wheel
example referred to an earlier version; do not use it as the current release.

GF support is an optional package extra/environment dependency where available.

## Validate a request

```bash
semantik-architect validate-request examples/orgo_fr_request.json
```

This does not require a released language runtime.

## Configure runtimes

Place immutable RuntimeSets beneath a runtime root:

```text
runtime/
  activation.json                  # optional
  <runtime-set>/
    runtime.manifest.json
    capabilities.json
    bridge.json
    lexicon.json
    grammar.pgf
    profile-*.json
    conformance-*.json
```

Validate one:

```bash
semantik-architect --runtime-root runtime validate-runtime <runtime-set-id>
```

## Render

```bash
semantik-architect --runtime-root runtime render request.json
```

If the requested language/profile is not released or the RuntimeSet fails integrity/conformance checks, SA fails explicitly.
