# FPS estimate: Shifat's laptop (Intel UHD Graphics 600, 3 GB RAM)

**ESTIMATE, not measured on the device.** Estimated from a cloud run. Not measured on the device. Real FPS is only what the device itself shows.

- Page: https://cozy-isle.vercel.app/?lab=1
- Likely FPS: **18.7** (range 9.4 to 31.2, capped at 60 Hz)
- Frame time: likely 53.5 ms (range 32.1 to 106.7 ms)
- Main limit: GPU
- Confidence: low to medium (device tests saved, no real FPS anchor)
- GPU costs from: measured on the device (2026-12-05T00:36:25.703Z)
- CPU speed from: calibrated CPU slowdown

## Where the device time goes (per frame, estimated)

- CPU main thread: 12.6 ms
- GPU total: 53.5 ms
  - Shading pixels: 47.15 ms (14.06 reference megapixels, 20.03 per screen pixel)
  - Draw calls: 1 ms (40 per frame)
  - Triangles: 5.34 ms (339228 per frame)
  - Uploads: 0 ms (0 MB per frame)

## Measured in the cloud (inputs, exact counts)

- Window: steady phase, 36 frames over 19.3 s (cloud FPS 1.9; SwiftShader, not comparable to the device)
- Cloud GPU process time per frame: 1712.8 ms; main thread per frame: 12.5 ms
- Canvas: 702000 pixels
- Cloud renderer: ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (Subzero) (0x0000C0DE)), SwiftShader driver)

## How to make it real

1. Open https://shifatmasud.github.io/shade-device-lab/ on the device, tap Run, and save the result with `node scripts/calibrate-apply.mjs <device> '<JSON>'`. This replaces the guesses with measured CPU and GPU costs.
2. Read the FPS the game shows on the device (its own FPS overlay or DevTools) in the same scene, then run `node scripts/anchor.mjs --device <device> --estimate <this folder>/estimate.json --fps <number>`.
