# Timed Overrides

Timed Overrides allow GMs to apply temporary visibility state changes that automatically expire after a specified duration. When a timer expires, the manual override is removed and the [Automatic Visibility System (AVS)](AVS) resumes controlling that token pair relationship.

## Overview

Timers attach to manual AVS pair overrides (observer → target) with duration information. While a timed override is active:

- AVS calculations for that specific token pair are bypassed
- The manual visibility state remains in effect
- The timer counts down automatically
- When the timer expires (or is cancelled), the override is removed and AVS resumes control

## Timer Types

### Round-Based Timers

Round-based timers decrement during combat turn changes. They offer precise control over when the override expires:

- **Duration**: Specified in combat rounds (1-999)
- **Expiration timing**: Can expire at the start or end of a specific combatant's turn
- **Requirements**: Requires an active combat encounter
- **Combat end behavior**: Converts to permanent override when combat ends (timer removed but override persists)

**Example uses:**

- Invisibility spell lasting 3 rounds
- Hide action that should expire at the start of the enemy's turn
- Temporary concealment effects tied to combat rounds

### Real-Time Timers

Real-time timers expire after a wall-clock duration regardless of combat state:

- **Duration**: Specified in minutes (1-999)
- **Expiration**: Checked periodically by the GM client
- **Pause behavior**: Timer countdown pauses when the game is paused
- **No combat required**: Works outside of combat encounters

**Example uses:**

- Long-duration invisibility (10 minutes)
- Environmental effects with real-time durations
- Persistent concealment that isn't tied to combat rounds

## Applying Timed Overrides

### Timer Duration Dialog

The Timer Duration Dialog allows you to configure and apply a timed override:

![Timer Duration Dialog](images/timers/timer-duration-dialog.png)

**Dialog components:**

1. **Target Information**: Shows the token and the new visibility state being applied
2. **Duration Presets**: Quick-select buttons for common durations:
   - 1 Round, 3 Rounds, 5 Rounds (when in combat)
   - 1 Minute, 5 Minutes (always available)
3. **Custom Duration**: Enter a specific value and unit (rounds or minutes)
4. **Round Timing** (round-based timers only): Configure when the timer expires:
   - Select start or end of turn
   - Choose which combatant's turn triggers expiration

### From Action Dialogs

Action dialogs (Hide, Sneak, Seek, etc.) include a timer button (clock icon) on each row:

![Action Dialog Timer Button](images/timers/action-dialog-timer-button.png)

**To apply a timed override from an action dialog:**

1. Click the clock button on the desired row
2. Configure the timer in the Timer Duration Dialog
3. Click Apply to set the timed override
4. The clock button will highlight to show a timer is configured for that row
5. Apply the action changes - the override will be created with the timer

**The timer button shows three states:**

- **Default**: No timer configured for this row
- **Highlighted**: Timer configured but not yet applied
- **Badge indicator**: Active timer already exists for this token pair

### From Visioner Manager

Timed overrides can be applied directly from the [Visioner Manager](Visioner-Manager):

1. Select an observer token
2. Choose a target token from the list
3. Select the desired visibility state
4. Click "Apply for Duration..." instead of "Apply Now"
5. Configure the timer in the dialog that appears

## Managing Active Timers

### Active Timers Section

The Visioner Manager displays all active timed overrides in the "Active Timed Overrides" section:

![Active Timers Section](images/timers/active-timers-section.png)

**Information displayed:**

- **Token Pair**: Shows observer and target relationship
- **Current State**: The visibility state enforced by the override
- **Remaining**: Time/rounds remaining before expiration
- **Turn Timing**: (Round-based only) Shows when it expires (e.g., "Start of Goblin's turn")
- **Cancel Button**: Manually cancel the timer

**Live updates:**

- Round-based timers update on turn changes
- Real-time timers count down live in the UI
- Tooltip shows remaining time when hovering

### Cancelling Timers

To manually cancel a timer before it expires:

1. Open the Visioner Manager for the observer token
2. Find the timer in the "Active Timed Overrides" section
3. Click the cancel button (×) for that timer

When cancelled:

- The manual override is removed
- AVS resumes controlling that token pair
- The token pair's visibility recalculates based on current conditions

## Timer Expiration

When a timer expires:

1. The manual override is automatically removed
2. AVS recalculates the visibility state for that token pair
3. The token's visual effects update (if applicable)
4. A notification appears: "Timed override for [target] has expired"

### Combat End Behavior

When combat ends with active round-based timers:

- The timer metadata is removed
- The manual override **persists** as a permanent override
- Real-time timers are unaffected and continue counting down

This prevents round-based overrides from unexpectedly disappearing when combat ends.

## Technical Details

### Turn Timing

For round-based timers with specific turn timing:

- **Start of Turn**: Timer decrements when the selected combatant's turn begins
- **End of Turn**: Timer decrements when the selected combatant's turn ends

Without turn timing specified, the timer decrements on every turn change.

### Pause Handling

Real-time timers respect game pause state:

- When the game is paused, real-time countdowns freeze
- The pause duration is added to all active real-time timer expirations
- Round-based timers are unaffected by pause (tied to combat turns)

### GM Client Requirement

Timer expiration processing is handled by the GM client:

- Only the GM client checks for and processes timer expirations
- If no GM is logged in, timers will not expire
- When a GM logs in, pending expirations are processed

## Best Practices

1. **Use round-based timers** for combat effects tied to turn order
2. **Use real-time timers** for exploration mode or effects with real-world durations
3. **Set turn timing** on round-based timers to match spell/effect rules exactly
4. **Monitor active timers** in the Visioner Manager to avoid surprises
5. **Remember combat end behavior**: Round timers become permanent when combat ends
6. **Cancel timers** manually if conditions change (e.g., spell dispelled early)

## Related Features

- [Visioner Manager](Visioner-Manager): Main interface for managing visibility and timers
- [Actions](Actions): Action dialogs support timer configuration
- [AVS](AVS): Automatic Visibility System that resumes control when timers expire
- [Change Validation Manager](Change-Validation-Manager): Helps identify when overrides should be removed
