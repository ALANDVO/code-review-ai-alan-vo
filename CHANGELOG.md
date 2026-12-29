# Changelog

## 1.11.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.10.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.9.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.8.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.7.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## [1.6.1] - unreleased

### Added
- Rust-specific static analysis rules and evaluation samples (continued):
  - SEC014: `unwrap()` panic risk detection (high, security, CWE-248)
  - SEC015: `expect()` with static message panic risk (high, security, CWE-248)
  - BUG008: `println!()` macro in production code (low, bug)
  - MAINT004: `todo!()` / `unimplemented!()` unfinished implementation (low, maintainability)
- 7 Rust evaluation samples covering the new rules (RS-SEC-001 through RS-CLEAN-001)
- Targeted test `test_rust_evaluation_integration` for evaluation pipeline verification

### Changed
- Updated `feature-plan.json` to track `continue-implementation` feature
- Updated `PLAN.md` with completed/next feature status
- Updated `STATUS.md` with checkpoint progress

### Fixed
- Fixed duplicate test function definition issue in `backend/tests/test_main.py`
- Verified all 53 backend tests pass (including new Rust evaluation integration test)

## 1.6.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.5.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.4.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.3.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.2.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

## 1.1.0 — work-in-progress checkpoint

Partial code published for continued development. Known issues: STATUS.md.

### Added
- SARIF 2.1.0 export for static analysis findings (`GET /api/reviews/{id}/sarif` and `GET /api/reviews/sarif`) with filtering by language, search, and severity.
- SARIF export service (`backend/app/services/sarif_export.py`) with proper rule deduplication, CWE mapping, and SARIF schema validation.
- Backend tests for single-review export, multi-review export, and filtered exports.

## [1.0.0] - 2026-10-09

## Unreleased

### Added
- Rust-specific static analysis rules and evaluation samples:
  - SEC014: `unwrap()` panic risk detection (high, security, CWE-248)
  - SEC015: `expect()` with static message panic risk (high, security, CWE-248)
  - BUG008: `println!()` macro in production code (low, bug)
  - MAINT004: `todo!()` / `unimplemented!()` unfinished implementation (low, maintainability)
- 7 Rust evaluation samples covering the new rules (RS-SEC-001 through RS-CLEAN-001)
- Evaluation baseline expanded to 32 samples with 96.88% pass rate

- Add parameterized `search` and `severity` filters to `GET /api/reviews` and wire live `/api/stats` summary metrics and filter controls into the review history dashboard.
- Add local source/diff file import to the review submission form and scope `security_scan` submissions to security rules by default.
- Load product version dynamically from `VERSION` metadata in `backend/app/main.py` and return total persisted benchmark count in `GET /api/evals`.
- Add backend tests for `security_scan` scoping, search/severity filtering, LLM advisor adapters/error redaction, and admin evaluation pagination, plus frontend tests for signed OIDC PKCE callback verification and dashboard filtering.
- Add incremental roadmap tracking (`feature-plan.json`, `PLAN.md`, `STATUS.md`).
- Add a modular FastAPI backend and React dashboard for stored code reviews, deterministic security findings, and reproducible rule evaluation.
- Preserve the original command-line review interface.
- Isolate each application database and validate bearer-token claims against its configured identity provider.
- Add PKCE sign-in with signed ID-token validation, role controls, and memory-only access tokens.
- Add frontend build, authentication-boundary tests, container packaging, and public-runner CI.
- Correct the browser diff payload so findings use changed-file line numbers, and make the dashboard responsive on mobile.
- Verify real browser create/read/export workflows and a local OIDC protocol fixture through PKCE, signed tokens, authorized review creation, and administrator evaluation.

---

Alan Vo · [alanvo.net](https://alanvo.net) · [X: @alanvoasi](https://x.com/alanvoasi)
