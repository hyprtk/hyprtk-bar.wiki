# hyprtk-bar

> **Archived.** hyprtk-bar is retired. This wiki documents the **GTK4** taskbar
> that served the hyprtk desktop until it was replaced by
> **[hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt)** (Qt6/QML on
> Quickshell). The repository is archived and read-only, its last release was
> **0.4.10**, and nothing in the suite installs it any more.
>
> **Installing today? Go to the [hyprtk-bar-qt wiki](https://github.com/hyprtk/hyprtk-bar-qt/wiki).**

**hyprtk-bar was** a taskbar for the Hyprland Wayland compositor — Python with
**PyGObject** and **GTK4** on `gtk4-layer-shell`. It hosted the app menus,
workspaces, a task list, system monitoring, a system tray, quick settings and a
built-in notification centre, themed live from the **pywal16** palette.

Everything below is a record of that bar. Some of what it depended on — the
rofi app menu, Thunar as the file manager — has since left the desktop as well,
so treat the instructions here as history rather than a path to a working setup.

---

## What replaced it

| | |
| --- | --- |
| **Current bar** | [hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt) — the same feature set rewritten on Qt: QML presentation on [Quickshell](https://quickshell.org/) with a Python backend |
| **Documentation** | [hyprtk-bar-qt wiki ↗](https://github.com/hyprtk/hyprtk-bar-qt/wiki) |
| **Desktop role** | unchanged — one bar per monitor, modules left / centre / right, its own notification daemon, SNI tray, quick settings, desktop widgets |
| **Retired** | **2026-10-13**, with **0.4.10** as the last release; the suite's remaining GTK-era pieces (the rofi-based launcher) went in **v1.5.0** on 2026-11-16 |

If you arrived here from a link, follow the bar-qt wiki; the GTK bar's module
names, `.rasi` palettes and pywal hooks do not exist in the current install.

---

## Why this wiki still exists

The Qt bar covers the same feature set — the same modules, the same left /
centre / right layout model, the same settings pages — and its launcher themes
were ported from this bar's `.rasi` palettes. The pages here record how that bar
behaved and what it depended on, which is what the rewrite was measured against.
They are kept as an archive: not maintained, and not updated for anything after
the retirement.

---

## What it did

| | |
| --- | --- |
| **Modular bar** | Arrange modules across left / centre / right from the settings window |
| **Live theming** | One wallpaper drove the whole palette via pywal16; re-themed with zero restart |
| **Start menu** | Built in (the former standalone hyprtk-menu): search, favourites, recents, power bar, 4 layouts |
| **Arc menu** | A radial FAB overlay (Android Material style) |
| **Task list** | Pinned + running apps, hover previews, click to focus, middle-click to close |
| **Notification centre** | Its own `org.freedesktop.Notifications` daemon — toasts + history, no separate daemon |
| **System tray** | StatusNotifier (SNI) items with native `com.canonical.dbusmenu` menus |
| **Quick settings** | Wi-Fi / Bluetooth / volume / brightness flyout |
| **System monitor** | Mission-Center-style dialog with live CPU/RAM/disk/network/GPU graphs |
| **Desktop widgets** | Free-floating clock, weather, audio visualizer, disks, network, CPU/RAM, sysinfo — drag to place, snap into groups |
| **Multi-monitor** | One bar per monitor, each with its own active workspace |

---

## Archive contents

### Onboarding

| Page | Covered |
| --- | --- |
| **[Installation](Installation)** | What the installer needed and did — read as history |
| **[Architecture](Architecture)** | How the bar was put together |
| **[Portability](Portability)** | The per-distro dependency model (GTK4 + gtk4-layer-shell) |

### Using it

| Page | Covered |
| --- | --- |
| **[Configuration](Configuration)** | `~/.config/hyprtk-bar/config.json` |
| **[Modules](Modules)** | Every module id and its options |
| **[Theming](Theming)** | pywal / imported / manual palettes, the Theme Manager |
| **[Menus](Menus)** | The start menu (4 layouts) and the arc menu |
| **[Notifications](Notifications)** | The built-in notification daemon and centre |
| **[System Tray](System-Tray)** | StatusNotifier items and DBusMenu |
| **[Panels](Panels)** | Quick settings, system monitor, calendar, clipboard, window title |
| **[Desktop Widgets](Desktop-Widgets)** | Free-floating widgets, snapping and placement |
| **[Settings Window](Settings-Window)** | The live settings dialog, tab by tab |
| **[Troubleshooting](Troubleshooting)** | Problems it had and their fixes |

### Internals

| Page | Covered |
| --- | --- |
| **[Installer Internals](Installer-Internals)** | `install.sh` — dependency maps, venv, self-test, autostart |
| **[Bundling](Bundling)** | Vendored scripts and the bundled pywal16 |
| **[Development](Development)** | Project layout, running from source, the CI matrix |

---

## Requirements (as archived)

- A **Hyprland** session (the bar drove `hyprctl` and the Hyprland event socket)
- **Python ≥ 3.10**
- **GTK4** and **gtk4-layer-shell ≥ 1.0** (GObject-Introspection typelibs)
- **PyGObject** + **pycairo** from the package manager, **`dbus-next`** in the venv

A GTK3 escape hatch existed during the port (`HYPRTK_GTK=3`), but GTK4 was the
target and is what the installer provisioned.

---

## License

GPL-2.0 — see [LICENSE](https://github.com/hyprtk/hyprtk-bar/blob/main/LICENSE).

---

## Part of the hyprtk suite

hyprtk is one desktop kept in twelve repositories — this wiki documents one of
them, retired though it is:

| project | what it is |
| --- | --- |
| [**dotfiles**](https://github.com/hyprtk/dotfiles) | the desktop itself: the any-distro installer, the Hyprland Lua config, themes and 60+ scripts |
| [**hyprtk-bar-qt**](https://github.com/hyprtk/hyprtk-bar-qt) | the Qt6/QML (Quickshell) bar — **the current bar** |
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
