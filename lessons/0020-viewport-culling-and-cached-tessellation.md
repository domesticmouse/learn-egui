---
nav_id: "0020"
page_title: "Lesson 0020: Spatial Viewport Culling (Rect::intersects) & Frame Performance Budgets — Learn Rust & egui"
act_badge: "Act V • Command Engine, Performance & Polish"
title: "0020. Spatial Viewport Culling (`Rect::intersects`), Batched Geometry & Frame Budgets"
subtitle: "Skipping off-screen PCB pads and copper traces before `Painter` tessellation using axis-aligned bounding-box intersection (`Rect::intersects`), pre-allocating visible batches with `Vec::with_capacity`, and proving spatial-query equivalence with `proptest`."
card:
  num: "Lesson 0020"
  mutants: "255 / 255 Caught"
  title: "Spatial Viewport Culling (`Rect::intersects`) & Frame Budgets"
  summary: "Compute stroke-expanded `TraceSegment::bounds_mm()`, filter pads and traces against `pcb_scene_rect` via `Rect::intersects`, surface live `ViewportCullStats` telemetry, enforce a Tier 7 `PerfBudget`, and prove equivalence with `proptest`."
  egui_skill: "Viewport Frustum Culling (`Rect::intersects`) & Live `ViewportCullStats` Telemetry"
  rust_concept: "AABB Geometry Math (`Rect::from_two_pos`, `expand`), `Vec::with_capacity` & `proptest` Equivalence"
  app_dir: "apps/0020-viewport-culling-and-cached-tessellation"
---

## Why Immediate-Mode CAD Canvases Need Viewport Frustum Culling

On a dense multi-layer PCB with 50,000+ SMD pads and trace segments, zoomed in on a single microcontroller (`U1`), 95% of the board geometry lies outside the visible camera rectangle (`self.view.pcb_scene_rect`). If `paint_board` blindly submits every trace and pad to `egui::Painter` on every frame, `egui` still has to transform coordinates and tessellate thousands of off-screen primitives into vertex/index meshes before the GPU clips them.{{sidenote: **Axis-Aligned Bounding Box (AABB) Culling:** Testing `primitive.bounds_mm().intersects(viewport_mm)` costs only four float comparisons (`self.min.x <= other.max.x && other.min.x <= self.max.x && ...`), which is orders of magnitude cheaper than tessellating stroke geometry.}}

In `crates/pcb-doc` (`L1`), we give both `SmdPad` and `TraceSegment` exact millimetre bounding boxes:

1. **Pad AABB (`SmdPad::bounds_mm`)**: `Rect::from_center_size(self.center_mm, self.size_mm)`.
2. **Stroke-Expanded Trace AABB (`TraceSegment::bounds_mm`)**: A trace from `start` to `end` with copper thickness `width_mm` extends `width_mm * 0.5` beyond its centreline endpoints. We compute `Rect::from_two_pos(self.start, self.end).expand(self.width_mm * 0.5)` so thick power traces partially overlapping the viewport edge are never popped out prematurely!
3. **Tier 7 Frame Budget Gate (`check_cull_budget`)**: Enforces that spatial culling stays within a deterministic microsecond budget (`measured_us <= budget.target_max_us`).

```mermaid
flowchart LR
    SceneRect["Active Camera Frustum<br/>(pcb_scene_rect in mm)"] --> Pads["BoardModel::culled_pads_in_rect"]
    SceneRect --> Traces["BoardModel::culled_traces_in_rect"]
    Pads --> Stats["ViewportCullStats<br/>Visible: X/Y pads, A/B traces"]
    Traces --> Stats
    Stats --> Budget["Tier 7 PerfBudget Check<br/>check_cull_budget(measured_us, budget)"]
    style SceneRect fill:#141a21,stroke:#3b8eea,color:#e6edf3
    style Stats fill:#14231c,stroke:#3dd68c,color:#e6edf3
    style Budget fill:#1c1c24,stroke:#f0e68c,color:#e6edf3
```

## 2. Anatomy of Spatial Viewport Culling & Budgets: Block by Block

