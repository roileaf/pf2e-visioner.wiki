<!-- markdownlint-disable MD041 -->

Wall segments opened using Foundry Wall Controls are granted a new Visioner-specific menu allowing you to set flags, such as making the wall hidden (discoverable through the [Seek action](Actions#seeking-for-hidden-walls-and-secret-doors),) setting a stealth DC, and specifying what degree of [cover](Auto‐Cover#walls-and-cover) the wall grants.

## Wall Settings Dialog

![Wall Settings](images/actions/seek_wall_settings.png)

- **Cover:** Overrides the Auto-Cover system when the ray between an observer and a target passes through this segment; use to force a degree of cover.

- **Hidden Wall:** Mark the wall as discoverable via the Seek action. Successfully discovered segments show a luminescent PIXI overlay to the seeker.

- **Wall Identifier:** A human-friendly identifier for quick reference and for chaining discovery to other wall segments.

- **Stealth DC:** A custom DC for discovering this wall with Seek. If blank, the global default from Settings applies.

- **Connected Walls:** One-way links to other wall segments that should be discovered when this segment is found. To make a two-way relationship, set the connection on the other segment as well.

**Visioner also adds a full Wall Settings window, accessible through Foundry Wall Controls in the Scene Controls:**

![Wall Control UI](images/actions/seek_wall_control_ui.png)

**The full menu allows for quickly adding Visioner flags from a filterable list of all wall segments on the map:**

![Full Wall Settings Menu](images/actions/seek_wall_settings_full.png)
