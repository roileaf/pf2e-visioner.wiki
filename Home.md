# Overview

PF2e Visioner is a comprehensive suite of tools that provides GMs and players a high level of control over relational vision and cover in the Pathfinder 2e system for Foundry. Visioner is designed to greatly improve the quality of life for GMs and players who interact with stealth and cover mechanics to a high degree. In addition to tracking degrees of observation and cover between individual tokens, the module introduces powerful automated systems for both cover and vision to significantly streamline the process of applying effects that interact with the PF2e system.

## Important Note Regarding Automation

PF2e Visioner's fully automated subsystems use information hard-coded into the world, such as walls and lighting on a scene, as well as actor traits and effects, to determine vision states and cover for tokens as their positions and ambient conditions change.

***These systems are easily toggled off in settings and are designed to be as easy to override as possible.*** We realize that no scene can be pre-hardcoded with all the information needed to replace the creative interpretation of a map and GM discretion. The automation systems are designed to provide recommended rules-informed baseline values to save GMs even more time and effort managing visibility and cover - they are not intended to replace the adjudication process entirely.

While GMs are more than welcome to accept auto-cover and visibility calculations unconditionally at times to expedite and streamline gameplay, please recognize the trade-off: the algorithm may not fully consider all the conditions in your imaginary world. We ask you to consider this both as you play and in bug-reporting and feature requests.

## Basics - Visioner Manager and Action Dialogs

The scope of pf2e Visioner is fairly comprehensive, but the core features are few and straightforward. Many users will be able to leverage most functionality they need by familiarizing themselves with the [Visioner Manager](Visioner-Manager.md) - the core menu for manually adjusting observation and cover pair relationships between tokens, and understanding the additions the module makes to various stealth and cover related system [actions.](Actions.md)

## Tooltips

### Observation and Vision Tooltips

Visioner implements tooltips to show observation states at a glance. By default, the GM sees tooltips but other users may have them enabled in the [settings.](Settings.md) Visibility/ Observation Tooltips act on mouse hover. **By default tooltips are turned off for players.** You may have one token selected but quickly hover over another token to better understand its observation relationships. Tooltips do not override visibility shapes in Foundry, so regular players will not see tokens or tooltips that they are unable to see through their token vision. Even with tooltips enabled, players will not see indicators for undetected tokens.

**By default, tooltips quickly show how target tokens appear to an observer being hovered over:**

> [!IMPORTANT]
> When players without GM privileges have tooltips enabled, they are restricted to observer mode to mitigate meta-game information.

| GM View | Token View |
| --- | --- |
|![Tooltip Target GM](images/home/tooltip-target-gm.png) | ![Tooltip Target Token-Vision](images/home/tooltip-target-token-vision.png) |

For GMs, and players with the feature enabled, you may also hold a keybind (default O) to show the opposite perspective.

**In the following figure, holding the keybind while hovering over Erzen illustrates how the tokens in low-light appear to him:**

![Tool Tip Observer Keybind](images/home/tooltip-observer-keybind.png)

In the above case the [Automatic Vision System](AVS.md) is enabled, so the dimly lit tokens are concealed to Erzen.

### Cover Tooltip

Visioner provides another keybind (default G) to quickly show cover relationships between tokens.

**The following figure shows (GM vision turned on) the cover of other tokens from the perspective of the hovered token on the top left:**

![Tooltip Cover](images/home/tooltip-cover.png)

## Glossary of Terms

The following internal terminology may prove useful to advanced users:

- **Auto-Cover:** The subsystem of Visioner which uses tokens and walls to apply conditional cover relationships between tokens without manual intervention. When enabled, tokens' relative degree of cover from one another is determined and updated by the module as they move through the scene. There are several ways to manually adjust relative cover states granted by the system, as needed.

- **AVS:** Automated Visibility System. AVS is the subsystem the module uses to automatically update the state of observation between token-pairs. It considers senses other than vision, conditions and effects on the actor, line of sight, and conditions on the scene (such as lighting.)

- **Foundry-Hidden:** The internal mechanism Foundry VTT uses to flag tokens not to be drawn on player canvas. This does *not* refer to the pf2e system condition of `Hidden`. Tokens that are Foundry-Hidden are neither visible nor interactable by users who don't have Gamemaster or Assistant Gamemaster user roles and are skipped over by AVS in order to save calculations.

- **Foundry-Invisible:** When the module uses a flag or effect on a token to tell Foundry not to draw that token on one or more player canvases. Like Foundry-Hidden, this does not refer to invisibility in the context of the system condition. Whereas Foundry-Hidden is a core feature that affects all non-GM users, flags and effects can be used in more flexible ways when specific contexts require it. Example: tokens are made Foundry-Invisible to all tokens for whom they are `Undetected`.

- **Observer:** Within a token-pair, the observer is the token observing a target.

- **Override (AVS):** AVS is capable of determining fully observed or concealed statuses based on ambient conditions, actor senses, and pf2e conditions; however, it is frequently necessary to explicitly upgrade or downgrade degrees of observation due to actions taken or for GM-determined reasons. These state changes, whether set manually by the GM in the Token Manager, or from accepting Visioner recommendations from an action, are stored in flags on the target token as an override value which supersedes AVS. AVS uses the Change Validation Manager to remind GMs of overrides that may no longer be pertinent due to token movement or other triggers.

- **Change Validation Manager:** GUI dialog comprised of a floating indicator button and a corresponding dialog. When token movement or line of sight changes in a way which may warrant removing an AVS override, this system allows visibility states to be quickly turned back over to AVS. Visioner won't ever perform this automatically, because removing more restrictive degrees of cover before the GM is ready could be extremely disruptive to immersion.

- **Recommendation:** Module-derived suggestions for upgrading or downgrading visibility or cover states, or for removing AVS overrides.

- **Target:** Within a token-pair, the target is the token being observed. This is not to be confused with a targeted token within Foundry, or the target of an action within pf2e. When Foundry or gameplay targets are spoken of in the wiki, we may say visibility-target or cover-target for the purpose of disambiguation.

- **Token-Pair:** A single conditional relationship between two tokens with regard to visibility or cover.

- **Visioner Manager:** Main UI Dialog that can be called up by GM-role users at any time. It shows and manages booth visibility and cover token-pair relationships.  

- **Quick Edit:** Streamlined dialog used to quickly manage vision and cover for a single token pair between a selected token and a targeted token in Foundry.
