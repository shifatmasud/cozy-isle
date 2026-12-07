# FPS estimate: Shifat's phone (Samsung Galaxy M02s, Adreno 506)

**ESTIMATE, not measured on the device.** Estimated from a cloud run. Not measured on the device. Real FPS is only what the device itself shows.

- Page: https://cozy-isle.vercel.app/?lab=1
- Likely FPS: **16** (range 8 to 26.7, capped at 60 Hz)
- Frame time: likely 62.5 ms (range 37.5 to 124.8 ms)
- Main limit: GPU
- Confidence: low to medium (device tests saved, no real FPS anchor)
- GPU costs from: measured on the device (2026-12-05T00:16:28.634Z)
- CPU speed from: calibrated CPU slowdown

## Where the device time goes (per frame, estimated)

- CPU main thread: 14.8 ms
- GPU total: 62.5 ms
  - Shading pixels: 60.87 ms (5.61 reference megapixels, 24.53 per screen pixel)
  - Draw calls: 0.38 ms (40 per frame)
  - Triangles: 1.27 ms (170734 per frame)
  - Uploads: 0 ms (0 MB per frame)

## Measured in the cloud (inputs, exact counts)

- Window: steady phase, 83 frames over 18.4 s (cloud FPS 4.5; SwiftShader, not comparable to the device)
- Cloud GPU process time per frame: 696.9 ms; main thread per frame: 15.3 ms
- Canvas: 228706 pixels
- Cloud renderer: ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (Subzero) (0x0000C0DE)), SwiftShader driver)

## How to make it real

1. Open https://shifatmasud.github.io/shade-device-lab/ on the device, tap Run, and save the result with `node scripts/calibrate-apply.mjs <device> '<JSON>'`. This replaces the guesses with measured CPU and GPU costs.
2. Read the FPS the game shows on the device (for Shade Verse: add `?debug`) in the same scene, then run `node scripts/anchor.mjs --device <device> --estimate <this folder>/estimate.json --fps <number>`.
