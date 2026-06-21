# 16 — Monster Statistics

> **SRD:** *Part 4: Game Mastering → Monster Statistics; Appendix — Monsters (individual stat blocks)*  
> **Cross-refs:** `17-encounter-building.md` (CR/XP), `13-conditions.md` (conditions monsters apply), `15-spellcasting.md` (spellcasting monsters)

---

## Stat block anatomy

Every monster has the following fields:

```
Name
Size, Type, Alignment

Armor Class N [armor type or natural armor note]
Hit Points Ndx + CON total [average shown]
Speed N ft [climb/swim/fly/burrow N ft]

STR  DEX  CON  INT  WIS  CHA
 N    N    N    N    N    N
(+N) (+N) (+N) (+N) (+N) (+N)

Saving Throws  [only listed if proficient; = ability modifier + PB]
Skills         [only listed if proficient]
Damage Vulnerabilities / Resistances / Immunities
Condition Immunities
Senses         [darkvision N ft, blindsight N ft, tremorsense N ft, truesight N ft, passive Perception N]
Languages      [list; "—" if none]
Challenge      N (XP value)

[Traits — always-on passive abilities]

ACTIONS
  [Action Name. Description.]

BONUS ACTIONS (if applicable)

REACTIONS (if applicable)

LEGENDARY ACTIONS (if legendary)
LAIR ACTIONS (if has a lair)
```

---

## Size categories

| Size | Space (ft) | Examples |
|---|---|---|
| Tiny | 2.5 × 2.5 | Imp, Sprite, Rat |
| Small | 5 × 5 | Goblin, Kobold, Halfling NPC |
| Medium | 5 × 5 | Human, Orc, Zombie |
| Large | 10 × 10 | Ogre, Lion, Hippogriff |
| Huge | 15 × 15 | Giant, Adult Dragon, Elephant |
| Gargantuan | 20 × 20+ | Ancient Dragon, Kraken, Tarrasque |

---

## Hit Points

```
Monster HP = average of (Hit Dice × die type) + CON modifier × Hit Dice count
```

Example: `10d10 + 20` → average = `(10 × 5.5) + 20 = 75 HP`.  
GMs can use the average (listed) or roll for variance.

---

## Monster Proficiency Bonus

Determined by CR, not level:

| CR | PB | CR | PB |
|---|---|---|---|
| 0–4 | +2 | 13–16 | +5 |
| 5–8 | +3 | 17–20 | +6 |
| 9–12 | +4 | 21–24 | +7 |
| — | — | 25–30 | +9 |

Saving throws and skills listed in the stat block already have PB added; Grail does not need to re-add it.

---

## Multiattack

Monsters with Multiattack list it as a special action:
```
Multiattack. The [monster] makes N attacks: one with its [weapon] and one with its [weapon].
```
This is how most monsters with multiple attacks work — it is not the same as the Fighter's Extra Attack.

---

## Recharge Abilities

Marked as **(Recharge X–6)** or **(Recharge 5–6)**:
- At the **start of the monster's turn**, roll 1d6.
- If the roll is within the recharge range, the ability is recharged.
- Starts available (fully charged) at the beginning of combat.

---

## Legendary Creatures

Three special mechanics available only to Legendary creatures:

### Legendary Resistance (N/day)
```
When the creature fails a saving throw, it can choose to succeed instead.
```
Uses per day listed in the stat block (usually 3). Refreshes on a long rest.

### Legendary Actions
Taken at the **end of another creature's turn** (not during the Legendary creature's own turn):
- Legendary creatures have a pool of **Legendary Action points** (usually 3), refreshed at the start of their turn.
- Each Legendary Action has a cost (1, 2, or 3 points).
- Only **one Legendary Action** can be used per trigger (end of another creature's turn).
- Cannot be used if Incapacitated.

### Lair Actions
On **Initiative Count 20** (losing ties), a Legendary creature in its lair can take a Lair Action from a list of options — no action or resource consumed from its own turn.
- Only one Lair Action per round.
- Not available if Incapacitated.

---

## Common traits

| Trait | Meaning |
|---|---|
| **Amphibious** | Can breathe air and water |
| **Darkvision N ft** | See in dim light as bright, darkness as dim light, within N ft; can't discern color in darkness |
| **Blindsight N ft** | Perceive surroundings without sight within N ft |
| **Tremorsense N ft** | Detect vibrations through contact with ground within N ft |
| **Truesight N ft** | See through illusions, invisibility, darkness; see true form of shapeshifters; within N ft |
| **Magic Resistance** | Advantage on saves against spells and magical effects |
| **Magic Weapons** | Monster's weapon attacks are considered magical for resistance/immunity purposes |
| **Keen Senses** | Advantage on Perception checks using one or more senses |
| **Pack Tactics** | Advantage on attacks if ally adjacent to target is not Incapacitated |
| **Spider Climb** | Can climb difficult surfaces including ceilings without a check |

---

## SRD Monster List Reference

The full monster stat blocks are in **SRD 5.1 PDF, Appendix — Monsters**.  
SRD includes: Aboleth, Angels, Animated Objects, Banshee, Basilisk, Beholder (not SRD), Bugbear, Bulette, Cambion, Chimera, Chuul, Cloaker, Couatl, Darkmantle, Demilich, Demons (Balor, Dretch, Glabrezu, Hezrou, Marilith, Nalfeshnee, Quasit, Vrock), Devils (Barbed, Bearded, Bone, Chain, Erinyes, Horned, Ice, Imp, Lemure, Pit Fiend), Dinosaurs, Displacer Beast, Doppelganger, Dragon (all types and ages), Drider, Dryad, Duergar, Elementals (Air, Earth, Fire, Water), Ettercap, Ettin, Flameskull, Gargoyle, Ghast, Ghost, Ghoul, Giants (Cloud, Fire, Frost, Hill, Stone, Storm), Gibbering Mouther, Gnoll, Goblin, Golem (Clay, Iron, Stone), Gorgon, Grick, Griffon, Grimlock, Hag (Green, Sea, Night), Harpy, Hell Hound, Hippogriff, Hobgoblin, Homunculus, Hydra, Jackalwere, Kobold, Kraken, Kuo-toa, Lamia, Lich, Lizardfolk, Lycanthropes (Werebear, Wereboar, Wererat, Weretiger, Werewolf), Magmin, Manticore, Medusa, Merfolk, Merrow, Mimic, Minotaur, Mummies (Mummy, Mummy Lord), Myconids, Nagas (Bone, Guardian, Spirit), Needle Blight, Night Hag, Nightmare, Nothic, Ochre Jelly, Ogre, Oni, Orc, Otyugh, Owlbear, Pegasus, Peryton, Piercer, Pixie, Pseudodragon, Purple Worm, Rakshasa, Reef Shark, Remorhaz, Revenant, Roc, Roper, Sahuagin, Salamander, Satyr, Shadow, Shambling Mound, Shield Guardian, Skeleton, Specter, Sphinx (Androsphinx, Gynosphinx), Sprite, Stirge, Succubus/Incubus, Tarrasque, Treant, Troll, Umber Hulk, Unicorn, Vampire (Vampire, Vampire Spawn), Wight, Will-o'-Wisp, Wraith, Wyvern, Xorn, Zombie.
