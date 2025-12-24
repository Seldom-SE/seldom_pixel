# `seldom_pixel` Architecture Review & Implementation Plan

_Last updated: 2025-12-23_

This document captures an architectural review of `seldom_pixel` plus a concrete implementation plan, prioritizing easy, high-value improvements.

---

## 1. High-Level Intent

- Bevy plugin for limited-palette 2D pixel art games.
- Renders into a logical pixel buffer (`ScreenSize`) using 8-bit palette indices, then uploads as an `R8Uint` texture.
- A WGSL shader (`src/screen.wgsl`) maps indices to RGB via a uniform palette.
- Features:
  - Sprites (`sprite.rs`)
  - Tilemaps (`map.rs`)
  - Text / typefaces (`text.rs`)
  - Filters (`filter.rs`)
  - UI layout (`ui.rs`)
  - Particles (`particle.rs`, feature-gated)
  - Lines (`line.rs`, feature-gated)
  - Cursor and camera (`cursor.rs`, `camera.rs`)

`PxLayer` (user type, usually via `#[px_layer]`) drives z-ordering and layer semantics across rendering, filters, and picking.

---

## 2. Project Direction (2025-12)

These are the goals driving the next architectural changes and should guide refactors.

1. **Decouple frame generation from sprites.**
   - Frames should be produced by a separate, composable module.
   - Sprites should consume frames, not embed animation logic.
2. **Make animation optional and fully controllable.**
   - Animation should be an opt-in system that can be replaced or driven externally.
   - Users should be able to control frame selection directly (e.g., manual index changes or linear-algebra time mapping).
3. **Enable pixel-perfect picking at the current frame.**
   - Picking must be able to test mouse hits against the actual rendered pixel of the current frame, not just a rectangle.
   - The architecture should remain open to supporting future masking or per-pixel collision logic.
4. **Support composite sprites formed from multiple frame parts.**
   - Users should be able to assemble sprites from multiple pieces (equipment, layers, effects).
   - Composition should work as baked assets, runtime composition, or entity-based assembly.
   - Frame selection should be driven by a single master frame with per-part bindings.

---

## 3. Key Architectural Decisions

### 3.1 Plugin composition

- `PxPlugin<L>` (`src/lib.rs`) wires together:
- `animation`, `blink`, `camera`, `cursor`, `palette`, `picking`, `position`,
  `screen`, `filter`, `line`, `map`, `rect`, `sprite`, `text`, `ui`.
- Each module exposes a `plug` function; they are domain-focused but tightly integrated.

### 3.2 Headed vs headless

- `headed` feature gates window, render graph, picking, and input integration.
- Core components / resources exist without `headed`, so logic can run headless.

### 3.3 CPU-side renderer

- `src/screen.rs`’s `PxRenderNode<L>`:
  - Queries render-world ECS for maps, tiles, sprites, texts, rects, lines, filters.
  - Groups them by layer into a `BTreeMap<L, LayerContents>`.
  - Draws each layer into a CPU `PxImage` (palette indices) and then uploads that to a GPU `R8Uint` texture.
  - A full-screen quad (`screen.wgsl`) turns indices into colors via a 256-entry palette uniform.

### 3.4 Palette-centric asset pipeline

- `Palette` asset (`palette.rs`) describes the allowed colors; top-left pixel is background, colors are packed from the rest of the image.
- A global static palette (`ASSET_PALETTE`) is initialized once at startup.
- Asset loaders for sprites (`sprite.rs`), tilesets (`map.rs`), filters (`filter.rs`), typefaces (`text.rs`) call `asset_palette().await` and convert RGBA textures into `PxImage` palette indices at load time.

### 3.5 Animation abstraction

- `Frames` trait (`animation.rs`) describes “things with frames backed by a `PxImage`”.
- `AnimatedAssetComponent` ties ECS components to assets and exposes `max_frame_count`.
- `PxAnimation`, `PxFrameSelector`, `PxFrameTransition`:
  - Control which frame is used (by index or normalized progress).
  - Optional ordered dithering to blend between frames.
- `draw_frame` and `draw_spatial` centralize “draw this animated asset into a `PxImageSliceMut` at a position/anchor/canvas, with filters”.
- Today, animation is effectively embedded in sprites via these traits and component bindings, which makes it harder to compose or override animation behavior from outside.

