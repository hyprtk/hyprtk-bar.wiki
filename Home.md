# hyprtk-bar

> **Retired.** This GTK3 bar is no longer part of the desktop; the
> current bar is **hyprtk-bar-qt** (Qt6/QML on Quickshell) —
> [wiki ↗](https://github.com/hyprtk/hyprtk-bar-qt/wiki) ·
> [repository ↗](https://github.com/hyprtk/hyprtk-bar-qt).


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

---

## Part of the hyprtk suite

hyprtk is one desktop kept in twelve repositories — this wiki documents one of
them, and every project installs or configures part of the same pywal-themed,
Arch-first Hyprland setup:

| project | what it is |
| --- | --- |
| [**dotfiles**](https://github.com/hyprtk/dotfiles) | the desktop itself: the any-distro installer, the Hyprland Lua config, themes and 60+ scripts |
| [**hyprtk-bar-qt**](https://github.com/hyprtk/hyprtk-bar-qt) | the Qt6/QML (Quickshell) bar: launcher, notifications, tray, quick settings, desktop widgets |
| [**hyprtk-fm**](https://github.com/hyprtk/hyprtk-file-manager) | the Qt6/QML file manager — default for `Super+F` and `inode/directory` |
| [**hyprtk-editor**](https://github.com/hyprtk/hyprtk-editor) | the Qt Quick text editor — default for `text/plain` and `text/markdown` |
| [**hyprtk-term**](https://github.com/hyprtk/hyprtk-term) | the Qt Quick terminal: libvterm core, tabs, scrollback search, pywal palette |
| [**hyprtk-calc**](https://github.com/hyprtk/hyprtk-calc) | the Qt Quick calculator: exact decimal arithmetic, three modes |
| [**hyprtk-shot**](https://github.com/hyprtk/hyprtk-shot) | the screenshot tool: frozen overlay, crop grips, annotations, window picker, pin to screen |
| [**hyprtk-rec**](https://github.com/hyprtk/hyprtk-rec) | the screen recorder: wf-recorder/wl-screenrec, mixed audio, GIF, trim, HUD |
| [**hyprtk-system-manager**](https://github.com/hyprtk/hyprtk-system-manager) | the suite's System Settings: displays, users, appearance, fonts, network, updates and suite app settings |
| [**config-manager**](https://github.com/hyprtk/hyprtk-hyprland-config-manager) | the Hyprland settings GUI, opened from the bar's Settings |
| [**hyprtk-usb**](https://github.com/hyprtk/hyprtk-usb) | writes a hyprtk ISO to a USB stick, with optional persistence |
| [**Hyprtk-ISO-Creator**](https://github.com/hyprtk/Hyprtk-ISO-Creator) | builds the installable ISO: `airootfs`, package lists, first-run seed |

Wikis: [dots wiki](https://github.com/hyprtk/dotfiles/wiki) · [bar-qt wiki](https://github.com/hyprtk/hyprtk-bar-qt/wiki) · [file-manager wiki](https://github.com/hyprtk/hyprtk-file-manager/wiki)
