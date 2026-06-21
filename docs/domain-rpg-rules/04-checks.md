# 04 — Checks

> **SRD:** *Using Ability Scores → Ability Checks, Saving Throws, Ability Scores and Skills*  
> **Cross-refs:** `01-resolution.md` (d20 system), `03-proficiency.md` (PB), `13-conditions.md` (conditions that impose disadvantage)

---

## Ability Checks

Used when a creature attempts a task with a chance of failure.

```
Ability Check = d20 + Ability Modifier [+ PB if proficient in a relevant skill] [+ other bonuses]
```

The GM sets the DC before the roll. If the check is impossible (no chance of failure or success), no roll is needed.

### When NOT to call for a roll
- The task is trivially easy for this character (experienced climber on a simple wall).
- Failure has no meaningful consequence.
- The outcome is determined by time, not skill (searching a room thoroughly).

---

## Skill Checks

A skill check is an ability check where a specific skill applies. The linked ability score is usually fixed but the GM may call for a different pairing:

> *"Intimidate using STR"* → the character flexes rather than threatens verbally. Still called as `STR (Intimidation)`.

Full skill-to-ability mapping: see `03-proficiency.md`.

---

## Saving Throws

Reactive resistance to a harmful effect. The triggering effect specifies which save is required and the DC.

```
Saving Throw = d20 + Ability Modifier [+ PB if proficient in that save]
```

Saving throw proficiencies are granted by class at character creation — two per class. See `07-classes.md`.

### Which ability resists which type of effect

| Save | Common effects |
|---|---|
| STR | Physical restraint, being thrown or knocked back |
| DEX | Explosive area effects (Fireball), avoiding projectile traps, dodging |
| CON | Poison, disease, extreme cold/heat, concentration checks, forced movement via internal force |
| INT | Illusions, mind-reading, some enchantments |
| WIS | Fear, charm, domination, possession |
| CHA | Banishment, soul-threatening effects |

### Concentration saves

A subset of CON saves. When a concentrating spellcaster takes damage, they must make a CON save:
```
DC = max(10, floor(damage_taken / 2))
```
See `15-spellcasting.md`.

---

## Contested Checks

When two creatures oppose each other directly. Both roll; the higher result wins.

```
Creature A check vs. Creature B check — higher total wins
```

**Tie-breaking:** The creature with the higher relevant modifier wins. If modifiers are also tied, the situation remains unchanged (the active party fails to change the status quo).

### Common contested pairs

| Situation | Active party | Resisting party |
|---|---|---|
| Grapple | STR (Athletics) | STR (Athletics) or DEX (Acrobatics) |
| Shove | STR (Athletics) | STR (Athletics) or DEX (Acrobatics) |
| Hide vs. notice | DEX (Stealth) | WIS (Perception) [active] or Passive Perception |
| Deceive | CHA (Deception) | WIS (Insight) |
| Persuade in opposition | CHA (Persuasion) | CHA (Persuasion) or WIS (Insight) |

---

## Group Checks

When the whole party must succeed (e.g., moving quietly, navigating). The GM calls for a group check:
- Everyone makes the same check individually.
- The group **succeeds** if at least **half** the party (rounded up) meets the DC.
- The group **fails** otherwise.
