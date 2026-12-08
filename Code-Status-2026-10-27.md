# Source-Verified Code Status — October 27, 2026

> **Scope:** local source snapshot dated October 27, 2026, compared with the supplied wiki pages. Tests were not rerun, and the live GitHub Wiki was not checked.

## Verified release line and added math profile

`pyproject.toml` declares **SemantiK Architect `1.3.0a2`**, represented as **1.3.0-alpha.2** in the README. In addition to the implemented deterministic semantic-to-human pipeline, source and contract tests now cover the **MathKristal Formula IR 1.0.0 ACL**, canonical graph projection with source traceability, `math-pure-1` and `math-natural-1` plans, Formula IR → Dedukti serialization and the `math.informalize_formula` operation through an Informath `RealizerPort` adapter. Unit tests exist at `tests/unit/test_mathkristal_acl.py` and `tests/unit/test_informath_math_realizer.py`.

## Not production-ready yet

The math profile is **candidate-only**: a real Informath runtime must be pinned, hashed and pass profile/language conformance. The current snapshot does not bundle a released production Informath RuntimeSet, and must not silently use French/English text templates as fallback.

The upstream `kristal_state/6.0` articulation boundary and Kristal/Kristall `7.0.0-draft.3.2` alignment are *integration boundaries*, not transfer of semantic truth authority to SemantiK Architect. Upstream systems choose what must be said; SemantiK decides how to articulate it faithfully.

## Source references

`README.md`, `pyproject.toml`, `docs/22_IMPLEMENTATION_STATUS.md`, `docs/reference/INFORMATH_MATH_REALIZATION.md`, `docs/reference/MATHKRISTAL_FORMULA_IR_PROJECTION.md`, `tests/unit/test_mathkristal_acl.py`, `tests/unit/test_informath_math_realizer.py`.
