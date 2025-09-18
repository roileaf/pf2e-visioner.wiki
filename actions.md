# Overview
PF2e Visioner adds additional functionality into the chat cards of several roll types and actions, tying the vision state manager in with the system. With the exception of Sneak and Seek, chat card callouts are exclusively visible to GM and Assistant GM user types.

For those actions which produce a "Results" dialog, allowing the GM to exert some discretion over recommended vision state changes, there will also exist an `Apply Changes` button, which accepts recommendations sight-unseen.

A description of the normal flow for each of these actions follows below; for information regarding how Pathfinder 2e feats and features modify some of the functionality described here, you may read about the feats we have hardcoded support for [here.](feats-features.md)

## Filters:
Each action dialog is able to filter results based on a number of criteria represented by checkboxes in the header of the window. Token pairs that are filtered out from view are ***not*** acted upon when changes are applied. Common filter descriptions are as follows:

| Filter | Description |
| --- | --- |
|**Hide Foundry-Hidden Tokens** | Tokens that have their visibility state toggled off by Foundry core are generally precluded from Visioner consideration in auto-cover and AVS, and may also be filtered from dialog boxes. This is particularly helpful on large maps with many tokens placed as Foundry-Hidden for setup.|
| **Ignore Allies** | Do not view or manipulate visibility states between allies (e.g. sneaking and becoming undetected by fellow party members.) |
| **Show Only Changes** | Filter out token-pair rows in the table in which the visibility state does not change. |
| **Show Only Encounter Tokens** | Filter out all tokens not in the current combat. |
| **Ignore Walls** ***(seek only)*** | Filter hidden walls and doors from seek results, and prevent the action from causing them to be discovered by the seeker. |

# Attack Consequences
When an actor `hidden` to or `undetected` by a target token attacks, they lose their advantageous visibility state by RAW. When such a token makes an attack, Visioner injects a callout into the associated chat card so the GM is able to quickly adjust visibility accordingly: 


![Attack Consequences Chat](images/actions/attack_consequences_chat.png) 

`Apply Changes` applies the default recommendations without opening the dialog. For most actions, that would mean accepting the visibility changes recommended based on RAW and auto-detected conditions. For Attack Consequences, the default behavior (with AVS turned on) would remove any forced visibility state like `hidden` or `undetected` and allow AVS to decide based on environmental conditions on the scene.

![Attack Consequences Dialog](images/actions/attack_consequences_dialog.png)

> [!IMPORTANT]
> The Remove Overrides button displayed above exists conditionally when AVS is turned on. It is intended this is the default when playing with AVS, as it will remove visibility states from the target token. This means instead of forcing a visibility state of `observed` as a consequence of attacking, lighting conditions etc. Will still apply.
> In the absence of AVS, the recommendation will default to `observed` and the GM will need to account for ambient conditions manually before accepting* 

# Hide
The Hide results dialog includes columns that break down how visibility change recommendations are derived: 

![Hide Results](images/actions/hide-results.png)

- The level of cover between the token and each observer determines if a Stealth bonus is applied to the roll for that token pair. Cover is determined by the Auto-Cover system, through manually setting a value before the roll, or through a blanket override on the roll dialog for the action.
- Cover is also one factor in determining if the Hide action meets its RAW requirement of being performed with cover or concealment. If the action is taken with either standard cover or better, or while concealed from the observing token, the action "passes" this prerequisite. Visioner bases this off of cover and vision mappings on the token, or off of AVS and Auto Cover. GMs are able to manually toggle action prerequisites by clicking on the large green or red button. This will immediately qualify (or disqualify) the action and affect the recommended visibility change.
- Each token pair displayed will show the roll breakdown on its own line, as well as its own degree of success, as bonuses from cover may vary from token to token.
- In all action dialogs, visibility state changes are pre-highlighted with the system recommended value, but that value may be reassigned by the GM before accepting. 
- Each token-pair row may be approved individually or the GM may accept all changes

