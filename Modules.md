# Modules

> **Archived.** hyprtk-bar is retired — the desktop's bar is now **[hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt/wiki)**. This page documents the GTK4 bar and is kept for reference.

The bar is assembled from modules placed into three sections — **left**,
**centre**, **right** — by the `layout` block in
**[Configuration](Configuration)**. Each module is a widget cached in
`Bar._widgets` and moved between sections by the **[Settings Window](Settings-Window)**.

---

## Module catalogue

| Id | Module | What it shows | Source |
| --- | --- | --- | --- |
| `start_button` | Start button | Opens the in-bar start menu | `src/hyprtk_bar/bar.py:47` |
| `quicklinks` | Quick links | Launcher buttons with Nerd Font glyphs | `src/hyprtk_bar/quicklinks.py` |
| `workspaces` | Workspaces | Workspace chips (occupied/empty, active highlighted) | `src/hyprtk_bar/workspaces.py` |
| `tasklist` | Task list | Pinned + running apps with hover previews | `src/hyprtk_bar/tasklist.py` |
| `window` | Active window | Title of the focused window (fixed width) | `src/hyprtk_bar/window.py` |
| `updates` | Updates | Package-update indicator (distro-agnostic) | `src/hyprtk_bar/updates.py` |
| `sysmon` | System monitor | CPU / RAM / disk readout; click for the dialog | `src/hyprtk_bar/sysmon.py` |
| `kbstate` | Keyboard state | Caps Lock / Num Lock indicators | `src/hyprtk_bar/kbstate.py` |
| `clock` | Clock | Time, date and a calendar popup | `src/hyprtk_bar/clock.py` |
| `notifications` | Bell | Unread badge + the notification centre | `src/hyprtk_bar/notifications.py` |
| `tray` | System tray | StatusNotifier (SNI) items | `src/hyprtk_bar/tray.py` |
| `quicksettings` | Quick settings | Wi-Fi / BT / volume / brightness flyout | `src/hyprtk_bar/quicksettings.py` |

There is also a **show-desktop strip** at the pill's end (`show_desktop`,
default `true`) that minimises/restores every window on the active workspace
(`README.md:32`).

---

## start_button

Opens the in-bar start menu (`Super + Space`, or click). Options:

```json
"center": {
  "start_button": true,
  "start_icon": "view-grid-symbolic",
  "start_glyph": "\uf015",
  "start_command": "~/.local/bin/hyprtk-bar-menu-toggle.sh",
  "pinned": []
}
```

`start_glyph` is a Nerd Font glyph (default `\uf015`, fa-home). See
**[Menus](Menus)**.

---

## quicklinks

A row of launcher buttons. Defaults (`src/hyprtk_bar/config.py:101`):

| Link | Glyph | Left-click | Right-click |
| --- | --- | --- | --- |
| Apps menu | `\uf00a` | rofi apps menu | — |
| Terminal | `\uf120` | preferred terminal | — |
| File manager | `\uf07c` | preferred file manager | — |
| Web browser | `\uf0ac` | preferred browser | — |
| Wallpaper | `\uf03e` | Theme Manager | random wallpaper |
| Clipboard history | `\uf0ea` | in-bar clipboard dialogue | — |
| Screenshot | `\uf083` | screenshot tool | — |

Options: `glyph_font` (default `Symbols Nerd Font` — must contain the glyphs),
`glyph_color` (`accent`, `fg`/`foreground`, `running`, or a CSS colour),
`icon_size` (`0` = follow the global icon size), and `links[]` with
`id`/`label`/`icon`/`command`/`command_right`/`command_middle`. An empty
`command` resolves from `xdg-settings` (`README.md:285`).

---

## workspaces

Compact chips per workspace; click to switch. Options:
`show_empty` (render all chips up to `max`), `max` (number of chips).

---

## tasklist

Pinned + running applications grouped by class, with a running/active indicator.
Interactions (`README.md:318`):

| Action | Result |
| --- | --- |
| Left-click | Focus the most recent window (minimise if already focused) |
| Middle-click | Close the app |
| Right-click / hover | Window preview |

Pinned entries (`center.pinned`) match `class` and launch `command` on click
when the app is not running; `icon` overrides the icon.

---

## window

Shows the focused window's title. `max_length` truncates it, `width` fixes the
module width (px) so neighbours never shift (`src/hyprtk_bar/config.py:225`).

---

## updates

A distro-agnostic update indicator. The default `updates.sh` /
`installupdates.sh` are **bundled with the bar** and detect the package manager
(pacman, apt, dnf, zypper, xbps, apk, emerge, nix) (`PORTABILITY.md:150`).
Options: `interval` (seconds between checks), `script`, `install_command`. The
scripts resolve **bundled-first**, falling back to the dotfiles copy.

---

## sysmon

Live CPU / RAM / disk readout with warning levels. `interval` (seconds),
`disk_path` (mount to monitor), `monitor` (left-click opens the Mission-Center
dialog), `data_points`, `network_iface`, and `pages`. See **[Panels](Panels)**.

---

## kbstate

Caps Lock / Num Lock indicators read from the keyboard LEDs; `poll_ms` sets the
poll interval.

---

## clock

Time + date with a calendar popup (`format`, `date_format`, `calendar`). See
**[Panels](Panels)**.

---

## notifications

A bell with an unread badge; opens the notification centre. `max_stored` caps the
history, `default_timeout` is the toast duration in ms (`0` persists). See
**[Notifications](Notifications)**.

---

## tray

StatusNotifier (SNI) system tray. `icon_size`, and `reset_nm_applet` (restart
`nm-applet` on startup). See **[System Tray](System-Tray)**.

---

## quicksettings

Wi-Fi / Bluetooth toggles, a volume slider with mute, and a brightness slider
(auto-hidden when no backlight exists). See **[Panels](Panels)**.

---

## See also

- **[Configuration](Configuration)** — the JSON that places and configures modules
- **[Settings Window](Settings-Window)** — the GUI for moving/showing modules
- **[Panels](Panels)** — the popups the modules open
