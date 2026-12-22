# Device run: Shifat's phone (Samsung Galaxy M02s, Adreno 506)

- **Page:** https://cozy-isle.vercel.app/?lab=1
- **When:** 2026-12-22T18:08:43.004Z
- **Screen:** 411 x 784 CSS px at pixel ratio 1.75, mobile, touch
- **CPU:** 9.69x slower (calibrated). Checked under load: 10.6x.
- **Network:** 4g (9 Mbps down, 1.5 Mbps up, 170 ms), cold cache
- **GPU:** real renderer was "ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (Subzero) (0x0000C0DE)), SwiftShader driver)" (software, so frame times are rough). The page was told: "ANGLE (Qualcomm, Adreno (TM) 506, OpenGL ES 3.2 V@415.0 (GIT@7677c8b89e Id4b4c8da21 1589356105) (Date:05/13/20))".

## Scorecard: 16 pass, 7 fail, 1 not measured

Confidence says how much a number from this cloud browser holds on the real device. High = counted work, the same on any device. Low = timing on different hardware.

| Area | Check | Value | Target | Result | Confidence |
|---|---|---|---|---|---|
| smooth | Average FPS during play | 6.9 fps | >= 25 | FAIL | low |
| smooth | 95% of frames faster than | 283.3 ms | <= 50 | FAIL | low |
| smooth | 99% of frames faster than | 350 ms | <= 67 | FAIL | low |
| smooth | Frames slower than 40 ms | 92.2 % | <= 10 | FAIL | low |
| smooth | Frame-to-frame change (steadiness) | 78.2 ms | <= 8 | FAIL | low |
| smooth | Hitches over 100 ms per minute | 330.4 /min | <= 2 | FAIL | low |
| smooth | Slowdown from start to end of steady play | 0 % | <= 15 | PASS | low |
| cpu | Main thread busy during play | 13.5 % | <= 70 | PASS | medium |
| cpu | Longest main-thread task during play | 391 ms | <= 100 | FAIL | medium |
| cpu | Blocking time per minute during play | 579.8 ms/min | <= 1,000 | PASS | medium |
| gpu | Draw calls per frame (95th pct) | 40 draws | <= 150 | PASS | high |
| gpu | Triangles per frame (95th pct) | 170,734 tris | <= 250,000 | PASS | high |
| gpu | Canvas pixels drawn each frame | 279,590 px | <= 322,224 | PASS | high |
| gpu | Shader programs alive | 6 programs | <= 60 | PASS | high |
| gpu | Time blocked on shader compile and link | 58 ms | <= 2,000 | PASS | low |
| gpu | Textures larger than the device limit | 0 textures | <= 0 | PASS | high |
| memory | JavaScript heap peak | 30.6 MB | <= 200 | PASS | high |
| memory | GPU memory estimate peak | 39.5 MB | <= 200 | PASS | medium |
| memory | Heap plus GPU estimate peak | 56.1 MB | <= 400 | PASS | medium |
| memory | Heap growth during steady play | 0 MB/min | <= 5 | PASS | high |
| load | Downloaded on a cold load | 0.5 MB | <= 20 | PASS | high |
| load | Requests on a cold load | 7 requests | <= 150 | PASS | high |
| load | Time to first WebGL draw | 7,987.6 ms | <= 20,000 | PASS | low |
| load | Time until frames are steady | - ms | <= 30,000 | N/A | low |

## Phases

| Phase | Seconds | Avg FPS | p50 ms | p95 ms | p99 ms | Hitches | Long tasks | Main thread busy | Draws p95 |
|---|---|---|---|---|---|---|---|---|---|
| load | 1.7 | 18.8 | 16.7 | 283.4 | 316.6 | 3 | 4 | 38.5% | 0 |
| loaded | 18.2 | 0.8 | 149.9 | 16,066.1 | 16,066.1 | 10 | 4 | 94.9% | 40 |
| play | 18.3 | 6.5 | 150 | 300 | 399.9 | 98 | 3 | 16.2% | 40 |
| steady | 20 | 7.3 | 133.3 | 266.7 | 283.3 | 111 | 0 | 10.8% | 40 |

Steady play, first third vs last third: p50 133.3 -> 133.3 ms, p95 266.7 -> 266.7 ms. Heap growth 0 MB/min, GPU estimate growth 0 MB/min.

## Load

- 0.5 MB in 7 requests (0 failed). Last byte at 1,853.1 ms.
- First byte 226.9 ms, first paint 1,632 ms, load event 1,071.7 ms, first WebGL draw 7,987.6 ms, steady frames from - ms.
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
- Canvas pixels: 279,590. Shader programs: 6 (7 links, 58 ms blocked, compile 2.2 ms).
- Textures: 26, largest 2,048 px, over the device limit: 0.
- Software GPU load on the cloud machine during play: 3 CPU cores (only useful to compare runs).

## Memory

- JavaScript heap peak 30.6 MB, GPU estimate peak 39.5 MB, together 56.1 MB.
- GPU estimate at the end: textures 38.1 MB, buffers 1.4 MB, renderbuffers 0 MB.
- Cloud process memory (not the device): renderer 508.5 MB, GPU process 306.6 MB.

## Scripts in slow frames during play

- o @ index-Dk-hiJCZ.js: 2596.5 ms over 211 slow frames (longest 385 ms)
- FrameRequestCallback @ : 42.4 ms over 3 slow frames (longest 19.1 ms)
- LO @ index-Dk-hiJCZ.js: 30.2 ms over 3 slow frames (longest 10.2 ms)
- U @ index-Dk-hiJCZ.js: 27.8 ms over 2 slow frames (longest 21.6 ms)
- a @ index-Dk-hiJCZ.js: 9.7 ms over 1 slow frames (longest 9.7 ms)
- x @ index-Dk-hiJCZ.js: 9.4 ms over 1 slow frames (longest 9.4 ms)
- PerformanceObserverCallback @ : 8 ms over 1 slow frames (longest 8 ms)
- DIV.onpointermove @ index-Dk-hiJCZ.js: 5.2 ms over 1 slow frames (longest 5.2 ms)

## What this run cannot tell you

- It does not run on the real GPU. WebGL ran on SwiftShader, a software renderer on the cloud CPU. GPU limits, the renderer name and the screen are copied. GPU speed, drivers and heat are not.
- CPU slowdown makes the whole page slower by one factor. It does not copy the device's cores, caches or how the phone slows down when it gets hot.
- Memory numbers are what the page uses. The cloud machine does not run out of RAM like a device with 1 GB free, and Android may kill the tab sooner. Use --heap-cap-mb to find heap crashes.
- Battery drain, power and device temperature are not measured.
- To confirm, run the same page on the real device (Chrome remote debugging, or the FPS meter) and compare.
