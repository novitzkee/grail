# 03 — Proficiency

> **SRD:** *Using Ability Scores → Proficiency Bonus, Skills*  
> **Cross-refs:** `02-abilities.md` (modifiers), `04-checks.md` (checks), `07-classes.md` (class-granted proficiencies)

---

## Proficiency Bonus (PB)

A flat bonus applied to any roll the character is trained in. Scales with **total character level** — not class level.

| Levels | PB |
|---|---|
| 1–4 | +2 |
| 5–8 | +3 |
| 9–12 | +4 |
| 13–16 | +5 |
| 17–20 | +6 |

---

## What proficiency applies to

| Category | Applied when |
|---|---|
| **Skills** | Character has proficiency in that skill |
| **Saving throws** | Character has proficiency in that save (class-granted) |
| **Attack rolls** | Character is proficient with the weapon or spell type |
| **Tools** | Character has proficiency with that tool |
| **Spell save DC** | Always: `DC = 8 + PB + spellcasting ability modifier` |

---

## Expertise

Granted by Bard (levels 3, 10) and Rogue (levels 1, 6) for specific skills or tools.

```
Roll modifier with Expertise = Ability Modifier + (2 × PB)
```

Expertise applies to skill checks and tool checks only — not saving throws or attack rolls.

---

## Jack of All Trades (Bard, level 2)

When making an ability check that uses a skill the character is **not** proficient in:

```
Roll modifier = Ability Modifier + floor(PB / 2)
```

Does not apply to attack rolls or saving throws.

---

## Skill list

Every skill is linked to exactly one ability score. Grail must track per-character proficiency for each.

| Skill | Ability | Skill | Ability |
|---|---|---|---|
| Acrobatics | DEX | Nature | INT |
| Animal Handling | WIS | Perception | WIS |
| Arcana | INT | Performance | CHA |
| Athletics | STR | Persuasion | CHA |
| Deception | CHA | Religion | INT |
| History | INT | Sleight of Hand | DEX |
| Insight | WIS | Stealth | DEX |
| Intimidation | CHA | Survival | WIS |
| Investigation | INT | Medicine | WIS |

---

## Tool proficiency

Tools are not skills but work the same way: add PB to relevant ability checks when proficient. Common tool categories:

- Artisan's tools (15 types: Smith's, Carpenter's, etc.)
- Gaming sets (Dice set, Dragonchess, Playing card set, Three-Dragon Ante)
- Musical instruments (Bagpipes, Drum, Dulcimer, Flute, Lute, Lyre, Horn, Pan flute, Shawm, Viol)
- Thieves' tools (for lock-picking and trap disarming)
- Navigator's tools, Poisoner's kit, Herbalism kit, Disguise kit, Forgery kit

> **SRD:** *Equipment → Tools*
