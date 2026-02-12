# Overview

PF2e Visioner provides GMs and players control over relational vision and cover in the Pathfinder 2e system for Foundry. In addition to tracking degrees of observation and cover between individual tokens, the module introduces optional automated systems for both cover and vision, to help streamline the process of applying observation and cover effects.

## Important Notes Regarding Automation

PF2e Visioner's automated perception and cover systems use information hard-coded into the current scene, such as walls and lighting, as well as actor traits and effects.

***These systems are easily toggled off in settings and are designed to be as easy to override as possible while enabled.***

No Foundry scene can be pre-hardcoded with *all* the information needed to replace the creative interpretation of a map or GM discretion. The [Automatic Visibility System (AVS)](AVS) and the [Auto-Cover](Cover#auto-cover) systems are designed to provide recommended rules-informed baselines to save GMs even more time and effort managing visibility and cover - they aren't intended to replace the adjudication process entirely.

Some users may want to accept cover and visibility calculations unconditionally at times to expedite gameplay, but please recognize the trade-off: the algorithm may not fully consider all the conditions in your imaginary world. We ask users to consider this both as you play and as you submit bug reports and feature requests.

> [!WARNING]
> ***There is a known edge case when AVS is enabled in which tokens on the very edge of another token's Foundry line of sight may have vision states applied by AVS that are inconsistent with how core Foundry measures the visibility of the token. The degree to which this might negatively affect immersion depends on the preferences of your table, but we strongly encourage you to read more about the phenomenon on the [Known Issues](Known-Issues#avs-line-of-sight-conflict) page of this document***

## Basics - Visioner Manager and Action Dialogs

The scope of pf2e Visioner is comprehensive, but the core features are few and straightforward. Many users will be able to leverage most of what they need from the module if they are familiar with the [Visioner Manager](Visioner-Manager) - the core menu for manually adjusting observation and cover pair relationships between tokens - and understand the additions we make to stealth and cover related [actions.](Actions)

## Visibility State Icons and Tooltips

### Visibility State Icons

In Dialogs and Tooltips, Visioner makes use of the following FontAwesome icons to represent different visibility states:

| Dialog State | Dialog | Tooltip |
| ----- | ------ | ------- |
| **AVS** | ![AVS Dialog Icon](images/home/vision-state-avs.png) | *no tooltip - vision state granted by AVS will be displayed instead* |
| **Observed** | ![Observed Dialog Icon](images/home/vision-state-observed.png) | *not signified with tooltips* |
| **Concealed** | ![Concealed Dialog Icon](images/home/vision-state-concealed.png) | ![Concealed Tooltip Icon](images/home/tooltip-concealed.png) |
| **Hidden** | ![Hidden Dialog Icon](images/home/vision-state-hidden.png) | ![Hidden Tooltip Icon](images/home/tooltip-hidden.png) |
| **Undetected** | ![Undetected Dialog Icon](images/home/vision-state-undetected.png) | ![Undetected Tooltip Icon](images/home/tooltip-undetected.png) |

> [!NOTE]
> ***Other symbols used in Visioner include [sense icons](Senses#sense-icons) that appear near visibility states to indicate what sense is being used to perceive a target, and [cover icons](Cover#cover-icons) which show degrees of cover***

## Hover Tooltips

### Observation and Vision Tooltips

Visioner implements tooltips to show the observation state between tokens and the [sense](Senses#sense-icons) used for perception at a glance. These tooltips show badges above observing tokens when you hover over a target.

![Hover Tooltips](images/home/hover-tooltips.png)

By default, the GM sees tooltips but other users may have them enabled in the [settings.](Settings) Visibility/ Observation Tooltips act on mouse hover. **By default tooltips are turned off for players.** You may have one token selected but quickly hover over another token to better understand its observation relationships. Tooltips do not override visibility shapes in Foundry, so regular players will not see tokens or tooltips that they are unable to see through their token vision. Even with tooltips enabled, players will not see indicators for undetected tokens.

#### Target Mode

**By default, tooltips quickly show how a target token being hovered over appears to observer tokens within the viewport:**

| GM View | Token View |
| --- | --- |
|![Tooltip Target GM](images/home/tooltip-target-gm.png) | ![Tooltip Target Token-Vision](images/home/tooltip-target-token-vision.png) |

#### Observer View

GMs may also hold a keybind (default `O`) to show how the hovered token perceives others. In other words, tooltips will update to treat the hovered token as the observer and surrounding tokens as its targets.

**In the following figure, holding the keybind while hovering over Erzen illustrates how the tokens in low-light appear to him:**

![Tool Tip Observer Keybind](images/home/tooltip-observer-keybind.png)

In the above case the [Automatic Vision System](AVS) is enabled, so the dimly lit tokens are concealed to Erzen.

### Cover Tooltip

Visioner provides another keybind (default `G`) to quickly show cover relationships between tokens.

**The following figure shows (GM vision turned on) the cover of other tokens from the perspective of the hovered token on the top left:**

![Tooltip Cover](images/home/tooltip-cover.png)

### Cover Visualization

Cover visualization shows a heatmap overlay showing areas and degree of cover from a target (hovered) from the perspective of a selected token. Further information can be found in the [Cover](Cover#cover-visualization-grid-overlay) section of the wiki.

### Summary of Permissions

#### GM Users

- Can always see tooltips unless **Enable Hover Tooltips** is explicitly disabled in Settings
- Fully visible Target View on any token with hover, Observer View with keybind
- All tokens are owned (GM is permitted to see tooltips for all token relationships) but visibility will be restricted by token vision when token(s) selected in Foundry

#### Player Users

- Tooltips must be enabled in settings
- Observer Mode (default hover for players): Always allowed when tooltips are enabled - shows how their tokens see others
- Player Target Mode (ALT): Must be enabled in settings. Only works for tokens owned by player

### Summary of Default Keybinds

| Key     | Action                                             |
| ------- | -------------------------------------------------- |
| **Alt** | Player target mode overlay (controlled tokens only)|
| **O**   | Toggle observer mode while held                    |
| **G**   | Show Auto-Cover Overlay                            |
| **Y**   | Cover Visualization                                |

## Glossary of Terms

The following internal terminology may prove useful to advanced users:

- **Action Results Dialog:** (often shortened to Results Dialog) The Visioner-provided dialog attached to several actions (for example: Seek, Sneak, Hide, Take Cover). It lists token-pairs, the current state of each, and Visioner recommendations on how Visibility or Cover states might change based on the results of the action taken. Within these dialogs, Visioner provides controls to accept or reject changes row-by-row or in bulk.

- **Auto-Cover:** The subsystem of Visioner which uses tokens and walls to apply conditional cover relationships between tokens without manual intervention. When enabled, tokens' relative degree of cover from one another is determined and updated by the module as they move through the scene. There are several ways to manually adjust relative cover states granted by the system, as needed.

- **AVS:** Automated Visibility System. AVS is the subsystem the module uses to automatically update the state of observation between token-pairs. It considers senses other than vision, conditions and effects on the actor, line of sight, and conditions on the scene (such as lighting).

- **AVS Concealment (Region):** A type of scene region Visioner treats as an area of concealment (for example smoke or mist). AVS performs ray-cast tests for these regions between an observer and target and applies concealment if appropriate; unlike event-triggered regions, these do not require a token to enter the region to affect observation.

- **Bright Light:** A lighting level in Visioner/Foundry in which normal vision treats tokens as fully observed. Bright light is the baseline for clear visibility in the lighting rules.

- **Change Validation Manager:** GUI dialog comprised of a floating indicator button and a corresponding dialog. When token movement or line of sight changes in a way which may warrant removing an AVS override, this system allows visibility states to be quickly turned back over to AVS. Visioner won't ever perform this automatically, because removing more restrictive degrees of observation before the GM is ready could be extremely disruptive to immersion.

- **Dim Light:** A lighting level in Visioner/Foundry that typically causes tokens without special vision to be treated as concealed. Dim light corresponds to low-light or shadowed conditions and is used by AVS when determining degrees of observation.

- **Foundry-Hidden:** The internal mechanism Foundry VTT uses to flag tokens not to be drawn on player canvas. This does *not* refer to the pf2e system condition of `Hidden`. Tokens that are Foundry-Hidden are neither visible nor interactable by users who don't have Gamemaster or Assistant Gamemaster user roles and are skipped over by AVS in order to save calculations.

- **Foundry-Invisible:** When the module uses a flag or effect on a token to tell Foundry not to draw that token on one or more player canvases. Like Foundry-Hidden, this does not refer to invisibility in the context of the system condition. Whereas Foundry-Hidden is a core feature that affects all non-GM users, flags and effects can be used in more flexible ways when specific contexts require it. *Example: tokens are made Foundry-Invisible to all clients for whom they are `Undetected`.*

- **Imprecise Sense:** An imprecise sense lets you know that a creature is present in the general area but doesn’t reveal its exact square or precise location. In Visioner this typically means the actor can at best detect tokens with a `Hidden` observation state unless another precise sense is available.

- **Observer:** Within a token-pair, the observer is the token observing a target.

- **Override (AVS):** A flagged state on a token-pair that supersedes AVS. Overrides may be set manually by a GM or set by accepting a Visioner action recommendation; the Change Validation Manager helps identify when those overrides no longer match AVS's expected state.

- **Precise Sense:** A precise sense pinpoints a creature’s location to a specific square or exact position, enabling the observer to determine the creature’s exact location. In Visioner a precise special sense can allow an actor to achieve an `Observed` state even when vision is otherwise impaired.

- **Quick Edit:** Streamlined dialog used to quickly manage vision and cover for a single token pair or for applying the same bulk change between multiple token pairs. Select observers and foundry-target targets and use the abridged dialog to apply.

- **Recommendation:** Module-derived suggestions for upgrading or downgrading visibility or cover states, or for removing AVS overrides.

- **Special Senses:** Collective term for non-visual detection methods (for example tremorsense, lifesense, echolocation). In Visioner these senses are considered alongside vision when AVS determines observation states; each special sense may be configured as Precise or Imprecise on an actor which affects the observation outcome.

- **Target:** Within a token-pair, the target is the token being observed. This is not to be confused with a targeted token within Foundry, or the target of an action within pf2e. When Foundry or gameplay targeting is also referenced in the wiki, we may say visibility-target or cover-target to signify the target of a token-pair, and targeted token to signify Foundry mechanics.

- **Timed Override:** A manual AVS override that automatically expires after a specified duration. Timed overrides can be round-based (tied to combat turns) or real-time (wall-clock minutes). When the timer expires, the override is removed and AVS resumes controlling that token pair. See [Timers](Timers) for detailed information.

- **Token-Pair:** A single set of conditional relationships between two tokens with regard to visibility and cover. A token might have standard cover from - and be hidden to - one observer but have no cover from - and be observed by - another; each unique relationship requires its own tracking. This is a foundational need that Visioner was developed to address. At one time, within each token-pair the user will work with visibility and cover states using one token as the observer and the other as the target.

- **Visioner Manager:** A central UI Dialog that can be called up by GM-role users at any time. It shows and manages both visibility and cover token-pair relationships for manual adjustment.

- **Visioner Visibility (Region):** A type of scene region that enforces a hard visibility override (Observed, Concealed, Hidden, or Unobserved) when configured and applied to tokens entering or within the region. Unlike AVS Concealment, Visioner Visibility regions use Foundry scene region events (for example Token Enters / Token Exits) to apply their behavior.
