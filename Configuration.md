# Configuration

> **Archived.** hyprtk-bar is retired — the desktop's bar is now **[hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt/wiki)**. This page documents the GTK4 bar and is kept for reference.

Configuration lives in **`~/.config/hyprtk-bar/config.json`**. It is created with
sane defaults on first run, and the **[Settings Window](Settings-Window)** edits
it for you — but you can hand-edit it and pick *Reload config* from the bar's
right-click menu (`README.md:182`).

The shipped defaults are in the repo's `config.json`; any key you omit falls back
to the code default in `src/hyprtk_bar/config.py:147`.

> **Reload vs restart:** *Reload config* restarts the bar process so the latest
> **source and** config load — a plain config reload can't pick up new modules
> (`README.md:324`).

---

## Top-level options

| Key | Default | Description |
| --- | --- | --- |
| `position` | `"bottom"` | `bottom` or `top` edge of the monitor |
| `height` | `42` | Bar pill height in px (min 20) |
| `gap_in` | `6` | Transparent gap between the pill and app windows (px) |
| `gap_out` | `6` | Transparent gap between the pill and the screen edge (px) |
| `radius` | `12` | Pill corner radius |
| `opacity` | `0.95` | Pill background alpha |
| `width` | `"100%"` | Pill width: a pixel value, or `"NN%"` of the monitor |
| `align` | `"center"` | Placement when `width` < 100%: `left`, `center`, `right` |
| `monitors` | `"primary"` | `"primary"`, `"all"`, or a list of monitor names |
| `show_desktop` | `true` | Enable the show-desktop strip at the pill's end |

---

## Theme

| Key | Default | Description |
| --- | --- | --- |
| `theme.source` | `"pywal"` | `pywal` (live palette), `imported` (an imported theme), or `manual` (colors below) |
| `theme.theme_name` | `""` | Name of an imported theme (used when source is `imported`) |
| `theme.background` / `foreground` / `accent` / `hover` / `running` | … | Manual palette (used when source is `manual`) |
| `theme.border_color` | `""` | Manual border colour (`""` = accent) |
| `theme.border_animation` | `true` | Animate the pill border colour |

With `pywal` the bar reads `~/.cache/wal/colors.json` and **tracks the whole
`~/.cache/wal` directory**, so re-theming happens automatically whenever the
wallpaper changes (`README.md:210`). See **[Theming](Theming)**.

`use_pywal` is a legacy boolean: on first run it seeds `theme.source`.

---

## Layout

`layout` places modules into the three sections. Each section is a **list of
module ids** (`src/hyprtk_bar/config.py:95`):

```json
"layout": {
  "left":   ["start_button", "quicklinks", "tasklist", "window"],
  "center": ["workspaces"],
  "right":  ["updates", "sysmon", "kbstate", "clock", "notifications", "tray", "quicksettings"]
}
```

Module ids: `start_button`, `quicklinks`, `workspaces`, `tasklist`, `window`,
`updates`, `sysmon`, `kbstate`, `clock`, `notifications`, `tray`,
`quicksettings`. Their options are on the **[Modules](Modules)** page.

> If your config predates `layout`, it is **migrated automatically** from the
> legacy `*.enabled` flags (`src/hyprtk_bar/config.py:632`).

---

## Animations and font

```json
"animations": { "mode": "high", "speed": 15 },
"font": { "family": "", "size": 12, "icon_size": 0 }
```

- `animations.mode` — `low`, `high`, or `custom` (with `speed`).
- `font.family` — `""` uses the system default.
- `font.size` — base text size in px; module icons scale from it.
- `font.icon_size` — `0` = auto (scales with the font size), else px.

---

## Module options (defaults)

```json
"center": {
  "start_button": true,
  "start_icon": "view-grid-symbolic",
  "start_glyph": "\uf015",
  "start_command": "~/.local/bin/hyprtk-bar-menu-toggle.sh",
  "pinned": []
},
"quicklinks": {
  "enabled": true,
  "glyph_font": "Symbols Nerd Font",
  "glyph_color": "accent",
  "icon_size": 0,
  "links": [ { "id": "terminal", "label": "Terminal", "icon": "\uf120", "command": "alacritty" } ]
},
"workspaces":    { "enabled": true, "show_empty": true, "max": 5 },
"clock":         { "enabled": true, "format": "%H:%M", "date_format": "%a %d %b", "calendar": true },
"sysmon":        { "enabled": true, "interval": 2, "disk_path": "/" },
"window":        { "enabled": true, "max_length": 40, "width": 220 },
"tray":          { "enabled": true, "icon_size": 20, "reset_nm_applet": true },
"quicksettings": { "enabled": true },
"notifications": { "enabled": true, "max_stored": 50, "default_timeout": 5000 },
"updates":       { "enabled": true, "interval": 60, "script": "…/updates.sh", "install_command": "…/installupdates.sh" }
```

