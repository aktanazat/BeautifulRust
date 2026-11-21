---
name: rust-best-practices
description: >-
  Write or review idiomatic, robust Rust. Use whenever you write, refactor, debug, explain,
  review, audit or critique Rust: crates, modules, traits, error types, async, unsafe/FFI,
  Cargo.toml, tests, rustdoc, clippy, rustfmt, .rs files, diffs and PRs.
---

# Rust best practices

Positions where agents commonly go wrong. Library code (anything with external users)
follows the API rules strictly; application code favors concrete types, `anyhow`-style
errors, and no speculative generality. If `Cargo.toml` depends on `bevy` or `bevy_ecs`,
read `references/bevy.md` first. A review, audit or critique follows
`../rust-review/SKILL.md`.

## Before you hand back code

```bash
cargo fmt
cargo clippy --all-targets --all-features -- -D warnings
cargo test
cargo doc --no-deps   # libraries
```

- Fix lints rather than silence them. When one is wrong for an item, use
  `#[expect(clippy::name, reason = "...")]` on the narrowest item; `#[allow]` only in
  generated or macro code.
- Never `#![deny(warnings)]` in source; enforce `-D warnings` in CI.
- Configure lints in `Cargo.toml` `[lints]` / `[workspace.lints]`. If a project has none,
  suggest `lints/lints.toml` and `lints/clippy.toml` from
  https://github.com/morganlinton/BeautifulRust (needs `rust-version` 1.81+).

## Ownership and borrowing

- Don't clone to end a borrow. First: a named `let` or a block to shorten the borrow;
  `std::mem::take` / `mem::replace` / `Option::take` to move out of `&mut`; split a struct
  so disjoint fields borrow separately; indices into an owning `Vec` as a last resort.
- Parameters take the most general borrow: `&str` not `&String`, `&[T]` not `&Vec<T>`,
  `&T` not `&Box<T>`, `Option<&T>` not `&Option<T>`. `impl AsRef<Path>` / `AsRef<str>` is
  fine on read-only parameters, never on struct fields (store `PathBuf`, `String`).
  Libraries that only iterate take `impl IntoIterator<Item = T>`.
- Paths are `Path` / `PathBuf`, never bare `String`.
- Take `T` by value when you store or consume it, not `&T` plus an internal clone. Return
  tuples or structs, not `&mut` out-parameters (caller-owned buffers excepted).
- Prefer owned data in structs; a lifetime on a type gets a descriptive name (`'src`).
- No `Rc`, `Arc`, `Box`, or `RefCell` in public signatures: constructors return `Self`,
  not `Rc<RefCell<Self>>`. A shared service implements cheap `Clone` over `Arc<Inner>`.

## Types and API design

- No `get_` prefix: `fn name(&self) -> &str`, `name_mut`. Getters return `Option<&T>` /
  `&T`, not clones. `as_` free, `to_` costly, `into_` consumes. Error types read
  verb-object-error (`ParseBoolError`). No `Manager`/`Service`/`Helper`/`Util` names; no
  module name repeated in the type (`foo::Id`).
- No `bool` parameters in public or shared signatures: use a two-variant enum or two
  methods (`report()` / `report_verbose()`). When refactoring, an existing `bool`
  parameter is a smell to remove.
- Newtypes for units and IDs; one encoding an invariant validates in `TryFrom` /
  `FromStr` / `try_new` and has no infallible `From` from the raw type.
- `Option` for absence, never sentinels; data-carrying enums instead of "X only valid if
  Y"; `bitflags` for independent flags.
- Derive every std trait the fields allow: `Debug` on every public type (hand-write to
  redact secrets), `Clone`, `PartialEq`/`Eq`, `PartialOrd`/`Ord` (never `PartialOrd`
  alone when a total order exists), `Hash`, `Default`; `Copy` only for small types.
  `Display` for errors and anything meant to be read. `#[must_use]` on pure functions.
- A hand-written `Ord` needs hand-written `PartialEq`, `PartialOrd`, and `Hash` comparing
  the same fields; document which fields equality ignores.
- Implement `From`/`TryFrom` (never `Into`), `FromStr` (not an ad-hoc `from_str`),
  `FromIterator`/`Extend` on collections. Prefer `from`/`into` to lossy `as`. `Deref`
  only on smart pointers, never for inheritance.
- No trait bounds on struct definitions; put them on `impl` blocks.
- Provide `new()` agreeing with `Default`. Beyond two optional parameters, a builder:
  `Foo::builder()`, setters named after fields, `build() -> Result<Foo, Error>`.
- Private by default; fields private unless the struct is passive data. Prefer
  `pub(crate)`. `#[non_exhaustive]` on public enums and public-field structs that may
  grow; seal traits not meant for downstream impls.
- Expose each item at one path; re-export individually, never by glob. Don't leak
  third-party types; gate `serde` impls behind a `serde` feature.
- Traits only for generic programming or extension traits; essential functionality is
  inherent. Prefer concrete types, then generics, then `dyn` wrapped in your own struct.
  Closures: most general `Fn*` bound, closure parameter last.
- Macros only when functions and generics can't; prefer `macro_rules!`.

## Refactoring someone else's code

- Fix every smell the request covers: borrow-checker clones, `&String`/`&Vec<T>` params,
  `unwrap` on fallible paths, `Rc<RefCell<_>>` in signatures, `get_` getters, `bool`
  params, `+` concatenation, `#![deny(warnings)]`, error types without `Error`,
  `HashMap` iteration order in output.
