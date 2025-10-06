<!-- markdownlint-disable MD041 -->

This document describes the public API exported by the PF2E Visioner module. It is intended for other module authors and for GMs scripting against the module.

Access the API via:

```js
const api = game.modules.get('pf2e-visioner')?.api;
```

All methods are available on the `api` object. Where a method must be awaited, the method title is suffixed with " (async)".

---

## Overview

- Namespace: `game.modules.get('pf2e-visioner').api`
- Primary responsibilities:
  - Open/manage the Visioner token manager UI
  - Read and set per-token visibility and cover
  - Bulk operations and cleanup utilities
  - Access to the Auto-Visibility System helpers (`api.autoVisibility`)

## Quick note about permissions

Many operations are restricted to GMs and will show a notification or return false if called by non-GM users.

## Manager / UI

### openTokenManager (async)

Open or focus the Visioner Token Manager. If no `observer` is provided, the currently controlled token is used.

Signature:

```js
openTokenManager(observer = null, options = { mode: 'observer' })
```

Returns the manager instance (or `undefined`/`null` on failure).

### openTokenManagerWithMode (async)

Open the Visioner Token Manager with an explicit mode (`'observer'` or `'target'`).

Signature:

```js
openTokenManagerWithMode(observer, mode = 'observer')
```

## Visibility API

### bulkSetVisibility (async)

Apply many visibility changes in a single operation. Accepts either:

- An Array of { observerId, targetId, state } entries, or
- A Map of observerId => Array<{ targetId, state }>

Signature:

```js
bulkSetVisibility(updates, options = {})
```

Options may include direction controls and whether changes are treated as automatic.

### getVisibility

Return the current visibility state between two tokens.

Signature:

```js
getVisibility(observerId, targetId)
```

Returns one of: `'observed' | 'hidden' | 'undetected' | 'concealed'` or `null` on error.

### getVisibilityFactors (async)

Return a structured object explaining the primary factors affecting visibility between two tokens (lighting, conditions, special senses, reasons).

Signature:

```js
getVisibilityFactors(observerId, targetId)
```

Returns an object: `{ state, lighting, reasons, slugs }` or `null` on error.

### setVisibility (async)

Set a visibility state between two tokens. Accepts only valid states: `'observed'`, `'hidden'`, `'undetected'`, `'concealed'`.

Signature:

```js
setVisibility(observerId, targetId, state, options = {})
```

Returns `true` on success, `false` on failure.

### updateTokenVisuals (async)

Trigger a manual update of token visuals (rebuild effects and refresh visuals).

Signature:

```js
updateTokenVisuals()
```

## Cover API

### getCover

Get the current cover state between two tokens.

Signature:

```js
getCover(observerId, targetId)
```

Returns one of: `'none' | 'lesser' | 'standard' | 'greater'` or `null` on error.

### setCover (async)

Set the cover state between two tokens.

Signature:

```js
setCover(observerId, targetId, state, options = {})
```

Returns `true` on success, `false` on failure.

### getAutoCoverState

Query the auto-cover system to determine cover between two tokens (may use cached values).

Signature:

```js
getAutoCoverState(observer, target, options = {})
```

Returns a cover string or `null` on error.

## Scene and cleanup utilities

### refreshEveryonesPerception

Request clients to refresh their canvas/perception. This is a synchronous helper (will trigger client updates).

Signature:

```js
refreshEveryonesPerception()
```

### restorePartyTokens (async)

Restore party tokens using the module's restoration routine. Returns promise which resolves when finished.

Signature:

```js
restorePartyTokens()
```

### clearAllSneakFlags (async)

Clear all sneak-active flags across the current scene.

Signature:

```js
clearAllSneakFlags()
```

Returns `true` on success.

### clearAllSceneData (async)

Comprehensive cleanup of all Visioner scene data: resets token flags, removes module-created effects, clears caches, and refreshes visuals.

Signature:

```js
clearAllSceneData()
```

Returns `true` on success.

### clearAllDataForSelectedTokens (async)

Clear Visioner data for a specific list of tokens (selected tokens). Similar to `clearAllSceneData` but scoped.

Signature:

```js
clearAllDataForSelectedTokens(tokens = [])
```

Returns `true` on success.

## Debugging / Explanation helpers

### explainVisibility (async)

Produce a detailed explanation of why a target has a particular visibility state from an observer's perspective. Useful for debugging and tooltips.

Signature:

```js
explainVisibility(observer, target)
```

Returns an object containing `visibility`, token summaries, lighting, LOS, special detection flags and a human-readable `reasons` array.

### getRollOptions

Return roll-options (an array of strings) useful for integrating with PF2E roll preparation.

Signature:

```js
getRollOptions(observerId, targetId)
```

### addRollOptions

Add Visioner-generated roll options to a roll options object (mutates the passed object).

Signature:

```js
addRollOptions(rollOptions, observerId, targetId)
```

## Condition manager

### getConditionManager

Return the module's ConditionManager instance (singleton) used for invisibility/sneak handling.

Signature:

```js
getConditionManager()
```

## Auto-Visibility System (api.autoVisibility)

The `autoVisibility` object contains helpers to interact with the module's Auto-Visibility System (AVS).

Key helpers:

- `enable()` / `disable()` — turn AVS on or off
- `recalculateAll(force = false)` — recalculate visibility for all tokens
- `updateTokens(tokens)` — request AVS to update specific tokens (may not be available in older refactors)
- `calculateVisibility(observer, target)` — run a visibility calculation
- `clearLightCache()` / `clearVisionCache()` / `forceRecalculate()` — cache and troubleshooting helpers
- `testInvisibility()` / `testLifesense(observerId, targetId)` — debug helpers
- `clearAllAVSOverrides()` (async) — clear all AVS overrides (memory + persistent)

Usage example (simple):

```js
const api = game.modules.get('pf2e-visioner')?.api;
// Get visibility
const vis = api.getVisibility(observerId, targetId);

// Set visibility (async)
await api.setVisibility(observerId, targetId, 'hidden');

// Use autoVisibility helper
api.autoVisibility.recalculateAll();
```

---

If you need a more detailed per-method example or want the file adjusted for the wiki (frontmatter, anchors, etc.), tell me which format you prefer and I will update the file.

Generated from module source: `scripts/api.js` (public export surface).
