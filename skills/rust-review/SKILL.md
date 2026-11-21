---
name: rust-review
description: >-
  Review Rust code (file, module, crate, diff, PR) and write a prioritized report where
  each finding cites a rule and a code fix. Use for review, audit, critique, "check", or
  "what's wrong with / make more idiomatic" requests on Rust.
---

# Rust review

The output is a review in `REVIEW.md` (or chat if asked), not a rewrite: leave the code
unchanged and never include a rewritten full module. The rules are the
`rust-best-practices` skill's; read it if installed.

## Scope

- Review exactly what was pointed at; for a diff, the changed lines and what they break.
- Say at the top whether it is a library (API rules strict) or an application.
- Respect the edition and MSRV in `Cargo.toml`.
- If it depends on `bevy`/`bevy_ecs`, first read `bevy.md` in the `rust-best-practices`
  skill's references. Never flag by-value system parameters, `use bevy::prelude::*`, or
  public fields on plain-data components; for `type_complexity`, recommend a crate-level
  allow or a type alias, not splitting the system.

## Tools

If a toolchain exists, run `cargo fmt --check`,
`cargo clippy --all-targets --all-features -- -W clippy::pedantic`, and `cargo test`; group
repeated warnings into one finding. If not, say so.

## Priority order

1. Correctness and soundness: `unsafe` without `// SAFETY:`, unsound safe APIs,
   `unwrap`/`expect`/indexing/wrapping casts reachable from input, `Ord`/`PartialEq`/`Hash`
   disagreement, `MutexGuard` across `.await`, Bevy B0001 query conflicts, unordered
   systems reading each other's deferred `Commands`, unwrapped `single()`/`get()`.
2. Errors: error types without `Display` + `std::error::Error`; `()`/`String`/`anyhow` as
   a library error; `map_err(|_| ..)` losing context; panics for expected failures.
3. API: `&String`/`&Vec<T>`/`&Box<T>` params; `bool` params; `Rc`/`RefCell`/`Arc` in
   public signatures; missing `Debug`/`Display`/`Default`/`FromStr`; `get_` getters;
   missing `#[non_exhaustive]`.
4. Idiom: borrow-checker clones, check-then-unwrap, `+` string building, `HashMap`
   iteration order in output, `#![deny(warnings)]` in source (enforce in CI instead),
   `#[allow]` without reason.
5. Docs and tests: missing `# Errors`/`# Panics`/`# Safety`, doc examples with `unwrap()`,
   untested logic.

## Report

~~~markdown
# Rust review: <target>

<What it does, library or app, verdict, the top fix, whether clippy/tests ran.>

## Must fix
### 1. <Title> (`src/file.rs:42`)
**Rule:** <name and source, e.g. "C-GOOD-ERR, Rust API Guidelines">
**Problem:** <what breaks, one or two sentences>
**Fix:**
```rust
<smallest change>
```

## Should fix
## Consider
## What's already good
- <2 to 4 specific things>
~~~

- Must fix: bugs, soundness holes, reachable panics, API mistakes that become breaking
  once published. Should fix: real cost. Consider: style and deliberate quirks.
- Every finding cites `file:line` (or `whole file`) and a look-up-able rule: an API
  Guidelines code (`C-GETTER`, `C-COMMON-TRAITS`, `C-GOOD-ERR`, `C-CALLER-CONTROL`,
  `C-CUSTOM-TYPE`, `C-STRUCT-PRIVATE`, `C-QUESTION-MARK`), an Effective Rust item (3
  Option/Result transforms, 4 Error types, 18 don't panic, 22 visibility, 29 Clippy), a
  Microsoft code (`M-PANIC-ON-BUG`, `M-PANIC-IS-STOP`, `M-AVOID-WRAPPERS`,
  `M-STRONG-TYPES`, `M-LINT-OVERRIDE-EXPECT`, `M-PUBLIC-DEBUG`), a clippy lint, or Bevy's
  docs/error code.
- Show each fix as code, only the changed lines. Group repeats into one finding.
- Five to ten findings for a short file; don't bury a bug among nits.
- If the project has no `[lints]` table, end by suggesting `lints/lints.toml` and
  `lints/clippy.toml` from https://github.com/morganlinton/BeautifulRust, naming findings
  it would have caught.
