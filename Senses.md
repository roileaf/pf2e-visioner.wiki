# Special Senses Guide for GMs

This guide explains how **vision types** (normal vision, low-light vision, darkvision, greater darkvision) and **special senses** (tremorsense, lifesense, echolocation) work in PF2E Visioner. Understanding these mechanics helps you know what your players and NPCs can detect in different situations.

## Quick Start

**Most important things to know:**

1. **Visioner picks the best sense automatically** – it checks vision first, then falls back to special senses if needed
2. **Lighting matters for vision** – bright light, dim light, darkness, and magical darkness all affect what creatures can see
3. **Special senses bypass many limitations** – tremorsense, lifesense, and echolocation can detect invisible creatures and see through walls
4. **Conditions change everything** – blinded, deafened, dazzled, and invisible all interact differently with each sense type

---

## How Visioner Chooses Senses

### Understanding the Decision Process

When determining whether a creature can detect another creature, Visioner goes through a **priority-based decision tree**. It tries senses in a specific order and uses the **first sense that successfully detects** the target.

### Vision Senses (Checked First)

Before checking any special senses, Visioner evaluates **vision-based detection** in this order:

1. **Greater Darkvision** → Works in all lighting, including magical darkness
2. **Darkvision** → Works in darkness and dim light (impaired by Rank 4+ magical darkness)
3. **Low-Light Vision** → Works in bright and dim light (fails in any darkness)
4. **Normal Vision** → Works in bright light (concealed in dim, fails in darkness)

**Important:** Vision senses are skipped if:

