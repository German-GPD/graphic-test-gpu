# GPD GPU Benchmark

A browser-based, real-time GPU stress test built with HTML, CSS, JavaScript and WebGL 2.0.

## Run

Open [index.html](./index.html) in a browser with WebGL 2.0 support, or publish the repository with GitHub Pages.

## Controls

The only workload control is a 10-step difficulty slider. Higher levels increase the number of animated 3D instances rendered every frame. Start and stop the benchmark with the controls.

## Live metrics

- **FPS** — frames presented per second, measured with `requestAnimationFrame`.
- **Frame time** — time between rendered frames.
- **GPU time** — GPU execution time measured with `EXT_disjoint_timer_query_webgl2`, when supported.
- **GPU load estimate** — GPU execution time relative to the measured frame interval. This is an estimate, not a hardware utilization sensor reading.
- **Instances / triangles** — current scene workload.

Browsers do not expose a universal API for reading the GPU's actual utilization percentage or temperature. If timer queries are unavailable, GPU time and the load estimate are shown as unavailable rather than fabricated.

## Safety

The benchmark runs continuously until stopped. High levels can cause low frame rates, increased power consumption and heat. Stop the test if the system becomes unstable or temperatures are concerning. The page automatically pauses when the browser tab is hidden.

## Tech

- WebGL 2.0
- Instanced geometry
- GLSL ES 3.00 shaders
- Optional GPU timer queries

No build step or external dependencies are required.
