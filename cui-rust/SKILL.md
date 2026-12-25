---
name: cui-rust
description: >
  Build apps in Rust with Ryuko (repo ChiakoRh/Ryuko) — the most complete
  Rust wrapper for CUI, the C99 immediate-mode engine: `ryuko` + `ryuko-sys`
  v0.7.0 on crates.io, safe by default (no public `unsafe`, no panics across
  FFI), typed `*_opts` builders, closure containers that can't be left
  unbalanced, every public `cui.h` function wrapped (564/564), vendored CUI
  v1.6.0 (`29d34e4`), headless rendering, native Windows/Linux/macOS +
  wasm32 web,
  Windows-first. Step-by-step app construction; CUI theming. Use when building
  a CUI app in Rust, or porting C/C++ CUI code to Rust. For native C/C++
  use cui-app; pure-C app as WASM use cui-web; CSS-only web look use cui-style.
---
# cui-rust — Ryuko, the Rust binding for CUI

**Ryuko is a solid foundation for any Rust app's UI** — and it is the **most
complete Rust wrapper for CUI**: it reimplements no layout, text or painting
and adds no second renderer; everything CUI can do is one layer away; **every
public `cui.h` function has a safe counterpart, 564/564**, checked by
`tools/coverage.py`. It is a wrapper, not a new toolkit. Repo:
`https://github.com/ChiakoRh/Ryuko`. The vendored CUI inside
`ryuko-sys/upstream/cui` is upstream `29d34e4` (release `v1.6.0`) plus
Ryuko's own OpenMono font-role commit (never edit it; a CUI upstream change
means deliberately re-vendor + rewrap). Latest release **v0.7.0**.

## Install (crates.io only)

```toml
[dependencies]
ryuko = "0.7.0"
```

`ryuko-sys` comes in transitively. No git tag, no cloned CUI needed to *use*
it — the C engine is vendored in the crate. Rust **1.75+** and a **C
compiler** (MSVC on Windows / gcc / clang); **no LLVM**, no CMake: bindings
are generated ahead of time and committed, the build only runs `cc`. First
build compiles CUI (~45 s), then incremental. `ryuko-sys` feature
`text-shaping` (default on). **No system-wide CUI install.**

### Platforms
- **Windows** `win32`, **Linux** `X11` + `dl`/`m`/`pthread`, **macOS**
  `Cocoa` + `QuartzCore` + `OpenGL` (`cui_app_x11.c`, `cui_app_cocoa.m`);
  **wasm32** web. **Only Windows/MSVC actually runs + tests**; Linux/macOS
  build+link paths exist but are untested; everything else is CUI/host+glue
  differences, not a Rust API difference.
- **Only those three are wired in `ryuko-sys/build.rs`.** CUI upstream also
  has `wayland` and `sdl3` backends (native Wayland needs `wayland-client`,
  `wayland-egl`, `wayland-cursor`, `xkbcommon`, `wayland-protocols` >= 1.31,
  `wayland-scanner`) — **not reachable from Ryuko yet**; using them means
  CMake with `-DCUI_PLATFORM=…` outside `cargo`.
- **Web/WASM** — see `## Web / WASM (wasm32)` below.

### Recent CUI features you *do* get in 0.7.0
Verified wrapped: `ui.board(...)` + `ui.board_menu(...)` (free-form canvas:
boxes joined by lines, `CUI_BOARD_ELBOW`, `dash`, end caps, labels),
`ui.title_bar(...)` + `ui.title_bar_hit_test(...)` (custom title bar via
`AppDesc::custom_title_bar`), `ui.focus_id(id)`, **click-on-press**
(`ui.set_click_on_press` / `ui.click_on_press` / `ui.click_on_press_scope`),
**table group rows** (`table.group_row(&mut open, TableGroupRowOpts)`) and
**window backdrops** (`AppDesc::backdrop` + `backdrop_opacity`, the `Backdrop`
enum `None`/`Translucent`/`Blur`/`BlurAlways`/`Window`/`Sidebar`/`Popover`,
`App::set_backdrop` / `set_backdrop_opacity` / `run_with_backdrop`),
**image load from memory** (`ui.image_load_memory(bytes)` — a PNG or JPEG
straight from a byte slice), **live frames** (`App::set_live_frame` /
`clear_live_frame` — the frame CUI runs while the system holds the loop
during a window resize), **close interception** (`App::set_intercept_close`
/ `App::close_requested` — ask before closing a window with unsaved work)
and **wall-clock rulers** (`FlameOpts::clock_epoch` / `utc`, the same on
`TraceOpts`).

