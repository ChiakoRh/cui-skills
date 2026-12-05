---
name: cui-rust
description: >
  Build native desktop apps in Rust with Ryuko (repo ChiakoRh/Ryuko), the safe idiomatic Rust
  API over CUI's C99 immediate-mode engine: `ryuko` + `ryuko-sys` v0.4.0 on
  crates.io, typed `*_opts` builders, closure containers that can't be left
  unbalanced, no `unsafe` in the public API, no panics across FFI, every
  public `cui.h` function wrapped (557/557), vendored CUI 1.5.0, headless
  rendering, Windows-first. Use when building a CUI app in Rust or porting
  C/C++ CUI code to Rust. For native C/C++ use cui-app; same C app as WASM
  use cui-web; CSS-only web look use cui-style.
---
# cui-rust — Ryuko, the Rust binding for CUI

Ryuko is a **wrapper, not a new toolkit**: it reimplements no layout, text or
painting and adds no second renderer; everything CUI can do is one layer away.
Repo: `https://github.com/ChiakoRh/Ryuko`. Upstream CUI 1.5.0 is **vendored
untouched** inside `ryuko-sys/upstream/cui` (never edit it; a CUI upstream
change means deliberately re-vendor + rewrap; `tools/coverage.py` keeps the
count honest).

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
`text-shaping` (default on). Windows (MSVC) tested; Linux (X11) and macOS
(Cocoa) build paths exist but are untested. (No WASM target — web apps are
`cui-web`.)

## Model (same as CUI, Rust-shaped)

- **Component = method call**; it draws itself, handles input, returns what
  happened (`ui.button` → `true` on the clicked frame).
- **State = your variables**; the screen is re-described every frame; no
  widgets to create/keep/update.
- **Containers = closures**; a `Drop` guard ends the container, so `return`
  or panic can't leave CUI unbalanced.
- **`*_opts` builders**: every CUI `*_opts` has a Rust mirror with `Default`;
  name only what you change (`BoxOpts::new().pad(24.0).gap(12.0)`).
- **Safe by default**: `unsafe` only inside `ryuko-sys` / the FFI edge; no
  panic crosses the boundary.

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

**Headless** (tests, docs images — real frames, no window):

```rust
use ryuko::{BoxOpts, Context};

let mut ctx = Context::headless(640, 480);
ctx.frame(1.0 / 60.0, |ui| {
    ui.column(BoxOpts::new().pad(20.0), |ui| ui.text("Rendered to memory"));
});
assert!(ctx.write_png("shot.png"));
```

## Theming / styling

Same CUI token system and theming as `cui-app` (`docs/theming.md` in Ryuko);
native renderer, **not** the `cui-style` CSS layer. Names follow CUI's own,
option structs track the vendored `cui.h`, so they move when it moves.

## Source of truth

Local clone `Ryuko` (or read the published crate): `README.md`,
`docs/getting-started.md`, `docs/reference.md`, `docs/migration.md`
(C→Rust porting), `docs/theming.md`, `docs/integration.md`, per-area docs
(`layout`, `forms`, `data`, `charts`, `chat`, `files`, `creative`, `devtools`),
and `examples/`. C semantics of a wrapped call = the pinned `cui.h` inside
`ryuko-sys/upstream/cui`; the `cui-app` skill documents those semantics
against upstream CUI.

## Limitations

- **API is 0.4 and will change** — nothing is frozen yet.
- **Media is image only**; no video/audio (`Texture`, `image`, `image_viewer`,
  `cropper`, `image_compare` are wrapped).
- **Parity is pinned to the vendored header**; upstream additions need a
  deliberate re-vendor + wrapper.
- **No accessibility tree** — CUI draws its own components; no screen-reader
  tree. Not suitable for apps that must be accessible to blind users.
- **Windows first**; Linux/macOS untested.

## Building Ryuko itself (not needed to *use* it)

Workspace `ryuko-sys` + `ryuko` + `examples`; `cargo test --workspace`;
gates: `cargo fmt --all`, `cargo clippy --workspace --all-targets -- -D
warnings`, `python tools/coverage.py --missing`. Regenerate bindings after
re-vendoring: `cargo run -p ryuko-sys --example regen-bindings`. See the
repo's own `AGENTS.md`, `PLAN.md`, `memory.md`. Demo bins:
`cargo run -p ryuko-examples --bin hello`. Live component catalog/site:
`docs/` + `web/`, served from `web/site`.
