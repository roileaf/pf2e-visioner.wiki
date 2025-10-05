# Change Validation Manager (Override Indicator & Dialog)

The Change Validation Manager protects you from silent, unintended loss of manual visibility overrides when the Auto‑Visibility System (AVS) recomputes states after movement, lighting, wall, or status changes.

It has two coordinated UI pieces:

1. Override Indicator (floating badge) – lightweight, always-on HUD element that pulses when there are invalidated overrides to review.
2. Change Validation Dialog – structured review table where you can accept (apply AVS changes) or reject (keep your manual override) per pair, per group, or in bulk.

---

## When It Appears

The system queues a validation event when ALL are true:

1. A token with at least one manual visibility/cover override moves OR a global recomputation changes an expected state (lighting, walls, elevation, concealment, cover geometry, region effects, senses, stealth states).
2. AVS detects that the current computed visibility and/or cover no longer matches what the override originally asserted.
3. The difference is meaningful (visibility state or cover level changed – cosmetic or identical states are ignored).

If nothing actually changed (e.g. the override still matches recalculated state), no indicator is shown.

---

## Core Concepts

| Term             | Meaning                                                                                                                                                              |
| ---------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Manual Override  | A user‑chosen visibility state (Observed / Concealed / Hidden / Undetected) or cover level (None / Lesser / Standard / Greater) stored for one observer→target pair. |
| Expected State   | What AVS believed the pair would be when you set the override (snapshot used for later drift detection).                                                             |
| Current State    | What AVS now computes after the triggering change.                                                                                                                   |
| Invalid Override | A manual override whose expected state no longer matches current AVS result (visibility and/or cover differ).                                                        |
| Accept Change    | Drop the manual override for that dimension and adopt the new AVS result.                                                                                            |
| Reject Change    | Keep the original manual override (re‑affirm it); AVS will continue treating that override as authoritative until the next drift.                                    |

---

## Override Indicator (Floating Badge)

![Override Indicator](images/avs/changes-validation-indicator.png)

Behavior:

- Pulses while there are pending invalid overrides.
- Shows a count = number of invalidated pairs (after filtering out non‑meaningful differences).
- Drag to reposition; position persists locally (not shared across clients).
- Color / theming respects Visioner global styles & colorblind mode.

Mouse Interactions:

- Left‑Click: Opens the Change Validation Dialog.
- Right‑Click: Accept All (apply AVS changes and clear overrides) – shows a toast.
- Shift + Right‑Click: Reject All (keep all overrides) – shows a toast.
- Hover: Tooltip summary grouped by whether the moved token was observer or target (when known).

Sneak Handling:

- When a token is in an active Sneak state, the indicator intentionally filters out target‑side changes (others seeing the sneaker) so you focus on what the sneaking token observes.

---

## Change Validation Dialog

![Override Indicator](images/avs/changes-validation-dialog.png)

Opened from the indicator or directly by code when a large batch occurs. It splits invalid overrides into two logical tables when a moved token is known:

| Table               | Perspective                    | Rows Represent                           |
| ------------------- | ------------------------------ | ---------------------------------------- |
| Changes as Observer | Moved token acting as observer | The moved token's view of others         |
| Changes as Target   | Moved token being observed     | Other observers' view of the moved token |

If no specific mover can be resolved (edge recompute cases), all entries appear in whichever table context is available.

Each Row Contains:

- Token chip (observer or target) with portrait (actor image fallback to token texture or default svg).
- Source badge (Manual Override / Sneak / Action type) – icon + label.
- State delta visualization:
  - Visibility previous → current (only shown if different)
  - Cover previous → current (only shown if different)
- Reason / contextual description (tooltip provides full text).
- Action buttons: Accept (check icon) / Reject (times icon).

Bulk Actions:

- Accept (table header): Applies all changes in that table only.
- Accept All (footer): Applies every change across both tables.
- Reject All (footer): Keeps all overrides (no state change) and closes dialog.

---

## What “Accept” vs “Reject” Does Internally

| Action | Effect                                                                                              | Persistence                                                                  |
| ------ | --------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Accept | Removes the specific manual override entry for that pair dimension(s); AVS result becomes canonical | Token flags updated; subsequent recomputes treat it as baseline              |
| Reject | Keeps existing manual override entry as‑is (re‑affirms it)                                          | Override remains stored; next drift may re‑prompt if AVS result shifts again |

Accept All / group operations iterate the same logic in batch (efficient: no per‑row UI reflow until after loop completes).

---

## Grouping Logic & IDs

Override IDs are synthesized as `${observerId}-${targetId}` for deterministic lookup. Group operations filter by whether the moved token is the observer or target. If the moved token cannot be reliably resolved (rare), entries are not split and only global bulk actions are shown.

---

## Source Badges

| Badge                                            | Meaning (Examples)                                            |
| ------------------------------------------------ | ------------------------------------------------------------- |
| Manual Override                                  | User manually set visibility/cover pair                       |
| Sneak                                            | State change caused by Sneak logic altering expectation       |
| Action (Point Out, Seek, Hide, Create Diversion) | Temporary or rule‑driven effect adjusted visibility           |
| System                                           | Internal AVS structural adjustment (lighting / region change) |

Badges let you quickly triage which overrides are likely safe to accept (e.g. geometry shift) vs ones you may want to keep (intentional manual concealment).

---

## Sneak & Filtering Details

While sneaking, Visioner prioritizes the sneaker’s perspective. Target‑side deltas (others better or worse at seeing the sneaker) are hidden in the indicator to reduce noise mid‑stealth. They still appear in the dialog unless explicitly filtered by session design. This keeps focus on decisions the controlling player is most likely to make quickly.

---

## Typical Workflow

1. Move a token that has an existing manual override (e.g. forced Hidden to a foe).
2. Indicator pulses: count 1.
3. Hover: confirm which pair changed.
4. Click: Dialog opens; visibility shows Hidden → Observed.
5. Decide:

- Accept: Let AVS update (override removed).
- Reject: Keep override (stays Hidden even if geometry says otherwise).

6. Close dialog or use Accept All for multiple simultaneous shifts.

---
