# 10 — Combat Flow

> **SRD:** *Combat — The Order of Combat, Movement and Position, Actions in Combat*  
> **Cross-refs:** `01-resolution.md` (d20), `11-attacks.md` (attack rolls), `13-conditions.md` (Grappled, Prone), `14-death.md` (0 HP)

---

## Combat sequence

```
1. Determine Surprise
2. Roll Initiative (all combatants)
3. Order initiative list (highest to lowest)
4. Each creature takes a Turn in initiative order
5. Repeat from step 4 until combat ends
```

One full cycle through the initiative list = **1 Round** (≈ 6 seconds in-world).

---

## Step 1: Surprise

The GM determines if either side is surprised. A creature is surprised if it failed to notice the threat.

- Surprised creatures **cannot move, take actions, or reactions on their first turn**.
- Roll DEX (Stealth) for the hiding side vs. Passive Perception of each target.
- If the ambushers split (some noticed, some not), only the unnoticed ones grant surprise.

---

## Step 2: Initiative

```
Initiative = d20 + DEX modifier
```

- All combatants roll simultaneously (or GM rolls for monster groups).
- List ordered **highest to lowest**.
- **Ties:** Higher DEX modifier goes first; still tied → simultaneous or GM-decided.
- Initiative order is **fixed for the duration of combat**.

---

## Turn structure

On a creature's turn, it may do the following **in any order**:

| Resource | Default amount | Notes |
|---|---|---|
| **Movement** | Up to Speed (ft) | Can split around actions; difficult terrain costs 2 ft per ft |
| **Action** | 1 | See action list below |
| **Bonus Action** | 1 (if applicable) | Only if a feature/spell grants one this turn |
| **Free object interaction** | 1 | Draw/stow one weapon, open one unlocked door, etc. |

Additionally, per **Round** (not per turn):

| Resource | Amount | Trigger |
|---|---|---|
| **Reaction** | 1 | Specific event (Opportunity Attack, Ready, Shield spell, etc.) |

---

## Actions

| Action | Effect |
|---|---|
| **Attack** | Make weapon or unarmed strike (+ Extra Attack if applicable) |
| **Cast a Spell** | Spell with casting time 1 action |
| **Dash** | Add Speed to movement for this turn |
| **Disengage** | Movement this turn doesn't provoke Opportunity Attacks |
| **Dodge** | Until your next turn: attack rolls against you have Disadvantage; you have Advantage on DEX saves (requires awareness of attacker) |
| **Help** | Ally you can reach gains Advantage on their next ability check or attack roll before your next turn |
| **Hide** | DEX (Stealth) check; must be obscured; result is the DC for others to spot you |
| **Ready** | Declare trigger + response action/move; spend your Reaction when triggered |
| **Search** | WIS (Perception) or INT (Investigation) check |
| **Use an Object** | Interact with a second object (the first is free) |

---

## Movement rules

- Movement can be split around actions and bonus actions.
- Moving through difficult terrain costs **2 ft per 1 ft** moved.
- Moving through a hostile creature's space costs **2 ft per 1 ft** (difficult) — only possible for creatures ≥2 sizes different.
- You can drop prone for free (costs no movement); **standing up costs half your Speed**.
- Crawling costs 1 extra ft per ft moved.
- Jumping: Long jump = STR score ft (running)/half (standing still); High jump = 3 + STR modifier ft (running); speed is consumed.

---

## Opportunity Attacks

When a creature **voluntarily moves out of a hostile creature's reach**, that hostile may:
- Use its **Reaction** to make **one melee attack** against the departing creature.
- Triggered by leaving reach, not by being pushed, teleporting, or using Disengage.

---

## Two-Weapon Fighting

When you take the Attack action with a **Light** melee weapon:
- As a **bonus action**, make one attack with a different **Light** melee weapon in the other hand.
- **Do not add ability modifier to the bonus attack's damage** (unless negative modifier — always add negatives).
- The Two-Weapon Fighting Style (Fighter/Ranger) removes this restriction and allows the ability modifier to be added.

---

## Grappling

Replaces one attack when you take the Attack action:
- Attacker: STR (Athletics) check.
- Target: STR (Athletics) or DEX (Acrobatics) (target's choice).
- **Success:** Target gains **Grappled** condition (speed = 0).
- **Escape:** Target uses an action; repeat the contested check.
- Grapple ends if the grappler becomes Incapacitated or uses an action to release.
- Moving a Grappled creature: move at **half speed** while dragging.

---

## Shoving

Replaces one attack when you take the Attack action:
- Attacker: STR (Athletics) check.
- Target: STR (Athletics) or DEX (Acrobatics) (target's choice).
- **Success:** Target is knocked **Prone** OR shoved **5 ft away** (attacker's choice).
- Can only shove creatures up to one size larger than you.
