# Research: Blood port

Sources read on 2026-12-31 from the `dev` branch of `anomalyco/blood` (its skill says it matches the v0.0.28 snapshot): `README.md`,
`skills/blood/SKILL.md`, `skills/blood/references/language.md`,
`skills/blood/examples/tour.blood`, `docs/guide/{language,effects,testing}.md`.
The "Documented" lines were read from those guides. The "Confirmed" lines were
checked against the installed Blood 0.0.28 compiler during the spike and the port
(Constitution IV); its `blood guide`, `blood map` and `blood show` are the authority,
not the copies read beforehand.

## Decisions

### D1. Which Blood, which version

- **Decision**: `anomalyco/blood`, the latest release at install time, then recorded.
- **Rationale**: the authors chose "latest". Blood can download the version a project pins, and `blood rewrite --to X.Y.Z` migrates sources.
- **Alternatives**: `jkindrix/blood` (a different language with the same name); freezing on v0.0.28.
- **Confirmed**: Blood 0.0.28 installed on 2026-12-31; pinned with `toolchain: "0.0.28"` in `blood/package.blood` (`blood toolchain use`).

### D2. Enums with methods

- **Documented**: `@derive(Copy, Eq, Show) pub enum Race { Elf, Dwarf }`; methods as `pub fn Race.generate_features(r: Race) -> ...`; `match r { .Elf => .., .Dwarf => .. }` is exhaustive.
- **Open**: Blood's naming guide wants snake_case functions; Scala has `generateFeatures`. Follow Blood's linter and note the rule once.
- **Confirmed**: yes. `@derive(Copy, Eq, Show) pub enum`, `pub fn Race.generateFeatures(r: Race)`, exhaustive `match` with `.Elf =>`, alternatives with `|`; a missing arm is refused with `non_exhaustive_match`. `@derive(std.Variants)` gives `Profession.values()`, `count()` and `at(i)` for a fieldless enum, which matches Scala's `values`. `blood lint` accepts camelCase function and parameter names and UpperCamel file names, so the Scala names are kept; Blood's naming guide prefers snake_case, which the book should mention once.

### D3. Case classes, `copy`, `toString`

- **Documented**: `pub struct Avatar { name: str, ... }`, update with `Avatar { features: f, ..a }`, defaults on fields (`items: MagicalItemList = ...` to verify for non-literal defaults). `@derive(Show)` exists; a derived enum prints `Race.Elf`, not `Elf`.
- **Open**: how to write a custom `Show` (hand-written `impl`), needed to match the Scala `toString` text.
- **Confirmed**: yes. `..a` moves the non-Copy fields out of `a`, which is refused for a borrowed parameter (`moved_read_param`); `copy(...)` on a borrowed value is `T { field, ..a.clone() }`. Custom text is `impl std.Show for T { fn show(x: T, mut s: str) { s.push("...") } }` and string holes use it. Derived `Show` on an enum prints `Race.Elf`, where Scala prints `Elf`. A struct default may be a struct literal (`items: MagicalItemList = MagicalItemList {}`).

### D4. Companion `apply` and factories

- **Documented**: constructors are `T.new`, `T.from_*`.
- **Decision**: `Avatar.apply(name, race, profession)` becomes `Avatar.new(...)`; `Avatar.fresh` keeps its name.
- **Confirmed**: yes, `Avatar.new`. A bare `str` parameter is a borrow, so storing it takes `name.clone()`.

### D5. Exceptions and `require`

- **Documented**: `fn f() -> T fails { Death }`, `fail Death { name }`; tests use `?` or `catch { Death { .. } => .. }`. `requires cond` on free functions traps, blaming the caller. Refined types trap at the constructor; `T.check(n)` returns an `Option`.
- **Decision**: `DeathException` becomes a failure `Death`, because the Scala test observes it. `require` in `DieRoll.roll` and the stat constructors becomes `requires` or a refinement; where a test must observe the refusal, use the `check` form or a declared failure.
- **Constraint**: `requires` and `ensures` are documented as unsupported on service and layer operations and on trait/impl methods. `DieRoll.roll` is a service operation (D6), so the `noDice > 0` check goes in a free wrapper function with `requires`, or becomes a declared failure.
- **Open**: can a test observe a trap? If not, "Hitpoints requires a positive value" tests `Hitpoints.check(0)` is `.None`.
- **Confirmed**: `fails { Death }` with `fail Death { msg }`, observed in a test with `try { f()?; "" } catch { Death { msg } => msg }`. `requires` works on a free function. A trap can be observed only with `std.test.expect_trap`, which needs the FFI capability (`std.test.TrapChild` is an `extern service`); the port does not take that capability, so trapping preconditions are not tested. Where a test must see a refusal, use a failure or `T.check`.

