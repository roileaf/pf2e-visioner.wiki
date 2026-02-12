<!-- markdownlint-disable MD041 -->
<!-- markdownlint-disable MD049 -->
## Overview

PF2e Visioner adds functionality to the chat cards of several pf2e system actions, tying vision and cover state management in with the system. With few exceptions (notably Sneak and Seek) the UI elements Visioner adds to roll chat cards are exclusively visible to GM and Assistant GM user types.

Actions that have Visioner features added produce a Results Dialog, which the GM will use to modify or quickly accept recommended state changes. Visioner will also inject the action's chat card with an `Apply Changes` button which accepts all auto-generated recommendations, sight-unseen.

A description of the *standard* flow for each of these actions follows below. Visioner may make some modifications to some of the workflows described when the actor taking the action has a [feat or class feature](Feats-and-Features) that affects the way the action works for them.

## Results Dialogs

Visioner adds a results dialog to actions allowing GMs to easily alter the visibility or cover state of tokens affected by the action. These each resemble the Visioner Manager interface in that they list token pairs and the current visibility or cover state between them; these dialogs also pre-select recommended changes to those states based on results.

> [!NOTE]
> ***The token avatars in these dialogs are interactive. Clicking on them will pan the canvas to center on the token represented***

### Timer Button (Clock Icon)

Each row in action results dialogs includes a timer button (clock icon) that allows you to configure a [timed override](Timers) for that specific token pair:

- **Click the clock button** to open the Timer Duration Dialog
- **Configure duration** (rounds or real-time) and timing settings
- The button **highlights** to show a timer is configured for that row
- When you **apply the action changes**, the override is created with the timer attached

This allows you to apply temporary visibility changes that automatically expire. For example:

- Hide action that expires at the start of an enemy's turn
- Invisibility spell lasting 3 rounds
- Temporary concealment effect with a real-time duration

See [Timers](Timers) for complete information about configuring and managing timed overrides.

### Filters

Each action dialog is able to filter results based on a number of criteria represented by checkboxes in the header of the window. Token pairs that are filtered out from view are ***not*** acted upon when changes are applied.

**Filters include:**

| Filter                             | Description                                                                                                                                                                                                                                                                                |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Filter by Viewport**             | Only tokens that are within the visible range of the GM's screen will be shown in the dialog and acted upon. This prevents tokens that are not Foundry-hidden but well outside of the immediate "action" from impacting workflow and performance.                                          |
| **Hide Foundry-Hidden Tokens**     | Tokens that have their visibility state toggled off by Foundry core are generally precluded from Visioner consideration in auto-cover and AVS, and may also be filtered from dialog boxes. This is particularly helpful on large maps with many tokens placed as Foundry-Hidden for setup. |
| **Ignore Allies**                  | Do not view or manipulate visibility states between allies (e.g. sneaking and becoming undetected by fellow party members.)                                                                                                                                                                |
| **Show Only Changes**              | Filter out token-pair rows in the table in which the visibility state does not change.                                                                                                                                                                                                     |
| **Show Only Encounter Tokens**     | Filter out all tokens not in the current combat.                                                                                                                                                                                                                                           |
| **Ignore Walls** **_(seek only)_** | Filter hidden walls and doors from seek results, and prevent the action from causing them to be discovered by the seeker.                                                                                                                                                                  |

## Attack Consequences

When an token is `hidden` to or `undetected` by a target but the token attacks, they lose their advantageous visibility state by RAW. When a token makes an attack, Visioner allows the GM to adjust their visibility to surrounding tokens accordingly:

![Attack Consequences Chat](images/actions/attack_consequences_chat.png)

**Attack Consequences Dialog:**

![Attack Consequences Dialog](images/actions/attack_consequences_dialog.png)

- If AVS is enabled, the default recommendation for the attacker will be to revert to AVS management. This effectively sets their visibility to `Observed`, unless other factors like lighting affect their natural visibility state.
- If AVS is disabled, the default recommendation is `Observed`.
- In either cases, the GM may make adjustments in any dialog before accepting changes.

## Create a Diversion

When a player uses Create a Diversion, the Results Dialog will allow the GM to make them hidden to tokens where applicable:

![Create Diversion Results](images/actions/create_diversion_results_dialog.png)

## Hide

The Hide Results Dialog includes columns that break down how visibility change recommendations are derived:

![Hide Results](images/actions/hide-results.png)

- The degree of cover the token has from each observer determines if a Stealth bonus is applied to the roll for that token pair. Cover is determined by the Auto-Cover system (if enabled), by manually setting a value before the roll, or from a blanket override on the roll dialog for the action.
- Cover is also one factor in determining if the Hide action meets its RAW requirement of being performed with cover or concealment. If the action is taken with either standard cover or better, or while concealed from the observing token, the action "passes" this prerequisite. GMs are able to manually toggle action prerequisites regardless if Visioner thinks they should pass by clicking on the large green or red button under that column. This will immediately qualify (or disqualify) the action and affect the final recommended visibility change.
- Each token pair displayed will show the roll breakdown on its own line, as well as its own degree of success, as bonuses from cover may vary from token to token.

## Point Out

When a player targets a single creature they can see (as `Hidden` or better) and uses point out, a dialog will become available to the GM to change other party members' perception of that creature from `Undetected` to `Hidden`.

![Point Out Results](images/actions/point-out-results.png)

*Instead of listing multiple targeted creatures, the dialog will list the allies to whom the change would apply.*

## Seek

**The Seek action will function slightly differently depending on specific settings:**

