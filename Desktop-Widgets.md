# Desktop Widgets

> **Archived.** hyprtk-bar is retired — the desktop's bar is now **[hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt/wiki)**. This page documents the GTK4 bar and is kept for reference.

Desktop widgets are **free-floating layer-shell surfaces owned by the bar
process** — think conky panels, independent of the bar's own modules. Each has
its own placement, size, opacity and theming, is enabled/disabled on its own, and
is configured from the settings window's **Widgets** page. They live in
`src/hyprtk_bar/desktop/` (`src/hyprtk_bar/desktop/manager.py:1`).

---

## The widgets

| Id | Shows |
| --- | --- |
| `clock` | Digital / text / dials (cairo) — JSON theme files, optional date |
| `weather` | City via Open-Meteo (keyless) — current conditions + daily forecast, Nerd Font weather glyphs, offline cache |
| `visualizer` | Audio levels from **cava** (synthetic fallback) — `bars` / `wave` / `mirror` / `dots` / `glow` |
| `disk` | Per-drive usage bars + model + aggregate read/write rates |
| `network` | Interface, IP, up/down rates and a rolling graph |
| `resources` | CPU % + graph (optional per-core), RAM, swap, temperature, load |
| `sysinfo` | Host, OS, kernel, uptime, CPU, GPU, total memory, disk summary |

Clock, weather and visualizer are the originals; `disk` / `network` /
`resources` / `sysinfo` are the data widgets, built on a shared `SampledWidget`
base (`src/hyprtk_bar/desktop/sampled.py:1`) that reuses the bar's
`monitor_data.py` sources.

---

## Moving & snapping

To move a widget, **hold `Super + Shift` and left-drag** it on the desktop
(`Super + left mouse` stays window-drag). The drag switches the widget to
`position: "free"` and persists the new margins (`src/hyprtk_bar/desktop/base.py:1`).

> The move is **compositor-driven**: a layer-shell surface with
> `keyboard_mode = none` never receives the `Super` modifier in GTK, so
> `Super + Shift + left mouse` is a Hyprland bind (press/release) that runs
> `hyprtk-bar-widget-move.sh`. The bar reads its control FIFO
> (`src/hyprtk_bar/desktop/control.py:1`), polls the cursor over Hyprland's
> command socket and moves the widget under it.

**Snap groups:** widgets that share a non-empty `snap_group` are laid out
together along `snap_axis` (`horizontal` / `vertical`), ordered by `snap_order`.
A group uses one **uniform cell** — the largest member's size — and each member
is resized to that cell with its **content scaled to fit** (fonts, paddings,
graphs, dials, glyphs and box spacings all scale). Drop a widget with an edge
within **28 px** of another and they snap (side-by-side → horizontal, stacked →
vertical); dragging one out detaches it. `snap_group` / `snap_axis` /
`snap_order` are also editable in the settings page.

---

## The usable area (bar avoidance)

Widgets **never sit under the bar**. The usable area is the monitor inset by the
bar's **exclusive-zone thickness** on all four sides — the bar thickness acts as
a border widgets may not overlay. The manager reads it from Hyprland
(`monitors[].reserved`) and clamps every widget (anchored, `free` or snapped)
into it, scaling a widget's content down if it would not fit; a snap group is
clamped and scaled as a whole (`src/hyprtk_bar/desktop/manager.py:1`).

---

## Theming

Widgets theme from **pywal by default** — `resolve_widget_palette` pulls the live
wallpaper palette regardless of the bar's own theme source
(`src/hyprtk_bar/desktop/theme.py:1`). Each widget's `background` /
`foreground` / `accent` is `""` to follow that palette live, or an explicit
`#RRGGBB` to pin it. The settings UI exposes this as a **Theme** checkbox +
colour picker.

---

## Config

All widgets share a `widgets` block; `enabled` is the master switch. Common keys
per widget: `enabled`, `layer` (`background` / `bottom` / `top`), `position`
(a 9-way anchor or `free`), `margin_x` / `margin_y`, `width` / `height`
(0 = auto), `opacity`, `radius`, `padding`, `background` / `foreground` /
`accent`, `scale`, and `snap_group` / `snap_axis` / `snap_order`. Widget-specific
keys (e.g. `city`, `style`, `drives_max`, `show_*`) are documented in the
**[Configuration](Configuration)** page and `WIDGETS.md` in the repo.

```jsonc
"widgets": {
  "enabled": true,
  "clock":      { "enabled": true,  "position": "top-right", "style": "dials" },
  "weather":    { "enabled": true,  "position": "top-left", "city": "London" },
  "visualizer": { "enabled": false, "position": "bottom-center", "style": "bars" },
  "disk":       { "enabled": false, "position": "bottom-left", "drives_max": 3 },
  "network":    { "enabled": false, "position": "bottom-left", "interface": "auto" },
  "resources":  { "enabled": false, "position": "bottom-left", "show_cores": false },
  "sysinfo":    { "enabled": false, "position": "bottom-left" }
}
```

---

## Settings

The settings window's **Widgets** page has a master enable and one notebook tab
per widget, with every field mapping 1:1 to the config keys above. *Apply*
writes the config and the manager diffs it — creating, updating or destroying
surfaces live, with no bar restart (`src/hyprtk_bar/desktop/manager.py:1`).

---

## Source map

```
src/hyprtk_bar/desktop/
├── base.py        DesktopWidgetWindow — surface, placement, snap, theming
├── manager.py     build/reload, snap groups, drag, usable-area clamping
├── control.py     Super+Shift move FIFO
├── theme.py       per-widget, scale-aware scoped CSS
├── sampled.py     SampledWidget base (periodic sample + render)
├── clock.py       clock (digital / text / dials)
├── clock_theme.py clock theme-file loader
├── weather.py     weather + Open-Meteo client
├── visualizer.py  audio visualizer (cava) + cairo effects
├── disk.py        hard disks
├── network.py     network
├── resources.py   processor / RAM
└── sysinfo.py     system information
```

---

## See also

- **[Configuration](Configuration)** — the `widgets` block
- **[Settings Window](Settings-Window)** — the Widgets page
- **[Theming](Theming)** — palettes the widgets follow