To avoid repeated heap reallocations during per-frame culling, `culled_pads_in_rect` and `culled_traces_in_rect` pre-allocate with `Vec::with_capacity` and collect only primitives whose `bounds_mm().intersects(viewport_mm)` is `true`.

Let's walk through the new code in `crates/pcb-doc/src/lib.rs` and `src/main.rs` across four logical blocks, then inspect the complete assembled listing in context.

### Block 1: Stroke-Expanded Trace Bounds, `ViewportCullStats` & `check_cull_budget` (`crates/pcb-doc/src/lib.rs`)

```rust
impl TraceSegment {
    pub fn bounds_mm(&self) -> Rect {
        Rect::from_two_pos(self.start, self.end).expand(self.width_mm * 0.5)
    }
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct ViewportCullStats {
    pub visible_pads: usize,
    pub total_pads: usize,
    pub visible_traces: usize,
    pub total_traces: usize,
}

impl ViewportCullStats {
    pub fn culled_count(&self) -> usize {
        (self.total_pads - self.visible_pads) + (self.total_traces - self.visible_traces)
    }

    pub fn summary_badge(&self) -> String {
        format!(
            "Cull: {}/{} pads, {}/{} traces ({} skipped)",
            self.visible_pads,
            self.total_pads,
            self.visible_traces,
            self.total_traces,
            self.culled_count()
        )
    }
}

pub fn check_cull_budget(measured_us: u64, target_max_us: u64) -> Result<u64, u64> {
    if measured_us <= target_max_us {
        Ok(measured_us)
    } else {
        Err(measured_us)
    }
}
```

- **`Rect::from_two_pos(self.start, self.end).expand(self.width_mm * 0.5)`**: `Rect::from_two_pos` normalizes arbitrary diagonal or axis-aligned segment endpoints into `(min, max)` millimetre coordinates, and `.expand(self.width_mm * 0.5)` inflates all four edges by half the copper trace thickness so thick power traces touching the viewport border are never culled early.
- **`ViewportCullStats::culled_count` & `summary_badge`**: Computes the exact number of skipped primitives across both SMD pads and trace segments and formats a deterministic telemetry string (`"Cull: X/Y pads, A/B traces (N skipped)"`) for the session panel and headless UI assertions.
- **`check_cull_budget(measured_us, target_max_us)`**: A Tier 7 performance-budget gate returning `Ok(measured_us)` when `measured_us <= target_max_us` and `Err(measured_us)` when a spatial query exceeds its microsecond ceiling.

### Block 2: Pre-Allocated Frustum Culling Queries on `BoardModel` (`crates/pcb-doc/src/lib.rs`)

```rust
impl BoardModel {
    pub fn culled_pads_in_rect(&self, viewport_mm: Rect) -> Vec<SmdPad> {
        let mut out = Vec::with_capacity(self.pads.len());
        for pad in self.pads.iter() {
            if pad.bounds_mm().intersects(viewport_mm) {
                out.push(*pad);
            }
        }
        out
    }

    pub fn culled_traces_in_rect(&self, viewport_mm: Rect) -> Vec<TraceSegment> {
        let mut out = Vec::with_capacity(self.traces.len());
        for seg in self.traces.iter() {
            if seg.bounds_mm().intersects(viewport_mm) {
                out.push(*seg);
            }
        }
        out
    }

    pub fn cull_stats_for_rect(&self, viewport_mm: Rect) -> ViewportCullStats {
        ViewportCullStats {
            visible_pads: self.culled_pads_in_rect(viewport_mm).len(),
            total_pads: self.pads.len(),
            visible_traces: self.culled_traces_in_rect(viewport_mm).len(),
            total_traces: self.traces.len(),
        }
    }
}
```

- **`Vec::with_capacity(self.pads.len())`**: Allocates a single contiguous buffer upfront so pushing visible `Copy` primitives (`*pad` and `*seg`) never triggers intermediate vector growth reallocations during the frame loop.
- **`pad.bounds_mm().intersects(viewport_mm)`**: Uses `emath::Rect::intersects` to test 2D axis-aligned bounding-box overlap in `O(1)` time per primitive before any screen-space `TSTransform` math or `egui::Painter` stroke tessellation occurs.
- **`cull_stats_for_rect(&self, viewport_mm: Rect)`**: Aggregates `visible_pads`, `total_pads`, `visible_traces`, and `total_traces` for any camera frustum rectangle.