# Point Out
![Point Out Results](images/actions/point-out-results.png)

When a player targets a single creature they can see (as `hidden` or better) and uses point out, a dialog will become available to the GM to change other party members' perception of that creature from `undetected` to `hidden`. Instead of listing multiple targeted creatures, the dialog will list the allies to whom the change would apply.

# Seek
The Seek action will function slightly differently depending on the state of related module settings:
- If a template is being used, the roll chat will be injected with a user-interactable callout and button. This is visible to both the GM and the player, allowing them to place a template with a 15' radius with which to perform Seek:

    ![Seek Template Button](images/actions/seek_template_chat.png)

     Once the template is set, the `Open Results` and `Apply Changes` buttons will become visible to the GM, as below.

- If, instead, a default distance is set in settings, results will automatically be bounded by that range from the token of origin and results will be available to the GM immediately:

    ![Seek Results Buttons](images/actions/seek_range_chat.png)

Opening the dialog yields a results window similar to those of other actions:

![Seek Results](images/actions/seek_results_dialog.png)

The Seek results dialog differs in that the visibility states column changes how the acting token *perceives* the tokens listed, instead of affecting how they are perceived by them. 

In addition, Seek is particularly interesting because in addition to seeking to improve visibility on character tokens, Visioner provides using Seek on Loot Tokens and Hazards with a stealth DC, and even adds properties to hidden walls and doors to allow players to discover them with the sneak action. 

## Seeking for Loot and Hazard Tokens
Any token with a Stealth DC is potentially interactable with the Visioner Sneak interface. Due to the technical limitations of needing to respect Foundry-Hidden tokens, loot actor tokens and hazards you wish to make discoverable through the action will need to be set up in advance:

1. Foundry visibility needs to be toggled on
2. In order to make the tokens not visible to players, Visioner visibility will need to be set to `unobserved` for all player owned tokens

Discoverable loot tokens with DC left blank will use a default DC that may be adjusted in settings.

## Seeking for Hidden Walls and Secret Doors
Visioner adds the ability to flag segments of hidden walls or doors with a DC for the seek template.

Wall segments opened using Foundry Wall Controls are granted a new Visioner-specific menu allowing you to set flags, such as making the wall hidden (discoverable through the seek action) and setting a stealth DC:


| Wall Settings | Description |
| --- | --- |
| ![Wall Settings](images/actions/seek_wall_settings.png) | **Hidden Wall:** Toggling the wall as hidden marks it to Visioner as discoverable by the Seek action. Successful Seek rolls including that wall segment will highlight it with a luminescent PIXI overlay to the seeker, alerting them to the fact they have discovered a hidden wall or door.<br> <br> **Wall Identifier:** Acts as a way for the GM to quickly identify and reference wall segments without needing to refer to their UUID. Wall identifiers can be used to chain discovery of one wall segment to another using connected walls (see below.) <br> <br> **Stealth DC:** Allows each wall segment customized to have its own custom DC value. If left blank, the default DC specified in settings is used. <br> <br> **Connected Walls:** Allows discovery of one wall segment to chain to other wall segments. Note that this relationship is one-way - to make the relationship two way you will need to also fill out the connected walls field on the other wall(s). |

Visioner also adds a full Wall Settings window, accessible through Foundry Wall Controls in the sidebar:

![Wall Control UI](images/actions/seek_wall_control_ui.png)

The full menu allows for quickly adding Visioner flags from a filterable list of all wall segments on the map:

![Full Wall Settings Menu](images/actions/seek_wall_settings_full.png)

> [!NOTE]
> Visioner allows further customization of walls in the form of fine tuning of cover granted by individual wall segments. To read about walls further check out [the related section](auto-cover.md#walls-and-cover) of the Auto-Cover page.

# Sneak
Sneak undoubtedly has the most complex workflow of the actions enhanced by Visioner. 