# 02 — Ability Scores

> **SRD:** *Using Ability Scores → Ability Scores and Modifiers*  
> **Cross-refs:** `05-character-creation.md` (when and how scores are assigned), `03-proficiency.md` (PB stacks on top)

---

## The six abilities

| Abbr | Ability | Governs |
|---|---|---|
| STR | Strength | Melee attack/damage, Athletics, carrying capacity, forced entry |
| DEX | Dexterity | Ranged attack/damage, AC (no/light armor), Initiative, Acrobatics, Sleight of Hand, Stealth |
| CON | Constitution | HP per level, Concentration saves, Endurance |
| INT | Intelligence | Wizard spellcasting (spell DC & attack), Arcana, History, Investigation, Nature, Religion |
| WIS | Wisdom | Cleric/Druid/Ranger spellcasting, Insight, Medicine, Perception, Survival, Animal Handling |
| CHA | Charisma | Bard/Paladin/Sorcerer/Warlock spellcasting, Deception, Intimidation, Performance, Persuasion |

---

## Modifier formula

```
Ability Modifier = floor((Score − 10) / 2)
```

| Score | Modifier | Score | Modifier |
|---|---|---|---|
| 1 | −5 | 12–13 | +1 |
| 2–3 | −4 | 14–15 | +2 |
| 4–5 | −3 | 16–17 | +3 |
| 6–7 | −2 | 18–19 | +4 |
| 8–9 | −1 | 20–21 | +5 |
| 10–11 | +0 | 22–23 | +6 |

PC scores are normally 1–20. Creatures can have scores up to 30 (modifier +10).

---

## Score generation methods

Grail must support all three; the method is selected at session/campaign creation.

### Standard Array
Assign these six values freely across the six abilities: **15, 14, 13, 12, 10, 8**

### Point Buy
Each character has **27 points** to spend. Scores start at 8.

| Score | Point cost |
|---|---|
| 8 | 0 |
| 9 | 1 |
| 10 | 2 |
| 11 | 3 |
| 12 | 4 |
| 13 | 5 |
| 14 | 7 |
| 15 | 9 |

Maximum purchasable score before species bonuses: **15**.

### Rolled
Roll `4d6`, drop the lowest die, sum the remaining three. Repeat six times. Assign the six results freely.  
Example: Roll `[5, 3, 4, 2]` → drop 2 → score is `5+3+4 = 12`.

---

## Ability Score Increases (ASI)

Granted at specific levels (see `18-advancement.md`). Each event allows one of:
- +2 to one score, OR
- +1 to two different scores

**Cap:** No score may exceed **20** via ASI. Some magic items or class features override this cap.

---

## Applying species bonuses

After generating base scores and assigning them, add the species' ability score bonuses.  
Example: Hill Dwarf adds +2 STR, +1 WIS on top of whatever was rolled or bought.  
See `06-species.md` for the full list.