- The observer is **blinded**
- The target is **invisible** (vision can't detect invisible creatures)

### Non-Visual Senses (Fallback Options)

If vision fails (or cannot be used), Visioner checks these **special senses** in priority order:

1. **Tremorsense** (imprecise) → Detects vibrations through ground
2. **Lifesense** (imprecise) → Detects living/undead creatures
3. **Echolocation** (precise) → Uses sound reflections
4. **Hearing** (imprecise) → Detects sounds/movement
5. **Scent** (imprecise) → Detects by smell

**How it works:**

- Each sense has **specific requirements** (e.g., tremorsense needs target on ground, echolocation needs hearing)
- Visioner checks if the sense's requirements are met
- If yes, that sense is used; if no, it moves to the next sense in the priority list

### Why Priority Matters

**Example Scenario:**
An elf (with greater darkvision and tremorsense) encounters an invisible earth elemental (on the ground) standing in magical darkness.

1. ❌ **Greater Darkvision** → Can detect in magical darkness but cannot detect invisible creatures (vision fails)
2. ✅ **Tremorsense** → Can detect vibrations through ground → Elemental is **Hidden**

The elf detects the elemental using tremorsense, not vision, because vision cannot see invisible creatures even with greater darkvision.

### How Conditions Affect Senses

Conditions can dramatically change what creatures can perceive. Here's a comprehensive breakdown:

| Condition           | Affected Senses       | Result                                                            |
| ------------------- | --------------------- | ----------------------------------------------------------------- |
| **Blinded**         | Vision only           | Falls back to other senses (tremorsense, lifesense, etc.)         |
| **Deafened**        | Echolocation, Hearing | Echolocation stops working entirely; cannot hear sounds           |
| **Dazzled**         | All vision types      | Even if vision works, all creatures appear **concealed**          |
| **Invisible**       | Vision only           | Other senses (tremorsense, lifesense, echolocation) work normally |
| **Flying/Elevated** | Tremorsense only      | Tremorsense fails; other senses unaffected                        |
| **Silence Spell**   | Echolocation, Hearing | Blocks sound completely within 10-foot emanation                  |

#### Understanding the Silence Spell

The **Silence** spell creates a 10-foot emanation where sound cannot exist:

**What Silence blocks:**

- **Hearing** – Cannot detect creatures by sound
- **Echolocation** – Requires sound reflections, so it fails completely
- Sound-based communication and spellcasting

**What Silence does NOT block:**

- **Vision** – You can still see normally (unless other factors apply)
- **Tremorsense** – Detects vibrations, not sound
- **Lifesense** – Detects vital essence, not sound
- **Scent** – Detects by smell, not sound

**How Visioner handles Silence:**

- If either the observer OR target has the Silence effect, sound is blocked between them
- Treated the same as standing on opposite sides of a sound-blocking wall
- Non-auditory senses work normally

**Important:** Unlike being Deafened (which is a condition on the observer), Silence is an **area effect** that blocks sound for everyone within or passing through it.

#### Understanding the Dazzled Condition

**Dazzled** is a common condition that applies when:

- A creature enters bright light from darkness (temporary adjustment period)
- Certain spells or effects create glaring light
- Flash effects temporarily blind

**What Dazzled Does:**

- Vision-based senses **still work** (you can see)
- But all creatures you see appear **concealed** (20% miss chance)
- Applies to normal vision, low-light vision, darkvision, and greater darkvision
- Does NOT affect non-visual senses (tremorsense, lifesense, etc.)

**GM Tip:** Dazzled downgrades detection from "Observed" to "Concealed" but doesn't prevent vision entirely. It's different from being blinded!

### Sense Precision and Detection Results

Understanding **sense precision** is critical to knowing what your players can detect.

#### Precise Senses

**Can make targets: Observed**

- Vision (normal, low-light, darkvision, greater darkvision)
- Echolocation
- Light-perception (rare)

**What this means:**

- You know the target's **exact location**
- You can make attacks without penalty (unless concealment/cover apply)
- The target is not flat-footed against you

#### Imprecise Senses

**Maximum result: Hidden**

- Tremorsense
- Lifesense
- Hearing
- Scent

**What this means:**

- You know the target's **general area** but not exact location
- Target is **hidden** from you (flat-footed against you)
- You must guess the target's square to attack
- You have a 50% chance to miss due to hidden status (DC 11 flat check)

#### How Concealment Interacts with Senses

Even if a **precise sense** detects a target, additional factors can downgrade the result:

| Factor                      | Result               | Why                                             |
| --------------------------- | -------------------- | ----------------------------------------------- |
| Dim light (normal vision)   | **Concealed**        | Poor lighting obscures details                  |
| Rank 4+ magical darkness    | **Concealed**        | Even darkvision is impaired by powerful magic   |
| Dazzled condition           | **Concealed**        | Observer's vision is impaired                   |
| Fog/mist/smoke              | **Concealed/Hidden** | Physical obscurement blocks line of sight       |
| Invisible + imprecise sense | **Hidden** (at best) | Imprecise senses cannot pinpoint invisible foes |

### Decision Flow Summary

```
Is the observer blinded OR target invisible?
  ↓ YES → Skip vision senses, check non-visual senses
  ↓ NO → Check vision senses in priority order

Vision Check:
  ✅ Greater Darkvision? → Observed (unless dazzled)
  ✅ Darkvision? → Observed (concealed in Rank 4+ darkness)
  ✅ Low-Light Vision? → Observed in bright/dim light only
  ✅ Normal Vision? → Observed in bright, concealed in dim

If vision fails or unavailable:
  ✅ Tremorsense? → Hidden (if target on ground)
  ✅ Lifesense? → Hidden (if target living/undead)
  ✅ Echolocation? → Observed (if not deafened)
  ✅ Hearing? → Hidden (if target makes sound)
  ✅ Scent? → Hidden (if within range)

If all senses fail:
  → Target is **Undetected**
```

## Vision and Lighting

### Normal Vision vs Special Vision Types

Most creatures rely on **vision** to perceive the world, but different types of vision work differently based on lighting conditions.

| Vision Type            | Works in Bright Light | Works in Dim Light | Works in Darkness | Works in Magical Darkness | Notes                                          |
| ---------------------- | --------------------- | ------------------ | ----------------- | ------------------------- | ---------------------------------------------- |
| **Normal Vision**      | ✅ Observed           | ⚠️ Concealed       | ❌ Cannot see     | ❌ Cannot see             | Most common type                               |
| **Low-Light Vision**   | ✅ Observed           | ✅ Observed        | ❌ Cannot see     | ❌ Cannot see             | Treats dim light as bright                     |
| **Darkvision**         | ✅ Observed           | ✅ Observed        | ✅ Observed       | ✅ Observed (Rank 1-3)    | Impaired by Greater Magical Darkness (Rank 4+) |
| **Greater Darkvision** | ✅ Observed           | ✅ Observed        | ✅ Observed       | ✅ Observed (All Ranks)   | Works even in the darkest magical darkness     |

### How Lighting Affects Vision

Visioner considers **three sources** of lighting when determining what a creature can see:

1. **Observer's lighting** (the light level where the observer is standing)
2. **Target's lighting** (the light level where the target is located)
3. **Ray lighting** (the lighting along the line of sight between observer and target)

The system uses the **darkest** of these three to determine the effective lighting level, with this priority:

**Greater Magical Darkness** > **Magical Darkness** > **Natural Darkness** > **Dim Light** > **Bright Light**

#### Important Lighting Rule

If you're standing in darkness but looking at someone in bright light, normal vision can still see them! The system checks the lighting along the entire path, not just where you're standing.

### Vision Sense Breakdown

#### Normal Vision

- **Works in:** Bright light (observed), dim light (concealed)
- **Fails in:** Any darkness
- **Common for:** Most humanoids without special traits

#### Low-Light Vision

- **What it does:** Treats dim light as if it were bright light
- **Works in:** Bright light, dim light (both → observed)
- **Fails in:** Natural darkness, magical darkness
- **Common for:** Elves, gnomes, half-elves, some animals
- **GM Tip:** Low-light vision is great for twilight/torch-lit areas but useless in complete darkness

#### Darkvision

- **What it does:** Allows creatures to see clearly in darkness and dim light
- **Works in:** Bright light, dim light, natural darkness, magical darkness (Rank 1-3)
- **Impaired by:** Greater Magical Darkness (Rank 4+) → sees creatures as **concealed**
- **Common for:** Dwarves, half-orcs, many underground creatures
- **GM Tip:** Most creatures with darkvision see normally in typical dungeon darkness, but high-level darkness spells still affect them

#### Greater Darkvision

- **What it does:** Superior vision that works in all lighting conditions
- **Works in:** All lighting levels, including Greater Magical Darkness
- **Never impaired:** Always sees clearly (unless blinded or other effects apply)
- **Common for:** Drow, some demons, powerful creatures
- **GM Tip:** Greater darkvision is extremely rare and powerful—only a few creatures have it

### Magical Darkness Explained

Visioner recognizes two types of magical darkness:

- **Magical Darkness (Rank 1-3):** Created by spells like _Darkness_. Regular darkvision works normally in this.
- **Greater Magical Darkness (Rank 4+):** Created by higher-level darkness effects. Only greater darkvision works fully; regular darkvision sees creatures as **concealed**.

### Combining Vision with Conditions

| Condition   | Effect on Vision                                            |
| ----------- | ----------------------------------------------------------- |
| **Blinded** | Vision completely fails; creature must use other senses     |
| **Dazzled** | Even if vision detects target, target becomes **concealed** |
| **Dazzled** | Applies to all vision types (normal, low-light, darkvision) |
| **Bright**  | Dim light doesn't cause concealment with low-light vision   |

## Quick Reference: Special Senses

| Sense            | Precision | Bypasses Invisibility? | Works Through Walls? | Special Limitations                            |
| ---------------- | --------- | ---------------------- | -------------------- | ---------------------------------------------- |
| **Tremorsense**  | Imprecise | ✅ Yes                 | ✅ Yes               | Target must be on the ground at same elevation |
| **Lifesense**    | Imprecise | ✅ Yes                 | ✅ Yes               | Only detects living & undead creatures         |
| **Echolocation** | Precise   | ✅ Yes                 | ✅ Yes               | Requires hearing (fails when deafened)         |

---

## Tremorsense

**What it does:** Detects vibrations through the ground, allowing creatures to sense other creatures by feeling their movements.

### Tremorsense: What GMs Should Expect

✅ **Works great for:**

- Detecting invisible creatures on the ground
- Sensing enemies through walls
- Finding hidden creatures that are standing/walking on the ground

❌ **Fails when:**

- The target is **flying** or **elevated** (even 5 feet off the ground)
- The target is at a **different elevation** than the observer
- The observer themselves is flying

### Tremorsense Results

When tremorsense successfully detects a creature, that creature is **Hidden** (not Observed, because tremorsense is imprecise).

### Tremorsense Example Scenarios

- ✅ **Works:** Earth elemental detects an invisible rogue sneaking across the ground
- ✅ **Works:** Buried ankhrav senses party members walking on the surface above
- ❌ **Fails:** Tremorsense cannot detect a flying invisible creature
- ❌ **Fails:** Creature on ground floor cannot detect someone on the second floor with tremorsense

---

## Lifesense

**What it does:** Detects the vital essence of living and undead creatures within range.

### Lifesense: What GMs Should Expect

✅ **Detects:**

- Living creatures (humanoids, animals, beasts, etc.)
- Undead creatures (zombies, vampires, ghosts, etc.)
- Even if they're invisible

❌ **Cannot detect:**

- Constructs (golems, animated objects, etc.)
- Objects (chests, doors, traps, etc.)
- Inanimate matter

### Lifesense Results

When lifesense successfully detects a creature, that creature is **Hidden** (not Observed, because lifesense is imprecise, if it's a precise sense it will be **Observed**).

### Lifesense Example Scenarios

- ✅ **Works:** Detecting an invisible vampire
- ✅ **Works:** Finding living creatures hiding in a dark room
- ✅ **Works:** Sensing undead through walls
- ❌ **Fails:** Cannot detect an invisible golem (it's a construct)
- ❌ **Fails:** Cannot detect magical traps or hidden doors

### UI Indication

In Visioner, when a creature is detected by lifesense, it will show a special indication to represent its presence.
(images/senses/lifesense.png)

---

## Echolocation

**What it does:** Uses sound reflections to create a precise mental map of surroundings, similar to how bats navigate.

### Echolocation: What GMs Should Expect

✅ **Works great for:**

- Detecting invisible creatures **precisely** (Observed, not just Hidden!)
- Works even when blinded
- Can detect elevated/flying targets
- Works through walls

❌ **Completely fails when:**

- The observer is **deafened** (echolocation requires hearing)
- The observer or target is within a **Silence** spell area (no sound can exist)

### Special Note

Echolocation is a **precise** sense, which means it reveals creatures as **Observed** instead of just Hidden. This is much more powerful than tremorsense or lifesense!

### Echolocation Example Scenarios

- ✅ **Works:** Bat with echolocation detects an invisible wizard in complete darkness
- ✅ **Works:** Blind creature with echolocation can "see" normally using sound
- ✅ **Works:** Can detect creatures behind walls or in the next room
- ❌ **Fails:** Creature is deafened by a Silence spell - echolocation stops working immediately
- ❌ **Fails:** Observer has Silence effect active - cannot produce sound reflections to echolocate
- ❌ **Fails:** Target has Silence effect active - sound reflections are absorbed by the silence aura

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

### Vision and Lighting Questions

#### Q: Does darkvision let me see in complete darkness?

**A:** Yes! Regular darkvision allows you to see clearly in natural darkness and magical darkness (Rank 1-3) as if it were bright light. Only Greater Magical Darkness (Rank 4+) impairs darkvision, causing concealment.

#### Q: If I have darkvision, do I need a torch?

**A:** No, you don't **need** one, but there's no penalty for using one either. Darkvision works just as well in bright light as in darkness. However, allies without darkvision will appreciate the light!

#### Q: What's the difference between low-light vision and darkvision?

**A:**

- **Low-light vision**: Treats dim light as bright light, but **fails completely** in darkness
- **Darkvision**: Works in **all darkness** (natural and magical), plus dim and bright light

Think of low-light vision as "enhanced twilight vision" and darkvision as "see-in-the-dark vision."

#### Q: Can creatures with greater darkvision be affected by darkness spells?

**A:** Greater darkvision sees through **all** magical darkness without penalty. However, other effects like fog, invisibility, or the Dazzled condition still affect them normally.

#### Q: I'm in a dark room looking at someone in a lit hallway. Can I see them with normal vision?

**A:** **Yes!** Visioner checks the lighting along the entire line of sight. If the target is in bright or dim light, normal vision can see them even if you're standing in darkness. You're looking **at** the light, not trying to see **through** darkness.

#### Q: How does the Silence spell interact with different senses?

**A:** The Silence spell blocks **all sound** within its 10-foot emanation:

- **Hearing**: Completely blocked – cannot detect creatures by sound
- **Echolocation**: Completely blocked – requires sound reflections to work
- **Tremorsense**: Still works – detects vibrations, not sound
- **Lifesense**: Still works – detects vital essence, not sound
- **Scent**: Still works – detects by smell, not sound
- **Vision**: Still works – you can see normally (light isn't affected by Silence)

**Important:** If either the observer OR target has the Silence effect active, sound is blocked between them (same as a sound-blocking wall).

#### Q: Can tremorsense detect someone standing perfectly still?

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