- Keep public behavior identical unless changing it is the point. Panic-to-`Err` is
  wanted; dropping variants, derives, or constructor arguments is not.
- When asked for a change list, give each change a one-line reason, show every public
  signature change before and after, and name behavior deliberately left unchanged.
- Preserve and flag quirks you don't understand. Pin untested behavior with tests first.
- Leave unrelated code alone: no renames or restructuring beyond what the task needs.

## Errors and panics

- `Option` when absence is normal, `Result` when the caller may need to know why,
  `panic!`/`assert!`/`expect("why")` only for bugs. Never panic on bad input; no
  `catch_unwind` as control flow. No `unwrap()`/`expect()` in library code outside tests
  and doc examples.
- Pattern-match instead of check-then-unwrap: `if let`, `let .. else`, combinators; never
  `if x.is_some() { x.unwrap() }`.
- Panic messages carry the values; prefer `expect("reason")` to `unwrap()`. Lock
  poisoning is fatal: `.lock().expect("lock poisoned")`.
- Library errors: a dedicated type implementing `Display` and `std::error::Error`,
  `Send + Sync + 'static`, with `source()` for wrapped causes; never `()`, `String`,
  `Box<dyn Error>`, or `anyhow::Error` publicly. Messages lowercase, no trailing
  punctuation. `From<Upstream>` for `?`. An enum per cause (`thiserror`) or a struct with
  private kind and `is_xxx()`; no crate-wide catch-all enum. Return consumed arguments
  inside the error.
- Applications: `anyhow`/`eyre` with `.context(..)`; messages name the failing file,
  line, or value. `main` returns `Result` (or an `ExitCode` derived from one) and never
  panics on bad input. Count and skip recoverable bad records; report per-item failures
  without aborting the run.
- `Drop` never fails, panics, or blocks; offer `close(self) -> Result<()>`.

## Idioms

- Iterators for short pipelines; collect fallible steps into `Result<Vec<_>, E>`; a
  `for` loop when the body is large. `for x in it` over `.for_each`.
- `format!`/`write!` with inline args, never `+` chains.
- Output never depends on `HashMap` iteration order: sort, or use `BTreeMap`.
- Annotate types on `.parse()`, `.collect()`, `.into()` where inference hides intent.
- Drop guards bind a name (`let _guard`); `let _ =` drops immediately.
- Imports: one `use` per module path; types unqualified, functions module-qualified
  (`mem::take`). No globs except `use super::*` in tests, `use Enum::*` locally, and a
  framework prelude like `bevy::prelude::*`. Don't define your own prelude.
- Magic numbers become documented `const`s. Log with `tracing`/`log`, not `println!`,
  except a CLI's own output.

## Concurrency and async

- Public types and returned futures are `Send`; pin it with a
  `const _: () = { const fn assert_send<T: Send>() {} assert_send::<MyClient>(); };`
  check. No `Rc` or `RefCell` borrow across `.await`.
- One lock per invariant, short scopes, no user closures under a lock, never return a
  `MutexGuard` publicly. Prefer channels.
- Long CPU work in async yields or goes to `spawn_blocking`. Libraries don't spawn
  threads or assume a runtime.

## Unsafe and FFI

- `unsafe` only for a novel abstraction, a benchmarked need, or FFI. Every block gets
  `// SAFETY:`; every `unsafe fn` a `# Safety` section; enable `unsafe_op_in_unsafe_fn`.
- Encapsulate in the smallest module behind a safe API; unsound safe functions are never
  acceptable. `unsafe` means "can cause UB", not "dangerous".
- No `transmute` for enums or lifetimes; no `unsafe impl Send` to silence the compiler.
  Run Miri.
- FFI: `#[repr(C)]`, `CString`/`CStr`, free on the allocating side, RAII wrappers, null
  checks returning `Result`, `catch_unwind` at the boundary, `bindgen` in a `foo-sys` crate.

## Crates and dependencies

- Flat `crates/` workspace, shared `[workspace.dependencies]` and `[workspace.lints]`.
- Leaf modules named after their primary item; group by use case, not by kind.
- Version ranges (`"1"`, `"1.4"`), never `"*"`. Commit `Cargo.lock` for binaries.
- Features additive and bare-named (`std`, `serde`); never `no-std` or test-only features.
- Semver breaks: removing items, adding variants to exhaustive enums, adding fields to
  constructible structs, adding trait bounds. Deprecate before removing.

## Docs

- `///` on every public item, `//!` on crates and public modules; one-line first
  sentence. Sections as applicable: `# Examples`, `# Errors` (any `Result`),
  `# Panics`, `# Safety`.
- Doc examples use `?` with a hidden `fn main() -> Result<..>`, never `unwrap()`.
- Document what the signature can't say; don't restate the name. `//` comments only for
  facts the code can't show. No `TODO`s or design essays.

## Tests

- Put logic in functions outside `main` and unit-test them; integration tests in
  `tests/` for public API. Test behavior and properties, including edge rules, not
  restated constants.
- Code reading the clock, randomness, or network takes it from its caller only when the
  product needs that seam; no test-only constructors or features.
- Fuzz untrusted parsers (`cargo fuzz`); benchmark with `criterion`/`divan`.
- Assertions carry context: `assert_eq!(got, want, "input {input:?}")`.

## Performance

Measure first. Then: `with_capacity`, reuse caller buffers, `Box<str>`/`Arc<str>` for
long-lived immutable data, faster hashers only for trusted keys, `mimalloc` in apps.
