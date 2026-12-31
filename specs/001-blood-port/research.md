# Research: Blood port

Sources read on 2026-12-31 from the `dev` branch of `anomalyco/blood` (its skill says it matches the v0.0.28 snapshot): `README.md`,
`skills/blood/SKILL.md`, `skills/blood/references/language.md`,
`skills/blood/examples/tour.blood`, `docs/guide/{language,effects,testing}.md`.
Nothing here has been run through the compiler yet. Once Blood is installed, `blood guide`, `blood map` and `blood show` from the installed binary are the authority, not these copies. The "Confirmed" lines are filled
in by the spike (Constitution IV).

## Decisions

### D1. Which Blood, which version

- **Decision**: `anomalyco/blood`, the latest release at install time, then recorded.
- **Rationale**: the authors chose "latest". Blood can download the version a project pins, and `blood rewrite --to X.Y.Z` migrates sources.
- **Alternatives**: `jkindrix/blood` (a different language with the same name); freezing on v0.0.28.
- **Confirmed**: —

### D2. Enums with methods

- **Documented**: `@derive(Copy, Eq, Show) pub enum Race { Elf, Dwarf }`; methods as `pub fn Race.generate_features(r: Race) -> ...`; `match r { .Elf => .., .Dwarf => .. }` is exhaustive.
- **Open**: Blood's naming guide wants snake_case functions; Scala has `generateFeatures`. Follow Blood's linter and note the rule once.
- **Confirmed**: —

### D3. Case classes, `copy`, `toString`

- **Documented**: `pub struct Avatar { name: str, ... }`, update with `Avatar { features: f, ..a }`, defaults on fields (`items: MagicalItemList = ...` to verify for non-literal defaults). `@derive(Show)` exists; a derived enum prints `Race.Elf`, not `Elf`.
- **Open**: how to write a custom `Show` (hand-written `impl`), needed to match the Scala `toString` text.
- **Confirmed**: —

### D4. Companion `apply` and factories

- **Documented**: constructors are `T.new`, `T.from_*`.
- **Decision**: `Avatar.apply(name, race, profession)` becomes `Avatar.new(...)`; `Avatar.fresh` keeps its name.
- **Confirmed**: —

### D5. Exceptions and `require`

- **Documented**: `fn f() -> T fails { Death }`, `fail Death { name }`; tests use `?` or `catch { Death { .. } => .. }`. `requires cond` on free functions traps, blaming the caller. Refined types trap at the constructor; `T.check(n)` returns an `Option`.
- **Decision**: `DeathException` becomes a failure `Death`, because the Scala test observes it. `require` in `DieRoll.roll` and the stat constructors becomes `requires` or a refinement; where a test must observe the refusal, use the `check` form or a declared failure.
- **Constraint**: `requires` and `ensures` are documented as unsupported on service and layer operations and on trait/impl methods. `DieRoll.roll` is a service operation (D6), so the `noDice > 0` check goes in a free wrapper function with `requires`, or becomes a declared failure.
- **Open**: can a test observe a trap? If not, "Hitpoints requires a positive value" tests `Hitpoints.check(0)` is `.None`.
- **Confirmed**: —

### D6. Dice

- **Documented**: host randomness is a capability (`.Random`), with a `Random.Fixed` test layer; tests can also take `(seed: u64, mut t: std.Tape)`.
- **Decision**: `DieRoll` is our own service with `roll(no_dice)`, a `DieRoll.Live` layer over `std` randomness and a `DieRoll.Fixed` layer for tests. Functions that roll get `needs { DieRoll }`.
- **Rationale**: this is what `math.random()` hides in Scala, and it is the feature Blood's README leads with.
- **Open**: exact `std` random API (`blood map --sig 'std.*rand*'`); whether a stateful fixed layer (a sequence of rolls) is needed or a constant suffices. Enum methods that roll cannot be trait/impl methods, since those are pure; plain `fn Race.f` with `needs` is expected to work.
- **Confirmed**: —

### D7. `Map[CreatureFeature, Int]` and `List[MagicalItem]`

