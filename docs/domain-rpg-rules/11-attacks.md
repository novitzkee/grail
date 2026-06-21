# 11 — Attack Rolls and Armor Class

> **SRD:** *Combat — Making an Attack, Melee and Ranged Attacks*  
> **Cross-refs:** `01-resolution.md` (d20), `09-equipment.md` (AC formulas, weapon list), `12-damage.md` (on hit)

---

## Attack roll formula

```
Attack Roll = d20 + Ability Modifier + PB (if proficient with weapon/spell)
```

Compare to target's AC:
- `Attack Roll >= AC` → **Hit** → roll damage
- `Attack Roll < AC` → **Miss** → no damage
- Natural 1 → automatic miss regardless of AC
- Natural 20 → automatic hit + **Critical Hit**

---

## Which ability modifier to use

| Situation | Modifier |
|---|---|
| Melee weapon (default) | STR |
| Ranged weapon (default) | DEX |
| Finesse weapon (dagger, rapier, scimitar, shortsword, whip, dart) | STR **or** DEX (attacker's choice; same modifier for damage) |
| Thrown weapon (melee) | STR |
| Thrown weapon with Finesse property | STR or DEX |
| Spell attack (all) | Spellcasting ability (INT / WIS / CHA; class-dependent) |

---

## Ranged attacks — range rules

Each ranged weapon has **Normal/Long range** in feet.

| Range | Effect |
|---|---|
| ≤ Normal range | No modifier |
| > Normal range and ≤ Long range | **Disadvantage** on attack roll |
| > Long range | Cannot target |

**Firing into melee:** A ranged attack roll has **Disadvantage** if a hostile creature is within 5 ft of the attacker (and the creature is not Incapacitated).

---

## Critical Hits

On a natural 20:
1. Roll **all damage dice twice** (including bonus dice such as Sneak Attack, Divine Smite, and Hex).
2. Add modifiers **once**.

```
Crit Damage = (weapon_dice × 2) + [bonus_dice × 2] + ability_modifier + other_flat_bonuses
```

> Modifiers (ability score, magic item +N) are NOT doubled — only the dice.

---

## Armor Class

AC is a static value (not rolled). See `09-equipment.md` for full armor table and AC formulas by armor type.

**Common AC baseline examples:**

| Character | Typical AC |
|---|---|
| Unarmored (no feature) | 10 + DEX |
| Leather armor + DEX +3 | 14 |
| Chain mail (Fighter) | 16 |
| Plate + Shield (Paladin) | 20 |
| Barbarian unarmored + DEX +2 CON +3 | 15 |

**Monsters:** AC is listed in the stat block. See `16-monster-stats.md`.

---

## Cover

Obstacles between attacker and target grant AC and DEX save bonuses:

| Cover type | AC bonus | DEX save bonus |
|---|---|---|
| **Half cover** (low wall, large furniture) | +2 | +2 |
| **Three-quarters cover** (arrow slit, thick tree) | +5 | +5 |
| **Total cover** | Cannot be targeted directly | — |
