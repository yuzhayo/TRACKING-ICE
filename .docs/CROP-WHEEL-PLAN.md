# CROP-WHEEL-PLAN.md - zoom and rotate for desktop crop

Small feature. The crop screen already zooms and rotates for touch; a desktop mouse
has one pointer, so pan works and zoom/rotate are unreachable. This adds the missing
input, nothing else.

## 1. GOAL

On desktop, while the crop overlay is open:

| Input | Result |
|---|---|
| Ctrl + scroll up/down | photo larger / smaller, about the photo's own centre |
| Alt + scroll up/down | photo rotates clockwise / counter-clockwise, about the photo's own centre |
| plain scroll | nothing |
| drag | pan, exactly as it works now |

Reaching the crop screen and having to adjust the note is already mandatory
(`commitCrop` refuses an untouched transform). This makes that step possible with a mouse.

## 2. CONTRACT

- The transform that leaves the cropper is still `{ rot, zoom, px, py }`. No new
  field, no format change, no backend change. An existing saved crop stays valid.
- Zoom is clamped to the existing `ZOOM_MIN 0.3` / `ZOOM_MAX 10`.
- Rotation is normalised to `-180..180` by the existing `normalizeRot`.
- Every change ends with `clampPan(...)`, the same guard pinch already passes through.
- Pivot is the photo centre for both gestures. No cursor anchoring, no pan
  compensation - `drawCrop` already scales and rotates from the image centre.

## 3. OUT OF SCOPE

- No touch or pointer changes. The pinch path is not edited.
- No new component, no new file, no new JSON path, no new text string.
- No UI hint, no help overlay, no keyboard shortcuts, no double-click reset.
- No auto-zoom after rotation. White padding from an uncovered corner is shown as-is.
- No change to `drawCrop`, `renderCrop`, `cropDataUrl`, `clampPan`, `quantize`.
- No deploy without an explicit operator instruction.

## 4. FILES TOUCHED

| File | Change |
|---|---|
| `src/frame-cropper.svelte` | one `onwheel` handler on the crop canvas |
| `package.json` | version `0.1.0` -> `0.1.1` |

Nothing else. No local `AGENTS.md` is being introduced: this change adds no folder,
no command and no JSON path, so `README.md` stays accurate as written.

## 5. IMPLEMENTATION SHAPE

One handler, three decisions:

1. Ignore the event if the image is not loaded, or neither Ctrl nor Alt is held.
2. Ctrl held: `zoom = clamp(zoom * exp(-deltaY * 0.0015))` (one mouse notch = 100 ->
   about 1.16x). Alt held: `rot = rot + deltaY * 0.03` (one notch = 3 degrees).
3. Call `clampPan` with the new transform and assign it to `t`.

Two details that are required, not optional:

- `event.preventDefault()` when a modifier matched. Without it Ctrl + wheel runs the
  browser's page zoom and the app never sees a usable gesture. Plain wheel and
  Ctrl + wheel outside the cropper keep their normal behaviour.
- Firefox reports wheel distance in lines (`deltaMode === 1`). One normalisation line
  (`deltaY * 16`) keeps the feel identical to Chrome's pixel deltas.

No redraw code: `t` is already `$state` and the existing `$effect` repaints the canvas.

## 6. ORDER OF WORK

1. Add the handler and wire it to the canvas element.
2. Bump `package.json` version.
3. `npm run check` -> 0 errors, 0 warnings.
4. `npm run build` -> green.
5. Report the built asset hash. Stop. Commit, push and deploy only on an explicit order.

## 7. VERIFICATION GATE

Desktop only, one pass:

- Ctrl + wheel over the crop frame: photo grows and shrinks from its centre; the
  browser zoom indicator stays at 100%.
- Alt + wheel: photo turns smoothly, stops at the zoom/rotation limits.
- Drag still pans; the frame does not move.
- Confirm still sends the same four numbers; Cancel still discards the photo.
- Mouse wheel outside the cropper (outside the overlay) still zooms the page normally.

Touch path is not modified, so it is inherited unchanged - not re-tested on a device
unless the operator asks.

## 8. DONE WHEN

The five checks above pass on desktop and the diff contains only the handler, its
binding, and the version number.

## 9. RELEASE

Version bump happens in the same change. Commit and push are part of the change only
when ordered. Production deploy is a manual `wrangler pages deploy dist` from this
machine and happens only on an explicit instruction.
