<!-- markdownlint-disable MD041 -->
## AVS: Line of Sight Conflict

### Description

A known edge case exists where AVS may assign a vision state that conflicts with Foundry's native line of sight (LOS). This happens because AVS must use a different LOS calculation than Foundry to ensure special senses are correctly blocked by walls. This conflict occurs almost exclusively at the corners and edges of a token's vision.

*For example, a token might be barely visible according to Foundry from an angle around a wall, but the AVS line-of-sight check may fail, resulting in an Undetected state.*

Currently, there is no perfect, automated solution for this within the module that avoids significant performance issues. This edge case typically occurs in ambiguous situations where GM adjudication is often needed anyway. Depending on your table's preferences, you may prefer one of the following strategies:

### Mitigation Strategies

- **Disable LOS Raycasting** - [This setting](Settings#disable-line-of-sight-raycasting) avoids the issue entirely by using only Foundry's native vision shapes. While this prevents the edge case, the GM must be aware that walls and other obstructions will require more manual intervention for special senses.
- **Manual Overrides** - Since this issue is predictable, many GMs find it simple enough to manually adjust vision states using the Visioner Manager or Results Dialogs when the conflict arises.
