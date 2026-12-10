---
name: rust-review
description: >-
  Review Rust code (file, module, crate, diff, PR) and write a prioritized report where
  each finding cites a rule and a code fix. Use for review, audit, critique, "check", or
  "what's wrong with / make more idiomatic" requests on Rust.
---

# Rust review

Write the review to `REVIEW.md` (or chat if asked). Leave the code unchanged; never include
a rewritten module. The rules are the `rust-best-practices` skill's.

- Review exactly what was pointed at; for a diff, the changed lines and what they break.
  Say whether it is a library or an application; respect the edition and MSRV.
- Bevy crates: first read `bevy.md` in the `rust-best-practices` skill's references. Never flag by-value
  system parameters, `use bevy::prelude::*`, or public fields on plain-data components;
  `type_complexity` gets a crate-level allow or a type alias.
- Run `cargo fmt --check`, `cargo clippy --all-targets --all-features -- -W clippy::pedantic`
  and `cargo test` if a toolchain exists; else say so.

## Priority

1. Soundness: `unsafe` without `// SAFETY:`, panics reachable from input, `Ord`/`Hash`
   disagreement, `MutexGuard` across `.await`, Bevy B0001 conflicts, unordered systems
   reading deferred `Commands`, unwrapped `single()`/`get()`.
2. Errors: no `Display` + `Error`; `String`/`anyhow` as a library error; `map_err(|_| ..)`.
3. API: `&String`/`&Vec<T>` params, `bool` params, `Rc`/`RefCell` in public signatures,
   missing common traits, `get_` getters.
4. Idiom: borrow-checker clones, check-then-unwrap, `+` string building, `HashMap` order
   in output, `#![deny(warnings)]` in source, `#[allow]` without reason.
5. Docs and tests: missing `# Errors`/`# Panics`/`# Safety`, `unwrap()` in doc examples.

## Report

~~~markdown
# Rust review: <target>

<What it does, library or app, verdict, top fix, whether clippy/tests ran.>

## Must fix
### 1. <Title> (`src/file.rs:42`)
**Rule:** <name and source, e.g. "C-GOOD-ERR, Rust API Guidelines">
**Problem:** <one or two sentences>
**Fix:**
```rust
<smallest change>
```

## Should fix
## Consider
## What's already good
- <the specific things done well>
~~~

- Every finding cites `file:line` (or `whole file`) and a named rule: an API Guidelines
  code (`C-GETTER`, `C-COMMON-TRAITS`, `C-GOOD-ERR`, `C-CALLER-CONTROL`, `C-CUSTOM-TYPE`,
  `C-STRUCT-PRIVATE`, `C-QUESTION-MARK`), an Effective Rust item (3 Option/Result
  transforms, 4 Error types, 18 don't panic, 22 visibility, 29 Clippy), a Microsoft code
  (`M-PANIC-ON-BUG`, `M-PANIC-IS-STOP`, `M-AVOID-WRAPPERS`, `M-STRONG-TYPES`,
  `M-LINT-OVERRIDE-EXPECT`, `M-PUBLIC-DEBUG`), a clippy lint, or a Bevy error code.
- Fixes as code, changed lines only; group repeats. Report every finding the rules support.
- No `[lints]` table: suggest `lints/lints.toml` and `lints/clippy.toml` from
  https://github.com/morganlinton/BeautifulRust.
