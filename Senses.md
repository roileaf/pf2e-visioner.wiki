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

| Sense            | Default Precision | Invisible? | Through Walls? | Limitations                                 |
| ---------------- | ----------------- | -----------| -------------- | ------------------------------------------- |
| **Tremorsense**  | Imprecise\*       | ✅         | ✅             | Target must be on ground at same elevation |
| **Lifesense**    | Imprecise\*       | ✅         | ✅             | Only living & undead creatures             |
| **Echolocation** | Precise\*         | ✅         | ✅             | Blocked by Deafened or Silence spell       |

> [!IMPORTANT]
> Each special sense can be configured as **Precise** or **Imprecise** on individual actors in Foundry. Visioner uses your configured precision setting for all calculations.

#### New UI Element - Lifesense

Because lifesense allows users to detect tokens that Foundry would not normally even display, when a foundry-invisible token is detected by lifesense, Visioner adds a cyan PIXI box around the spaces the token occupies to show that a creature is within its range. Such a creature (or creatures) may be targeted and un-targeted by `right-clicking` (`SHIFT` + `right-click` to select multiples). Once a creature is selected the cyan box will change color to reflect its disposition.

| Lifesense GUI - Un-Targeted | Lifesense GUI - Targeted |
| --------------------------- | ------------------------ |
| ![Lifesense GUI un-targeted](images/senses/lifesense-untargeted.png) | ![Lifesense GUI Targeted](images/senses/lifesense-targeted.png) |

### Conditions

| Condition     | Applies to | Effect                                                                 |
| ------------- | ---------- | ---------------------------------------------------------------------- |
| **Blinded**   | Observer   | Vision fails for the blinded creature; they must rely on other senses. |
| **Deafened**  | Observer   | Echolocation and hearing fail for the deafened creature.               |
| **Dazzled**   | Observer   | Vision-based observations are treated as Concealed for that observer.  |
| **Invisible** | Target     | The target is invisible to vision; other senses may still detect it.   |
| **Silence**   | Area       | An area effect that blocks echolocation and hearing within the zone.   |

## For the Seek Action

- **Senses configured as Imprecise** → Hidden at best
- **Senses configured as Precise** → Can achieve Observed
- **Vision** → Always precise (can achieve Observed)
- Feat badges show active abilities
