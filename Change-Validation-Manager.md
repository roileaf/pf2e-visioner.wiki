# Change Validation Manager (Override Indicator & Dialog)

The Change Validation Manager allows GMs to manage manually overridden visibility states that AVS suspects should return to being automated.

***Example:***
If Valeros takes a Sneak action and succeeds against a goblin warrior, applying changes will manually override AVS ambient detection to make him Undetected to the goblin. If Valeros takes an action to move again, Visioner will list that state as a potentially invalid override that needs to be reviewed by the GM.

In the example above, returning Valeros to AVS would be the correct move after he breaks his Unobserved state by moving around the scene; however, there are many cases (token moved to the improper spot, cover was maintained when moving and GM says it's enough to keep him unobserved, etc) where Visioner could create a lot of work for the GM by being overzealous returning Valeros to automated vision tracking.

In technical terms, running these recommended state changes through a validation dialog protects you from silent, unintended loss of manual visibility overrides when the Auto‑Visibility System (AVS) recomputes states after movement, lighting, wall, or status changes.

It has two coordinated UI pieces:

1. Override Indicator (floating badge) – lightweight, always-on HUD element that pulses when there are invalidated overrides to review.
2. Change Validation Dialog – structured review table where you can accept (apply AVS changes) or reject (keep your manual override) per pair, per group, or in bulk.

## When It Appears

The system queues validation when ALL are true:

1. A token with at least one manual visibility/cover override moves OR a global recomputation changes an expected state (lighting, walls, elevation, concealment, cover geometry, region effects, senses, stealth states).
2. AVS detects that the current computed visibility and/or cover no longer matches what the override originally asserted.
3. The difference is meaningful (visibility state or cover level changed – cosmetic or identical states are ignored).                               |

## Override Indicator (Floating Badge)

![Override Indicator](images/avs/changes-validation-indicator.png)

Behavior/ UI:

- Pulses while there are pending invalid overrides
- Shows a count representing the number of potentially invalidated pairs
- Drag to reposition
- Color / theming respects Visioner global styles & colorblind mode

Mouse Interactions:

- Left‑Click: Open the Change Validation Dialog
- Right‑Click: Accept All
- Shift + Right‑Click: Reject All
- Hover: Tooltip summary grouped by whether the moved token was observer or target

Sneak Handling:

- When a token is moving during a Sneak action, the indicator intentionally filters out target‑side changes (changes to how others see the sneaker) because Visioner must assume the Sneak action could be successful in which case the target won't have seen the Sneaking token.
- On the other hand if the Sneaking actor has a potential visibility change as the *observer* during a Sneak action (e.g. sneaks past a door frame and sees a previously Unobserved token inside) Visioner will prompt the GM with the Validation Manager for that pair.

## Change Validation Dialog

![Override Indicator](images/avs/changes-validation-dialog.png)

The Change Validation Dialog is opened from the indicator. It splits invalid overrides into two logical tables when a moved token is known:

| Table               | Perspective                    | Rows Represent                           |
| ------------------- | ------------------------------ | ---------------------------------------- |
| Changes as Observer | Moved token acting as observer | The moved token's view of others         |
| Changes as Target   | Moved token being observed     | Other observers' view of the moved token |

Each Row Contains:

- Token chip with portrait
- Source badge (Manual Override / Sneak / Action type)
- State delta visualization:
  - Visibility previous → current (only shown if different)
  - Cover previous → current (only shown if different)
- Action buttons: Accept / Reject
