# 01 — Core Resolution Mechanic

> **SRD:** *Using Ability Scores → Advantage and Disadvantage, Ability Checks, The D20*  
> **Cross-refs:** `03-proficiency.md` (modifier stack), `04-checks.md` (check types)

---

## The d20 roll

Every contested outcome resolves the same way:

```
Result = d20 + modifiers
Success if Result >= target (DC or AC)
```

This single mechanic covers ability checks, attack rolls, and saving throws.

---

## Difficulty Class (DC)

| DC | Label |
|---|---|
| 5 | Very easy |
| 10 | Easy |
| 15 | Medium |
| 20 | Hard |
| 25 | Very hard |
| 30 | Nearly impossible |

The GM (Grail) sets the DC before the roll is made, based on the task's objective difficulty — not the character's capability.

---

## Natural 1 and Natural 20

The **face value** of the die before modifiers. Applies only to specific roll types:

| Roll type | Natural 1 | Natural 20 |
|---|---|---|
| Ability check | No special rule — just a low result | No special rule — just a high result |
| Attack roll | **Automatic miss** (regardless of AC) | **Automatic hit + Critical Hit** |
| Saving throw | No special rule | No special rule |
| Death saving throw | Counts as **2 failures** | Creature regains **1 HP**, becomes conscious |

> **Common misrule:** "Nat 1 = automatic failure on saves" is NOT in the SRD. Grail does not implement it unless the table enables a house-rule flag.

---

## Advantage and Disadvantage

**Advantage:** Roll 2d20, use the **higher** result.  
**Disadvantage:** Roll 2d20, use the **lower** result.

### Stacking rule (critical)

Multiple sources of the same type **do not stack**. Regardless of how many sources exist:

```
(≥1 source of Advantage) AND (≥1 source of Disadvantage) → roll 1d20 normally
```

### Common triggers

| Advantage on attack | Disadvantage on attack |
|---|---|
| Target is Prone (melee) | Target is Prone (ranged) |
| Attacker is Invisible | Attacker is Blinded |
| Help action from ally | Attacker is Restrained |
| Reckless Attack (Barbarian) | Long-range shot (beyond normal range) |

---

## Passive Scores

Used when the GM checks something without alerting the player (noticing an ambush, recalling lore passively).

```
Passive Score = 10 + all modifiers that apply to the active roll
```

Advantage/disadvantage adjustment:

```
+5 if the character would have Advantage on the active roll
−5 if the character would have Disadvantage
```

**Passive Perception** is the most common: `10 + WIS modifier [+ PB if proficient in Perception]`.
