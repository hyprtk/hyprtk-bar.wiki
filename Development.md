# Development

> **Archived.** hyprtk-bar is retired — the desktop's bar is now **[hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt/wiki)**. This page documents the GTK4 bar and is kept for reference.

hyprtk-bar is a Python (PyGObject/GTK4) application — GTK3 was the starting
point, and a `HYPRTK_GTK=3` escape hatch survived the port, but GTK4 is the
target. This page covers running it
from source, the CI matrix and how to contribute.

---

## Running from source

The app is a standard Python package under `src/`, run as a module:

```bash
git clone https://github.com/hyprtk/hyprtk-bar.git
cd hyprtk-bar
python3 -m venv --system-site-packages .venv
.venv/bin/pip install dbus-next
.venv/bin/python -m hyprtk_bar --verbose
```

`--verbose` enables debug logging; `--print-config` dumps the resolved config as
JSON and exits (`src/hyprtk_bar/__main__.py:254`).

The **`--system-site-packages`** flag is essential: PyGObject/pycairo come from
the system (they have no wheels), and the bar's scripts expect the bundled `wal`.
`proc.bootstrap_environment()` puts `~/.local/bin` on PATH and exports
`HYPRTK_WAL` at startup (`src/hyprtk_bar/__main__.py:273`).

### Nix dev shell

The flake provides a dev shell with the whole GTK/layer-shell stack and `wal`
exposed from the vendored tree (`flake.nix:22`):

```bash
nix develop
```

---

## Project layout

See **[Architecture](Architecture#project-layout)** for the full module map.
In brief:

- `src/hyprtk_bar/` — the application (bar, modules, overlays, IPC, services)
- `scripts/` — the bundled shell scripts (theme, rofi, updates, toggles)
- `themes/` — bundled `hyprtk*` bar themes
- `assets/` — fonts, layout CSS, screenshots
- `vendor/pywal16/` — the vendored pywal16 (`VENDOR.md` records provenance)
- `install.sh` — the installer
- `derivation.nix` / `flake.nix` — the Nix package

---

## CI: the install matrix

`.github/workflows/install-matrix.yml` proves the installer works on every family
by running, in a container per distro:

1. **`./install.sh --dry-run`** — detection + dependency report.
2. **`./install.sh --no-extras`** — a real install of the core typelibs +
   PyGObject via the package manager and the `--system-site-packages` venv.
3. **Bundled pywal16 self-test** — asserts `venv/bin/wal` runs.
4. **Import self-test** — imports `Gtk`, `GtkLayerShell` and `hyprtk_bar` in the
   installed venv (the same check the installer's own self-test performs).

Families exercised: **Arch, Debian bookworm, Ubuntu noble, Fedora,
openSUSE Tumbleweed, Void, Alpine** (`install-matrix.yml:18`). Gentoo and NixOS
are handled separately (not package-manager-detectable in a throwaway container).

```mermaid
flowchart LR
    P["push / PR"] --> M["install-matrix"]
    M --> D["--dry-run"]
    D --> I["--no-extras install"]
    I --> W["wal self-test"]
    W --> G["import Gtk + GtkLayerShell + hyprtk_bar"]
```

---

## Adding a module

A module is a GTK widget registered in `Bar` (`src/hyprtk_bar/bar.py:108`) and
placed by a module id in `layout`. To add one:

1. Build the widget class (see e.g. `src/hyprtk_bar/clock.py`).
2. Register it in `Bar` so it appears in `Bar._widgets` by id.
3. Add its id to the valid-module set in `config.py` (so `layout` validation and
   the Settings → Modules tab accept it).
4. Add its default options to `DEFAULTS` (`src/hyprtk_bar/config.py:147`).

Module glyphs are Nerd Font codepoints sized by the Fonts tab's *Icon size*
setting.

---

## Versioning

The version lives in `pyproject.toml` and `derivation.nix`; user-visible changes
are recorded in
[`CHANGELOG.md`](https://github.com/hyprtk/hyprtk-bar/blob/main/CHANGELOG.md)
(keep-a-changelog style, `Added` / `Changed` / `Fixed`).

---

## License

GPL-2.0.

---

## See also

- **[Architecture](Architecture)** — the module map in detail
- **[Installer Internals](Installer-Internals)** — `install.sh`
- **[Portability](Portability)** — the per-distro model
