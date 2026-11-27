# Settings Window

> **Archived.** hyprtk-bar is retired — the desktop's bar is now **[hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt/wiki)**. This page documents the GTK4 bar and is kept for reference.

The floating settings window is the GUI for `~/.config/hyprtk-bar/config.json`.
Open it from the bar's **right-click menu** (*Bar settings…*). Every control
applies **live** on *Apply* — no bar restart (`README.md:345`).

The window is frameless and draggable by its header; **`Esc` closes it**
(`README.md:359`). It is built in `src/hyprtk_bar/bar_settings.py`.

---

## Tabs

| Tab | Controls | Source |
| --- | --- | --- |
| **Bar** | Height, width (`NN%` or px), alignment, gaps, opacity, radius, position, monitors, show-desktop | `bar_settings.py:275` |
| **Fonts** | Font family, base size, and **Icon size** (module glyphs + start) | `bar_settings.py:276` |
| **Themes** | Theme source (pywal / imported / manual), imported theme, *Import…* | `bar_settings.py:277` |
| **Animations** | Animated border toggle, animation mode and speed | `bar_settings.py:278` |
| **Arc Menu** | FAB overlay: position, shape, sizes, colours, theming source, item list | `bar_settings.py:280` |
| **Menu** | Start menu: enabled, layout, position, alignment, gaps, *Follow hyprtk-bar* | `bar_settings.py:281` |
| **Quicklinks** | Quick-link buttons, glyph font/colour/size | `bar_settings.py:282` |
| **Modules** | Show/hide each module, assign it to left / center / right, reorder | `bar_settings.py:283` |
| **Widgets** | Enable the desktop widgets and configure each one (clock, weather, visualizer, disk, network, resources, sysinfo): layer, position, margins, size, opacity, colours, **snap group / axis / order**, and widget-specific options | `bar_settings.py` |

The **Modules** tab is how you rearrange the bar — no config-file surgery and no
drag-and-drop (`README.md:13`). There is also a **Reset layout** action to restore
the default arrangement (`README.md:357`).

---

## The menu settings

The *Menu* tab anchors the start menu to the bar (`menu.follow_bar`), while the
*Arc Menu* tab configures the FAB overlay — including its item list, with
add/edit/remove/reorder and installed-app search (`README.md:350`). See
**[Menus](Menus)** for the underlying config blocks.

---

## Reload vs restart

The bar menu also offers **Reload config**, which **restarts the bar process** so
the latest source **and** config load. A plain config reload cannot pick up new
modules, which is why it is a full restart (`README.md:324`).

---

## See also

- **[Configuration](Configuration)** — the JSON this window edits
- **[Modules](Modules)** — module ids and options
- **[Menus](Menus)** — the Menu and Arc Menu tabs in depth
