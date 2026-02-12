<!-- markdownlint-disable MD041 -->

## Overview

The Visioner Manager provides a centralized location for GMs to manage token visibility and cover. Bring up the token manager by selecting any token and using the assigned hotkey (CTL+SHIFT+V by default).

Both visibility and cover states may be viewed and manipulated, and each of those either as the Observer or as the Target.

> [!IMPORTANT]
> **_AUTO-COVER / AVS USERS:_**  
> **_Visioner Manager updates the `Current State` column of the visibility tab to reflect the AVS assigned degree of observation_**  
> **_However, Visioner Manager DOES NOT currently communicate Auto-Cover levels in the cover tab. You may set cover levels manually here, but the cover level highlighted when bringing up the Visioner Manager will only show a degree of cover if it was assigned manually_**

## Visioner Manager UI

![Visioner Manager](images/visioner-manager/visioner-manager.png)

Token pairs being managed by the Visioner Manager are subject to [filters](Actions#filters) that are described in depth in on the Actions page of this document.

### Applying Visibility Changes

When applying visibility state changes in the Visioner Manager, you have two options:

- **Apply Now**: Applies the visibility change as a permanent manual override
- **Apply for Duration...**: Opens the [Timer Duration Dialog](Timers#timer-duration-dialog) to configure a timed override that automatically expires

### Active Timed Overrides Section

The Visioner Manager displays all active [timed overrides](Timers) in a dedicated section at the top of the visibility tab. This section shows:

- Observer and target token relationship
- Current visibility state enforced by the override
- Remaining time (rounds or real-time)
- Turn timing information (for round-based timers)
- Cancel button to manually end the timer

The timer display updates live as combat progresses or real-time passes. See [Timers](Timers) for complete information about timed overrides.

## Quick Edit

![Quick Edit](images/visioner-manager/quick_edit.png)

The Quick Edit dialog is a lightweight version of the Visioner Manager which allows you to make rapid manual adjustments to vision and cover states. The dialog is trigger with a UI button in the Token Controls tab of Foundry Scene Controls:

![UI Button](images/visioner-manager/quick_edit_ui_button.png)

Alternatively, a hotkey may be assigned. You must select at least one token and one target.

The Quick Edit Dialog cannot make individual changes between different pairs of tokens. A single vision or cover state is set between all selected tokens and all tokens that are targeted by the user in Foundry. This makes the dialog useful primarily for either batch changes (e.g. a GM applying blanket change of concealment) or for quickly processing a single token pair's vision or cover.
