<!-- markdownlint-disable MD041 -->

Wall segments opened using Foundry Wall Controls are granted a new Visioner-specific menu allowing you to set flags, such as making the wall hidden (discoverable through the [Seek action](Actions.md#seeking-for-hidden-walls-and-secret-doors),) setting a stealth DC, and specifying what degree of [cover](Auto‐Cover.md#walls-and-cover) the wall grants.

<!-- markdownlint-disable MD033 -->
<table>
  <tr>
    <td style="width:580px; vertical-align:top; padding-right:16px;">
      <img src="images/actions/seek_wall_settings.png" alt="Wall Settings" style="max-width:100%; height:auto; display:block;" />
    </td>
    <td style="vertical-align:middle;">
      <ul style="margin:0; padding-left:1.25em;">
        <li style="margin-bottom:1.3rem;"><strong>Cover:</strong> Overrides the Auto-Cover system when the ray between an observer and a target passes through this segment; use to force a degree of cover.</li>
        <li style="margin-bottom:1.3rem;"><strong>Hidden Wall:</strong> Mark the wall as discoverable via the Seek action. Successfully discovered segments show a luminescent PIXI overlay to the seeker.</li>
        <li style="margin-bottom:1.3rem;"><strong>Wall Identifier:</strong> A human-friendly identifier for quick reference and for chaining discovery to other wall segments.</li>
        <li style="margin-bottom:1.3rem;"><strong>Stealth DC:</strong> A custom DC for discovering this wall with Seek. If blank, the global default from Settings applies.</li>
        <li><strong>Connected Walls:</strong> One-way links to other wall segments that should be discovered when this segment is found. To make a two-way relationship, set the connection on the other segment as well.</li>
      </ul>
    </td>
  </tr>
</table>
<!-- markdownlint-enable MD033 -->

**Visioner also adds a full Wall Settings window, accessible through Foundry Wall Controls in the sidebar:**

![Wall Control UI](images/actions/seek_wall_control_ui.png)

**The full menu allows for quickly adding Visioner flags from a filterable list of all wall segments on the map:**

![Full Wall Settings Menu](images/actions/seek_wall_settings_full.png)