- If a template is being used, the roll chat will be injected with a user-interactable callout and button. This is visible to both the GM and the player, allowing them to place a template with a 15' radius with which to perform Seek:

  ![Seek Template Button](images/actions/seek_template_chat.png)

  Once the template is set, the `Open Results` and `Apply Changes` buttons will become visible to the GM, as below.

- If, instead, a default distance is set in settings, results will automatically be bounded by that range from the token of origin and results will be available to the GM immediately:

  ![Seek Results Buttons](images/actions/seek_range_chat.png)

> [!NOTE]
> ***If both the template and the seek range are disabled in settings, the range is only limited by the filters on the Results Dialog***
>
> ***e.g. checking Limit by Viewport will effectively limit the Seek to the screen of the GM when they open the Results Dialog***

**Opening the dialog yields a results window similar to those of other actions:**

![Seek Results](images/actions/seek_results_dialog.png)

*The Seek Results Dialog changes how the acting token **perceives** the tokens listed, instead of affecting how they are perceived by them.*

In addition to character tokens, you may use Seek on Loot Tokens and Hazards Tokens with a stealth DC. Visioner also adds properties to hidden walls and doors to allow players to discover them with Seek.

### Seeking for Loot and Hazard Tokens

Any token with a Stealth DC is potentially interactable. Due to the technical limitations of needing to respect Foundry-Hidden tokens, loot actor tokens and hazards you wish to make discoverable through the action will need to be set up in advance:

1. Foundry visibility needs to be toggled on
2. In order to make the tokens not visible to players, Visioner visibility will need to be set to `Hidden` for all player owned tokens:
    ![Loot States](images/actions/seek-loot-states.png)

- Discoverable tokens with a stealth DC left blank will use a default DC that may be adjusted in settings.
- Both Loot and Hazard tokens have an optional Minimum Proficiency field, which may be used to restrict discovery to characters with a certain level of proficiency in Perception. This is particularly useful for hazards, as it allows you to set a minimum proficiency rank required to notice the hazard.

![Loot Token Config](images/actions/loot_token.png)

*DC and Minimum Proficiency are set on the token configuration window, under PF2E Visioner.*

## Seeking for Hidden Walls and Secret Doors

Visioner adds the ability to flag segments of hidden walls or doors with a DC for the seek template. See [Wall Settings](Wall-Settings) for more information on setting up walls and secret doors for discovery using Seek.

## Sneak

Sneak undoubtedly has the most complex workflow of the actions enhanced by Visioner.

When a Sneak action is rolled, the chat card will be injected with a callout. This callout is visible to both the GM and the player, and includes a button for to begin sneak movement and a reminder of maximum distance:

| Game Master View                                      | Player View                                                   |
| ----------------------------------------------------- | ------------------------------------------------------------- |
| ![Sneak GM Callout](images/actions/sneak_gm_chat.png) | ![Sneak Player Callout](images/actions/sneak_player_chat.png) |

> [!IMPORTANT]
> ***AVS USERS: Once a player rolls sneak, their movement is locked in place by an effect until `Start Sneak` is clicked to begin movement. If the action needs to be cancelled (e.g. because of a mis-click) the effect may be removed manually by the GM or the player.***

Once `Start Sneak` is clicked, the player may move their token. While the sneak movement is in progress, an effect on the token informs the player and GM that the token is Foundry-Invisible to all other players. This applies both to allies and opposition. Once the sneak is completely resolved the token will reappear to players according to its Visioner visibility state.

**Once the player clicks `Start Sneak`, their callout changes, reminding them to tell the GM when their movement is complete. For the GM, the callout changes to the familiar GM prompt to open the Results Dialog or Apply Changes:**

![Modified Sneak GM Callout](images/actions/sneak_gm_chat_2.png)

Visioner determines that movement has ended when the GM uses `Open Sneak Results` or `Apply Changes` on the sneak chat card.

**Sneak Results Dialog:**

![Sneak Results](images/actions/sneak_results.png)

- An information chip in the header will call out the max distance the token was allowed to move while sneaking given the type of movement taken. Additional information for the GM to consider regarding [feats and class features](Feats-and-Features) may also be found in the header area.
- If AVS and Auto-Cover are enabled, Visioner uses them to test that the prerequisites for the Sneak action are met at the start and end positions of the movement. If either test fails, sneak cannot be performed against that token and the visibility state recommendation will default to `AVS`. Just as with Hide, the GM may override each Pass/ Fail, and recommended results will adjust accordingly.
- Cover bonus should be applied to the roll if a degree of cover is maintained over the course of the entire movement, by RAW. ***Due to technical limitations and the likelihood that player paths may confuse automation, cover bonuses for Sneak must be manually applied by the GM.***

> [!IMPORTANT]
> ***AVS USERS: While a token is moving under Sneak, [Change Validation Manager](Change-Validation-Manager) treats that token as unobservable and will not prompt to remove overrides affecting it. Other tokens remain subject to AVS prompts as normal: If the sneaking token gains full line of sight to a hidden or unobserved token while moving, Change Validation Manager will still prompt the GM to decide whether the target token should be revealed.***

## Take Cover

When a player uses the Take Cover action, the system will prompt for level of cover like normal.

**Visioner injects a callout into the associated chat card for the GM and provides another Dialog to manage cover on a token-pair level:**

![Take Cover Results](images/actions/take_cover_results_dialog.png)

Whereas the system would have applied the user's selection as a blanket system cover effect, Visioner's dialog uses the user selection as the baseline level of coverage applied, but allows the GM to select cover between tokens on a pair-by pair basis. When the results are applied, Visioner removes the system condition, so it does not interfere with the module's handling of coverage or confuse the user.
