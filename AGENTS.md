# AGENTS.md

Guidance for coding agents working in this repository.

## Scope and precedence

- This file applies to the whole repository.
- Follow direct user instructions first, then this file, then tool defaults.
- Keep changes minimal, focused, and consistent with existing patterns.

## Repository facts

- Language: Rust (library + CLI binary).
- Rust toolchain target in `Cargo.toml`: edition `2024`, rust-version `1.85`.
- Primary crate: `changelogs`.
- Main binary entrypoint: `src/main.rs`.
- Integration tests: `tests/golden.rs`, `tests/python_adapter.rs`.
- CI branch is `master` (see `.github/workflows/ci.yml`).

## Rule files check (Cursor / Copilot)

- No `.cursorrules` file found.
- No `.cursor/rules/` directory found.
- No `.github/copilot-instructions.md` found.
- If any of these files are added later, treat them as required policy input.

## Setup and common commands

- Install dependencies: `cargo fetch`.
- Build (debug): `cargo build` or `make build`.
- Build (release): `cargo build --release` or `make release`.
- Install local binary: `cargo install --path .` or `make install`.
- Run CLI locally: `cargo run -q -- <args>` or `make run ARGS="status"`.
- Clean build artifacts: `cargo clean` or `make clean`.

## Formatting and linting

- Format check (CI style): `cargo fmt --all -- --check`.
- Format write: `cargo fmt`.
- Clippy (CI style): `cargo clippy --workspace -- -D warnings`.
- Stricter local clippy (optional): `cargo clippy --all-targets --all-features -- -D warnings`.
- All-in-one local check: `make check`.
- Autofix helper: `make fix` (runs `cargo fmt` + `cargo clippy --fix`).

## Test commands

- Run all tests: `cargo test`.
- Run all tests quietly (Makefile style): `cargo test -- --quiet`.
- Run one integration test target: `cargo test --test golden`.
- Run one integration test function: `cargo test --test golden golden_single_crate_patch`.
- Run one integration test exactly: `cargo test --test golden golden_single_crate_patch -- --exact`.
- Run one Python adapter integration test: `cargo test --test python_adapter test_poetry_discover`.
- Run one unit test by path/name filter: `cargo test plan::tests::test_assemble_simple_bump`.
- Show test output: `cargo test <filter> -- --nocapture`.

## Golden tests and fixtures

- Fixture docs live in `tests/fixtures/README.md`.
- Golden test harness: `tests/golden.rs`.
- Update expected golden outputs: `UPDATE_GOLDENS=1 cargo test --test golden`.
- Review golden diffs carefully before commit.
- Fixture structure convention:
  - `tests/fixtures/<name>/packages.toml` (required)
  - `tests/fixtures/<name>/changelog/*.md` (required)
  - `tests/fixtures/<name>/config.toml` (optional)
  - `tests/fixtures/<name>/expected/*` (goldens)

## High-level code map

- `src/lib.rs`: public exports and shared types (`BumpType`).
- `src/error.rs`: crate error enum (`thiserror`) and crate `Result<T>` alias.
- `src/config.rs`: `.changelog/config.toml` model, defaults, load/save.
- `src/workspace.rs`: ecosystem detection, workspace discovery, package operations.
- `src/ecosystems/`: adapter abstraction and Rust/Python implementations.
- `src/changelog_entry.rs`: changelog parse/serialize/read/write/delete.
- `src/plan.rs`: release planning logic and dependency bump propagation.
- `src/changelog_writer.rs`: changelog markdown generation and file updates.
- `src/cli/*.rs`: CLI subcommand handlers (`add`, `status`, `version`, etc.).

## Code style guidelines

### Imports

- Prefer explicit imports; avoid wildcard imports outside test modules.
- Keep import groups stable and readable.
- Existing code commonly groups as crate imports, then third-party, then `std`.
- If a file already has an established import order, follow that file.

### Formatting

- Use rustfmt defaults; do not hand-format against formatter output.
- Keep lines and wrapping rustfmt-friendly (especially long `println!` and `format!`).
- Keep match arms and builder chains readable; split over multiple lines when needed.

### Types and ownership

- Use concrete structs/enums for domain concepts (`Workspace`, `PackageRelease`, etc.).
- Use `&str` / `&Path` for borrowed inputs; return owned `String`/`PathBuf` when needed.
- Prefer enums over stringly-typed state (example: `BumpType`, `Ecosystem`, `PublishResult`).
- Derive traits consistently (`Debug`, `Clone`, `PartialEq`, `Eq`, serde traits where needed).

### Naming conventions

- Types/traits/enums: `UpperCamelCase`.
- Functions/modules/variables: `snake_case`.
- Constants: `SCREAMING_SNAKE_CASE`.
- Test names usually start with `test_` (unit) or `golden_` (golden integration tests).

### Error handling

- In library code, prefer crate-level typed errors: `crate::error::Result<T>` / `Error`.
- In CLI entrypoints, `anyhow::Result<()>` is used for ergonomic command failures.
- Propagate errors with `?`; use `map_err` when adding contextual/domain-specific errors.
- Avoid `unwrap`/`expect` in production paths unless invariants are immediately proven.
- `unwrap` is acceptable in tests for setup/assertion brevity.

### Control flow and patterns

- Prefer early returns for invalid states (common throughout CLI/workspace code).
- Use `let Some(x) = ... else { ... };` for clear option handling.
- Keep functions focused; extract helpers for reusable parsing/transformation logic.
- Sort deterministic outputs where useful (`releases.sort_by`, sorted warnings/authors).

### I/O and external commands

- Use `std::process::Command` with explicit args arrays.
- Validate command success and surface stderr/stdout on failure.
- Be explicit with filesystem writes; preserve existing file structure and headers.
- For manifest edits, prefer `toml_edit` to preserve formatting where possible.

### Serialization and config

- Use serde derives for TOML/YAML-facing structs.
- Add `#[serde(default)]` and explicit default helpers for backward-compatible config.
- Keep config schema changes reflected in `Config::default_toml()` and tests.

## Testing expectations for code changes

- Minimum before merge: `cargo fmt --all -- --check`, `cargo clippy --workspace -- -D warnings`, `cargo test`.
- If changing fixture behavior or changelog rendering, run `cargo test --test golden`.
- If changing Python adapter behavior, run `cargo test --test python_adapter`.
- If goldens changed intentionally, run with `UPDATE_GOLDENS=1` and verify diffs.

## Change hygiene

- Do not commit secrets (for example `.env` files or tokens).
- Avoid unrelated refactors in focused fixes.
- Keep public behavior and docs aligned (update `README.md` when CLI behavior changes).
- Preserve compatibility with both Rust and Python ecosystem flows where relevant.
