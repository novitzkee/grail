# 15 — Spellcasting

> **SRD:** *Spellcasting — How to Cast a Spell, Spell Lists*; *Part 3: Spells*  
> **Spell list reference:** SRD 5.1 PDF, Part 3 (pp. 93–194 approx.) — all SRD spells with full descriptions  
> **Cross-refs:** `07-classes.md` (which classes cast, which ability), `04-checks.md` (Concentration saves), `05-character-creation.md` (Step 7)

---

## Spell anatomy

Every spell has the following properties:

| Property | Values |
|---|---|
| **Level** | 0 (cantrip) through 9 |
| **School** | Abjuration, Conjuration, Divination, Enchantment, Evocation, Illusion, Necromancy, Transmutation |
| **Casting time** | 1 action, 1 bonus action, 1 reaction (with trigger), 1 minute, 10 minutes, 1 hour, 8 hours |
| **Range** | Self, Touch, N feet, Sight, Unlimited |
| **Components** | V (Verbal), S (Somatic), M (Material — specific item or arcane focus) |
| **Duration** | Instantaneous, 1 round, N minutes, N hours, 8 hours, 24 hours, Until dispelled, Concentration (up to N) |

---

## Spell Slots

Full casters (Bard, Cleric, Druid, Sorcerer, Wizard) use this slot progression:

| Level | 1st | 2nd | 3rd | 4th | 5th | 6th | 7th | 8th | 9th |
|---|---|---|---|---|---|---|---|---|---|
| 1 | 2 | — | — | — | — | — | — | — | — |
| 2 | 3 | — | — | — | — | — | — | — | — |
| 3 | 4 | 2 | — | — | — | — | — | — | — |
| 4 | 4 | 3 | — | — | — | — | — | — | — |
| 5 | 4 | 3 | 2 | — | — | — | — | — | — |
| 6 | 4 | 3 | 3 | — | — | — | — | — | — |
| 7 | 4 | 3 | 3 | 1 | — | — | — | — | — |
| 8 | 4 | 3 | 3 | 2 | — | — | — | — | — |
| 9 | 4 | 3 | 3 | 3 | 1 | — | — | — | — |
| 10 | 4 | 3 | 3 | 3 | 2 | — | — | — | — |
| 11 | 4 | 3 | 3 | 3 | 2 | 1 | — | — | — |
| 12 | 4 | 3 | 3 | 3 | 2 | 1 | — | — | — |
| 13 | 4 | 3 | 3 | 3 | 2 | 1 | 1 | — | — |
| 14 | 4 | 3 | 3 | 3 | 2 | 1 | 1 | — | — |
| 15 | 4 | 3 | 3 | 3 | 2 | 1 | 1 | 1 | — |
| 16 | 4 | 3 | 3 | 3 | 2 | 1 | 1 | 1 | — |
| 17 | 4 | 3 | 3 | 3 | 2 | 1 | 1 | 1 | 1 |
| 18 | 4 | 3 | 3 | 3 | 3 | 1 | 1 | 1 | 1 |
| 19 | 4 | 3 | 3 | 3 | 3 | 2 | 1 | 1 | 1 |
| 20 | 4 | 3 | 3 | 3 | 3 | 2 | 2 | 1 | 1 |

**Half casters** (Paladin, Ranger): use half their class level (round up) to look up the above table.  
**Warlock (Pact Magic):** unique — see `07-classes.md`.  
All slots recharge on a **long rest** (Warlock: short or long rest).

---

## Cantrips

- Spell level 0. Require no spell slot. Can be cast any number of times.
- Most damage cantrips scale at **levels 5, 11, and 17** (+1 damage die each time).

---

## Casting a Spell

1. Spend a spell slot of the spell's level or higher.
2. Satisfy all components:
   - **V:** Must be able to speak.
   - **S:** Must have one free hand.
   - **M:** Must hold the material (consumed if listed as consumed) OR an **arcane focus** (rod, staff, wand, orb, crystal) or **holy symbol** (Cleric/Paladin) as a substitute for non-consumed materials.
