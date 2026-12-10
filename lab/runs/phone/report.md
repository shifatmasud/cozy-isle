# Device run: Shifat's phone (Samsung Galaxy M02s, Adreno 506)

- **Page:** https://cozy-isle.vercel.app/?lab=1
- **When:** 2026-12-10T19:02:55.908Z
- **Screen:** 980 x 1869 CSS px at pixel ratio 1.75, mobile, touch
- **CPU:** 7.69x slower (calibrated). Checked under load: 7.9x.
- **Network:** 4g (9 Mbps down, 1.5 Mbps up, 170 ms), cold cache
- **GPU:** real renderer was "ANGLE (Google, Vulkan 1.3.0 (SwiftShader Device (Subzero) (0x0000C0DE)), SwiftShader driver)" (software, so frame times are rough). The page was told: "ANGLE (Qualcomm, Adreno (TM) 506, OpenGL ES 3.2 V@415.0 (GIT@7677c8b89e Id4b4c8da21 1589356105) (Date:05/13/20))".

## Scorecard: 16 pass, 7 fail, 1 not measured

Confidence says how much a number from this cloud browser holds on the real device. High = counted work, the same on any device. Low = timing on different hardware.

| Area | Check | Value | Target | Result | Confidence |
|---|---|---|---|---|---|
| smooth | Average FPS during play | 4.3 fps | >= 25 | FAIL | low |
| smooth | 95% of frames faster than | 366.7 ms | <= 50 | FAIL | low |
| smooth | 99% of frames faster than | 516.6 ms | <= 67 | FAIL | low |
| smooth | Frames slower than 40 ms | 98.9 % | <= 10 | FAIL | low |
| smooth | Frame-to-frame change (steadiness) | 54.4 ms | <= 8 | FAIL | low |
| smooth | Hitches over 100 ms per minute | 249.3 /min | <= 2 | FAIL | low |
| smooth | Slowdown from start to end of steady play | -0 % | <= 15 | PASS | low |
| cpu | Main thread busy during play | 7.9 % | <= 70 | PASS | medium |
| cpu | Longest main-thread task during play | 519 ms | <= 100 | FAIL | medium |
| cpu | Blocking time per minute during play | 654.5 ms/min | <= 1,000 | PASS | medium |
| gpu | Draw calls per frame (95th pct) | 40 draws | <= 150 | PASS | high |
| gpu | Triangles per frame (95th pct) | 170,734 tris | <= 250,000 | PASS | high |
| gpu | Canvas pixels drawn each frame | 279,590 px | <= 1,831,620 | PASS | high |
| gpu | Shader programs alive | 6 programs | <= 60 | PASS | high |
| gpu | Time blocked on shader compile and link | 394.4 ms | <= 2,000 | PASS | low |
| gpu | Textures larger than the device limit | 0 textures | <= 0 | PASS | high |
| memory | JavaScript heap peak | 38.6 MB | <= 200 | PASS | high |
| memory | GPU memory estimate peak | 39.5 MB | <= 200 | PASS | medium |
| memory | Heap plus GPU estimate peak | 78.1 MB | <= 400 | PASS | medium |
| memory | Heap growth during steady play | 0.2 MB/min | <= 5 | PASS | high |
| load | Downloaded on a cold load | 0.5 MB | <= 20 | PASS | high |
| load | Requests on a cold load | 7 requests | <= 150 | PASS | high |
| load | Time to first WebGL draw | 15,456.5 ms | <= 20,000 | PASS | low |
| load | Time until frames are steady | - ms | <= 30,000 | N/A | low |

## Phases

| Phase | Seconds | Avg FPS | p50 ms | p95 ms | p99 ms | Hitches | Long tasks | Main thread busy | Draws p95 |
|---|---|---|---|---|---|---|---|---|---|
| load | 2 | 13.9 | 16.7 | 449.9 | 449.9 | 3 | 4 | 37.9% | 0 |
| loaded | 28.4 | 0.4 | 266.7 | 23,899.1 | 23,899.1 | 11 | 3 | 93.1% | 40 |
| play | 22.8 | 4.1 | 233.4 | 350 | 800 | 90 | 1 | 10% | 40 |
| steady | 20 | 4.6 | 216.7 | 383.2 | 416.8 | 86 | 0 | 5.5% | 40 |

Steady play, first third vs last third: p50 216.7 -> 216.6 ms, p95 383.2 -> 250 ms. Heap growth 0.2 MB/min, GPU estimate growth 0 MB/min.

## Load

- 0.5 MB in 7 requests (0 failed). Last byte at 2,151.5 ms.
- First byte 191.4 ms, first paint 1,944 ms, load event 1,170.8 ms, first WebGL draw 15,456.5 ms, steady frames from - ms.
- By type: Script 0.4 MB, Stylesheet 0.06 MB, Font 0.02 MB, Document 0 MB, Other 0 MB

Largest files:

- index-Dk-hiJCZ.js (Script): 0.4 MB
- css2 (Stylesheet): 0.06 MB
- o-0XIpIxzW5b-RxT-6A8jWAtCp-cGWtyO5Cb36v1vg.woff2 (Font): 0.01 MB
- o-0XIpIxzW5b-RxT-6A8jWAtCp-cUW1yO5Cb36v1vg.woff2 (Font): 0.01 MB
- index-BAiiyWGm.css (Stylesheet): 0 MB
- / (Document): 0 MB
- favicon.ico (Other): 0 MB

## GPU work (counted)

- Draw calls per frame: p50 40, p95 40, max 40
- Triangles per frame: p50 170,734, p95 170,734, max 170,734
- Canvas pixels: 279,590. Shader programs: 6 (7 links, 394.4 ms blocked, compile 0 ms).
- Textures: 26, largest 2,048 px, over the device limit: 0.
- Software GPU load on the cloud machine during play: 3.1 CPU cores (only useful to compare runs).

## Memory

- JavaScript heap peak 38.6 MB, GPU estimate peak 39.5 MB, together 78.1 MB.
- GPU estimate at the end: textures 38.1 MB, buffers 1.4 MB, renderbuffers 0 MB.
- Cloud process memory (not the device): renderer 509.9 MB, GPU process 333 MB.

## Scripts in slow frames during play

- o @ index-Dk-hiJCZ.js: 1767 ms over 148 slow frames (longest 516.4 ms)
- U @ index-Dk-hiJCZ.js: 23.9 ms over 2 slow frames (longest 14.2 ms)
- x @ index-Dk-hiJCZ.js: 14.5 ms over 1 slow frames (longest 14.5 ms)
- LO @ index-Dk-hiJCZ.js: 9.6 ms over 1 slow frames (longest 9.6 ms)

## What this run cannot tell you

- It does not run on the real GPU. WebGL ran on SwiftShader, a software renderer on the cloud CPU. GPU limits, the renderer name and the screen are copied. GPU speed, drivers and heat are not.
- CPU slowdown makes the whole page slower by one factor. It does not copy the device's cores, caches or how the phone slows down when it gets hot.
- Memory numbers are what the page uses. The cloud machine does not run out of RAM like a device with 1 GB free, and Android may kill the tab sooner. Use --heap-cap-mb to find heap crashes.
- Battery drain, power and device temperature are not measured.
- To confirm, run the same page on the real device (Chrome remote debugging, or the FPS meter) and compare.
