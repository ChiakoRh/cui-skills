---
description: Set up the CUI skills (cui-app / cui-web / cui-py / cui-style / cui-rust) — asks what the user needs, installs only that chain, clones the projects, records paths.
---

# cui-setup

Follow the flow in the **`cui-setup`** skill (it ships with the suite, so it
is already installed if this command is): ask which branches the user wants
(`cui-app` / `cui-web` / `cui-py` / `cui-style` / `cui-rust`), check for git / CMake /
clang / Python, install only the missing tools for their OS (Debian, Fedora,
Arch, openSUSE, Alpine, macOS, Windows — see the skill for the exact
commands), clone what the chosen branches need, record `paths.json`, verify
one check per branch, and finish with a table: branch → tools → clone path →
verified or not.