3. Complete the casting time.
4. Resolve the spell effect (attack roll or saving throw as applicable).

---

## Spell Attack Rolls

For spells that require an attack roll (e.g., *Fire Bolt*, *Toll the Dead*, *Eldritch Blast*):

```
Spell Attack Roll = d20 + PB + spellcasting ability modifier
```

Compare to target's AC. Critical Hit rules apply.

---

## Spell Save DC

For spells that allow a saving throw:

```
Spell Save DC = 8 + PB + spellcasting ability modifier
```

The target rolls the appropriate save against this DC. Effect on failure and success are specified per spell.

---

## Upcasting (Higher-Level Slots)

A spell can be cast using a slot **higher** than its minimum level. Most spells list an "At Higher Levels" clause that describes the additional effect (e.g., +1d6 damage per slot level above 1st).

If no scaling is listed, there is no additional benefit beyond expending a higher slot.

---

## Concentration

Some spells require **Concentration** for their duration. Key rules:

- A spellcaster can maintain only **one Concentration spell at a time**. Casting another ends the first.
- If the caster takes damage, they must make a **CON saving throw**:
  ```
  DC = max(10, floor(damage_taken / 2))
  ```
  Failure: Concentration ends (spell ends immediately).
- Becoming Incapacitated or dying ends Concentration automatically.
- Moving, attacking, or casting non-Concentration spells does **not** break Concentration.

---

## Ritual Casting

Spells tagged **[Ritual]** can be cast without expending a spell slot if cast as a ritual:
- **Casting time:** Add 10 minutes to the normal casting time.
- **No spell slot consumed.**
- Restriction by class:
  - **Wizard:** Can ritual-cast any Ritual spell in their spellbook without preparation.
  - **Cleric / Druid:** Must have the spell prepared.
  - **Bard:** Must have the spell in their spells-known list.

---

## Prepared vs. Known spellcasters

| Type | Classes | Mechanic |
|---|---|---|
| **Prepared** | Cleric, Druid, Paladin | Choose spells to prepare each long rest from the full class list. `Prepare count = spellcasting_ability_modifier + class_level (÷2 for Paladin)` |
| **Known** | Bard, Ranger, Sorcerer, Warlock | Fixed list of spells known; change one known spell when gaining a level |
| **Spellbook** | Wizard | Spellbook contains spells; prepare `INT modifier + Wizard level` per day |

---

## Concentration and Bonus-Action Spells

> **Critical rule:** If you cast a spell as a **Bonus Action**, you may only cast a **cantrip** as your Action that turn (not another spell with a casting time of 1 action).

---

## Spell Saving Throw — Half Damage

Many area spells deal "half damage on a successful save." This means:
- **Failed save:** Full damage + full effect.
- **Successful save:** Half damage (floor), no additional effect.

Evasion (Rogue/Monk feature) changes this: no damage on a successful DEX save.

---

## SRD Spell Reference

The full text of all SRD spells is in **SRD 5.1 PDF, Part 3 — Spells** (alphabetical).  
Key SRD spells by level:

| Level | Examples |
|---|---|
| Cantrip | Fire Bolt, Eldritch Blast, Sacred Flame, Mage Hand, Minor Illusion, Prestidigitation |
| 1st | Magic Missile, Shield, Healing Word, Cure Wounds, Detect Magic, Thunderwave |
| 2nd | Misty Step, Hold Person, Spiritual Weapon, Scorching Ray, Invisibility |
| 3rd | Fireball, Lightning Bolt, Counterspell, Dispel Magic, Spirit Guardians |
| 4th | Banishment, Greater Invisibility, Polymorph, Wall of Fire |
| 5th | Cone of Cold, Hold Monster, Mass Cure Wounds, Raise Dead |
| 6th | Disintegrate, Flesh to Stone, Globe of Invulnerability, True Seeing |
| 7th | Forcecage, Plane Shift, Teleport |
| 8th | Antimagic Field, Mind Blank, Power Word Stun |
| 9th | Power Word Kill, True Polymorph, Wish |