**New in 0.7.0 (CUI 1.6.0)**: **fullscreen** (`App::fullscreen` /
`AppDesc::fullscreen` — an F11 is two calls), **worker wake-up**
(`App::wake` — a worker publishes a result, then wakes the loop; no
polling), **software-renderer threads** (`App::set_sw_threads`, `1` draws
on the window thread alone), **native display handle** (`App::native_display`
— the X11 `Display *` / Wayland `wl_display *`), **system CJK fallback**
(`ui.add_system_font_fallback()`, `AppDesc::load_system_cjk`,
`Context::headless_with_system_cjk`), **day-first dates**
(`Strings::day_first`), **tab badges and sizes** (`TabsOpts::badges` /
`size`), **graph edge styles** (`GraphEdgeStyle::Solid` / `Dashed` /
`Dotted` plus `weight`, `label`, `tone` on `GraphEdge`) and **hover readouts
in trace/flame views** (`TraceResult::hovered_track`, `has_hover_time` /
`hover_time` on both results, `TraceOpts::gutter_width`).
Copy shapes from the `board` / `titlebar` demo examples.

## Build an app (step by step)

1. **New crate:** `cargo new myapp`, then **`cargo add ryuko@0.7.0`** — keep
   the `@0.7.0`: a bare `cargo add ryuko` can resolve an older entry from a
   stale local index cache and silently give you a pre-0.7 API.
2. **Skeleton** (one native window, a few components, one dependency):

```rust
use ryuko::{App, AppDesc, BoxOpts, ButtonOpts, ButtonVariant};

fn main() {
    let mut app = App::new(AppDesc::new("Hello").size(420, 260));
    let mut clicks = 0;

    while app.frame(|ui| {
        ui.column(BoxOpts::new().pad(24.0).gap(12.0), |ui| {
            ui.heading("Hello, Ryuko", 1);
            ui.secondary("A native window, a few components and one dependency.");
            ui.text(&format!("Clicked {clicks} times"));
            if ui.button("Click me", ButtonOpts::new().variant(ButtonVariant::Primary)) {
                clicks += 1;
            }
        });
    }) {}
}
```
`App::new(AppDesc::new(title).size(w, h))`, `app.frame(|ui| …)`, `ui.*`
components inside containers; run `cargo run`.
3. **State = your plain variables**, mutated inside the `app.frame` closure.
   The screen is re-described **every frame**; nothing to create/keep/update.
   A component returns what happened (`ui.button` → `true` on the clicked
   frame); derive what to draw from your variables this frame.
4. **Containers = closures + `*_opts`.** Containers are closures; a `Drop`
   guard ends the container, so `return` or panic can't leave CUI unbalanced.
   Every CUI `*_opts` has a Rust mirror with `Default`; name only what you
   change (`BoxOpts::new().pad(24.0).gap(12.0)`). Find components and exact
   option names in `docs/reference.md`, `docs/layout.md`, `docs/forms.md`,
   `docs/data.md`, `docs/charts.md`, … (~210 CUI components wrapped); copy
   shapes from `examples/`. Start from `docs/getting-started.md`;
   C→Rust ports read `docs/migration.md`.
5. **Theming** with the shared CUI token system (`docs/theming.md`); native
   renderer, **not** `cui-style`. **RTL**, shaping, icons, emoji as in
   `cui-app`. Option structs track the vendored `cui.h`, so they move when it
   moves. **API is 0.7**, will change; nothing frozen; pin `"0.7.0"`.
6. **Verify**, then ship: render first with **headless** (no window), then run
   native, then test web if targeted.

**Headless** (tests, docs images — real frames, no window):

```rust
use ryuko::{BoxOpts, ButtonOpts, Context, Rect};

let mut ctx = Context::headless(640, 480);
ctx.set_reduced_motion(true);
let mut rect = Rect::default();
for _ in 0..2 {
    ctx.frame(1.0 / 60.0, |ui| {
        ui.column(BoxOpts::new().pad(20.0), |ui| {
            if ui.button("Go", ButtonOpts::new()) {}
            rect = ui.last_rect();
        });
    });
}
assert!(rect.w > 0.0, "first frame's `last_rect` is still empty");
assert!(ctx.write_png("shot.png"));
```
- **`ui.last_rect()` reports the *previous* frame's layout** — the first
  frame's rect is empty, so a measurement taken on frame 1 is stale. Run
  **2 frames minimum** before asserting on rects, hit boxes or clicks (that
  is what `ryuko/tests/frame.rs` does: first frame warm-up, second frame
  assert). Input tests need one more frame per event.
- `ctx.set_reduced_motion(true)` pins animations/timers so the pixels are
  reproducible.
- Inspect without a file: `ctx.draw_counts()` → `(vertices, commands)` of the
  last frame; `ctx.render_rgba()` → raw pixels; `write_png_rgba(path, w, h,
  pixels)` for a custom buffer.
- `cargo test --workspace`; `cargo clippy --all-targets -- -D warnings`;
  `cargo fmt`. (Headless rendering is real output checked against pixels/draw
  data, not mockups.)

**Screenshot / debug a real app** (a normal windowed run, PNG on disk):

```sh
CUI_SCREENSHOT=out.png CUI_SCREENSHOT_FRAMES=90 cargo run
```

