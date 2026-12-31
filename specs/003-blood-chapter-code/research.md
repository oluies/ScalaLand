# Research: Blood code for chapters with no Scala original

Everything here was compiled and run with Blood 0.0.28 on 2026-12-31.

## Which chapters need a unit

- **Decision**: basics (2), ownership (3), collections (9), tests (10).
- **Rationale**: the book plan's proposal named basics, collections and tests. Ownership is added: the ported code has borrowed and `move` parameters, but its only `mut` parameters are inside `Show` impls, and a chapter on parameter modes needs a function that changes its caller's value.
- **Not needed**: getting started (1) shows commands, not code; failures (5), services (6), traits and generics (7) and own types (8) are written over the ported packages; chapter 11 lists what is missing.

## Confirmed constructs

- `if` and `match` as expressions; `match` on integer literals with `|` and a guard (`n if n >= 6`).
- A `let` binding is reassigned without `mut`; `for x in xs`, `for _ in 0..n`; `loop (a: T = .., b: T = ..) { .. break v .. continue(.., ..) }`.
- String holes `$name` and `${expr}`; tuples with `.0` and `.1`.
- Parameter modes: bare (read borrow), `mut` (written at the call site too: `heal(mut a, 4)`), `move` (`retire(move a)`).
- `Vec` methods with trailing closures: `map`, `filter`, `fold(init) { acc, x => .. }`, `count`, `find`, `sort_by { a, b => .. }`. A closure captures a local.
- A two-parameter closure is written `{ a, b => .. }`. The form `{ (a, b) => .. }` is refused with `syntax_error`, which asks for an explicit return type.
- A function parameter of closure type: `damage: Member -> i64`, called as `damage(m)`, passed as a trailing closure.
- `Map<str, i64>` with `insert` and `lookup(..) ?? 0`.
- A layer for another namespace's service: `pub layer scalaland.enums.DieRoll.Six: scalaland.enums.DieRoll { .. }`.
- Tests with a seed, `test ".." (seed: u64)`, and with drawn input, `(seed: u64, mut t: std.Tape)` and `t.pick(20)`.
- `@derive(Eq, Show)` on a struct with a `str` field; comparing `Vec<str>` with a list literal.

## Open

- Listings that must not compile (use after `move`, writing through a read borrow) belong to feature 002 and its `rejected` check (T005a). Their diagnostics are recorded there when the check exists.
- Whether a default layer reaches `main` without `provide` has not been run: the package is a library.