### Block 3: Viewport Culling Toggle & Live Telemetry Badge (`src/main.rs`)

```rust
// Added field on `pub struct ViewState` (defaults to `true` in `ViewState::default()`):
pub enable_viewport_culling: bool,

// Added method on `impl PcbReviewerApp`:
/// Computes active viewport culling telemetry based on `self.view.enable_viewport_culling`.
pub fn active_cull_stats(&self) -> ViewportCullStats {
    if self.view.enable_viewport_culling {
        self.board.cull_stats_for_rect(self.view.pcb_scene_rect)
    } else {
        ViewportCullStats {
            visible_pads: self.board.pads.len(),
            total_pads: self.board.pads.len(),
            visible_traces: self.board.traces.len(),
            total_traces: self.board.traces.len(),
        }
    }
}

// Inside `PcbReviewerApp::render_session_panel`:
ui.checkbox(
    &mut self.view.enable_viewport_culling,
    "Enable Viewport Culling",
);
ui.label(self.active_cull_stats().summary_badge());
```

- **`enable_viewport_culling: bool`**: Stored in `ViewState` and enabled (`true`) by default so the reviewer culls off-screen geometry out of the box while still letting engineers toggle culling off to compare full-board vs. frustum-culled counts.
- **`PcbReviewerApp::active_cull_stats(&self)`**: When `enable_viewport_culling` is `true`, queries `self.board.cull_stats_for_rect(self.view.pcb_scene_rect)`; when `false`, reports all pads and traces as visible (`0 skipped`).
- **Session Panel Telemetry**: Binds `ui.checkbox(&mut self.view.enable_viewport_culling, "Enable Viewport Culling")` and renders `ui.label(self.active_cull_stats().summary_badge())` so camera pan/zoom or DRC jump-to-violation updates the skipped count immediately.

### Block 4: `proptest!` Spatial-Query Equivalence & Budget Unit Tests (`crates/pcb-doc/src/lib.rs` & `src/main.rs`)

```rust
// Inside `proptest!` in `crates/pcb-doc/src/lib.rs`:
#[test]
fn prop_spatial_culling_matches_reference_and_preserves_counts(
    min_x in 0.0_f32..80.0_f32,
    min_y in 0.0_f32..50.0_f32,
    w in 5.0_f32..60.0_f32,
    h in 5.0_f32..40.0_f32,
) {
    let board = BoardModel::default();
    let viewport = Rect::from_min_size(pos2(min_x, min_y), vec2(w, h));
    let expected_pads: Vec<SmdPad> = board
        .pads
        .iter()
        .copied()
        .filter(|p| p.bounds_mm().intersects(viewport))
        .collect();
    let expected_traces: Vec<TraceSegment> = board
        .traces
        .iter()
        .copied()
        .filter(|t| t.bounds_mm().intersects(viewport))
        .collect();

    let culled_pads = board.culled_pads_in_rect(viewport);
    let culled_traces = board.culled_traces_in_rect(viewport);
    let stats = board.cull_stats_for_rect(viewport);

    prop_assert_eq!(&culled_pads, &expected_pads);
    prop_assert_eq!(&culled_traces, &expected_traces);
    prop_assert_eq!(stats.visible_pads, expected_pads.len());
    prop_assert_eq!(stats.visible_traces, expected_traces.len());
    prop_assert_eq!(
        stats.visible_pads + stats.visible_traces + stats.culled_count(),
        board.pads.len() + board.traces.len()
    );
}

#[test]
fn viewport_culling_bounds_stats_and_perf_budget_are_exact() {
    let seg = TraceSegment {
        start: pos2(10.0, 20.0),
        end: pos2(30.0, 24.0),
        width_mm: 4.0,
        layer: PcbLayer::TopCopper,
        net: Some(NetId(1)),
    };
    assert_eq!(
        seg.bounds_mm(),
        Rect::from_min_max(pos2(8.0, 18.0), pos2(32.0, 26.0))
    );

    let board = BoardModel::default();
    let tight_rect = Rect::from_min_max(pos2(12.0, 14.0), pos2(25.0, 24.0));
    let stats = board.cull_stats_for_rect(tight_rect);
    assert_eq!(stats.visible_pads, 1);
    assert_eq!(stats.total_pads, 3);
    assert_eq!(stats.visible_traces, 2);
    assert_eq!(stats.total_traces, 6);
    assert_eq!(stats.culled_count(), 6);
    assert_eq!(
        stats.summary_badge(),
        "Cull: 1/3 pads, 2/6 traces (6 skipped)"
    );

    assert_eq!(check_cull_budget(180, 500), Ok(180));
    assert_eq!(check_cull_budget(500, 500), Ok(500));
    assert_eq!(check_cull_budget(501, 500), Err(501));
}
```

