# bambara-text-normalization — agent rules (workspace stub, 2026-12-13)

Fork of `MALIBA-AI/bambara-text-normalization` (remote `origin` = upstream,
`fork` = utachicodes). Sync from `origin` before branching; push to `fork`.

## Verify
- Prereq (once per environment): `pip install -e .` — without it pytest
  fails with `ModuleNotFoundError: bambara_normalizer` (src-layout package).
- `python3 -m pytest tests/ -q`
- `ruff check .` · `isort . --check-only` (pre-commit: `pre-commit install`)

## Rules
- Branch `feature/…` / `fix/…` → PR (per CONTRIBUTING.md). Conventional
  commits, SemVer; version bump lives in `src/bambara_normalizer/__init__.py`.
- Orthographic variants are features, not bugs: normalization must respect
  valid variation (WER/CER presets) — tests in `tests/` are the spec.
  Known seed gap: metadata URLs disagree across pyproject/README — fix in a
  small dedicated PR, don't drive-by.