### 3.6 World vs camera space

- `PxCanvas` (`camera.rs`) distinguishes:
  - `World`: positions relative to world, offset by `PxCamera`.
  - `Camera`: positions relative to the camera (HUD/UI).
- `draw_spatial` applies `PxCamera` for world objects and keeps camera-space sprites fixed.

### 3.7 UI as layout over pixel primitives

- `ui.rs` defines layout structures:
  - Containers: `PxRow`, `PxGrid`, `PxStack`, `PxScroll`.
  - Decoration: `PxMinSize`, `PxMargin`.
  - Root marker: `PxUiRoot`.
- `calc_min_size` and `layout_inner` compute per-frame layout in pixel space against `Screen::computed_size`.
- UI is built from the same primitives as the renderer: `PxRect`, `PxText`, `PxSprite`, `PxFilterLayers<L>`.

### 3.8 Filters as palette-to-palette maps

- `PxFilterAsset` wraps a `PxImage` mapping `[palette_index, frame] -> palette_index`.
- `PxFilter` attaches a filter to a single entity.
- `PxFilterLayers<L>` lets a filter apply to:
  - A single layer (`Single { layer, clip }`)
  - A range of layers (`Range(RangeInclusive<L>)`)
  - A list of layers (`Many(Vec<L>)`)
- `clip` vs `over` distinguishes “pre-layer only entity pixels” vs “post-layer including background”.

### 3.9 Picking integration

- `picking.rs` integrates with `bevy_picking`:
  - Uses `PxRect` + `PxFilterLayers<L>` as hit regions.
  - Computes per-layer depths with a `BTreeMap` rather than a fixed z.
- Current picking is rectangle-based and does not inspect actual sprite pixels or current animation frames.

---

## 4. Potential Problems / Code Smells

### 4.1 `init_screen` never marks itself initialized

**Location:** `src/screen.rs`

```rust
fn init_screen(
    mut initialized: Local<bool>,
    // ...
) {
    if *initialized {
        return;
    }

    let Some(palette) = palettes.get(&**palette) else {
        return;
    };

    // set screen.palette ...

    *initialized = false;
}
```

- `initialized` starts as `false`; once a palette is present, this system keeps running every frame.
- Intended behavior appears to be “run once on successful palette load”, but we never set it to `true`.
- Results: unnecessary palette copy per frame and redundant overlap with `update_screen_palette`.

### 4.2 `PxImage::trim_right` can shrink width to zero

**Location:** `src/image.rs`

- `trim_right` trims trailing all-zero columns by:
  - Testing the last column for zero.
  - Removing it from each row.
  - Decrementing `self.width`.
- If the entire image is all zero, `self.width` can reach `0` while the loop still calls `self.height()` (`len / width`), causing division by zero.
- Likely only triggered by fully transparent/misconfigured assets, but still a correctness bug.

### 4.3 Palette size > 255 not enforced

**Location:** `src/palette.rs` (`Palette::new`)

- Assumes “up to 255 colors” (index 0 is special, rest are color entries).
- `indices` map uses `i as u8` for color index, without checking how many colors are in the palette.
- More than 255 colors overflows silently and wraps indices modulo 256 → very confusing visual results.

### 4.4 `Palette::new` uses `unwrap` inside loader

**Location:** `src/palette.rs`

- `image.convert(TextureFormat::Rgba8UnormSrgb).unwrap()` will panic if conversion fails.
- The loader already returns `Result<Palette, _>`; this should be reported as an error instead.

### 4.5 Global static `ASSET_PALETTE`

**Location:** `src/palette.rs`

- Uses `static mut ASSET_PALETTE`, `AtomicBool`, and `Event` to coordinate palette initialization.
- The current code is carefully guarded, but the pattern:
  - Is non-idiomatic in Bevy (compared to resource-based approaches).
  - Is easy to get wrong if extended (unsafe invariants).

### 4.6 `PxImageSliceMut::for_each_mut` allocates on every call

**Location:** `src/image.rs`

```rust
self.image.iter_mut().enumerate().collect::<Vec<_>>()[..]
    .iter_mut()
    .for_each(|(i, row)| {
        row.iter_mut().enumerate().collect::<Vec<_>>()[..]
            .iter_mut()
            .for_each(|(j, pixel)| {
                f(slice_idx, image_idx, pixel);
            });
    });
```