- **pinned** entries: `class` matches running windows, `command` launches on
  click when not running, `icon` overrides the icon.
- **quicklinks.links**: `icon` is a Nerd Font glyph, `label` the tooltip,
  `command` runs on left-click; optional `command_right` / `command_middle`.
  A link whose `command` is empty resolves it from `xdg-settings` (e.g. the
  browser). Commands with shell operators run through a shell automatically
  (`README.md:285`).
- **quicklinks.glyph_font** must actually contain the glyphs — the system font's
  PUA fallback renders them as the wrong glyph (`README.md:288`).
- **tray.reset_nm_applet** restarts `nm-applet` on startup so it re-registers
  with this bar's tray watcher.

The `menu` and `arcmenu` blocks have their own pages: **[Menus](Menus)**.

---

## Desktop widgets

The `widgets` block configures the free-floating **desktop widgets**, which are
separate from the bar's modules — `clock`, `weather`, `visualizer`, `disk`,
`network`, `resources` and `sysinfo`. Each widget has `enabled`, `layer`
(`background` / `bottom` / `top`), `position` (a 9-way anchor or `free`),
`margin_x` / `margin_y`, `width` / `height` (0 = auto), `opacity`, `radius`,
`padding`, `background` / `foreground` / `accent`, `scale`, and the snap keys
`snap_group` / `snap_axis` / `snap_order`, plus its own widget-specific keys.

```jsonc
"widgets": {
  "enabled": true,
  "clock":   { "enabled": true,  "position": "top-right", "style": "dials" },
  "weather": { "enabled": true,  "position": "top-left", "city": "London" },
  "disk":    { "enabled": false, "position": "bottom-left", "drives_max": 3 }
}
```

Full schema, placement, snapping and bar avoidance: **[Desktop Widgets](Desktop-Widgets)**.

---

## Full default config

<details>
<summary>Expand for the complete default block (<code>src/hyprtk_bar/config.py:147</code>)</summary>

```json
{
  "position": "top",
  "height": 38,
  "gap_in": 4,
  "gap_out": 4,
  "radius": 12,
  "opacity": 0.75,
  "width": "85%",
  "align": "center",
  "monitors": "primary",
  "theme": {
    "source": "pywal",
    "theme_name": "hyprtk-liquid-glass",
    "background": "#1a1b26",
    "foreground": "#c0caf5",
    "accent": "#7aa2f7",
    "hover": "rgba(255, 255, 255, 0.08)",
    "running": "#7aa2f7",
    "border_color": "",
    "border_animation": true
  },
  "animations": { "mode": "high", "speed": 15 },
  "font": { "family": "", "size": 12, "icon_size": 0 },
  "themer": { "enabled": true, "wallpaper_dir": "~/Pictures/Wallpapers" },
  "layout": {
    "left": ["start_button", "quicklinks", "tasklist", "window"],
    "center": ["workspaces"],
    "right": ["updates", "sysmon", "kbstate", "clock", "notifications", "tray", "quicksettings"]
  }
}
```

</details>

---

## Migration and backups

- **Legacy layout** — `*.enabled` flags are converted into `layout` on load
  (`src/hyprtk_bar/config.py:632`).
- **Legacy arc menu** — `~/.config/hyprtk-arc-menu/config.json` is imported once
  into the `arcmenu` block (`src/hyprtk_bar/config.py:299`).
- **Legacy start menu** — `~/.config/hyprtk-menu/config.json` is imported once
  into the `menu` block (`src/hyprtk_bar/config.py:302`).
- **Backups** — the installer backs up the live config to `config.json.bak`
  before an update and restores it if the live file goes missing
  (`install.sh:481`). The app also keeps a last-good backup and auto-restores on
  load (`src/hyprtk_bar/config.py:699`).

---

## Inspecting the resolved config

```bash
hyprtk-bar --print-config
```

Prints the fully-resolved config (defaults + your overrides) as JSON
(`src/hyprtk_bar/__main__.py:254`).

---

## See also

- **[Modules](Modules)** — what each module does
- **[Settings Window](Settings-Window)** — the GUI editor for this file
- **[Theming](Theming)** — the `theme` block in depth