`CUI_SCREENSHOT` switches the shared app loop to continuous rendering, writes
one PNG after `CUI_SCREENSHOT_FRAMES` frames (**default 90** — a full second
at 60 fps, so entrance animations settle) and exits; status goes to stderr.
Handy companions, all read by `src/platform/cui_app.c`, so they work for any
Ryuko app with **zero code changes**: `CUI_RENDERER=software` (CPU renderer —
use in a VM, remote desktop or any box without a working GPU),
`CUI_THEME=dark|light`, `CUI_ACCENT=<name>`, `CUI_SCALE=1.5` to force a look
for the shot. The app keeps running normally until the frame count is hit —
click/type during warm-up if you need a specific state in the image.

## Web / WASM (wasm32)

**Ryuko builds for `wasm32-unknown-unknown`, not only native**: `ryuko-sys`
compiles vendored CUI for wasm32 with **clang `--target=wasm32` + wasm-ld**,
and CUI renders into the browser canvas. Requirements: `rustup target add
wasm32-unknown-unknown`, plus clang + wasm-ld on `PATH`.

**Copy the in-repo template `web/preview`** — a `cdylib` crate (`panic=
"abort"`, `opt-level="s"`, `lto`, own `[workspace]`, depends on `ryuko`).
Rust supplies the scene callbacks; the host `web_host.c` owns context, input
and pixels; `web/site/js/preview.js` loads the `.wasm`. The contract lives in
`web_host.h`: `web_content_count/name/width/height/accent/theme/warmup`,
`web_content_build(i, ctx, f)` (one frame of `ui.*` calls) and
`web_content_input(i, ctx, f)` — `f < 0` is scripted input before warm-up
(frame `-f - 1`), `f >= 0` builds. Route Rust allocation through the host
`malloc`/`free` shim (see `ShimAlloc`).

Build with `python tools/build_web.py` → `web/site/wasm/ryuko-preview.wasm`,
then serve `web/site`; asset hashes flow `index.html` → `app.js` → `preview.js`
→ `runtime.js`, so rebuild in that order (`tools/check_site.py`,
`tools/site.py`). The repo's separate `web_app.c` is a **plain-C**
`cui_app_run` pattern, not Ryuko's `App` — for pure-C → WASM use `cui-web`,
whose docs also cover the full web toolchain quirks. There is no polished
standalone template beyond `web/preview`.

## Source of truth

Local clone `Ryuko` (or read the published crate): `README.md`,
`docs/getting-started.md`, `docs/reference.md`, `docs/migration.md`
(C→Rust porting), `docs/theming.md`, `docs/integration.md`, per-area docs
(`layout`, `forms`, `data`, `charts`, `chat`, `files`, `creative`, `devtools`),
and `examples/`. Web sources: `web/`, `web/preview/`,
`web/site/`, `ryuko-sys/web/`, `tools/build_web.py`, `tools/check_site.py`,
`tools/site.py`. C semantics of a wrapped call = the pinned `cui.h` inside
`ryuko-sys/upstream/cui`; `cui-app` documents those semantics against
upstream CUI.

## Limitations

- **API is 0.7 and will change** — nothing is frozen yet. Coverage (564/564)
  is *wrapping* completeness, separate from *API* stability.
- **Parity is pinned to the vendored header**; upstream additions need a
  deliberate re-vendor + wrapper. The vendored snapshot is CUI release
  `v1.6.0` (`29d34e4`) + the local OpenMono commit, so a CUI release that
  moves past it reopens the gap.
- **Media is image only**; no video or audio. Image widgets are wrapped
  (`Texture`, `image`, `image_viewer`, `cropper`, `image_compare`); CUI has no
  audio/video widget — **absent in CUI itself, not merely unwrapped**. Comes
  from CUI, not Ryuko.
- **No accessibility tree** — CUI pixel-paints its own components and exposes
  no semantic tree to system accessibility (Windows UIA / Linux AT-SPI / macOS
  accessibility); screen readers can't read which widgets are on screen;
  apps that must work for blind users can't be built on it; keyboard a11y
  untested. Comes from **CUI, not Ryuko**; needs a semantic layer in CUI.
  Sighted use is unaffected.
- **Windows first**; Linux/macOS build paths exist but are untested; which
  platform works for you is a local check, not a core promise.
- What it is **not**: a new toolkit, no second renderer, **not** a CSS web
  framework, not replacement for pure-C workflows.

## Building Ryuko itself (not needed to *use* it)

Workspace `ryuko-sys` + `ryuko` + `examples`; `cargo test --workspace`;
gates: `cargo fmt --all`, `cargo clippy --workspace --all-targets -- -D
warnings`, `cargo test --workspace`, `python tools/coverage.py --missing`,
`python tools/docs.py --check`, `python tools/site.py`,
`python tools/check_site.py`, `python tools/build_web.py`. Regenerate
bindings after re-vendoring: `cargo run -p ryuko-sys --example
regen-bindings`. See the repo's own `AGENTS.md`, `PLAN.md`, `memory.md`.
Demo bins: `cargo run -p ryuko-examples --bin hello`. Live component
catalog/site: `docs/` + `web/site`, served from `web/site`.
