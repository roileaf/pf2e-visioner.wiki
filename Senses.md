<!-- markdownlint-disable MD041 -->
## Senses Guide for GMs

### Sense Icons

**In several GUI interfaces (e.g hover tooltips and the Seek Action Dialog) the following icons are used to show what sense is being used by one token to perceive another:**

<!-- markdownlint-disable MD033 -->
| **Sense** | **Icon** |
| --- | --- |
| Tremorsense | <img src="images/senses/sense-icon-tremorsense.png" alt="Tremorsense" style="width:36px; height:auto;" /> |
| Lifesense | <img src="images/senses/sense-icon-lifesense.png" alt="Lifesense" style="width:36px; height:auto;" /> |
| Scent | <img src="images/senses/sense-icon-scent.png" alt="Scent" style="width:36px; height:auto;" /> |
| Hearing | <img src="images/senses/sense-icon-hearing.png" alt="Hearing" style="width:36px; height:auto;" /> |
| Greater Darkvision | <img src="images/senses/sense-icon-greaterdarkvision.png" alt="Greater Darkvision" style="width:36px; height:auto;" /> |
| Darkvision | <img src="images/senses/sense-icon-darkvision.png" alt="Darkvision" style="width:36px; height:auto;" /> |
| Low Light Vision | <img src="images/senses/sense-icon-lowlightvision.png" alt="Low Light Vision" style="width:36px; height:auto;" /> |
| See Invisibility | <img src="images/senses/sense-icon-seeinvisibility.png" alt="See Invisibility" style="width:36px; height:auto;" /> |
| Vision/ Light Perception | <img src="images/senses/sense-icon-vision.png" alt="Vision" style="width:36px; height:auto;" /> |
| Echolocation | <img src="images/senses/sense-icon-echolocation.png" alt="Echolocation" style="width:36px; height:auto;" /> |
<!-- markdownlint-enable MD033 -->

### Vision Types & Lighting

| Vision Type            | Bright Light | Dim Light    | Darkness    | Magical Darkness (Rank 4+) |
| ---------------------- | ------------ | ------------ | ----------- | -------------------------- |
| **Normal Vision**      | ✅ Observed  | ⚠️ Concealed | ❌ Hidden   | ❌ Hidden                  |
| **Low-Light Vision**   | ✅ Observed  | ✅ Observed  | ❌ Hidden   | ❌ Hidden                  |
| **Darkvision**         | ✅ Observed  | ✅ Observed  | ✅ Observed | ⚠️ Concealed               |
| **Greater Darkvision** | ✅ Observed  | ✅ Observed  | ✅ Observed | ✅ Observed                |

All vision types are blocked by the Blinded condition.

### Special Senses

| Sense            | Default Precision | Invisible? | Through Walls? | Limitations                                 |
| ---------------- | ----------------- | -----------| -------------- | ------------------------------------------- |
| **Tremorsense**  | Imprecise\*       | ✅         | ✅             | Target must be on ground at same elevation |
| **Lifesense**    | Imprecise\*       | ✅         | ✅             | Only living & undead creatures             |
| **Echolocation** | Precise\*         | ✅         | ✅             | Blocked by Deafened or Silence spell       |

> [!IMPORTANT]
> Each special sense can be configured as **Precise** or **Imprecise** on individual actors in Foundry. Visioner uses your configured precision setting for all calculations.

#### New UI Element - Lifesense

Lifesense allows users to detect tokens that Foundry would not normally even display, which would block users lacking GM Vision from properly targeting and interacting with them.

When a foundry-invisible token is detected by lifesense, Visioner adds a cyan PIXI box around the spaces the token occupies to show that a creature is within its range. Such a creature may be targeted and un-targeted by `right-clicking` (`SHIFT` + `right-click` for multiples). Once a creature is selected, the cyan box will change color to reflect the target's disposition.

| Lifesense GUI - Un-Targeted | Lifesense GUI - Targeted |
| --------------------------- | ------------------------ |
| ![Lifesense GUI un-targeted](images/senses/lifesense-untargeted.png) | ![Lifesense GUI Targeted](images/senses/lifesense-targeted.png) |

### Conditions

**The following list details pf2e system conditions that Visioner accounts for when determining which is a token's current "best sense" as well as what degree of observation that sense is capable of:**

| Condition     | Applies to | Effect                                                                 |
| ------------- | ---------- | ---------------------------------------------------------------------- |
| **Blinded**   | Observer   | Vision fails for the blinded creature; they must rely on other senses. |
| **Deafened**  | Observer   | Echolocation and hearing fail for the deafened creature.               |
| **Dazzled**   | Observer   | Vision-based observations are treated as Concealed for that observer.  |
| **Invisible** | Target     | The target is invisible to vision; other senses may still detect it.   |
| **Silence**   | Area       | An area effect that blocks echolocation and hearing within the zone.   |

## For the Seek Action

When Visioner makes recommended [Seek](Actions#seek) results, they will correspond to the most capable sense the Seeker currently has, including accounting for conditions.

- **Senses configured as Precise** → Result can be Observed
- **Senses configured as Imprecise** → Result can be Hidden at best

As with all action results recommendations the results of Seek can be altered easily by the GM before accepting.