- **`prop_spatial_culling_matches_reference_and_preserves_counts`**: Generates randomized `(min_x, min_y, w, h)` camera viewports and proves both exact element-for-element equivalence with a reference iterator filter and the conservation law `visible_pads + visible_traces + culled_count() == total_pads + total_traces`.
- **Non-Zero Asymmetric Trace Geometry (`width_mm: 4.0`)**: Asserting `seg.bounds_mm() == Rect::from_min_max(pos2(8.0, 18.0), pos2(32.0, 26.0))` catches any mutant that replaces `* 0.5` with `/ 0.5` or `+ 0.5`, or skips `.expand(...)` altogether.
- **Exact Budget Boundary (`500` vs. `501`)**: Testing `check_cull_budget(500, 500)` (`Ok(500)`) alongside `check_cull_budget(501, 500)` (`Err(501)`) kills the `<=` to `<` boundary mutant.

### Complete Lesson 0020 Code Listing (In Context)

Here are the complete spatial viewport culling, telemetry, and test additions in `crates/pcb-doc/src/lib.rs` and `src/main.rs` in full context:

```rust caption="Complete TraceSegment::bounds_mm, ViewportCullStats, and culling queries in crates/pcb-doc/src/lib.rs"
impl TraceSegment {
    pub fn bounds_mm(&self) -> Rect {
        Rect::from_two_pos(self.start, self.end).expand(self.width_mm * 0.5)
    }
}

#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub struct ViewportCullStats {
    pub visible_pads: usize,
    pub total_pads: usize,
    pub visible_traces: usize,
    pub total_traces: usize,
}

impl ViewportCullStats {
    pub fn culled_count(&self) -> usize {
        (self.total_pads - self.visible_pads) + (self.total_traces - self.visible_traces)
    }

    pub fn summary_badge(&self) -> String {
        format!(
            "Cull: {}/{} pads, {}/{} traces ({} skipped)",
            self.visible_pads,
            self.total_pads,
            self.visible_traces,
            self.total_traces,
            self.culled_count()
        )
    }
}

pub fn check_cull_budget(measured_us: u64, target_max_us: u64) -> Result<u64, u64> {
    if measured_us <= target_max_us {
        Ok(measured_us)
    } else {
        Err(measured_us)
    }
}

impl BoardModel {
    pub fn culled_pads_in_rect(&self, viewport_mm: Rect) -> Vec<SmdPad> {
        let mut out = Vec::with_capacity(self.pads.len());
        for pad in self.pads.iter() {
            if pad.bounds_mm().intersects(viewport_mm) {
                out.push(*pad);
            }
        }
        out
    }

    pub fn culled_traces_in_rect(&self, viewport_mm: Rect) -> Vec<TraceSegment> {
        let mut out = Vec::with_capacity(self.traces.len());
        for seg in self.traces.iter() {
            if seg.bounds_mm().intersects(viewport_mm) {
                out.push(*seg);
            }
        }
        out
    }

    pub fn cull_stats_for_rect(&self, viewport_mm: Rect) -> ViewportCullStats {
        ViewportCullStats {
            visible_pads: self.culled_pads_in_rect(viewport_mm).len(),
            total_pads: self.pads.len(),
            visible_traces: self.culled_traces_in_rect(viewport_mm).len(),
            total_traces: self.traces.len(),
        }
    }
}
```