- Each call allocates:
  - A `Vec` of rows with their indices.
  - For each row, another `Vec` of columns and pixels.
- This is a hot path used to draw sprites, tilemaps, text, filters, etc. The allocations are unnecessary and expensive.

### 4.7 `PxRect` and `PxLine` draw over entire images

**Locations:** `src/rect.rs`, `src/line.rs`

- `PxRect`’s `draw` loops over `0..image.image_width()` × `0..image.image_height()`, then checks `contains_pixel` and `invert` to decide whether to apply the filter.
- `PxLine`:
  - Builds a `HashSet<IVec2>` of all Bresenham positions.
  - Loops over the entire image, checking membership.
- These approaches scale poorly with screen size and number of rects/lines.

### 4.8 Minor API / ergonomics issues

- `update_screen_palette` takes two `PaletteHandle` resources (`palette_handle`, `palette`) and uses them differently: confusing naming.
- `update_key_fields` (`ui.rs`) uses a slightly odd pattern to pick a key event; not wrong, but non-obvious.
- `PxTiles::pos` depends on `tile_poses` map, which can retain stale entries if tiles are despawned directly.

---

## 5. Easy Wins: Correctness & Performance

These are low-risk, localized changes that are good starting points.

### 5.1 Fix `init_screen` initialization logic

**Change:**

- In `init_screen`, set `*initialized = true` after successfully updating `screen.palette`.
- Keep `update_screen_palette` as the mechanism for responding to palette changes.

**Benefits:**

- Avoids unnecessary palette copying every frame.
- Clarifies the intended “run once on initialization” semantics.

---

### 5.2 Harden `PxImage::trim_right`

**Change:**

- Add guards to ensure:
  - If `self.image.is_empty()` or `self.width == 0`, return immediately.
  - If trimming would make `self.width` become `0`, stop trimming.
- Optionally add a small unit test (once a test harness exists) for:
  - Fully transparent images.
  - Images with a non-empty last column.

**Benefits:**

- Eliminates a potential division-by-zero crash on malformed assets.
- Makes trimming behavior explicit and safe.

---

### 5.3 Enforce palette size limit and avoid `unwrap`

**Changes:**

1. In `Palette::new`:
   - Replace `.convert(...).unwrap()` with an error mapping, e.g.:

     ```rust
     let image = image
         .convert(TextureFormat::Rgba8UnormSrgb)
         .ok_or("could not convert palette image to Rgba8UnormSrgb")?;
     ```

2. After building `colors`, enforce `colors.len() <= 256`:
   - If exceeded, return an error like `"palette contains more than 255 colors (max 255)"`.

**Benefits:**

- Avoids panics in the asset loader.
- Gives clear feedback when a palette image is misconfigured.

---

### 5.4 Implement `PxImageSliceMut::for_each_mut` without allocations

**Change (conceptual):**

- Re-implement `for_each_mut` as:
  - Precompute:
    - `row_min`, `row_max` from `slice.min.y` / `slice.max.y`.
    - `col_min`, `col_max` from `slice.min.x` / `slice.max.x`.
  - Nested loops:

    ```rust
    let slice_width = self.slice.width();
    for (row_index, row) in self.image[row_min..row_max].iter_mut().enumerate() {
        let y = row_index + row_min;
        for x in col_min..col_max {
            let slice_i =
                (y - self.slice.min.y) * slice_width + (x - self.slice.min.x);
            let image_i = y * self.width + x;
            let pixel = &mut row[x];
            f(slice_i as usize, image_i as usize, pixel);
        }
    }
    ```

- No `Vec` allocations; everything is index arithmetic.

**Benefits:**

- Removes per-call allocations from hot paths.
- Likely a noticeable improvement at higher resolutions or entity counts.

---

### 5.5 Restrict `PxRect` and `PxLine` drawing to affected regions

**Rect (`PxRect` in `src/rect.rs`):**

- Compute rect bounds in image space once (using the existing position/anchor and slice offsets).
- Intersect the rect with slice bounds, and iterate only over that intersection, applying filter to image pixels inside / outside as per `invert`.

**Line (`PxLine` in `src/line.rs`):**