### D6. Dice

- **Documented**: host randomness is a capability (`.Random`), with a `Random.Fixed` test layer; tests can also take `(seed: u64, mut t: std.Tape)`.
- **Decision**: `DieRoll` is our own service with `roll(no_dice)`, a `DieRoll.Live` layer over `std` randomness and a `DieRoll.Fixed` layer for tests. Functions that roll get `needs { DieRoll }`.
- **Rationale**: this is what `math.random()` hides in Scala, and it is the feature Blood's README leads with.
- **Open**: exact `std` random API (`blood map --sig 'std.*rand*'`); whether a stateful fixed layer (a sequence of rolls) is needed or a constant suffices. Enum methods that roll cannot be trait/impl methods, since those are pure; plain `fn Race.f` with `needs` is expected to work.
- **Confirmed**: yes. `pub service DieRoll default DieRoll.Live { fn sum(noDice: i64) -> i64; }`, a `Live` layer with `needs { std.sys.Random }` using `std.rand.below(6)`, a stateless `Fixed` layer (every die shows 3), and a free `DieRoll.roll` carrying `requires noDice > 0`. Enum methods that roll are plain functions with `needs { DieRoll }`. `std.rand.below` can fail with `std.os.Errno`; `Live` falls back to a die showing 1, and says so. Tests must `provide` a layer even though the service has a default: a test calling a `needs { S }` function without `provide` is refused with `service_wiring` (checked in the scratch project).

### D7. `Map[CreatureFeature, Int]` and `List[MagicalItem]`

- **Documented**: `Map<K, V>` needs `Eq + Hash` on `K` (`@derive(Eq, Hash)`); `Vec<T>`; `m.lookup(k) ?? 0`.
- **Open**: `item :: items` prepends; `Vec` appends. Keep the order the `toString` test expects.
- **Confirmed**: yes. `Map<CreatureFeature, i64>` with `@derive(Hash)` on the key, `m.lookup(k) ?? 0`, `for (k, v) in m.entries()`. There is no map literal: a test builds the map with `Map.new()` and `insert`. Prepending builds a new `Vec` with the new item first.

### D8. Opaque types

- **Documented**: `type Percent = u64 where self <= 100`.
- **Open**: is a refined alias nominal? If `Strength` and `Wisdom` are interchangeable, use `pub struct Strength { priv value: i64 }` with `Strength.new`. The base type is `i64` either way (D12), with the refinement `self >= 0` (`self >= 1` for `Hitpoints`).
- **Note**: arithmetic operators cannot be overloaded, so `Strength + Int` and `Hitpoints - damage` become named methods (`plus`, `minus`). That is a gap for the list.
- **Confirmed**: refined aliases are not nominal: a `Wisdom` alias is accepted where a `Strength` is expected. The func chapter uses single-field structs with a `priv` field (`pub struct Strength { priv n: i64 }`), built through `Strength.new`, which fails with `IllegalArgument`. Using a `Wisdom` as a `Strength` is refused with `type_mismatch`, and building `Hitpoints { n: 0 }` from another namespace is refused with `privacy_violation`.

### D9. `given` / `using BattleSystem`

- **Documented**: `pub service BattleSystem default BattleSystem.Default { fn damage(a: Strength, d: Strength) -> i64; }`, `pub layer BattleSystem.Brutal: BattleSystem { .. }`, `provide { BattleSystem.Brutal } { .. }`. `main` gets the default without `provide`; tests write `provide`.
- **Decision**: `attack(target)(using bs)` becomes `fn Avatar.attack(a, target) -> Avatar needs { BattleSystem }`.
- **Open**: `default` is itself a reserved word in the declaration; the layer may need the name `Standard`. The Scala test "Default given applies" has no `provide` in Scala; in Blood the test must provide the default layer explicitly. Note as a difference, not a gap.
- **Confirmed**: yes. The layer is `BattleSystem.Default` (the name is allowed) and the second is `BattleSystem.Brutal`. Tests write `provide { BattleSystem.Default } { .. }` or `provide { BattleSystem.Brutal } { .. }`; the default only reaches `main`, so func test 14 names it.

### D10. Type class `Attackable[A]`

- **Documented**: traits and `impl` blocks exist and are strictly pure; `fn biggest<T: std.Ord + std.Copy>(..)` shows bounds. No trait objects.
- **Open**: declaration syntax for a user trait and its `impl` for `Avatar` and for a built-in integer; whether `impl` on a built-in type is allowed (orphan rules). `summon[Attackable[Int]]` has no direct form; the nearest is calling the trait function with an explicit type argument.
- **Find out with**: `blood map --kind trait 'std.*'`, `blood show std.Ord`, `blood guide language`.
- **Confirmed**: yes. `pub trait Attackable { fn hp(a: Self) -> i64; fn damaged(a: Self, damage: i64) -> Self; }`, `impl Attackable for Avatar`, `impl Attackable for i64`, `fn Avatar.attack<T: Attackable>(attacker: Avatar, target: T) -> T`. `summon[Attackable[Int]].damaged(10, 3)` becomes the call `Attackable.damaged(n, 3)` with a typed `n: i64`; an untyped literal is refused with `untyped_literal`.

