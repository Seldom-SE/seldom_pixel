# seldom_pixel Goals

Last updated: 2025-12-22

## Product Goals

- Make frame generation a standalone, composable concern.
- Keep animation optional and fully controllable (manual or math-driven).
- Support pixel-perfect picking against the current frame.
- Support composite sprites composed from multiple frame parts (baked, runtime, or entity-based).

## Design Goals

- Separate data (frames) from behavior (animation) cleanly.
- Keep rendering predictable: drawables consume a "current frame" view.
- Preserve headless capability and maintain palette-indexed assets.

## Non-Goals (for now)

- A fully GPU-only rendering path.
- Overhauling the public API in a breaking way.
- Removing the existing rectangle-based picking.

## Open Questions

- Should pixel-perfect picking use raw frame data, post-filter data, or both?
- How should frame selection be expressed: component, resource, or trait object?
- What is the simplest public API that still allows manual control?
