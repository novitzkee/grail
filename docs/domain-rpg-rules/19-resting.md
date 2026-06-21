# 19 — Resting and Recovery

> **SRD:** *Adventuring — Resting*  
> **Cross-refs:** `07-classes.md` (class-specific recovery), `13-conditions.md` (Exhaustion recovery), `12-damage.md` (HP recovery)

---

## Short Rest

**Duration:** At least **1 hour** of light activity (eating, reading, tending wounds, light conversation). No strenuous activity.

**Benefit — Hit Dice:**
- Spend any number of **Hit Dice** (up to the character's unspent maximum).
- Per die: roll `Hit Die + CON modifier`; add result to current HP.
- Minimum HP regained per die: 0 (cannot heal negative).
- Spent Hit Dice are tracked; they are **not** recovered on a short rest.

**Other short-rest recovery (class-specific):**

| Class | Recovered on short rest |
|---|---|
| Barbarian | Rage uses (**not** recovered; long rest only) |
| Bard | Bardic Inspiration (from level 5: Font of Inspiration) |
| Fighter | Second Wind (1 use); Action Surge (1 use; 2 at lv 17) |
| Monk | Ki points (all) |
| Warlock | All Pact Magic spell slots |
| Wizard | Arcane Recovery (once per long rest; usable on short rest) |

---

## Long Rest

**Duration:** At least **8 hours**:
- Minimum **6 hours of sleep** (or trance for Elves: 4 hours).
- Up to **2 hours of light activity** (watching, reading, talking).

**Frequency limit:** A creature cannot benefit from more than **one long rest per 24-hour period**.

**Benefits:**
1. Regain **all lost HP**.
2. Regain **all expended spell slots** (except Warlock Pact Magic: recovered on short rest).
3. Regain spent **Hit Dice** up to `floor(total_hit_dice / 2)` (minimum 1).
4. Reduce Exhaustion by **1 level** (provided creature has food and water).
5. Reset all long-rest-limited features (Bardic Inspiration DC 5; Channel Divinity uses; Wild Shape uses; rage uses; etc.).
6. Lose any Temporary HP (unless the granting effect states otherwise).

---

## Interruption rule

If the long rest is interrupted by **1 hour or more** of strenuous activity (combat, casting spells, travelling at a normal or fast pace):

- The long rest must be **restarted** to receive its benefits.
- A creature can restart a long rest after an interruption if it still has 8 hours available.

---

## Hit Dice recovery reference

```
Max Hit Dice = total character level (one per level)
Recovered per long rest = floor(total_hit_dice / 2), minimum 1
```

Example: A level 6 character can recover up to 3 spent Hit Dice on a long rest.

---

## Food and water requirements

Failure to eat or drink imposes **Exhaustion**:

| Deprivation | Effect |
|---|---|
| No food for a day | Gain 1 level Exhaustion at the end of that day (CON save DC 10 + days without food to avoid; increase DC by 5 per consecutive day without food) |
| No water for a day | Gain 2 levels Exhaustion at day's end (1 level if lightly obscured or cool environment) |

A creature can survive **3 + CON modifier days** without food (minimum 1) before this applies.