### D11. Sealed trait with parameters, classes extending it

- **Decision**: `Race("Elf", Stats.forElf)` becomes an enum `Race { Elf, Dwarf }` with `race_name` and `base_stats` functions, or a struct value per race. Choose the form closer to the Scala test, which reads `Race.Elf.raceName`.
- **Gap**: no inheritance, no trait parameters.
- **Confirmed**: yes (traits chapter). `Race` and `Profession` are enums deriving `std.Variants`, with `raceName`/`baseStats` and `professionName`/`damageMultiplier` as functions that match on them.

### D12. Numbers

- **Decision**: `Int` becomes `i64` throughout, so `(a - b).max(0)` keeps its meaning. Unsigned types would trap or wrap on the subtraction.
- **Open**: `.max` on integers versus `std.num.max(a, b)`.
- **Confirmed**: yes, `i64` and `std.num.max(a, b)`; `(a - 7).max(0)` is refused with `dot_call: no method .max on i64`. Integer literals take their type from the slot; `.to_i64()` converts.

### D13. CI

- **Decision**: new `.github/workflows/blood.yml` on `ubuntu-latest`, path-filtered to `blood/**`, installing the recorded version from the GitHub release with SHA-256 check, then `blood check`, `blood lint`, `blood test`.
- **Open**: Clang 16+ on the runner image; cache location `~/.cache/blood`.
- **Confirmed**: written (`.github/workflows/blood.yml`), not run: nothing is pushed. The installer's `--version VER` flag is in its usage text (`tools/install/install.sh`, read 2026-12-31).

## Spike result (2026-12-31, Blood 0.0.28)

The enum chapter is ported in `blood/enums/`, six files for six Scala files, with six
tests for six ScalaTest cases. `blood check`, `blood lint` and `blood test` are green,
and a deliberately wrong assertion fails as it should. The port compiled on the first
attempt once the scratch experiments had settled the syntax.

What it means for the book: enums, exhaustive matching, structs and `copy` port almost
line for line. The first place Blood has an opinion Scala does not is ownership
(`..a.clone()`, `move item`, `name.clone()`), and the second is effects (`needs
{ DieRoll }`, `fails { Death }`, `provide` in every test). Both show up in the very
first chapter, so the book needs to introduce parameter modes and services before or
inside it. This matches what the Rust volume found.

## Gap list (final, 2026-12-31)

Each row is a `// GAP:` comment in the code and a row in the README, one to one.

| Scala 3 | `// GAP:` in | Blood form |
|---|---|---|
| Trait parameters, classes extending a sealed trait | `traits/Race.blood`, `traits/Profession.blood` | enum, with the parameters as functions |
| Opaque type aliases | `func/OpaqueTypes.blood` | single-field structs |
| Operators on user types | `func/OpaqueTypes.blood` (`plus`, `minus`) | named functions |
| Match types | `generic/Ability.blood` | an enum of results, decided at run time |
| `inline` with `inline match` | `generic/Ability.blood` | an ordinary function |
| Testing that a `require` refuses | `enums/DieRoll.blood` | not tested; needs FFI |

Differences that are not gaps, marked `// Scala:` or explained in a doc comment:
`throw` → declared failure; `given` → service with a default layer, which tests
must still `provide`; `copy` on a borrowed value → `..a.clone()`; `Profession.values`
→ `@derive(std.Variants)`; derived `Show` prints `Race.Elf`; `a ne b` and
`Map(k -> v)` have no equivalent that we found (absence not proven);
`summon[Attackable[Int]].damaged(10, 3)` → `Attackable.damaged(n, 3)` with a typed `n`;
`enum` and `trait` cannot be namespace names.

## Remaining chapters (2026-12-31)

`traits/`, `func/` and `generic/` are ported: 13 tests, all green on the first
run, 19 of 19 in total. Confirmed along the way: a layer may be named `Default`;
`type_mismatch` when a `Wisdom` struct is used as a `Strength`; `try f()` with an
expected `Option<T>` turns a failure into `.None`; a trait function can be called
as `Attackable.damaged(n, 3)`; `func` and `generic` are valid namespace names.
`D11` and `D9` above are confirmed by this. `D13` (CI) is written but has not run:
nothing has been pushed.
