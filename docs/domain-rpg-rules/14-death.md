# 14 — Death and Dying

> **SRD:** *Combat — Dropping to 0 Hit Points*  
> **Cross-refs:** `12-damage.md` (damage at 0 HP), `13-conditions.md` (Unconscious), `19-resting.md` (stabilization recovery)

---

## Dropping to 0 HP

The creature immediately:
1. Gains the **Unconscious** condition (see `13-conditions.md`).
2. Falls **Prone**.
3. Begins making **Death Saving Throws** on each of its turns.

Monsters and NPCs: typically die at 0 HP unless the GM decides otherwise (e.g., important NPCs who might surrender or be captured).

---

## Death Saving Throws

At the **start** of the unconscious creature's turn, roll a d20 (no modifiers):

| Roll | Result |
|---|---|
| 10 or higher | **Success** |
| 9 or lower | **Failure** |
| Natural 20 | Success + regain **1 HP** (becomes conscious, condition ends) |
| Natural 1 | Counts as **2 failures** |

**Tracking:**
- 3 successes → **Stable** (unconscious at 0 HP; no longer making saves)
- 3 failures → **Dead**
- Successes and failures are independent; they need not be consecutive.
- Both counters **reset to 0** the moment the creature regains any HP.

---

## Damage at 0 HP

If a creature at 0 HP takes damage:
- It suffers **1 death save failure**.
- If the damage is from a **Critical Hit** → **2 failures**.
- If the damage equals or exceeds the creature's **HP maximum** → **instant death** (see below).

---

## Instant Death (Massive Damage Rule)

A creature dies immediately (no death saves, no rolling) if:

```
creature is reduced to 0 HP AND remaining damage >= creature's HP maximum
```

Example: A creature has 30 HP maximum and 10 HP remaining. It takes 50 damage. Damage reduced to 0 HP = 50 − 10 = 40 remaining. 40 >= 30 (HP max) → instant death.

---

## Stabilization

A stable creature remains unconscious but is no longer dying.

**Stabilized by aid:**
- Another creature uses an **Action** to make a **DC 10 WIS (Medicine)** check on the unconscious creature.
- On success: creature is Stable (0 HP, unconscious, no longer making saves).

**Natural stabilization:**
- After `1d4 hours` without aid, a stable creature regains **1 HP** and becomes conscious.

**Healing:**
- Any healing applied (potion, spell, etc.) restores the specified HP and immediately ends the dying state; creature is no longer unconscious.

---

## Returning to consciousness

| Cause | Result |
|---|---|
| Regain any HP | Conscious; clears all death save successes/failures |
| Natural 20 on death save | Regain 1 HP; conscious |
| Natural stabilization after 1d4 hours | Regain 1 HP; conscious |
