# Gazebo rendering pipeline — interactive docs

Two self-contained, static HTML pages that illustrate how Gazebo
(`gz-sim → gz-sensors → gz-rendering → ogre-next`) turns SDF assets into
on-screen pixels and published sensor data.

- **`gz_rendering_pipeline.html`** — the whole pipeline as a clickable layered
  map (GUI render path vs sensor path) plus a scroll narrative, with three
  optimization callouts (worker-threads → 0, off-thread publish, readback dedup).
- **`gz_readback_dedup.html`** — a deep dive on optimization #3: removing the
  duplicate GPU→CPU image copy with a persistent-ticket readback. Real
  before/after code with `file:line` pointers, the invariants, the backend
  layer, and measured results.

Every box cites a real file and line in the open-source
[`gz-rendering`](https://github.com/gazebosim/gz-rendering) /
[`ogre-next`](https://github.com/OGRECave/ogre-next) sources. The benchmarks
ran the ogre2 **OpenGL (GL3Plus)** backend — gz-rendering's default; Vulkan is
the opt-in alternative.

## Viewing

No build step and no local assets (fonts load from Google Fonts over HTTPS) —
open any of the `.html` files directly in a browser, or visit the hosted site.

## Hosting (GitHub Pages)

`.nojekyll` is included so the files are served verbatim. The bare site URL
redirects to the pipeline map via `index.html`.
