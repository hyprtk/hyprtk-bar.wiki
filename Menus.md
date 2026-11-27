# Menus

> **Archived.** hyprtk-bar is retired — the desktop's bar is now **[hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt/wiki)**. This page documents the GTK4 bar and is kept for reference.

hyprtk-bar has two launchers built into the bar process — the **start menu**
(the former standalone `hyprtk-menu`) and the **arc menu** (the former
`hyprtk-arc-menu`). Both are owned by the bar, themed from its palette, and
toggled by a signal from a tiny script.

```mermaid
flowchart LR
    KB["Hyprland keybinding"] --> S1["hyprtk-bar-menu-toggle.sh<br>SIGUSR1"]
    KB --> S2["hyprtk-bar-arc-toggle.sh<br>SIGUSR2"]
    S1 --> MW["MenuWindow.toggle()"]
    S2 --> AW["ArcMenuWindow.toggle()"]
    BTN["start button / FAB"] --> MW
    BTN --> AW
```

---

## Start menu

A full application menu built into the bar: **search, a category sidebar, pinned
favourites, recently used, and a power bar**, in four layouts
(`README.md:36`):

| Layout | Style |
| --- | --- |
| `whisker` | Whisker-menu style (default) |
| `win7` | Windows 7 style |
| `win11` | Windows 11 style |
| `plasma` | KDE Plasma style |

- **Open** — the start button, or `Super + Space` (the toggle script signals the
  bar with `SIGUSR1`) (`README.md:333`).
- **Follow hyprtk-bar** — with `menu.follow_bar` on (default) the menu anchors to
  the bar's edge and aligns to the bar pill (its width + align + gaps); off
  positions it at a chosen screen corner. It themes from the bar's palette and
  re-themes live (`README.md:336`).
- **Configure** — the bar settings dialogue's *Menu* tab.

### `menu` config block

```json
"menu": {
  "enabled": true,
  "position": "auto",          // auto | top-* | center | bottom-*
  "align": "left",             // left | center | right
  "follow_bar": true,
  "gap_in": 4,
  "gap_out": 5,
  "layout": "whisker",         // whisker | win7 | win11 | plasma
  "width": 920,
  "height": 580,
  "sidebar_width": 180,
  "recents_width": 230,
  "show_recents": true,
  "max_recents": 10,
  "favorites": [],
  "recents": [],
  "power": {
    "lock": "pidof swaylock hyprlock || swaylock || hyprlock",
    "logout": "hyprctl dispatch exit",
    "reboot": "systemctl reboot",
    "shutdown": "systemctl poweroff",
    "suspend": "systemctl suspend",
    "hibernate": "systemctl hibernate"
  }
}
```

Legacy settings from the standalone app (`~/.config/hyprtk-menu/config.json`)
auto-import on first run (`src/hyprtk_bar/config.py:302`).

---

## Arc menu

A layer-shell surface pinned to a screen corner holding a round **FAB** with
sub-items **fanned out along an arc** — the Android Material arc-menu concept
(`src/hyprtk_bar/arcmenu.py:3`).

- **Open** — `Super + Ctrl + M`, or the FAB itself (the toggle script signals the
  bar with `SIGUSR2`) (`src/hyprtk_bar/arcmenu.py:7`).
- Positions: `top-left`, `top-center`, `top-right`, `bottom-left`,
  `bottom-center`, `bottom-right` (`src/hyprtk_bar/arcmenu.py:42`).
- Shapes: `circle`, or `square` (fans items on a square perimeter).
- Items animate out with an ease-out-cubic transition over `animation_time` ms.

### `arcmenu` config block

```json
"arcmenu": {
  "enabled": true,
  "position": "bottom-right",
  "shape": "circle",
  "transparent": false,
  "follow_bar": true,
  "use_pywal": true,
  "margin": 24,
  "radius": 140,
  "fab_size": 56,
  "item_size": 48,
  "animation_time": 300,
  "fab_icon": "view-grid-symbolic",
  "fab_glyph": "\uf00a",
  "glyph_size": 0,
  "fab_color": "#c084fc",
  "item_color": "#22d3ee",
  "close_on_unfocus": false,
  "close_on_click": true,
  "items": [
    { "glyph": "\uf0ac", "command": "firefox",   "tooltip": "Firefox" },
    { "glyph": "\uf120", "command": "alacritty", "tooltip": "Terminal" },
    { "glyph": "\uf07c", "command": "thunar",    "tooltip": "Files" },
    { "glyph": "\uf1ec", "command": "qalculate-gtk", "tooltip": "Calculator" },
    { "glyph": "\uf013", "action": "settings",   "tooltip": "Settings" }
  ]
}
```

Items support either a `command` (run on click) or an `action` (e.g.
`"settings"` opens the settings dialogue on the Arc Menu tab). The FAB/items are
themed from pywal `color5`/`color6` (`fab_color`/`item_color` defaults) or the
bar palette (`follow_bar`).

Legacy settings from `~/.config/hyprtk-arc-menu/config.json` auto-import on first
run (`src/hyprtk_bar/config.py:299`).

---

## Toggle keybindings

| Keybinding | Script | Signal | Feature |
| --- | --- | --- | --- |
| `Super + Space` | `hyprtk-bar-menu-toggle.sh` | `SIGUSR1` | start menu |
| `Super + Ctrl + M` | `hyprtk-bar-arc-toggle.sh` | `SIGUSR2` | arc menu |
| `Super + Ctrl + C` | `hyprtk-bar-clipboard-toggle.sh` | `SIGHUP` | clipboard history |

```lua
hl.bind("SUPER + SPACE",    hl.dsp.exec_cmd("~/.local/bin/hyprtk-bar-menu-toggle.sh"))
hl.bind("SUPER + CTRL + M", hl.dsp.exec_cmd("~/.local/bin/hyprtk-bar-arc-toggle.sh"))
hl.bind("SUPER + CTRL + C", hl.dsp.exec_cmd("~/.local/bin/hyprtk-bar-clipboard-toggle.sh"))
```

---

## See also

- **[Settings Window](Settings-Window)** — the *Menu* and *Arc Menu* tabs
- **[Configuration](Configuration)** — the full config reference
- **[Installation](Installation)** — the toggle scripts are installed to `~/.local/bin`
