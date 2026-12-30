# FPS estimate: Shifat's phone (Samsung Galaxy M02s, Adreno 506)

**ESTIMATE, not measured on the device.** Estimated from a cloud run. Not measured on the device. Real FPS is only what the device itself shows.

- Page: https://cozy-isle.vercel.app/?lab=1
- Likely FPS: **24.1** (range 10.4 to 40.1, capped at 60 Hz)
- Frame time: likely 41.5 ms (range 24.9 to 96 ms)
- Main limit: GPU
- Confidence: low to medium (device tests saved, no real FPS anchor)
- GPU costs from: measured on the device (2026-12-11T06:34:15.911Z)
- CPU speed from: calibrated CPU slowdown

## Where the device time goes (per frame, estimated)

- CPU main thread: 20.3 ms
- GPU total: 41.5 ms
  - Shading pixels: 39.87 ms (3.72 reference megapixels, 16.15 per screen pixel)
  - Draw calls: 0.41 ms (40 per frame)
  - Triangles: 1.25 ms (170734 per frame)
  - Uploads: 0 ms (0 MB per frame)

## Measured in the cloud (inputs, exact counts)

- Window: steady phase, 182 frames over 18.5 s (cloud FPS 9.9; SwiftShader, not comparable to the device)
- Cloud GPU process time per frame: 303 ms; main thread per frame: 20.3 ms
- Canvas: 230061 pixels
- Cloud renderer: ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (Subzero) (0x0000C0DE)), SwiftShader driver)

## How to make it real

1. Open https://shifatmasud.github.io/shade-device-lab/ on the device, tap Run, and save the result with `node scripts/calibrate-apply.mjs <device> '<JSON>'`. This replaces the guesses with measured CPU and GPU costs.
2. Read the FPS the game shows on the device (its own FPS overlay or DevTools) in the same scene, then run `node scripts/anchor.mjs --device <device> --estimate <this folder>/estimate.json --fps <number>`.