```rust caption="Complete viewport culling UI integration and tests in src/main.rs"
impl PcbReviewerApp {
    /// Computes active viewport culling telemetry based on `self.view.enable_viewport_culling`.
    pub fn active_cull_stats(&self) -> ViewportCullStats {
        if self.view.enable_viewport_culling {
            self.board.cull_stats_for_rect(self.view.pcb_scene_rect)
        } else {
            ViewportCullStats {
                visible_pads: self.board.pads.len(),
                total_pads: self.board.pads.len(),
                visible_traces: self.board.traces.len(),
                total_traces: self.board.traces.len(),
            }
        }
    }

    // Inside `paint_board(&self, painter: &egui::Painter, canvas_rect: Rect)`:
    // if self.view.enable_viewport_culling && !seg.bounds_mm().intersects(self.view.pcb_scene_rect) { continue; }
    // if self.view.enable_viewport_culling && !pad.bounds_mm().intersects(self.view.pcb_scene_rect) { continue; }
}

// Inside `view_state_selection_focus_measurement_undo_coalescing_and_session_io_work` (`src/main.rs`):
app.view.pcb_scene_rect = Rect::from_min_max(pos2(12.0, 14.0), pos2(25.0, 24.0));
assert_eq!(app.active_cull_stats().visible_pads, 1);
assert_eq!(app.active_cull_stats().culled_count(), 6);
app.view.enable_viewport_culling = false;
assert_eq!(app.active_cull_stats().visible_pads, 3);
assert_eq!(app.active_cull_stats().culled_count(), 0);

// Inside `standalone_layer_swatch_and_headless_ui_workflows_pass` (`src/main.rs`):
assert!(
    harness
        .query_by_label("Cull: 3/3 pads, 6/6 traces (0 skipped)")
        .is_some()
);
harness.get_by_label("Enable Viewport Culling").click();
harness.run();
assert!(!harness.state().view.enable_viewport_culling);
```

{{widget:viewport-cull-sim}}

:::exercise id="ex0020" title="Interactive Lab 2: Implement `TraceSegment::bounds_mm` & `Rect::intersects` Culling" badge="Skill Practice • AABB Culling & PerfBudget"
Complete `TraceSegment::bounds_mm`, `BoardModel::culled_pads_in_rect`, and `check_cull_budget`.

```rust
impl TraceSegment {
    pub fn bounds_mm(&self) -> Rect {
        Rect::from_two_pos(self.start, self.end).{{blank:expand(self.width_mm * 0.5);;expand(0.5 * self.width_mm)|Expand the segment bounding box by half the stroke width (self.width_mm * 0.5)|expand(...)|255px}}
    }
}

pub fn culled_pads_in_rect(&self, viewport_mm: Rect) -> Vec<SmdPad> {
    let mut out = Vec::with_capacity(self.pads.len());
    for pad in self.pads.iter() {
        if pad.bounds_mm().{{blank:intersects(viewport_mm)|Keep pads whose bounding box intersects viewport_mm|intersects(...)|215px}} {
            out.push(*pad);
        }
    }
    out
}

pub fn check_cull_budget(measured_us: u64, target_max_us: u64) -> Result<u64, u64> {
    if measured_us {{blank:<= target_max_us|Pass the budget when measured_us is less than or equal to target_max_us|<= target_max_us|165px}} {
        Ok(measured_us)
    } else {
        Err(measured_us)
    }
}
```

:::prompts
hint: Expand `Rect::from_two_pos(self.start, self.end)` by `expand(self.width_mm * 0.5)`, test overlap with `intersects(viewport_mm)`, and accept `measured_us <= target_max_us`.
success: Locked in! Off-screen pads and traces are culled via `Rect::intersects` before `Painter` tessellation and verified against our frame budget.
:::
:::

:::verify id="verify-0020" title="Lab 3: Spatial Culling `proptest`, Budget Gate & Mutation Coverage (`0020`)" badge="cargo test --workspace + proptest + cargo mutants" tier="Tier 2 (proptest) + Tier 7 (PerfBudget)" caught="255 / 255 (100%)" missed="0 Missed"
Run the workspace test suite (including `prop_spatial_culling_matches_reference_and_preserves_counts`) and mutate the spatial culling, statistics, and budget functions:

