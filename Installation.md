# Installation

> **Archived.** hyprtk-bar is retired — the desktop's bar is now **[hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt/wiki)**. This page documents the GTK4 bar and is kept for reference.

> Nothing here should be installed: the suite no longer provisions the GTK bar,
> and the package set it assumed (rofi, Thunar, …) has since left the desktop.

hyprtk-bar installs itself with a single bundled script. This page covers the
requirements, what the installer does, the flags, autostart and uninstall. For
the per-distro dependency model see **[Portability](Portability)**; for the
script's internals see **[Installer Internals](Installer-Internals)**.

---

## Requirements

| Need | Why |
| --- | --- |
| A **Hyprland** session | The bar talks to the compositor through `hyprctl` and the Hyprland event socket (`PORTABILITY.md:3`) |
| **Python ≥ 3.10** | The bar is a PyGObject application |
| **GTK4** + **gtk4-layer-shell ≥ 1.0** | GI typelibs — the bar anchors with the layer-shell protocol |
| **PyGObject** + **pycairo** | Installed from the distro, **not** pip (no binary wheels exist) |
| **`dbus-next`** | Pure-Python; pip-installed into the venv |

`install.sh` installs all of the system pieces for you.

---

## Install

```bash
git clone https://github.com/hyprtk/hyprtk-bar.git
cd hyprtk-bar
./install.sh
```

### What it does

1. **Detects the package manager** and installs any missing system dependencies
   (`install.sh:113` — a `DEPS` map per family, skipped when already present).
2. **Creates `~/.local/share/hyprtk-bar/`** with a `--system-site-packages`
   virtualenv and copies in the source (`install.sh:490`, `install.sh:501`).
3. **Pip-installs `dbus-next`** and editable-installs the bar with `--no-deps` —
   PyGObject/pycairo come from the system, so **no compiler is required**
   (`install.sh:503`).
4. **Drops a `hyprtk-bar` launcher** on `~/.local/bin` (`install.sh:509`).
5. **Vendors pywal16** and drops a `wal` launcher — no separate AUR/PyPI pywal
   install (`install.sh:515`).
6. **Installs a desktop entry** and wires **Hyprland autostart**
   (`install.sh:583`, `install.sh:586`).

It also installs the bundled **Symbols Nerd Font** (glyph icons), the
**hyprtk\* bar themes**, and a few **wallpapers**
(`install.sh:452`, `install.sh:465`, `install.sh:474`).

> **Your config is preserved across updates.** The live `config.json` is backed
> up before the install and restored if it goes missing
> (`install.sh:481`).

### Self-test

Before finishing, the installer imports GTK + `GtkLayerShell` inside the venv and
**fails loudly** if it cannot — catching the common Arch case where GDK's xlib
typelib is missing (`install.sh:595`). It then checks that the bundled `wal`
runs (`install.sh:611`).

---

## Flags

| Flag | Effect |
| --- | --- |
| *(none)* | Full install: system deps + optional feature binaries + venv |
| `--dry-run` | Report requirements and what is missing; change nothing (`install.sh:67`) |
| `--no-deps` | Skip system package installation (implies `--no-extras`) (`install.sh:72`) |
| `--no-extras` | Install core typelibs only; skip optional feature binaries (`install.sh:77`) |
| `--wal-only` | Provision just the bundled pywal16 (vendor tree + venv + `wal`) and exit (`install.sh:82`) |
| `--uninstall` | Remove the bar, its launchers, desktop entry and autostart block (`install.sh:36`) |
| `--help` | Usage |

`--wal-only` is what the hyprtk dotfiles' `1-install.sh` calls early, before its
own pywal init steps and the later full bar install
([hyprtk dots wiki ↗](https://github.com/hyprtk/dotfiles/wiki/Installation)).

### Optional feature binaries (`EXTRAS`)
The extras install the subprocess tools each feature uses — NetworkManager,
BlueZ, PipeWire/WirePlumber, `brightnessctl`, `dmidecode`, `pciutils`,
`cliphist`, `wl-clipboard`, `rofi`, `libnotify`, `wob`, `papirus-icon-theme`,
`polkit`, `awww`, `matugen` (`install.sh:142`). On Arch, `papirus-folders` comes
from the AUR (`install.sh:154`).

---

## NixOS

Use the flake:

```bash
nix run github:hyprtk/hyprtk-bar
```

or add it as an input:

```nix
inputs.hyprtk-bar.url = "github:hyprtk/hyprtk-bar";
```

The derivation (`derivation.nix`) installs the bar, its assets/scripts/themes and
the bundled Nerd Font into the store and surfaces the data dir via
`HYPRTK_BAR_DATA_DIR`; config stays at `~/.config/hyprtk-bar/config.json`. The
flake also provides a dev shell with `wal` exposed from the vendored tree
(`flake.nix:22`).

---

## Autostart with Hyprland

`install.sh` adds an autostart block to `~/.config/hypr/autostart.lua` (or
`hyprland.lua`) automatically, and removes it on `--uninstall`
(`install.sh:524`). To do it by hand:

**Lua config** (hyprtk dotfiles):

```lua
hl.on("hyprland.start", function()
    hl.exec_cmd("awww-daemon &")
    hl.exec_cmd("~/.local/share/hyprtk-bar/scripts/wal-watcher.sh &")
    hl.exec_cmd("~/.local/bin/hyprtk-bar &")
end)
```

**Plain `hyprland.conf`:**

```
exec-once = $HOME/.local/bin/hyprtk-bar
```

The bar **locks itself to a single instance** — a second launch simply exits
(`src/hyprtk_bar/__main__.py:47`).

---

## Keybindings

Hyprland keybindings can't talk to the bar directly, so `install.sh` drops three
tiny scripts on `~/.local/bin` that forward a **signal** to the running bar
(`install.sh:570`):

| Script | Signal | Feature |
| --- | --- | --- |
| `hyprtk-bar-menu-toggle.sh` | `SIGUSR1` | start menu |
| `hyprtk-bar-arc-toggle.sh` | `SIGUSR2` | arc menu |
| `hyprtk-bar-clipboard-toggle.sh` | `SIGHUP` | clipboard history |

```lua
hl.bind("SUPER + SPACE",    hl.dsp.exec_cmd("~/.local/bin/hyprtk-bar-menu-toggle.sh"))
hl.bind("SUPER + CTRL + M", hl.dsp.exec_cmd("~/.local/bin/hyprtk-bar-arc-toggle.sh"))
hl.bind("SUPER + CTRL + C", hl.dsp.exec_cmd("~/.local/bin/hyprtk-bar-clipboard-toggle.sh"))
```

Every other feature is opened by clicking its glyph in the bar. See
**[Menus](Menus)**.

---

## Uninstall

```bash
./install.sh --uninstall
```

Removes `~/.local/share/hyprtk-bar/`, the `~/.local/bin` launchers, the desktop
entry, the bundled font and the autostart block (`install.sh:36`).

---

## See also

- **[Configuration](Configuration)** — the config file the installer preserves
- **[Portability](Portability)** — the per-distro dependency mapping
- **[Troubleshooting](Troubleshooting)** — if the bar does not appear
