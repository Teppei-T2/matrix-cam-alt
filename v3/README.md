# MATRIX CAM V3 — ADAPTIVE MATRIX (experimental)

V1 at the root and V2.5 at /v2/ are unchanged. V3 is a standalone app at /v3/, with separate settings and manifest. Camera images are processed locally in the browser; no external AI or depth service is used. Existing font loading may contact Google Fonts.

## Rendering model
1. Shared feature pass at glyph-cell resolution: multiscale luminance, signed detail, chromatic edges, local activity, bounded shadow confidence. The shadow model does not invent data from totally black input.
2. A second cell-resolution pass computes glow, glyph, structure and night evidence. User biases and adaptation strength adjust these scores. Normalize to sum 1; cap the night contribution at 0.45. Fine-scale and neighborhood contrast are structure cues, not measured distance or semantic segmentation.
3. Temporal ping-pong buffers filter normalized weights. Retention is adjusted for frame time and attenuated by changing features; reset when geometry, source, or rendering mode changes.
4. One shared glyph grid combines the contribution scores. Structure favors denser stable glyphs; shadow support can retain dim glyphs; vertical grouped density and a controlled contour layer preserve the V1/V2 aesthetic. Soft-knee highlight compression bounds final output. No four full-resolution renders.
5. Existing high-resolution recording, microphone, original-image comparison, character sets, and movable live HUD are inherited from V2.5.

## Controls
- Adaptive, Adaptive Portrait, Adaptive Space, Adaptive Night presets.
- Adaptation strength, temporal weight smoothing, four independent contribution biases.
- Diagnostic view: mixed weights, each contribution separately, or shadow evidence. Diagnostic views are not intended for capture; live recording suppresses them.
- Existing V2 modes retained. Use /v2/ for exact previous app.

## Validation
- JS syntax and DOM ID reference checks.
- 1,000 numerical test inputs for the normalization invariant and night cap (CPU mirror of shader mathematics).
- Manual device checks still required: WebGL shader compilation, Pixel 7 Chrome and iPhone Safari camera/audio, GPU performance and thermal behavior, transitions from bright to dark, moving and distant subjects, saved glyph clarity, live HUD layout. The algorithm has not been visually calibrated on a device.
- Automatic weighting is heuristic, not a trained scene-recognition system.
