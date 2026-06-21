# 05 — Character Creation

> **SRD:** *Step-by-Step Characters*  
> **Cross-refs:** `02-abilities.md`, `06-species.md`, `07-classes.md`, `08-backgrounds.md`, `09-equipment.md`, `15-spellcasting.md` (if spellcaster)

---

## Overview

Character creation follows a fixed sequence. Each step feeds the next. Grail must collect all decisions before the first session begins.

```
Step 1: Choose a Species
Step 2: Choose a Class
Step 3: Determine Ability Scores
Step 4: Describe the Character (Background + Alignment + Personality)
Step 5: Choose Starting Equipment (or roll starting gold)
Step 6: Calculate Derived Statistics
Step 7: Choose Spells (spellcasting classes only)
```

---

## Step 1: Choose a Species

Species determines:
- Ability score bonuses applied after base scores are set (Step 3)
- Special traits (darkvision, resistance, movement speed, etc.)
- Languages known (always Common + one or more others)
- Sometimes: proficiencies in specific skills or weapons

**SRD species:** Dwarf, Elf, Halfling, Human, Dragonborn, Gnome, Half-Elf, Half-Orc, Tiefling.  
Full traits: see `06-species.md`.

---

## Step 2: Choose a Class

Class determines:
- **Hit Die** (used for HP and healing)
- **Armor and weapon proficiencies**
- **Saving throw proficiencies** (two per class)
- **Starting skill choices** (choose N from a specific list)
- **Starting equipment** (alternative: starting gold by class)
- **Class features** unlocked at each level
- **Spellcasting** (if applicable): ability used, how spells are prepared/known

**SRD classes:** Barbarian, Bard, Cleric, Druid, Fighter, Monk, Paladin, Ranger, Rogue, Sorcerer, Warlock, Wizard.  
Full class details: see `07-classes.md`.

---

## Step 3: Determine Ability Scores

Choose generation method (Standard Array, Point Buy, or Rolled). See `02-abilities.md` for all three methods.

**Sequence:**
1. Generate six raw scores using the chosen method.
2. Assign each score to one of the six abilities (STR, DEX, CON, INT, WIS, CHA).
3. Add species ability score bonuses on top.
4. Calculate each ability modifier: `floor((score − 10) / 2)`.

**Guidance on assignment:**  
Prioritize the primary ability for the chosen class (see `07-classes.md`). CON is universally valuable for HP and Concentration. Species bonuses can influence placement — assign the base score that, combined with the bonus, produces the highest modifier in the desired ability.

---

## Step 4: Describe the Character

### Background

Choose one Background. Each provides:
- Two skill proficiencies
- One or two tool or language proficiencies
- A Background Feature (a narrative/social ability)
- Suggested Characteristics (Personality Traits, Ideals, Bonds, Flaws)

**SRD backgrounds:** Acolyte, Criminal, Folk Hero, Noble, Sage, Soldier.  
Full details: see `08-backgrounds.md`.

> **Note:** If the background provides a skill proficiency the class already grants, the character chooses any other skill proficiency instead.

### Alignment

A two-axis descriptor (not mechanically enforced in 5e beyond certain spells/features):
- **Law–Chaos axis:** Lawful, Neutral, Chaotic
- **Good–Evil axis:** Good, Neutral, Evil
- Combined: Lawful Good, Neutral Good, Chaotic Good, Lawful Neutral, True Neutral, Chaotic Neutral, Lawful Evil, Neutral Evil, Chaotic Evil

### Languages

All characters speak **Common**. Additional languages come from species and background.  
SRD standard languages: Common, Dwarvish, Elvish, Giant, Gnomish, Goblin, Halfling, Orc.  
SRD exotic languages: Abyssal, Celestial, Draconic, Deep Speech, Infernal, Primordial, Sylvan, Undercommon.

---

## Step 5: Choose Starting Equipment

Two options — mutually exclusive, chosen at character creation:

### Option A: Class starting equipment
Each class definition lists specific items granted at level 1. Background also provides a small equipment package.  
See `07-classes.md` (per-class list) and `08-backgrounds.md`.

### Option B: Roll starting gold, buy equipment
Roll the die specified for the class, multiply by 10, spend the result in gp freely.

| Class | Starting Gold Roll |
|---|---|
| Barbarian | 2d4 × 10 gp |
| Bard | 5d4 × 10 gp |
| Cleric | 5d4 × 10 gp |
| Druid | 2d4 × 10 gp |
| Fighter | 5d4 × 10 gp |
| Monk | 5d4 gp |
| Paladin | 5d4 × 10 gp |
| Ranger | 5d4 × 10 gp |
| Rogue | 4d4 × 10 gp |
| Sorcerer | 3d4 × 10 gp |
| Warlock | 4d4 × 10 gp |
| Wizard | 4d4 × 10 gp |

Equipment available for purchase: see `09-equipment.md`.

---

## Step 6: Calculate Derived Statistics

After all choices are finalized, compute the following values:

| Stat | Formula |
|---|---|
| **HP (Level 1)** | Hit Die max + CON modifier |
| **Armor Class** | Depends on armor worn (see `09-equipment.md` and `11-attacks.md`) |
| **Initiative** | DEX modifier |
| **Passive Perception** | 10 + WIS modifier [+ PB if proficient in Perception] |
| **Proficiency Bonus** | +2 at level 1 (see `03-proficiency.md`) |
| **Spell Save DC** | 8 + PB + spellcasting ability modifier (spellcasters only) |
| **Spell Attack Bonus** | PB + spellcasting ability modifier (spellcasters only) |
| **Carrying Capacity** | STR score × 15 lbs (standard), or STR score × 30 lbs (variant encumbrance) |

---

## Step 7: Choose Spells (spellcasting classes only)

Spellcasters choose their starting spells according to their class type:

| Spellcaster type | Starting spells |
|---|---|
| **Prepared (Cleric, Druid, Paladin)** | Prepare `class_level + spellcasting_modifier` spells from full class list each long rest. Also know all cantrips listed. |
| **Known (Bard, Ranger, Sorcerer, Warlock)** | Select a fixed number of spells known at level 1 (class-specific). Cannot be changed without leveling. |
| **Spellbook (Wizard)** | Start with 6 spells in spellbook (2 chosen at higher levels per level gained). Prepare `INT modifier + wizard_level` spells per day. |

Cantrips known at level 1 are fixed per class (Cleric: 3, Wizard: 3, Sorcerer: 4, Bard: 2, Warlock: 2, Druid: 2).  
All spell mechanics: see `15-spellcasting.md`.