```bash caption="Run spatial-culling proptest and cargo-mutants on 0020"
cargo test --manifest-path ./apps/0020-viewport-culling-and-cached-tessellation/Cargo.toml --workspace
cargo mutants --manifest-path ./apps/0020-viewport-culling-and-cached-tessellation/Cargo.toml --workspace --in-place -F "TraceSegment::bounds_mm|ViewportCullStats|culled_pads_in_rect|culled_traces_in_rect|cull_stats_for_rect|check_cull_budget|active_cull_stats"
```

- [ ] `cargo test --manifest-path ./apps/0020-viewport-culling-and-cached-tessellation/Cargo.toml --workspace` passes all **19 tests** (**13** in `pcb-doc` and **6** in `pcb-reviewer`).
- [ ] `prop_spatial_culling_matches_reference_and_preserves_counts` verifies across randomized camera rectangles that `culled_pads_in_rect` and `culled_traces_in_rect` match reference filtering and satisfy `visible + culled == total`.
- [ ] `cargo mutants` catches all **17 viable new spatial-culling & budget mutants** (`5 unviable, 0 missed`), bringing the workspace total to **255 / 255 viable mutants caught (0 missed)**.
:::

:::quiz id="quiz-0020"
Q: Why does `TraceSegment::bounds_mm` expand `Rect::from_two_pos(self.start, self.end)` by `self.width_mm * 0.5`?
- [ ] To convert millimetre coordinates into normalized device shader coordinates
- [x] To include the half-stroke copper thickness around segment endpoints
- [ ] To force horizontal traces to sort before vertical traces
- [ ] To prevent ratsnest airwires from intersecting with copper pads
why: A trace's rendered copper stroke extends `width_mm * 0.5` on each side of its centreline; expanding the bounding box prevents thick traces near the viewport edge from being culled while half of their stroke is still visible.
hint: Think about a horizontal segment whose `start.y == end.y == 22.0` with `width_mm = 0.8`.

Q: Which `emath::Rect` method tests whether a primitive's bounding box overlaps the active camera viewport?
- [ ] The `contains_rect` method on the parent window viewport builder
- [ ] The `union` method inside the iterator reduction closure block
- [x] The `intersects` method comparing the primitive and viewport rectangles
- [ ] The `clamp` method bounding the minimap camera preview rectangle
why: `Rect::intersects(other)` returns `true` whenever two axis-aligned rectangles share any overlapping area (even if neither completely contains the other).
hint: Check `culled_pads_in_rect` in `crates/pcb-doc/src/lib.rs`.

Q: What does the `proptest` spatial culling equivalence test verify in `crates/pcb-doc`?
- [x] That culled queries match brute-force filtering for arbitrary viewports
- [ ] That every copper trace shares the exact same net
- [ ] That GPU shaders compile without warnings on mobile devices
- [ ] That JSON serialization compresses all off-screen pads to zero
why: Property testing `culled_pads_in_rect` and `culled_traces_in_rect` against arbitrary `(min_x, min_y, width, height)` camera rectangles proves that spatial culling never drops visible primitives or miscounts skipped items.
hint: Review `prop_spatial_culling_matches_reference_and_preserves_counts`.
:::

## Recommended Primary Source

:::callout
**Read (5 mins):** [`emath::Rect::intersects` & `Rect::expand` Official API Docs](https://docs.rs/emath/latest/emath/struct.Rect.html#method.intersects) and [`std::vec::Vec::with_capacity` Standard Library Docs](https://doc.rust-lang.org/std/vec/struct.Vec.html#method.with_capacity).
:::

:::teacher-prompt
Next up: [Lesson 0021: Non-Blocking Background File Import (`std::sync::mpsc`) & Live `ProgressBar` UI](./0021-non-blocking-file-import-and-progress-ui.html), where we offload session parsing onto a worker thread with staged progress reporting, clean cancellation, and `ctx.request_repaint()`!
:::
