# FPS estimate: Shifat's phone (Samsung Galaxy M02s, Adreno 506)

**ESTIMATE, not measured on the device.** Estimated from a cloud run. Not measured on the device. Real FPS is only what the device itself shows.

- Page: https://cozy-isle.vercel.app/?lab=1
- Likely FPS: **18.6** (range 9.1 to 31, capped at 60 Hz)
- Frame time: likely 53.8 ms (range 32.3 to 109.3 ms)
- Main limit: GPU
- Confidence: low to medium (device tests saved, no real FPS anchor)
- GPU costs from: measured on the device (2026-12-05T00:16:28.634Z)
- CPU speed from: calibrated CPU slowdown

## Where the device time goes (per frame, estimated)

- CPU main thread: 14.3 ms
- GPU total: 53.8 ms
  - Shading pixels: 52.11 ms (4.8 reference megapixels, 21.01 per screen pixel)
  - Draw calls: 0.38 ms (40 per frame)
  - Triangles: 1.27 ms (170734 per frame)
  - Uploads: 0 ms (0 MB per frame)

## Measured in the cloud (inputs, exact counts)

- Window: steady phase, 114 frames over 19.4 s (cloud FPS 5.9; SwiftShader, not comparable to the device)
- Cloud GPU process time per frame: 524.7 ms; main thread per frame: 13.8 ms
- Canvas: 228706 pixels
- Cloud renderer: ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (Subzero) (0x0000C0DE)), SwiftShader driver)

## How to make it real

1. Open https://shifatmasud.github.io/shade-device-lab/ on the device, tap Run, and save the result with `node scripts/calibrate-apply.mjs <device> '<JSON>'`. This replaces the guesses with measured CPU and GPU costs.
2. Read the FPS the game shows on the device (for Shade Verse: add `?debug`) in the same scene, then run `node scripts/anchor.mjs --device <device> --estimate <this folder>/estimate.json --fps <number>`.
