# Installer Internals

> **Archived.** hyprtk-bar is retired — the desktop's bar is now **[hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt/wiki)**. This page documents the GTK4 bar and is kept for reference.

`install.sh` is a single ~650-line bash script that installs hyprtk-bar on any
supported distribution. This page explains its structure. For the *results* see
**[Portability](Portability)**; for the user-facing side see
**[Installation](Installation)**.

---

## Flow

```mermaid
flowchart TD
    A["parse flags"] --> B["detect_pkg_manager"]
    B --> C{"--dry-run?"}
    C -->|yes| D["report requirements, exit"]
    C -->|no| E["install DEPS<br>(GI typelibs + Python bindings)"]
    E --> F["check gtk4-layer-shell &gt;= 1.0"]
    F --> G["install EXTRAS<br>(feature binaries)"]
    G --> H["--wal-only? → provision wal, exit"]
    H --> I["Nerd font · themes · wallpapers"]
    I --> J["back up live config"]
    J --> K["copy src/assets/scripts/vendor"]
    K --> L["create venv + pip dbus-next<br>+ editable install"]
    L --> M["launchers · autostart · desktop entry"]
    M --> N["self-test: import GTK + layer shell"]
    N --> O["link into /usr/local/bin if needed"]
```

---

## Detection and maps

`detect_pkg_manager` (`install.sh:95`) returns `pacman` / `apt` / `dnf` /
`zypper` / `xbps` / `apk` / `emerge` / `nix` / `none`.

Two associative arrays drive installation:

- **`DEPS`** — the system runtime deps per manager: GI typelibs + Python GI
  bindings + venv tooling (`install.sh:113`). On **openSUSE** the Python entries
  are rewritten to versioned names (`python313-gobject`) for the running
  interpreter (`install.sh:130`). On **Void/Alpine** the typelibs come from
  `-devel`/`-dev` subpackages (`install.sh:118`).
- **`EXTRAS`** — the optional feature binaries (NetworkManager, BlueZ,
  PipeWire/WirePlumber, `brightnessctl`, `dmidecode`, `cliphist`, `rofi`,
  `wib`, `papirus-icon-theme`, `polkit`, …) (`install.sh:142`), plus
  **`EXTRAS_AUR`** for Arch (`papirus-folders`) (`install.sh:154`).

---

## Dependency checks

- `typelib_present` scans the GI repository dirs for a typelib
  (`install.sh:157`).
- `deps_ok` requires **`Gtk-4.0`**, **`Gtk4LayerShell-1.0`** *and* **`xlib-2.0`** —
  the last is needed to import Gtk at all (PyGObject pulls GDK's GdkX11 in)
  (`install.sh:168`).
- `layer_shell_new_enough` imports `Gtk4LayerShell` and requires **≥ 1.0**;
  `warn_layershell` prints the source-build steps otherwise
  (`install.sh:186`, `install.sh:190`).
- `run_root` uses `sudo` (or runs directly as root) (`install.sh:199`).

---

## The venv (why `--system-site-packages`)

PyGObject and pycairo publish **no binary wheels**, so a plain venv pip-install
would build them from source on every distro — needing a C compiler + GI/cairo
headers. Instead the installer installs the distro's own PyGObject/pycairo via
`DEPS`, creates the venv with `--system-site-packages`, and pip-installs only the
pure-Python **`dbus-next`** plus the bar itself (`--no-deps`)
(`install.sh:496`).

The `hyprtk-bar` launcher is a tiny shell script that execs the venv Python
(`install.sh:509`):

```bash
#!/bin/bash
exec "$INSTALL_DIR/venv/bin/python3" -m hyprtk_bar "$@"
```

---

## Config preservation

An update must never reset customisations. The live `config.json` is backed up to
`config.json.bak` before the install, and restored if it goes missing afterwards
(`install.sh:481`, `install.sh:588`).

---

## Autostart wiring

`configure_autostart` (`install.sh:524`) edits `~/.config/hypr/autostart.lua`
(or `hyprland.lua`):

- removes any previously-added block so it can be upgraded in place;
- **leaves an existing `hyprtk-bar` autostart alone** (e.g. the dotfiles' own);
- only adds the wallpaper daemon + `wal-watcher.sh` lines when `awww` or `swww`
  is actually installed.

The added block is fenced with `-- >>> hyprtk-bar autostart` markers, which
`--uninstall` removes.

---

## Self-test

After installing, the script imports **GTK + `GtkLayerShell`** inside the venv and
**exits non-zero** with a clear cause if that fails — catching the Arch case where
GDK's xlib typelib is missing (`install.sh:595`). It then checks the bundled
`wal` runs (`install.sh:611`).

---

## PATH reachability

`~/.local/bin` is not on PATH by default on a fresh Arch, and Hyprland's
autostart doesn't source shell rc files. When it is missing, the installer links
the launcher (and toggle scripts, and `wal`) into `/usr/local/bin`, which is
always on PATH (`install.sh:623`).

---

## See also

- **[Installation](Installation)** — the flags and what they do
- **[Portability](Portability)** — the package mapping in full
- **[Bundling](Bundling)** — what gets vendored and why