- Instead of:
  - Building a `HashSet` of all Bresenham points, then
  - Scanning the full image,
- Use only the Bresenham output:
  - For each point, map to image coordinates.
  - Check whether it lies in the slice; if so, apply filter to that pixel.
  - For `invert`, you may still need some complementary logic, but you can avoid scanning the entire image.

**Benefits:**

- Complexity becomes proportional to object size, not full screen size.
- Particularly important for larger logical screens or many UI elements.

---

## 6. Baseline Architectural Improvements

These are more structural and can be tackled after (or alongside) the easy wins.

### 6.1 Modularize `screen.rs` and `ui.rs`

**Goal:** Reduce file size and clarify responsibilities.

**Directions:**

- `screen`:
  - `screen/pipeline.rs` – render graph, `PxPipeline`, `PxUniform`, `PxUniformBuffer`, node registration.
  - `screen/node.rs` – `PxRenderNode`, queries, layer aggregation.
  - `screen/draw.rs` – per-type drawing (maps, sprites, text, rects, lines, filters, cursor).
- `ui`:
  - `ui/layout.rs` – `calc_min_size`, `layout_inner`, `layout`.
  - `ui/input.rs` – `PxKeyField`, `PxTextField`, and their update systems.
  - `ui/widgets.rs` – `PxRow`, `PxGrid`, `PxStack`, `PxScroll`, etc.

**Benefits:**

- Easier navigation and reasoning.
- Clearer extension points for new drawables and UI patterns.

---

### 6.2 Clarify palette lifecycle and ownership

**Goal:** Reduce reliance on globals and make palette use explicit.

**Potential future refactor:**

- Store “asset palette” as a normal resource and/or asset, referenced by handle.
- Pass palette information into loaders via settings or context rather than `asset_palette()` global.
- Keep `Screen::palette` as the runtime palette used by the shader, with `update_screen_palette` as the only mutator.

**Benefits:**

- Safer and easier to test.
- Opens the door for multiple palettes, palette blending, etc.

---

### 6.3 Sharpen layering / filtering semantics

**Goal:** Make it easier to understand and reuse `PxFilterLayers<L>`.

**Ideas:**

- Provide helper constructors for common patterns:
  - “Filter exactly this layer, clipped”.
  - “Overlay filter over these layers, including background”.
  - “Filter all layers in a UI group”.
- Consider separating “visual filter layers” from “picking layers” if they diverge further.

**Benefits:**

- Reduces boilerplate and potential mistakes in specifying layer ranges.
- Makes behavior more discoverable.

---

## 7. Longer-Term Performance Directions

### 7.1 Reuse CPU and GPU buffers

**Idea:**

- Introduce a `PxRenderBuffer` resource containing:
  - CPU `PxImage` backing storage sized to `Screen::computed_size`.
  - GPU `Texture` reused across frames.
- On screen resize:
  - Reallocate both buffers.
- In `PxRenderNode`:
  - Clear the existing buffer each frame.
  - Upload new data into the existing texture (no `create_texture` per frame).

**Benefit:**

- Less allocation / texture churn at high frame rates.

### 7.2 Explore GPU-centric palette rendering

**Idea:**

- Keep assets palette-indexed but:
  - Upload sprites/tiles/typefaces as `R8Uint` textures.
  - Draw them directly into a render target using instancing / batching, with palette lookup and filters in shaders.
- Use CPU compositing only when necessary (advanced spatial filters, special effects).

**Benefit:**

- Better scalability for large scenes and resolutions.
- Retains palette-driven art style while leveraging GPU strengths.

---

## 8. Directional Architecture Changes (Aligned with Project Goals)

These changes align directly with the 2025-12 project goals and should be considered alongside the existing roadmap.

### 8.1 Frame generation as a standalone module

**Idea:**

- Introduce a small set of reusable components and traits:
  - `PxFrameSource` (asset or runtime source of frames).
  - `PxFrameView` (current frame index + optional metadata like size or anchor).
  - `PxFrameControl` (explicit or computed frame selection).
- Sprites and other drawables should depend only on `PxFrameView`, not on animation traits.

**Benefit:**

- Frames become composable; animation logic can be swapped or driven externally.

### 8.2 Animation as a separate, optional system

**Idea:**

