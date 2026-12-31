# Device run: Shifat's laptop (Intel UHD Graphics 600, 3 GB RAM)

- **Page:** https://cozy-isle.vercel.app/?lab=1
- **When:** 2026-12-31T08:23:01.897Z
- **Screen:** 1304 x 636 CSS px at pixel ratio 1
- **CPU:** 8.67x slower (calibrated). Checked under load: 8.7x.
- **Network:** wifi (20 Mbps down, 10 Mbps up, 40 ms), cold cache
- **GPU:** real renderer was "ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (Subzero) (0x0000C0DE)), SwiftShader driver)" (software, so frame times are rough). The page was told: "ANGLE (Intel, Intel(R) UHD Graphics 600 (0x00003185) Direct3D11 vs_5_0 ps_5_0, D3D11)".

## Scorecard: 16 pass, 7 fail, 1 not measured

Confidence says how much a number from this cloud browser holds on the real device. High = counted work, the same on any device. Low = timing on different hardware.

| Area | Check | Value | Target | Result | Confidence |
|---|---|---|---|---|---|
| smooth | Average FPS during play | 3.1 fps | >= 30 | FAIL | low |
| smooth | 95% of frames faster than | 616.7 ms | <= 40 | FAIL | low |
| smooth | 99% of frames faster than | 633.3 ms | <= 50 | FAIL | low |
| smooth | Frames slower than 33.3 ms | 94.2 % | <= 10 | FAIL | low |
| smooth | Frame-to-frame change (steadiness) | 133.8 ms | <= 6 | FAIL | low |
| smooth | Hitches over 100 ms per minute | 166.5 /min | <= 2 | FAIL | low |
| smooth | Slowdown from start to end of steady play | 0 % | <= 15 | PASS | low |
| cpu | Main thread busy during play | 6.8 % | <= 70 | PASS | medium |
| cpu | Longest main-thread task during play | 53 ms | <= 100 | PASS | medium |
| cpu | Blocking time per minute during play | 5.4 ms/min | <= 1,000 | PASS | medium |
| gpu | Draw calls per frame (95th pct) | 40 draws | <= 250 | PASS | high |
| gpu | Triangles per frame (95th pct) | 339,228 tris | <= 500,000 | PASS | high |
| gpu | Canvas pixels drawn each frame | 702,000 px | <= 853,750 | PASS | high |
| gpu | Shader programs alive | 6 programs | <= 80 | PASS | high |
| gpu | Time blocked on shader compile and link | 120.9 ms | <= 1,500 | PASS | low |
| gpu | Textures larger than the device limit | 0 textures | <= 0 | PASS | high |
| memory | JavaScript heap peak | 37.8 MB | <= 200 | PASS | high |
| memory | GPU memory estimate peak | 40.6 MB | <= 200 | PASS | medium |
| memory | Heap plus GPU estimate peak | 78.4 MB | <= 400 | PASS | medium |
| memory | Heap growth during steady play | 0.7 MB/min | <= 5 | PASS | high |
| load | Downloaded on a cold load | 0.5 MB | <= 20 | PASS | high |
| load | Requests on a cold load | 7 requests | <= 150 | PASS | high |
| load | Time to first WebGL draw | 11,284 ms | <= 10,000 | FAIL | low |
| load | Time until frames are steady | - ms | <= 20,000 | N/A | low |

## Phases

| Phase | Seconds | Avg FPS | p50 ms | p95 ms | p99 ms | Hitches | Long tasks | Main thread busy | Draws p95 |
|---|---|---|---|---|---|---|---|---|---|
| load | 0.8 | 17.4 | 16.7 | 233.3 | 233.3 | 2 | 4 | - | 0 |
| loaded | 23.3 | 0.5 | 333.4 | 19,265.9 | 19,265.9 | 12 | 3 | 87.5% | 40 |
| play | 13.1 | 3 | 333.3 | 583.3 | 633.2 | 37 | 1 | 9.1% | 40 |
| steady | 20 | 3.1 | 316.7 | 616.7 | 633.4 | 53 | 0 | 4.9% | 40 |

Steady play, first third vs last third: p50 316.6 -> 316.7 ms, p95 616.7 -> 633.4 ms. Heap growth 0.7 MB/min, GPU estimate growth 0 MB/min.

## Load

- 0.5 MB in 7 requests (0 failed). Last byte at 873.8 ms.
- First byte 72.9 ms, first paint 980 ms, load event 514.5 ms, first WebGL draw 11,284 ms, steady frames from - ms.
- By type: Script 0.4 MB, Stylesheet 0.06 MB, Font 0.02 MB, Document 0 MB, Other 0 MB

Largest files:

- index-Dk-hiJCZ.js (Script): 0.4 MB
- css2 (Stylesheet): 0.06 MB
- o-0XIpIxzW5b-RxT-6A8jWAtCp-cUW1yO5Cb.woff2 (Font): 0.01 MB
- o-0XIpIxzW5b-RxT-6A8jWAtCp-cGWtyO5Cb.woff2 (Font): 0.01 MB
- index-BAiiyWGm.css (Stylesheet): 0 MB
- / (Document): 0 MB
- favicon.ico (Other): 0 MB

## GPU work (counted)

- Draw calls per frame: p50 40, p95 40, max 40
- Triangles per frame: p50 339,228, p95 339,228, max 339,228
- Canvas pixels: 702,000. Shader programs: 6 (7 links, 120.9 ms blocked, compile 1.1 ms).
- Textures: 26, largest 2,048 px, over the device limit: 0.
- Software GPU load on the cloud machine during play: 3.1 CPU cores (only useful to compare runs).

## Memory

- JavaScript heap peak 37.8 MB, GPU estimate peak 40.6 MB, together 78.4 MB.
- GPU estimate at the end: textures 38.1 MB, buffers 2.5 MB, renderbuffers 0 MB.
- Cloud process memory (not the device): renderer 538.2 MB, GPU process 336.9 MB.

## Scripts in slow frames during play

- o @ index-Dk-hiJCZ.js: 782.2 ms over 82 slow frames (longest 28.1 ms)
- U @ index-Dk-hiJCZ.js: 49 ms over 2 slow frames (longest 42.3 ms)
- x @ index-Dk-hiJCZ.js: 11.4 ms over 1 slow frames (longest 11.4 ms)
- TimerHandler:setInterval @ index-Dk-hiJCZ.js: 10.1 ms over 1 slow frames (longest 10.1 ms)
- FrameRequestCallback @ : 6.6 ms over 1 slow frames (longest 6.6 ms)

## What this run cannot tell you

- It does not run on the real GPU. WebGL ran on SwiftShader, a software renderer on the cloud CPU. GPU limits, the renderer name and the screen are copied. GPU speed, drivers and heat are not.
- CPU slowdown makes the whole page slower by one factor. It does not copy the device's cores, caches or how the phone slows down when it gets hot.
- Memory numbers are what the page uses. The cloud machine does not run out of RAM like a device with 1 GB free, and Android may kill the tab sooner. Use --heap-cap-mb to find heap crashes.
- Battery drain, power and device temperature are not measured.
- To confirm, run the same page on the real device (Chrome remote debugging, or the FPS meter) and compare.
