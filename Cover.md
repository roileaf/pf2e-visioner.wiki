<!-- markdownlint-disable MD041 -->

## Auto-Cover

Visioner uses a performant and flexible ray-casting algorithm to determine cover between tokens. Cover is granted by wall segments and other tokens. Because RAW provides guidelines for how cover is determined, but leaves much to GM discretion, Visioner's algorithm is customizable through settings, and provides easy opportunity for GMs and players to make overrides on the fly.

The way Visioner Auto-Cover system determines cover between tokens is highly configurable. For more information about the settings available to customize the Auto-Cover system, [see here](Settings#auto-cover-settings).

### Manually Overriding Cover from Wall Segments

The `Advanced Wall Settings` menu within the Visioner specific wall options allows for cover granted by specific wall segments to be manually adjusted.

For more information about using Visioner's tools to customize wall segments [see here](Wall-Settings).

### Wall Height Support

> [!NOTE]
> Wall Height support may be released with 4.0.0 without documentation due to newness, or may be released at a later time

## Manual Cover Adjustments

**There are several places where manual adjustments to cover can be made:**

### Visioner Manager

A cover tab exists in the [Visioner Manger](Visioner-Manager) allowing manual adjustments between token pairs, much like the observation states.

### Roll Dialogs

When making a roll where cover factors into a calculated bonus, the ability to quickly adjust cover appears on the roll dialog as follows:

![Roll Cover Override](images/cover/cover-override-roll.png)

In Roll Dialog cover overrides, the cover level calculated by the system will be preselected, but clicking on a different button overrides the cover passed to the system for the purpose of bonuses.

**Reminder:**

- For actions taken (such as attacks) where the cover of the target from the origin token impacts its AC, overriding to a greater level of cover will benefit the target.
- For actions taken (such as Hide) where the cover of the origin token from its targets impacts a bonus to the action roll, overriding to a greater level of cover will benefit the origin token.

> [!IMPORTANT]
> When cover is overridden manually, the cover override buttons will be removed from roll dialogs.

![Cover Override Removed](images/cover/cover-override-removed.png)

### Cycle Token Cover

Cycle Token cover is a button added to Token Controls in Scene Tools, and provides a quick way of overriding the level of cover an actor token **_grants._** Auto cover is sophisticated enough to apply RAW regarding large tokens granting more cover than smaller tokens but this feature provides a way of accounting for GM fiat for particular tokens.

![Cycle Token Cover](images/cover/cycle-cover-button.png) ![Cycle Cover None](images/cover/cycle-cover-none.png) ![Cycle Cover Lesser](images/cover/cycle-cover-lesser.png) ![Cycle Cover Std](images/cover/cycle-cover-standard.png) ![Cycle Cover Greater](images/cover/cycle-cover-greater.png)

### Cover Visualization (Grid Overlay)

![Cover Visualization Overlay](images/cover/cover-visualization.png)

When you hold the Cover Visualization hotkey (configurable in keybindings) while hovering over a token, Visioner displays a colored grid overlay showing what cover that hovered token would have if your selected token moved to each grid position on the map.

**How it works:**

- Select a token (your potential attacker/observer)
- Hold the Cover Visualization hotkey
- Hover over another token (the target)
- A grid overlay appears showing cover levels from each position:
  - **Green**: No cover
  - **Yellow**: Lesser cover
  - **Orange**: Standard cover
  - **Red**: Greater cover
  - **White border**: Your selected token's current position
  - **Black/empty squares**: Positions blocked by walls or occupied by other tokens

**Features:**

- Respects fog of war (players only see cover for positions they can currently see)
- Accounts for walls, terrain, and other tokens
- Dynamically adjusts range based on scene size and token positions
- Client-specific visualization (only you see your overlay)
- Supports all colorblind modes

This tactical overlay helps you plan movement and positioning for optimal cover advantage during combat.
