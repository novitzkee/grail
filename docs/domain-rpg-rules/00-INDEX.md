# Grail Mechanics — Document Index

**Rule system:** D&D 5e SRD 5.1 (CC BY 4.0)  
**SRD source:** https://media.wizards.com/2023/downloads/dnd/SRD_CC_v5.1.pdf  
**Version:** 0.2 | **Status:** Active

---

## Incremental loading guide

Each file is self-contained for one topic. Load files on demand based on the current game situation.

| Situation | Load these files |
|---|---|
| Starting a new game | `05-character-creation` → `02-abilities` → `06-species` → `07-classes` → `08-backgrounds` → `09-equipment` |
| Resolving any roll | `01-resolution` + `03-proficiency` |
| Skill / ability check | `04-checks` |
| Entering combat | `10-combat-flow` + `11-attacks` + `12-damage` |
| Condition applied | `13-conditions` |
| Creature drops to 0 HP | `14-death` |
| Spell cast or contested | `15-spellcasting` |
| Spawning a monster | `16-monster-stats` |
| Building an encounter | `17-encounter-building` |
| Leveling up | `18-advancement` |
| Short or long rest | `19-resting` |

---

## File map

| File | Topic | SRD chapter |
|---|---|---|
| `01-resolution.md` | d20 system, DC, advantage/disadvantage, passive scores | *Using Ability Scores* |
| `02-abilities.md` | Six ability scores, modifiers, score generation | *Using Ability Scores* |
| `03-proficiency.md` | Proficiency bonus, skills list, expertise | *Using Ability Scores* |
| `04-checks.md` | Ability checks, skill checks, saving throws, contested rolls | *Using Ability Scores* |
| `05-character-creation.md` | Step-by-step character creation flow | *Step-by-Step Characters* |
| `06-species.md` | SRD species traits and ability bonuses | *Races* |
| `07-classes.md` | SRD class summaries: HD, saves, features, spell lists | *Classes* |
| `08-backgrounds.md` | SRD backgrounds: proficiencies, feature, languages | *Backgrounds* |
| `09-equipment.md` | Weapons, armor, tools, wealth, starting gear | *Equipment* |
| `10-combat-flow.md` | Initiative, round/turn structure, action economy, movement | *Combat* |
| `11-attacks.md` | Attack rolls, AC, critical hits | *Combat* |
| `12-damage.md` | Damage types, resistance/vulnerability/immunity, temp HP | *Combat* |
| `13-conditions.md` | All 15 conditions + exhaustion tiers | *Appendix A: Conditions* |
| `14-death.md` | 0 HP, death saves, stabilization, instant death | *Combat* |
| `15-spellcasting.md` | Spell slots, concentration, ritual, components, scaling | *Spellcasting* |
| `16-monster-stats.md` | Stat block anatomy, legendary actions, lair actions | *Monster Statistics* |
| `17-encounter-building.md` | CR, XP budget, difficulty thresholds, multipliers | *Building Combat Encounters* |
| `18-advancement.md` | XP table, level benefits, ASI schedule, feats | *Beyond 1st Level* |
| `19-resting.md` | Short rest, long rest, hit dice, interruption rules | *Adventuring — Resting* |

---

## Dependency graph

```
character-creation
  ├── 02-abilities      (score assignment)
  ├── 06-species        (species traits)
  ├── 07-classes        (class features, HD, saves)
  ├── 08-backgrounds    (skill/tool profs, starting gear)
  └── 09-equipment      (armor, weapons, tools)

any-roll
  ├── 01-resolution     (d20 + DC)
  └── 03-proficiency    (PB, expertise)

combat
  ├── 10-combat-flow    (initiative, actions)
  ├── 11-attacks        (attack roll, AC)
  ├── 12-damage         (damage, resistance)
  ├── 13-conditions     (applied effects)
  ├── 14-death          (0 HP handling)
  └── 15-spellcasting   (if spells involved)

session-management
  ├── 18-advancement    (leveling)
  └── 19-resting        (resource recovery)
```

---

## Notes on SRD scope

- All rules in this document set reference **SRD 5.1** (2014 base rules), not the 2024 revised rulebook.
- Content NOT in the SRD (specific subclasses, non-SRD spells, named monsters beyond the SRD list) is out of scope for Grail v1.
- The SRD spell list is in *Part 3 — Spells* of the SRD PDF; file `15-spellcasting.md` covers mechanics only.
- The SRD monster list is in *Part 4 — Monsters*; file `16-monster-stats.md` covers stat block anatomy; individual monsters reference the SRD directly.
