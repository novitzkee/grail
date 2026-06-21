# 17 — Encounter Building

> **SRD:** *Part 4: Game Mastering → Building Combat Encounters*  
> **Cross-refs:** `16-monster-stats.md` (CR), `18-advancement.md` (party level)

---

## Overview

Encounter difficulty is estimated by comparing the **adjusted XP** of all monsters to **party threshold XP** for the desired difficulty level.

```
Adjusted XP = sum(monster base XP) × multiplier(number of monsters)
```

---

## Step 1: Monster XP by CR

| CR | XP | CR | XP | CR | XP |
|---|---|---|---|---|---|
| 0 | 10 | 5 | 1,800 | 13 | 10,000 |
| 1/8 | 25 | 6 | 2,300 | 14 | 11,500 |
| 1/4 | 50 | 7 | 2,900 | 15 | 13,000 |
| 1/2 | 100 | 8 | 3,900 | 16 | 15,000 |
| 1 | 200 | 9 | 5,000 | 17 | 18,000 |
| 2 | 450 | 10 | 5,900 | 18 | 20,000 |
| 3 | 700 | 11 | 7,200 | 19 | 22,000 |
| 4 | 1,100 | 12 | 8,400 | 20 | 25,000 |

CR 21 = 33,000 | CR 22 = 41,000 | CR 23 = 50,000 | CR 24 = 62,000 | CR 25 = 75,000  
CR 26 = 90,000 | CR 27 = 105,000 | CR 28 = 120,000 | CR 29 = 135,000 | CR 30 = 155,000

---

## Step 2: Party difficulty thresholds (per character, by level)

| Level | Easy | Medium | Hard | Deadly |
|---|---|---|---|---|
| 1 | 25 | 50 | 75 | 100 |
| 2 | 50 | 100 | 150 | 200 |
| 3 | 75 | 150 | 225 | 400 |
| 4 | 125 | 250 | 375 | 500 |
| 5 | 250 | 500 | 750 | 1,100 |
| 6 | 300 | 600 | 900 | 1,400 |
| 7 | 350 | 750 | 1,100 | 1,700 |
| 8 | 450 | 900 | 1,400 | 2,100 |
| 9 | 550 | 1,100 | 1,600 | 2,400 |
| 10 | 600 | 1,200 | 1,900 | 2,800 |
| 11 | 800 | 1,600 | 2,400 | 3,600 |
| 12 | 1,000 | 2,000 | 3,000 | 4,500 |
| 13 | 1,100 | 2,200 | 3,400 | 5,100 |
| 14 | 1,250 | 2,500 | 3,800 | 5,700 |
| 15 | 1,400 | 2,800 | 4,300 | 6,400 |
| 16 | 1,600 | 3,200 | 4,800 | 7,200 |
| 17 | 2,000 | 3,900 | 5,900 | 8,800 |
| 18 | 2,100 | 4,200 | 6,300 | 9,500 |
| 19 | 2,400 | 4,900 | 7,300 | 10,900 |
| 20 | 2,800 | 5,700 | 8,500 | 12,700 |

**Total party threshold** = per-character value × number of characters.

---

## Step 3: Monster count multiplier

Number of monsters inflates effective difficulty (action economy advantage):

| Monster count | Multiplier |
|---|---|
| 1 | ×1 |
| 2 | ×1.5 |
| 3–6 | ×2 |
| 7–10 | ×2.5 |
| 11–14 | ×3 |
| 15+ | ×4 |

> **Small party (1–2 characters):** Increase multiplier by one step.  
> **Large party (6+ characters):** Decrease multiplier by one step.

---

## Step 4: Compare and classify

```
Adjusted XP = total_monster_XP × multiplier

If adjusted_XP < Easy_threshold        → Trivial (no meaningful challenge)
If Easy_threshold ≤ adjusted_XP < Medium  → Easy
If Medium ≤ adjusted_XP < Hard            → Medium
If Hard ≤ adjusted_XP < Deadly            → Hard
If adjusted_XP >= Deadly                  → Deadly
```

---

## XP award to players

Players receive the **base XP** (not adjusted XP) divided equally among the party.  
Adjusted XP is only used for encounter design, not for XP awards.

---

## Daily XP budget (optional pacing guideline)

A typical adventuring day consists of about **6–8 encounters** before requiring a long rest. As a guideline:

```
Daily XP budget per character ≈ Deadly threshold × 2
```

This accounts for the cumulative resource drain across multiple encounters.
