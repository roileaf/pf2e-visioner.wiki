# Special Senses Guide for GMs

Quick reference for how vision and special senses work in PF2E Visioner.

## Quick Reference

### Vision Types & Lighting

| Vision Type            | Bright Light | Dim Light    | Darkness    | Magical Darkness (Rank 4+) |
| ---------------------- | ------------ | ------------ | ----------- | -------------------------- |
| **Normal Vision**      | ✅ Observed  | ⚠️ Concealed | ❌ Hidden   | ❌ Hidden                  |
| **Low-Light Vision**   | ✅ Observed  | ✅ Observed  | ❌ Hidden   | ❌ Hidden                  |
| **Darkvision**         | ✅ Observed  | ✅ Observed  | ✅ Observed | ⚠️ Concealed               |
| **Greater Darkvision** | ✅ Observed  | ✅ Observed  | ✅ Observed | ✅ Observed                |

### Special Senses

| Sense            | Default Precision | Invisible? | Through Walls? | Limitations                                |
| ---------------- | ----------------- | ---------- | -------------- | ------------------------------------------ |
| **Tremorsense**  | Imprecise\*       | ✅         | ✅             | Target must be on ground at same elevation |
| **Lifesense**    | Imprecise\*       | ✅         | ✅             | Only living & undead creatures             |
| **Echolocation** | Precise\*         | ✅         | ✅             | Blocked by Deafened or Silence spell       |

> [!IMPORTANT]
> Each special sense can be configured as **Precise** or **Imprecise** on individual actors in Foundry. Visioner uses your configured precision setting for all calculations.

### Conditions

| Condition     | Effect                                     |
| ------------- | ------------------------------------------ |
| **Blinded**   | Vision fails, use other senses             |
| **Deafened**  | Echolocation and hearing fail              |
| **Dazzled**   | All vision becomes concealed               |
| **Invisible** | Vision fails, other senses work            |
| **Silence**   | Blocks echolocation and hearing completely |

---

## How Visioner Chooses Senses

**Priority order:**

1. Vision (if not blinded/invisible)
2. Tremorsense (if on ground)
3. Lifesense (if living/undead)
4. Echolocation (if not deafened)
5. Hearing (if not deafened)
6. Scent

**Uses the first sense that works.**

---

## Vision Details

### Lighting Rules

Visioner checks **three** lighting sources and uses the **darkest**:

- Observer's location
- Target's location
- Ray between them

**Important:** Standing in darkness looking at someone in bright light? You can see them!

### Vision Types

**Normal Vision:** Works in bright (observed) and dim (concealed). Fails in darkness.

**Low-Light Vision:** Treats dim as bright. Fails in darkness.

**Darkvision:** Works in all non-magical darkness. Concealed in Rank 4+ magical darkness.

**Greater Darkvision:** Works everywhere, even Rank 4+ magical darkness.

---

## Special Senses Details

### Tremorsense

✅ **Works:** Ground-level targets through walls  
❌ **Fails:** Flying/elevated targets

**Result:**

- **If configured as Imprecise:** Hidden
- **If configured as Precise:** Observed

### Lifesense

✅ **Detects:** Living creatures, undead  
❌ **Cannot detect:** Constructs, objects

**Result:**

- **If configured as Imprecise:** Hidden
- **If configured as Precise:** Observed

### Echolocation

✅ **Works:** Anywhere, even through walls  
❌ **Fails:** Deafened or Silence spell

**Result:**

- **If configured as Imprecise:** Hidden
- **If configured as Precise:** Observed

---

## For the Seek Action

- **Senses configured as Imprecise** → Hidden at best
- **Senses configured as Precise** → Can achieve Observed
- **Vision** → Always precise (can achieve Observed)
- Feat badges show active abilities (Keen Eyes, That's Odd, etc.)

**Note:** The precision of tremorsense, lifesense, and echolocation depends on how they're configured on each individual actor in Foundry.
