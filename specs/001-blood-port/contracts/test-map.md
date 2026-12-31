# Contract: test map

The interface this feature exposes is its test suite. Each ScalaTest case has one
Blood test; the Blood name is the Scala name unless Blood forbids it.

## enums — `AvatarSmokeTest.scala` → `enums/Avatar_tests.blood`

1. Avatar factory produces fresh stats per race
2. withStrength returns a new instance (immutability)
3. withHitpoints to 0 throws DeathException → "withHitpoints to 0 fails with Death"
4. Magical items add to the relevant CreatureFeature
5. Profession.climb is exhaustive (compile-time guarantee)
6. Wizard can magicAttack, Warrior cannot

## traits — `traits/Avatar_tests.blood`

7. Composition pulls trait parameters into one Avatar
8. Different race/profession combos yield independent Avatars
9. attackDamage uses Profession.damageMultiplier
10. Sealed Race + Profession enable exhaustive analysis

## func — `func/Avatar_tests.blood`

11. Opaque types prevent mixing strength with wisdom
12. Hitpoints requires a positive value
13. Hitpoints subtraction floors at 1, never throws
14. Default given BattleSystem applies subtraction
15. Explicit `using` selects the brutal ruleset → "Explicit provide selects the brutal ruleset"

## generic — `generic/Avatar_tests.blood`

16. Avatar attacks Avatar via typeclass
17. Avatar attacks bare Int via the Int Attackable instance
18. summon retrieves the typeclass instance directly (in Blood: `Attackable.damaged(n, 3)`)
19. Ability.perform returns Int for Climb, Boolean for Fly

Test 2's `a ne b` becomes an assertion that `a` is unchanged, since Blood has no
reference identity. Tests 5, 10 and 11 assert compile-time properties. In Blood each keeps a runtime
assertion; tests 10 and 11 carry a comment naming the diagnostic the compiler gives
(`non_exhaustive_match`, `type_mismatch`), both of which were tried.
