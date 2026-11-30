# Expedition Loop — Design Notes

**Status:** working draft
**Last updated:** 2026-11-30
**Related:** settlement, combat, progression

## 1. Core loop

1. Manage the settlement — craft, upgrade, repair, prepare gear.
2. Leave on an expedition.
3. Fight and loot through a linear gauntlet.
4. Extract — or die.
5. Return; threat rises.
6. Spend loot; defend when a raid triggers.
7. Repeat, deeper each time.

The central tension: **go out for more resources, or stay and fortify before the next raid.**

## 2. Expedition structure — linear gauntlet

- 4–6 connected areas.
- Each area contains enemies, loot, and a decision point.
- **Depth is the risk meter**: farther in means better loot and a longer way back to safety.
- The player may retreat at any time. They keep what they have already collected and forfeit everything deeper in.
- Reaching the end is a full extraction.

Why this shape: it is the simplest structure that still supports exploration and
risk/reward, and it gives every area a clean "push on or bank it" moment.

## 3. Failure — death

- Death ends the run.
- **All resources gathered during the run are lost.**
- **Crafted / equipped gear returns intact.**
- The player respawns at the settlement.

Rationale: the settlement is a true safe anchor, and the crafting loop is never
punished by a single bad fight. Resources are the stake, not equipment.

Rule of thumb: the player should always be able to answer *"what did I lose, and why?"*

## 4. Threat & raids

- Each completed expedition raises a **threat** value.
- At thresholds, the settlement is attacked by a **raid**.
- Raids scale with threat.
- No real-time clock: the player's own expeditions drive escalation, so pressure
  is earned and legible.

## 5. Progression axes

All three compete for the same resources — that competition is the point.

- **Gear** — weapons, armor, tools. Answers: *"Can I fight deeper and survive?"*
- **Facilities** — storage, workbench, healing, carry capacity. Answers: *"Can I
  sustain longer runs?"*
- **Defenses** — walls, traps, barricades. Answers: *"Can I survive the raid?"*

## 6. Open questions

- **In-run power:** does the player get stronger *during* a run (temporary pickups
  or upgrades), or is power fixed by the gear they carried in?
- Are expedition areas procedural, handcrafted, or hybrid?
- Do zombies drop resources?
- Is carry capacity limited (forcing loot choices)?
- Are raids playable defense, or abstracted resolution?
- What resource types exist, and what exactly does each buy?
- Does a *failed* expedition also raise threat?
- Is there a day counter, or is "expedition count" the only clock?

## 7. Implications for the build

Nothing here changes the current visual blockout. It tells us what the blockout
must eventually support:

- Player movement and combat.
- Area transitions / level streaming.
- Loot pickup and inventory.
- Settlement build UI and resource spending.
- Raid event and threat tracking.
