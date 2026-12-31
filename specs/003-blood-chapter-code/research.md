# Research: Blood code for chapters with no Scala original

Everything here was compiled and run with Blood 0.0.28 on 2026-12-31.

## Which chapters need a unit

- **Decision**: getting started (1), basics (2), ownership (3), collections (9), tests (10).
- **Rationale**: the book plan's proposal named basics, collections and tests. Ownership is added: the ported code has borrowed and `move` parameters, but its only `mut` parameters are inside `Show` impls, and a chapter on parameter modes needs a function that changes its caller's value.
- **Getting started** quotes what `blood new` writes. That code is kept as `blood/intro/hello.blood` so the chapter's listings come from tested source. Its entry function is called `hello`, not `main`: with a `main` in the package, `blood lint` reports every public function that no production code reaches (`unwired_export`) and exits 1.
- **Not needed**: failures (5), services (6), traits and generics (7) and own types (8) are written over the ported packages; chapter 11 lists what is missing.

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

- Listings that must not compile belong to feature 002. Its `rejected` check is built. The chapter on own types has one (`type_mismatch`), and the ownership chapter has three: `cannot_mutate_immutable_borrow` (writing through a read borrow), `convention_mismatch` (leaving out `mut` at the call) and `use_after_move`.
- A default layer does reach `main` without `provide`: run in a scratch program on 2026-12-31 (`service Greeter default Greeter.Plain`, `main` with `needs { Greeter }`, output `hi Bilbo`).
