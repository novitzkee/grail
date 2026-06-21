# 12 — Damage

> **SRD:** *Combat — Damage and Healing*  
> **Cross-refs:** `11-attacks.md` (hit conditions), `14-death.md` (0 HP)

---

## Damage roll

```
Damage = damage_dice + Ability Modifier [+ other bonuses]
```

- Damage cannot be reduced below **0** by resistances or other effects.
- Damage cannot be negative — floor is 0.

---

## Damage types

| Physical | Elemental | Esoteric |
|---|---|---|
| Bludgeoning | Fire | Force |
| Piercing | Cold | Psychic |
| Slashing | Lightning | Radiant |
| — | Thunder | Necrotic |
| — | Acid | Poison |

Each source of damage has exactly one type. The type matters for resistances, immunities, and vulnerabilities.

---

## Resistance, Vulnerability, Immunity

| Status | Effect on incoming damage of that type |
|---|---|
| **Resistance** | Take **half** damage (rounded down) |
| **Vulnerability** | Take **double** damage |
| **Immunity** | Take **no** damage |

**When multiple modifiers apply simultaneously:**
- Resistance + Vulnerability → **normal damage** (they cancel; order does not matter)
- Immunity always overrides resistance and vulnerability
- Multiple resistances do not stack (you can't take quarter damage)

---

## Temporary Hit Points (Temp HP)

A buffer separate from regular HP that absorbs damage first.

- Damage hits Temp HP before regular HP.
- Temp HP do not stack — you take the **higher** value if you gain more while you already have some.
- Healing does **not** restore Temp HP.
- Temp HP reset to 0 on a long rest unless the granting effect specifies otherwise.

```
Total effective HP pool = Temp HP + current HP
Damage first depletes Temp HP, then regular HP
```

---

## Healing

```
HP restored = healing_amount (cannot exceed HP maximum)
```

Healing cannot raise HP above maximum. Healing cannot restore Temp HP.

**Common healing sources:**
- *Cure Wounds* (spell): 1d8 + spellcasting modifier; scales +1d8 per slot level above 1st
- Potion of Healing: 2d4 + 2 (action to drink; bonus action if another creature administers)
- Hit Dice (short rest): roll Hit Die + CON modifier per die spent
- Long rest: full HP restored

---

## Falling damage

```
Falling damage = 1d6 bludgeoning per 10 ft fallen, max 20d6
```

A creature that falls lands Prone. On a successful DEX saving throw (DC 15), a creature can reduce the falling distance by 100 ft for the purpose of calculating damage.
