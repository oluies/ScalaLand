# Data model: Blood port

Types per chapter, as they stand in Scala 3. Blood forms are the working
hypothesis from [research.md](research.md) and change with the spike.

## enums (`scalaland_scala3_enum`)

- **Race**: `Elf`, `Dwarf`. `generateFeatures()` rolls strength/wisdom/charisma (Elf 2/4/4 dice, Dwarf 4/3/2) and sets hitpoints to twice the strength. Needs dice.
- **Profession**: `Thief`, `Warrior`, `Wizard`. `climb(strength)`, `weaponAttack(my, foe)`, `magicAttack(my, foe)`; results never below 0. Needs dice.
- **CreatureFeature**: `Strength`, `Wisdom`, `Charisma`. Used as a map key.
- **CreatureFeatureSet**: strength, wisdom, charisma, hitpoints (all integers). Custom text form.
- **Death** (Scala `DeathException`): carries a message naming the avatar.
- **DieRoll**: `roll(noDice)`, `noDice > 0`, sum of that many six-sided dice.
- **MagicalItem**: description, modifiers per `CreatureFeature`; `getModifier` defaults to 0.
- **MagicalItemList**: items, newest first; `add`, `calculateModifier` (sum over items).
- **Avatar**: name, race, profession, features, items (default empty). Derived strength/wisdom/charisma add item modifiers. `withX` return a new avatar; `withHitpoints(h)` fails with Death when `h <= 0`. Factory from name, race, profession rolls features.

## traits (`scalaland_scala3_trait`)

- **Stats**: strength, wisdom, charisma; `hitpoints` is twice the strength. Fixed values `forElf` (2, 4, 4) and `forDwarf` (4, 3, 2).
- **Race**: name and base stats; values `Elf`, `Dwarf`. Closed set.
- **Profession**: name and damage multiplier; `Warrior` 2, `Wizard` 1, `Thief` 1. Closed set.
- **Avatar**: name, race, profession; `stats` from the race; `attackDamage(target)` is `(my strength - target strength) * multiplier`, at least 0.

## func (`scalaland_scala3_func`)

- **Strength, Wisdom, Charisma**: non-negative integers, mutually incompatible types. `Strength` can be increased by an integer.
- **Hitpoints**: at least 1. Subtracting damage floors at 1.
- **BattleSystem**: `damage(attacker, defender)`. Default: `max(0, a - d)`. Brutal: `max(0, a - 2d)`.
- **Avatar**: name and the four stats; `attack(target)` returns the target with reduced hitpoints under the battle system in scope. `fresh(name, str, wis, cha)` sets hitpoints to twice the strength.

## generic (`scalaland_scala3_generic`)

- **Ability**: `Climb`, `Swim`, `Fly`. `perform(strength)(ability)` gives a number for Climb (`2 * strength`) and Swim (`strength`), and a boolean (`false`) for Fly.
- **Attackable[A]**: `hp(a)`, `damaged(a, damage)`. Instances for an integer (floor at 0) and for Avatar.
- **Avatar**: name, strength, hitpoints. `attack(target)` works for any Attackable target and returns the damaged target.
