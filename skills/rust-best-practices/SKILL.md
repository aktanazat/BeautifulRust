---
name: rust-best-practices
description: >-
  Write or review idiomatic, robust Rust. Use whenever you write, refactor, debug, explain,
  review, audit or critique Rust: crates, modules, traits, error types, async, unsafe/FFI,
  Cargo.toml, tests, rustdoc, clippy, rustfmt, .rs files, diffs and PRs.
---

# Rust best practices

Library code (anything with external users) follows the API rules strictly; application
code favors concrete types and `anyhow` errors. If `Cargo.toml` depends on `bevy` or
`bevy_ecs`, read `references/bevy.md` first. Reviews follow `../rust-review/SKILL.md`.

## Before you hand back code

```bash
cargo fmt
cargo clippy --all-targets --all-features -- -D warnings
cargo test
cargo doc --no-deps   # libraries
```

- Fix lints. A wrong one gets `#[expect(clippy::name, reason = "...")]` on the narrowest
  item; `#[allow]` only in generated code. Never `#![deny(warnings)]` in source.
- Lints live in `Cargo.toml` `[lints]`; if none, suggest `lints/lints.toml` and
  `lints/clippy.toml` from https://github.com/morganlinton/BeautifulRust (`rust-version` 1.81+).

## Ownership and borrowing

- Never clone to end a borrow: shorten it with a `let` or block, `mem::take`/`Option::take`,
  split the struct, or use indices.
- Parameters: `&str`, `&[T]`, `&T`, `Option<&T>`, never `&String`/`&Vec<T>`/`&Box<T>`/
  `&Option<T>`. Paths are `Path`/`PathBuf`, never `String`. Take `T` by value when you
  store it. Return values, not `&mut` out-parameters.
- No `Rc`, `Arc`, `Box` or `RefCell` in public signatures; constructors return `Self`.

## Types and API design

- No `get_` prefix (`name()`, `name_mut()`); getters return `&T`/`Option<&T>`. `as_` free,
  `to_` costly, `into_` consumes. No `Manager`/`Util` names.
- No `bool` parameters in shared signatures: a two-variant enum or two methods.
- Newtypes for units and IDs, validated in `TryFrom`/`FromStr`. `Option`, never sentinels.
- Derive every std trait the fields allow: `Debug` on every public type, `Clone`,
  `PartialEq`/`Eq`, `PartialOrd`/`Ord`, `Hash`, `Default`. `Display` for errors and
  readable types. A hand-written `Ord` needs `PartialEq`, `PartialOrd` and `Hash` over
  the same fields.
- Implement `From`/`TryFrom` (never `Into`) and `FromStr` (not an ad-hoc `from_str`).
- Fields private unless passive data; `pub(crate)`; `#[non_exhaustive]` on growable
  public enums. Re-export individually, never by glob. Gate `serde` behind a feature.
- `new()` agrees with `Default`; beyond two optional parameters, a builder.

## Refactoring someone else's code

- Fix every smell the request covers; keep public behavior identical unless the change is
  the point (panic-to-`Err` is wanted).
- A change list gives each change a one-line reason, every public signature before and
  after, and behavior deliberately left unchanged. Leave unrelated code alone.

## Errors and panics

- `Option` for normal absence, `Result` for failures, panics only for bugs. No
  `unwrap()`/`expect()` in library code outside tests; never panic on bad input.
- Pattern-match, never `if x.is_some() { x.unwrap() }`.
- Library errors: a dedicated type with `Display` + `std::error::Error`, `Send + Sync +
  'static`, `source()`; never `()`, `String`, `Box<dyn Error>` or `anyhow` publicly.
  Messages lowercase without trailing punctuation.
- Applications: `anyhow` with `.context(..)` naming the file, line or value. `main`
  returns `Result`. Count and skip bad records instead of aborting.
- `Drop` never fails or blocks; offer `close(self) -> Result<()>`.

## Idioms

- `format!` with inline args, never `+` chains. Output never depends on `HashMap` order:
  sort or use `BTreeMap`.
- Drop guards bind a name (`let _guard`). No glob imports except `use super::*` in tests
  and framework preludes.
- Magic numbers become `const`s; log with `tracing`, not `println!`.

## Concurrency and async

- Public futures are `Send`. No `RefCell` borrow or `MutexGuard` across `.await`.
- One lock per invariant, short scopes; prefer channels. CPU work goes to
  `spawn_blocking`. Libraries don't assume a runtime.

## Unsafe and FFI

- Every `unsafe` block gets `// SAFETY:`, every `unsafe fn` a `# Safety` section; enable
  `unsafe_op_in_unsafe_fn`. Wrap in a safe API; run Miri.
- No `transmute` for enums or lifetimes; no `unsafe impl Send` to silence the compiler.
- FFI: `#[repr(C)]`, `CString`/`CStr`, free on the allocating side, `catch_unwind` at the
  boundary, `bindgen` in a `foo-sys` crate.

## Crates and dependencies

- Version ranges (`"1"`, `"1.4"`), never `"*"`. Commit `Cargo.lock` for binaries.
- Features additive (`std`, `serde`). Semver breaks: removed items, new variants on
  exhaustive enums, new trait bounds.

## Docs

- `///` on every public item with `# Errors`, `# Panics`, `# Safety` as applicable.
- Doc examples use `?` with a hidden `fn main() -> Result<..>`, never `unwrap()`.

## Tests

- Logic lives outside `main` and is unit-tested; integration tests in `tests/`. Test the
  rules, including edge cases. `assert_eq!(got, want, "input {input:?}")`.
- No test-only constructors or features. Fuzz untrusted parsers (`cargo fuzz`).

## Performance

Measure first, then `with_capacity`, reused buffers, `Box<str>`/`Arc<str>`.
