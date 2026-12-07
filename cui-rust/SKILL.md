---
name: cui-rust
description: >
  Build apps in Rust with Ryuko (repo ChiakoRh/Ryuko) — the most complete
  Rust wrapper for CUI, the C99 immediate-mode engine: `ryuko` + `ryuko-sys`
  v0.4.0 on crates.io, safe by default (no public `unsafe`, no panics across
  FFI), typed `*_opts` builders, closure containers that can't be left
  unbalanced, every public `cui.h` function wrapped (557/557), vendored CUI
  1.5.0, headless rendering, native Windows/Linux/macOS + wasm32 web,
  Windows-first. Step-by-step app construction; CUI theming. Use when building
  a CUI app in Rust, or porting C/C++ CUI code to Rust. For native C/C++
  use cui-app; pure-C app as WASM use cui-web; CSS-only web look use cui-style.
---
# cui-rust — Ryuko, the Rust binding for CUI

**Ryuko is a solid foundation for any Rust app's UI** — and it is the **most
complete Rust wrapper for CUI**: it reimplements no layout, text or painting
and adds no second renderer; everything CUI can do is one layer away; **every
public `cui.h` function has a safe counterpart, 557/557**, checked by
`tools/coverage.py`. It is a wrapper, not a new toolkit. Repo:
`https://github.com/ChiakoRh/Ryuko`. Upstream CUI 1.5.0 is **vendored
untouched** inside `ryuko-sys/upstream/cui` (never edit it; a CUI upstream
change means deliberately re-vendor + rewrap). Latest release **v0.4.0**.

## Install (crates.io only)

```toml
[dependencies]
ryuko = "0.4.0"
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
- **Web/WASM** — see `## Web / WASM (wasm32)` below.

## Build an app (step by step)

1. **New crate:** `cargo new myapp`, `cargo add ryuko@0.4.0`.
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
   moves. **API is 0.4**, will change; nothing frozen; pin `"0.4.0"`.
6. **Verify**, then ship: render first with **headless** (no window), then run
   native, then test web if targeted.

**Headless** (tests, docs images — real frames, no window):

```rust
use ryuko::{BoxOpts, Context};

let mut ctx = Context::headless(640, 480);
ctx.frame(1.0 / 60.0, |ui| {
    ui.column(BoxOpts::new().pad(20.0), |ui| ui.text("Rendered to memory"));
});
assert!(ctx.write_png("shot.png"));
```
`cargo test --workspace`; `cargo clippy --all-targets -- -D warnings`;
`cargo fmt`. (Headless rendering is real output checked against pixels/draw
data, not mockups.)

## Web / WASM (wasm32)

**Ryuko builds for `wasm32-unknown-unknown`, not only native.** `ryuko-sys`
compiles vendored CUI for wasm32 with **clang `--target=wasm32` + wasm-ld**;
CUI renders in the browser canvas.

Requirements:
```sh
rustup target add wasm32-unknown-unknown
```
clang + wasm-ld on PATH (+ `cargo`).

**Rust side** must be a **`cdylib`** module. Shipping in-repo template =
**`web/preview`** (own `[workspace]`, `crate-type=["cdylib"]`, `panic=
"abort"`, `opt-level="s"`, `lto`, `publish=false`, depends on `ryuko`):
Rust supplies scene/app callbacks; host `web_host.c` owns context, input,
pixels; `web/site/js/preview.js` (or an equivalent JS page) loads the `.wasm`
and drives it.

Contract (`web_host.h`; `web/preview/src/lib.rs` shows it): 
- `web_content_count()` — number of scenes/apps; `web_content_name(i)`
- `web_content_width/height(i)`, `web_content_accent(i)` (`-1` default),
  `web_content_theme(i)` (0 light / 1 dark / `-1` either), `web_content_warmup(i)`
- `web_content_input(i, ctx, f)` / `web_content_build(i, ctx, f)`; per frame:
  `f < 0` scripted input before warm-up (frame `-f - 1`); `f >= 0` build the
  UI. `web_content_build` = draw one frame's `ui.*` calls.
- **Rust wasm allocator**: `web/preview` routes Rust allocation through the C
  shim's `malloc`/`free` shim (its `ShimAlloc`); copy it.

**Build in-repo demo:** `python tools/build_web.py` (checks `cargo`, clang,
wasm-ld; `rustup target add wasm32-unknown-unknown`; `cargo build
--target wasm32-unknown-unknown --release`, clang wasm32 + wasm-ld shim,
output `web/site/wasm/ryuko-preview.wasm`); serve `web/site`; scenes keyed
by catalog id; components without a scene fall back to PNG shots. Rebuild
order matters: site asset hashes flow `index.html` → `app.js` → `preview.js`
→ `runtime.js`; `python tools/check_site.py`, `python tools/site.py` after
wasm. (Ryuko repo also has a `web_app.c` shim: a **plain-C** `cui_app_run`
web app pattern, not Ryuko's `App::new`/`app.frame`.) For **pure-C apps →
WASM**, use `cui-web`; web builds here are Ryuko→wasm32 against CUI's
wasm32 backend, no separate polished standalone template beyond `web/preview`.
Full web toolchain quirks for pure C are in `cui-web`.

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

- **API is 0.4 and will change** — nothing is frozen yet. Coverage (557/557)
  is *wrapping* completeness, separate from *API* stability.
- **Media is image only**; no video or audio. Image widgets are wrapped
  (`Texture`, `image`, `image_viewer`, `cropper`, `image_compare`); CUI has no
  audio/video widget — **absent in CUI itself, not merely unwrapped**. Comes
  from CUI, not Ryuko.
- **Parity is pinned to the vendored header**; upstream additions need a
  deliberate re-vendor + wrapper.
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