- **Documented**: `Map<K, V>` needs `Eq + Hash` on `K` (`@derive(Eq, Hash)`); `Vec<T>`; `m.lookup(k) ?? 0`.
- **Open**: `item :: items` prepends; `Vec` appends. Keep the order the `toString` test expects.
- **Confirmed**: —

### D8. Opaque types

- **Documented**: `type Percent = u64 where self <= 100`.
- **Open**: is a refined alias nominal? If `Strength` and `Wisdom` are interchangeable, use `pub struct Strength { priv value: i64 }` with `Strength.new`. The base type is `i64` either way (D12), with the refinement `self >= 0` (`self >= 1` for `Hitpoints`).
- **Note**: arithmetic operators cannot be overloaded, so `Strength + Int` and `Hitpoints - damage` become named methods (`plus`, `minus`). That is a gap for the list.
- **Confirmed**: —

### D9. `given` / `using BattleSystem`

- **Documented**: `pub service BattleSystem default BattleSystem.Default { fn damage(a: Strength, d: Strength) -> i64; }`, `pub layer BattleSystem.Brutal: BattleSystem { .. }`, `provide { BattleSystem.Brutal } { .. }`. `main` gets the default without `provide`; tests write `provide`.
- **Decision**: `attack(target)(using bs)` becomes `fn Avatar.attack(a, target) -> Avatar needs { BattleSystem }`.
- **Open**: `default` is itself a reserved word in the declaration; the layer may need the name `Standard`. The Scala test "Default given applies" has no `provide` in Scala; in Blood the test must provide the default layer explicitly. Note as a difference, not a gap.
- **Confirmed**: —

### D10. Type class `Attackable[A]`

- **Documented**: traits and `impl` blocks exist and are strictly pure; `fn biggest<T: std.Ord + std.Copy>(..)` shows bounds. No trait objects.
- **Open**: declaration syntax for a user trait and its `impl` for `Avatar` and for a built-in integer; whether `impl` on a built-in type is allowed (orphan rules). `summon[Attackable[Int]]` has no direct form; the nearest is calling the trait function with an explicit type argument.
- **Find out with**: `blood map --kind trait 'std.*'`, `blood show std.Ord`, `blood guide language`.
- **Confirmed**: —

### D11. Sealed trait with parameters, classes extending it

- **Decision**: `Race("Elf", Stats.forElf)` becomes an enum `Race { Elf, Dwarf }` with `race_name` and `base_stats` functions, or a struct value per race. Choose the form closer to the Scala test, which reads `Race.Elf.raceName`.
- **Gap**: no inheritance, no trait parameters.
- **Confirmed**: —

### D12. Numbers

- **Decision**: `Int` becomes `i64` throughout, so `(a - b).max(0)` keeps its meaning. Unsigned types would trap or wrap on the subtraction.
- **Open**: `.max` on integers versus `std.num.max(a, b)`.
- **Confirmed**: —

### D13. CI

- **Decision**: new `.github/workflows/blood.yml` on `ubuntu-latest`, path-filtered to `blood/**`, installing the recorded version from the GitHub release with SHA-256 check, then `blood check`, `blood lint`, `blood test`.
- **Open**: Clang 16+ on the runner image; cache location `~/.cache/blood`.
- **Confirmed**: —

## Gap list (to be confirmed)

| Scala 3 | In | Blood form | Status |
|---|---|---|---|
| Match type `AbilityResult[A]` + `inline` match | generic/Ability | separate functions per ability, or an enum result | expected gap |
| Trait parameters, classes extending a sealed trait | traits/Race, Profession | enum or struct values | expected gap |
| Operators on opaque types (`+`, `-`) | func/OpaqueTypes | named methods | expected gap |
| `summon[Attackable[Int]]` | generic test | explicit call | to verify |
| Implicit default `given` in tests | func test | explicit `provide` | difference |
| `throw` | enums/Avatar | declared failure | difference |
| `enum` / `trait` as package names | all | `enums`, `traits` | naming |
