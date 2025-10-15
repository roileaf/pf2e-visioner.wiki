<!-- markdownlint-disable MD041 -->
## Customizing Dim Light Threshold

Visioner allows users to make adjustments to the threshold for Dim Light (the light level at which tokens being observed with standard vision are concealed).

- **Settings:** The default value for Dim Light scenes that are not adjusted individually can be found in the [General](Settings#general) heading of the Settings menu. We set the initial value to 0.25. There is not a defined consensus on what the value "should be" but this feels like a visually sensible and mathematically satisfying choice.
- **Per Scene:** The Dim Light threshold may also be set on a per-scene basis that takes priority over the set default. This may be useful for making tweaks to scenes that are lit differently than other maps in the world. Visioner injects module-specific scene settings into the scene configuration dialog (`right-click` a scene) including a slider for the low light threshold.

## Darkness

Pathfinder 2e's rules pertaining to areas covered by a source of magical darkness are more complex than Foundry's dark-source tool provides for natively. Visioner extends the functionality of darkness sources to allow for smooth interaction with pf2e rules.

**Visioner adds a checkbox to the light source dialog box when `Is Darkness Source` is enabled:**

![Darkness Source Dialog](images/lighting-conditions/darkness-dialog.png)

Checking the `Treat as Heightened Darkness (rank 4+)` box will ensure that tokens with Dark Vision are seeing other tokens as concealed while inside or peering into or through the darkened area, whereas only tokens with Greater Dark Vision are granted immunity.

Provided you use a module that adds a selection tool to the Lighting tab of Foundry Scene Controls, batch edits can be made to light sources with a Visioner-added button that also exists there:

![set-darkness-mode](images/lighting-conditions/set-darkness-mode.png)

> [!IMPORTANT]
> ***Selecting multiple light sources is not a Foundry-native feature. Users who do not wish to use unrelated 3rd party modules, such as BaileyWiki's [MassEdit](https://foundryvtt.com/packages/multi-token-edit/), may still individually configure light sources using the Visioner settings in Foundry's light source configuration dialog, but the Darkness Mode button in Scene Controls will not be operational***

Clicking the button will produce the following Dialog:

![Set Darkness Mode Dialog](images/lighting-conditions/set-darkness-mode-dialog.png)
