---
name: cui-setup
description: >
  Set up the CUI skill suite on a fresh machine: asks which branches the user
  needs (cui-app / cui-web / cui-py / cui-style), checks for git, CMake, clang
  and Python, installs only the missing tools for their OS, clones the CUI
  project, records paths.json, and verifies each branch. Use for first-time
  setup: "set up the CUI skills", "cui setup", "install CUI skills", or when
  another cui-* skill reports a missing tool or a missing clone.
---
# cui-setup

Set up the CUI skill suite for this machine. Adapt paths and package
commands to the OS. Do **not** install anything the chosen skills don't need.

## Flow

1. **Ask the user which skill branch they want** (they may pick more):
   - `cui-app` — native C/C++ desktop app
   - `cui-web` — that same C app as WebAssembly in the browser
   - `cui-py` — desktop app in Python (nexa)
   - `cui-style` — plain HTML/CSS UI in the CUI look (no build at all)
   - `cui-rust` — native app in **Rust** (Ryuko binding; `ryuko = "0.4.0"` from
     crates.io, no cloned CUI needed — CUI 1.5.0 is vendored inside)
2. **Check what already exists** — run once: `git --version`,
   `cmake --version`, `clang --version` (for `cui-web` also
   `clang --print-targets` and look for `wasm32`), `python --version`;
   for `cui-rust` also `rustc --version` / `cargo --version`.
   Report what's present before installing anything.
3. **Install only the missing tools for the chosen branches:**
   - Debian/Ubuntu: `sudo apt install git cmake clang lld llvm python3`
   - Fedora/RHEL: `sudo dnf install git cmake clang lld llvm python3`
   - Arch: `sudo pacman -S git cmake clang lld llvm python`
   - openSUSE: `sudo zypper install git cmake clang lld llvm python3`
   - Alpine: `sudo apk add git cmake clang lld llvm python3 build-base`
   - macOS: `brew install git cmake llvm python` (LLVM provides `wasm-ld`)
   - Windows: install git, CMake, LLVM, Python from official installers;
     Visual Studio Build Tools (MSVC) for `cui-app`.
   - `cui-style` alone needs nothing.
   - `cui-rust` needs a Rust toolchain (`rustup` / https://rustup.rs; Rust 1.75+)
     plus a C compiler; no LLVM, no CMake, no CUI clone.
4. **Clone the projects** (skip a clone if not needed for the chosen
   branches — `cui-py` works with `pip install nexa-ui` alone):
   ```sh
   git clone https://github.com/yappologistic/CUI.git   # cui-app, cui-web
   git clone https://github.com/x017/nexa.git           # cui-py development only
   ```
   Put them where the user wants (suggest `~/Git/CUI`, `~/Git/nexa`).
5. **Record the clone paths** in `paths.json` at the root of this skill
   suite (create the file if missing; use the JSON shape from the README).
6. **Install the skills themselves** for any chosen branch the agent doesn't
   have yet:
   ```sh
   npx -y skills add ChiakoRh/cui-skills --skill cui-app cui-web cui-py cui-style cui-rust -y
   ```
   (keep only the chosen ones; the skills CLI copies into the agent's own
   skills directory).
7. **Verify** one cheap check per branch:
   - `cui-app`: `cmake --version`, or configure the template
   - `cui-web`: `clang --print-targets | grep wasm32`
   - `cui-py`: `python -c "import nexa"` (after install)
   - `cui-style`: nothing to verify
   - `cui-rust`: scratch `cargo new`, add `ryuko = "0.4.0"`, `cargo build`

Finish with a table: branch → tools found/installed → clone path →
verified or not.
