# hyprtk-bar

**A modern, feature-complete taskbar for the Hyprland Wayland compositor** — built
with GTK3 and the layer-shell protocol. hyprtk-bar is the centrepiece of the
hyprtk desktop: it hosts app launchers, workspaces, a task list, system
monitoring, a system tray, quick settings and a built-in notification centre —
all themed live from your **pywal16** palette.

---

## Highlights

| | |
| --- | --- |
| **Modular bar** | Arrange modules across left / centre / right from the settings window — no config-file surgery |
| **Live theming** | One wallpaper drives the whole palette via pywal16; re-themes with **zero restart** |
| **Start menu** | Built in (the former standalone hyprtk-menu): search, favourites, recents, power bar, 4 layouts |
| **Arc menu** | A radial FAB overlay (Android Material style) |
| **Task list** | Pinned + running apps, hover previews, click to focus, middle-click to close |
| **Notification centre** | Its own `org.freedesktop.Notifications` daemon — toasts + history, **no separate daemon** |
| **System tray** | Full StatusNotifier (SNI) support, native `com.canonical.dbusmenu` menus |
| **Quick settings** | Wi-Fi / Bluetooth / volume / brightness flyout |
| **System monitor** | Mission-Center-style dialog with live CPU/RAM/disk/network/GPU graphs |
| **Desktop widgets** | Free-floating clock, weather, audio visualizer, hard disks, network, CPU/RAM and system info — drag to place, snap into groups, never overlay the bar |
| **Multi-monitor** | One bar per monitor, each with its own active workspace |

---

## Install

```bash
git clone https://github.com/hyprtk/hyprtk-bar.git
cd hyprtk-bar
./install.sh
```

This detects your package manager, installs the system deps, builds a
`--system-site-packages` virtualenv in `~/.local/share/hyprtk-bar/`, drops a
`hyprtk-bar` launcher on `~/.local/bin`, and vendors pywal16 so `wal` works with
no separate install.

See **[Installation](Installation)** for flags, autostart and uninstall.

---

## Wiki contents

### Onboarding

| Page | For |
| --- | --- |
| **[Installation](Installation)** | Requirements → install → autostart → uninstall |
| **[Architecture](Architecture)** | How the bar is put together (principal-level overview) |
| **[Portability](Portability)** | The per-distro dependency model and feature matrix |

### Using it

| Page | Covers |
| --- | --- |
| **[Configuration](Configuration)** | `~/.config/hyprtk-bar/config.json` reference |
| **[Modules](Modules)** | Every module id, its options and behaviour |
| **[Theming](Theming)** | pywal / imported / manual palettes and the Theme Manager |
| **[Menus](Menus)** | The start menu (4 layouts) and the arc menu |
| **[Notifications](Notifications)** | The built-in notification daemon and centre |
| **[System Tray](System-Tray)** | StatusNotifier items and native DBusMenu |
| **[Panels](Panels)** | Quick settings, system monitor, calendar, clipboard, window title |
| **[Desktop Widgets](Desktop-Widgets)** | Free-floating clock / weather / visualizer / disks / network / CPU-RAM / sysinfo, snapping and placement |
| **[Settings Window](Settings-Window)** | The live settings dialogue, tab by tab |
| **[Troubleshooting](Troubleshooting)** | Common problems and fixes |

### Internals

| Page | Covers |
| --- | --- |
| **[Installer Internals](Installer-Internals)** | `install.sh` — deps, venv, self-test, autostart wiring |
| **[Bundling](Bundling)** | Vendored scripts and the bundled pywal16 |
| **[Development](Development)** | Project layout, running from source, the CI matrix |

---

## Companion wikis

hyprtk-bar is part of the hyprtk desktop suite. The full desktop installer and
Hyprland configuration are documented in the companion wiki:

| Project | What it is | Docs |
| --- | --- | --- |
| **hyprtk dots** | The any-distro Hyprland installer + desktop config that installs and autostarts the bar | **[hyprtk dots wiki ↗](https://github.com/hyprtk/dotfiles/wiki)** |
| **hyprtk-usb** | Write a hyprtk ISO to a USB stick (+ persistence) | [repository ↗](https://github.com/hyprtk/hyprtk-usb) |

---

## Requirements

- A **Hyprland** session (the bar drives `hyprctl` + the Hyprland event socket)
- **Python ≥ 3.10**
- **GTK3** and **gtk-layer-shell** (GObject-Introspection typelibs)
- **PyGObject** + **pycairo** from your package manager, **`dbus-next`** in the venv

---

## License

GPL-2.0 — see [LICENSE](https://github.com/hyprtk/hyprtk-bar/blob/main/LICENSE).
