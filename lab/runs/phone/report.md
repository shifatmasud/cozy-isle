# Device run: Shifat's phone (Samsung Galaxy M02s, Adreno 506)

- **Page:** https://cozy-isle.vercel.app/?lab=1
- **When:** 2027-01-01T18:21:05.111Z
- **Screen:** 411 x 784 CSS px at pixel ratio 1.75, mobile, touch
- **CPU:** 6.98x slower (calibrated). Checked under load: 7.6x.
- **Network:** 4g (9 Mbps down, 1.5 Mbps up, 170 ms), cold cache
- **GPU:** real renderer was "ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (Subzero) (0x0000C0DE)), SwiftShader driver)" (software, so frame times are rough). The page was told: "ANGLE (Qualcomm, Adreno (TM) 506, OpenGL ES 3.2 V@415.0 (GIT@7677c8b89e Id4b4c8da21 1589356105) (Date:05/13/20))".

## Scorecard: 16 pass, 7 fail, 1 not measured

Confidence says how much a number from this cloud browser holds on the real device. High = counted work, the same on any device. Low = timing on different hardware.

| Area | Check | Value | Target | Result | Confidence |
|---|---|---|---|---|---|
| smooth | Average FPS during play | 4.9 fps | >= 25 | FAIL | low |
| smooth | 95% of frames faster than | 383.3 ms | <= 50 | FAIL | low |
| smooth | 99% of frames faster than | 400.1 ms | <= 67 | FAIL | low |
| smooth | Frames slower than 40 ms | 94.2 % | <= 10 | FAIL | low |
| smooth | Frame-to-frame change (steadiness) | 107.3 ms | <= 8 | FAIL | low |
| smooth | Hitches over 100 ms per minute | 253.2 /min | <= 2 | FAIL | low |
| smooth | Slowdown from start to end of steady play | -8.3 % | <= 15 | PASS | low |
| cpu | Main thread busy during play | 11.6 % | <= 70 | PASS | medium |
| cpu | Longest main-thread task during play | 475 ms | <= 100 | FAIL | medium |
| cpu | Blocking time per minute during play | 636.5 ms/min | <= 1,000 | PASS | medium |
| gpu | Draw calls per frame (95th pct) | 40 draws | <= 150 | PASS | high |
| gpu | Triangles per frame (95th pct) | 170,734 tris | <= 250,000 | PASS | high |
| gpu | Canvas pixels drawn each frame | 279,590 px | <= 322,224 | PASS | high |
| gpu | Shader programs alive | 6 programs | <= 60 | PASS | high |
| gpu | Time blocked on shader compile and link | 48 ms | <= 2,000 | PASS | low |
| gpu | Textures larger than the device limit | 0 textures | <= 0 | PASS | high |
| memory | JavaScript heap peak | 30.2 MB | <= 200 | PASS | high |
| memory | GPU memory estimate peak | 39.5 MB | <= 200 | PASS | medium |
| memory | Heap plus GPU estimate peak | 55.1 MB | <= 400 | PASS | medium |
| memory | Heap growth during steady play | 0.2 MB/min | <= 5 | PASS | high |
| load | Downloaded on a cold load | 0.5 MB | <= 20 | PASS | high |
| load | Requests on a cold load | 7 requests | <= 150 | PASS | high |
| load | Time to first WebGL draw | 12,363.8 ms | <= 20,000 | PASS | low |
| load | Time until frames are steady | - ms | <= 30,000 | N/A | low |

## Phases

| Phase | Seconds | Avg FPS | p50 ms | p95 ms | p99 ms | Hitches | Long tasks | Main thread busy | Draws p95 |
|---|---|---|---|---|---|---|---|---|---|
| load | 1.8 | 17.4 | 16.7 | 300 | 366.6 | 3 | 4 | 42.3% | 0 |
| loaded | 25.6 | 0.6 | 166.7 | 23,032.4 | 23,032.4 | 11 | 4 | 93% | 40 |
| play | 21.8 | 4.7 | 200 | 400 | 483.4 | 89 | 3 | 13.3% | 40 |
| steady | 20 | 5.1 | 200 | 383.3 | 383.3 | 86 | 0 | 9.9% | 40 |

Steady play, first third vs last third: p50 200 -> 183.4 ms, p95 383.3 -> 383.3 ms. Heap growth 0.2 MB/min, GPU estimate growth 0 MB/min.

## Load

- 0.5 MB in 7 requests (0 failed). Last byte at 1,924.5 ms.
- First byte 191 ms, first paint 1,712 ms, load event 1,074.8 ms, first WebGL draw 12,363.8 ms, steady frames from - ms.
- By type: Script 0.4 MB, Stylesheet 0.06 MB, Font 0.02 MB, Document 0 MB, Other 0 MB

Largest files:

- index-Dk-hiJCZ.js (Script): 0.4 MB
- css2 (Stylesheet): 0.06 MB
- o-0XIpIxzW5b-RxT-6A8jWAtCp-cUW1yO5Cb36v1vg.woff2 (Font): 0.01 MB
- o-0XIpIxzW5b-RxT-6A8jWAtCp-cGWtyO5Cb36v1vg.woff2 (Font): 0.01 MB
- index-BAiiyWGm.css (Stylesheet): 0 MB
- / (Document): 0 MB
- favicon.ico (Other): 0 MB

## GPU work (counted)

- Draw calls per frame: p50 40, p95 40, max 40
- Triangles per frame: p50 170,734, p95 170,734, max 170,734
- Canvas pixels: 279,590. Shader programs: 6 (7 links, 48 ms blocked, compile 0 ms).
- Textures: 26, largest 2,048 px, over the device limit: 0.
- Software GPU load on the cloud machine during play: 3.1 CPU cores (only useful to compare runs).

## Memory

- JavaScript heap peak 30.2 MB, GPU estimate peak 39.5 MB, together 55.1 MB.
- GPU estimate at the end: textures 38.1 MB, buffers 1.4 MB, renderbuffers 0 MB.
- Cloud process memory (not the device): renderer 509.1 MB, GPU process 299.7 MB.

## Scripts in slow frames during play

- o @ index-Dk-hiJCZ.js: 2347.3 ms over 161 slow frames (longest 468.8 ms)
- U @ index-Dk-hiJCZ.js: 30.8 ms over 3 slow frames (longest 19.1 ms)
- LO @ index-Dk-hiJCZ.js: 23.8 ms over 3 slow frames (longest 11.2 ms)
- x @ index-Dk-hiJCZ.js: 12.8 ms over 1 slow frames (longest 12.8 ms)
- PerformanceObserverCallback @ : 7.1 ms over 1 slow frames (longest 7.1 ms)
- DIV.onpointerdown @ index-Dk-hiJCZ.js: 5.9 ms over 1 slow frames (longest 5.9 ms)
- FrameRequestCallback @ : 5 ms over 1 slow frames (longest 5 ms)

## What this run cannot tell you

- It does not run on the real GPU. WebGL ran on SwiftShader, a software renderer on the cloud CPU. GPU limits, the renderer name and the screen are copied. GPU speed, drivers and heat are not.
- CPU slowdown makes the whole page slower by one factor. It does not copy the device's cores, caches or how the phone slows down when it gets hot.
- Memory numbers are what the page uses. The cloud machine does not run out of RAM like a device with 1 GB free, and Android may kill the tab sooner. Use --heap-cap-mb to find heap crashes.
- Battery drain, power and device temperature are not measured.
- To confirm, run the same page on the real device (Chrome remote debugging, or the FPS meter) and compare.