- Move animation into a module that updates `PxFrameControl` based on:
  - Manual steps (events, state machines).
  - Time-based functions (linear mapping, easing, or custom math).
  - Deterministic stepping (fixed tick rate independent of frame rate).
- The animation system should not be required for rendering.

**Benefit:**

- Users gain precise control of frame progression and can opt out entirely.

### 8.3 Pixel-perfect picking for current frame

**Idea:**

- Extend picking to support:
  - A `PxHitMask` source (derived from the current `PxFrameView`).
  - Querying a pixel at cursor position to test transparency or a specific index.
- Keep the existing rectangle picking for coarse/fast checks, but allow pixel-perfect refinement when needed.

**Benefit:**

- Enables precise mouse interaction and future collision logic based on pixels.

---

### 8.4 Composite sprites from multiple frame parts

**Idea:**

- Treat composite sprites as another `Frames + Spatial` source.
- Introduce a small frame-binding layer so parts derive their frame from a master:
  - `Inherit` (normalized master progress).
  - `Map(Vec<usize>)` (explicit per-part frame mapping).
  - Optional `Offset`/`Scale` (simple timing adjustments).
- Support three implementations behind the same interface:
  1. **Baked composite asset** (`PxCompositeSpriteAsset`) that compiles parts into a single sheet.
  2. **Runtime composite** (`PxCompositeSprite`) that draws parts into a shared slice each frame.
  3. **Entity-per-part** helpers that propagate the master frame to children.

**Benefit:**

- One animation source controls many visual parts.
- Composition is flexible without duplicating renderer logic.
- Baked assets preserve the GPU path, while runtime composition enables customization.

---

## 9. Implementation Strategy (Prioritized)

### Phase 1 – Quick, Safe Wins (Completed)

1. **Fix `init_screen` flag** (done)
   - Set `*initialized = true` after palette is first applied.
   - Confirm palette still updates via `update_screen_palette`.

2. **Harden `PxImage::trim_right`** (done)
   - Add width/empty checks.
   - Ensure no division-by-zero when trimming fully transparent images.

3. **Improve `Palette::new` robustness** (done)
   - Replace `unwrap` on `convert`.
   - Enforce `<= 255` colors and emit a clear error otherwise.

4. **Optimize `PxImageSliceMut::for_each_mut`** (done)
   - Remove all `Vec` allocations; use index arithmetic loops.

5. **Constrain `PxRect` drawing** (done)
   - Limit iteration to intersecting region of rect and slice.

6. **Constrain `PxLine` drawing** (done)
   - Draw only along Bresenham path (plus any required inverted region handling) without scanning full image.

### Phase 2 – Structural Clean-up (Completed)

7. **Refactor `screen.rs` into submodules** (done)
   - Keep public API stable; this is internal re-organization.

8. **Refactor `ui.rs` into layout/input/widgets modules** (done)
   - Simplify and clarify key/text field flows.

### Phase 3 – Palette & Layers

9. **Redesign palette lifecycle** (done)
   - Replace global `ASSET_PALETTE` with resource-centric approach.
   - Adjust loaders to use explicit palette context.

10. **Enhance `PxFilterLayers` ergonomics** (done)
    - Add helpers for common patterns and clearer docs.

### Phase 4 – Advanced Optimization

11. **Add `PxRenderBuffer` for buffer reuse** (done)
    - Reuse CPU/GPU buffers across frames.

12. **Prototype GPU-centric palette pipeline** (prototype done: sprites only)
    - Add `gpu_palette` feature flag and GPU sprite pass (palette lookup in shader).
    - Opt-in via `PxGpuSprite`; CPU renderer skips those sprites.
    - Current limits: sprites only, no filters, no dithering, drawn after CPU pass.

### Phase 5 – Frame / Animation / Picking Goals

13. **Introduce frame-view components** (done)
    - Added `PxFrameView` and `PxFrameControl` to decouple frame selection from sprites.

14. **Extract animation to a separate module** (done)
    - Frame selection and drawing moved to `frame` module; `PxAnimationPlugin` is opt-in.

15. **Add pixel-perfect picking** (done)
    - `PxPixelPick` enables per-pixel picking for sprites using current frame data.

---

This plan starts with the smallest, safest changes (Phase 1), which you can implement and ship incrementally, and then moves toward deeper refactors and optimizations as needed.
