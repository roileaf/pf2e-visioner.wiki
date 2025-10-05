# Special Senses Guide for GMs

This guide explains how Tremorsense, Lifesense, and Echolocation work in PF2E Visioner, so you know what to expect when creatures with these special senses interact with your game world.

## Quick Reference

| Sense            | Precision | Bypasses Invisibility? | Works Through Walls? | Special Limitations                            |
| ---------------- | --------- | ---------------------- | -------------------- | ---------------------------------------------- |
| **Tremorsense**  | Imprecise | ✅ Yes                 | ✅ Yes               | Target must be on the ground at same elevation |
| **Lifesense**    | Imprecise | ✅ Yes                 | ✅ Yes               | Only detects living & undead creatures         |
| **Echolocation** | Precise   | ✅ Yes                 | ✅ Yes               | Requires hearing (fails when deafened)         |

---

## Tremorsense

**What it does:** Detects vibrations through the ground, allowing creatures to sense other creatures by feeling their movements.

### What GMs Should Expect

✅ **Works great for:**

- Detecting invisible creatures on the ground
- Sensing enemies through walls
- Finding hidden creatures that are standing/walking on the ground

❌ **Fails when:**

- The target is **flying** or **elevated** (even 5 feet off the ground)
- The target is at a **different elevation** than the observer
- The observer themselves is flying

### Result

When tremorsense successfully detects a creature, that creature is **Hidden** (not Observed, because tremorsense is imprecise).

### Example Scenarios

- ✅ **Works:** Earth elemental detects an invisible rogue sneaking across the ground
- ✅ **Works:** Buried ankhrav senses party members walking on the surface above
- ❌ **Fails:** Tremorsense cannot detect a flying invisible creature
- ❌ **Fails:** Creature on ground floor cannot detect someone on the second floor with tremorsense

---

## Lifesense

**What it does:** Detects the vital essence of living and undead creatures within range.

### What GMs Should Expect

✅ **Detects:**

- Living creatures (humanoids, animals, beasts, etc.)
- Undead creatures (zombies, vampires, ghosts, etc.)
- Even if they're invisible

❌ **Cannot detect:**

- Constructs (golems, animated objects, etc.)
- Objects (chests, doors, traps, etc.)
- Inanimate matter

### Result

When lifesense successfully detects a creature, that creature is **Hidden** (not Observed, because lifesense is imprecise, if it's a precise sense it will be **Observed**).

### Example Scenarios

- ✅ **Works:** Detecting an invisible vampire
- ✅ **Works:** Finding living creatures hiding in a dark room
- ✅ **Works:** Sensing undead through walls
- ❌ **Fails:** Cannot detect an invisible golem (it's a construct)
- ❌ **Fails:** Cannot detect magical traps or hidden doors

---

## Echolocation

**What it does:** Uses sound reflections to create a precise mental map of surroundings, similar to how bats navigate.

### What GMs Should Expect

✅ **Works great for:**

- Detecting invisible creatures **precisely** (Observed, not just Hidden!)
- Works even when blinded
- Can detect elevated/flying targets
- Works through walls

❌ **Completely fails when:**

- The observer is **deafened** (echolocation requires hearing)

### Special Note

Echolocation is a **precise** sense, which means it reveals creatures as **Observed** instead of just Hidden. This is much more powerful than tremorsense or lifesense!

### Example Scenarios

- ✅ **Works:** Bat with echolocation detects an invisible wizard in complete darkness
- ✅ **Works:** Blind creature with echolocation can "see" normally using sound
- ✅ **Works:** Can detect creatures behind walls or in the next room
- ❌ **Fails:** Creature is deafened by a Silence spell - echolocation stops working immediately

---

## How These Senses Interact with the Seek Action

When a player uses the **Seek** action, Visioner shows which senses are being used in the dialog:

- **Tremorsense, Lifesense, Scent** appear in the "Available Senses" list as **imprecise** senses
- **Echolocation** appears as a **precise** sense
- The dialog shows the range for each sense
- GMs can see which sense detected the targets in the results

### Important for Seek

- Imprecise senses (tremorsense, lifesense) reveal creatures as **Hidden** at best
- Precise senses (echolocation, normal vision) can reveal creatures as **Observed**
- The Seek dialog will show a badge if the character has special feats like "Keen Eyes" that modify how these senses work

---

## Common GM Questions

### Q: Can tremorsense detect someone standing perfectly still?

**A:** Yes! In Pathfinder 2e, tremorsense detects creatures on the ground regardless of movement. The "movement action" check in Visioner is only to determine if the target is flying.

### Q: Does lifesense work on vampires?

**A:** Yes! Vampires have the "undead" trait, so lifesense detects them.

### Q: What happens if a creature has both echolocation and is deafened?

**A:** Echolocation stops working completely. The creature falls back to any other senses they have (vision, scent, etc.).

### Q: Can tremorsense detect creatures through thick walls?

**A:** Yes! Tremorsense works through walls as long as the target is on the ground at the same elevation.

### Q: Does elevation matter for lifesense or echolocation?

**A:** No! Only tremorsense cares about elevation. Lifesense and echolocation work regardless of elevation differences.

---

## Technical Notes for Advanced GMs

- All three senses bypass invisibility (they're non-visual)
- Tremorsense and lifesense are **imprecise** → max result is "Hidden"
- Echolocation is **precise** → can achieve "Observed"
- Priority order in Visioner: Tremorsense > Lifesense > Hearing > Scent
- These senses work through walls (no line-of-sight required)
- The Auto-Visibility System (AVS) in Visioner automatically calculates these senses when enabled
