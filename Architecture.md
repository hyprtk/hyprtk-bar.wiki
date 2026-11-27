# Architecture

> **Archived.** hyprtk-bar is retired — the desktop's bar is now **[hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt/wiki)**. This page documents the GTK4 bar and is kept for reference.

hyprtk-bar is a **single long-running GTK process** that draws one layer-shell
surface per monitor. This page is the principal-level map of how it is built.
For the install side see **[Installer Internals](Installer-Internals)**; for how
the hyprtk dotfiles install, vendor and autostart it, see the
**[hyprtk dots wiki ↗](https://github.com/hyprtk/dotfiles/wiki)**.

---

## The shape of the process

`hyprtk_bar.__main__:main` does three things: acquire a single-instance lock,
build one `HyprIPC`, and create a `BarWindow` per selected monitor
(`src/hyprtk_bar/__main__.py:118`). Then it runs `Gtk.main()`.

```mermaid
flowchart TD
    MAIN["__main__.main"] --> LOCK["flock ~/.runtime/hyprtk-bar.lock<br>(single instance)"]
    MAIN --> IPC["HyprIPC<br>hyprctl + socket2 thread"]
    IPC --> W1["BarWindow (primary monitor)"]
    IPC --> W2["BarWindow (other monitor)"]
    MAIN --> ARC["ArcMenuWindow<br>(SIGUSR2)"]
    MAIN --> MENU["MenuWindow<br>(SIGUSR1)"]
    MAIN --> WM["DesktopWidgetManager<br>(widget surfaces)"]
    W1 --> BAR["Bar: left | center | right"]
    W1 --> WD["surface watchdog<br>(self-heal)"]
```

- **Single instance** — an exclusive `flock` on `$XDG_RUNTIME_DIR/hyprtk-bar.lock`;
  a second launch exits (`src/hyprtk_bar/__main__.py:47`).
- **One IPC for all bars** — `HyprIPC` is created once and shared by every
  per-monitor `BarWindow`, so there is a single `hyprctl`/event-socket consumer
  (`src/hyprtk_bar/__main__.py:124`).
- **One bar per monitor** — `select_monitors(cfg)` reads the `monitors` setting
  and the first bar is the **primary** (it hosts the tray and notification
  daemon) (`src/hyprtk_bar/__main__.py:126`, `src/hyprtk_bar/app.py:65`).
- **Overlays are owned by the process** — the arc menu and start menu are created
  here (when enabled) and toggled by signals, not spawned as separate processes
  (`src/hyprtk_bar/__main__.py:148`, `src/hyprtk_bar/__main__.py:165`).
- **Desktop widgets** — a `DesktopWidgetManager` builds one free-floating
  layer-shell surface per enabled widget, diffing the config on reload and
  laying out snap groups; see **[Desktop Widgets](Desktop-Widgets)**
  (`src/hyprtk_bar/desktop/manager.py:1`).

### Signals

| Signal | Handler |
| --- | --- |
| `SIGTERM` | quit cleanly (`Gtk.main_quit`) (`__main__.py:176`) |
| `SIGUSR1` | toggle the start menu (`__main__.py:185`) |
| `SIGUSR2` | toggle the arc menu (`__main__.py:180`) |
| `SIGHUP` | toggle the clipboard history dialogue (`__main__.py:190`) |

The toggle scripts from **[Installation](Installation)** simply deliver these.

Desktop-widget moving is **not** a signal: `Super + Shift + left mouse` runs
`hyprtk-bar-widget-move.sh`, which writes `start` / `stop` to a control FIFO the
bar watches (`src/hyprtk_bar/desktop/control.py:1`) — GLib signal sources accept
only a fixed set of signals, so a FIFO carries the move commands.

### The surface watchdog

After a long session lock, Hyprland can drop the bar's `wl_surface` while the
process keeps running — the bar then never reappears. A worker-thread watchdog
polls `hyprctl layers` every 30s for the bar's own namespace and, after two
consecutive misses, **restarts the bar** automatically
(`src/hyprtk_bar/__main__.py:66`, `src/hyprtk_bar/__main__.py:43`).

---

## Concurrency model

`HyprIPC` owns the compositor connection: `hyprctl -j` queries and the **socket2
event stream**, which is read on a background thread; event handlers run on that
thread and marshal to the GTK main loop with `GLib.idle_add`
(`src/hyprtk_bar/ipc.py:1`, `src/hyprtk_bar/ipc.py:137`).

```mermaid
sequenceDiagram
    autonumber
    participant H as Hyprland
    participant T as IPC thread
    participant G as GTK main loop
    participant W as Bar widget
    H-->>T: socket2 event (workspace/monitor/openwindow…)
    T->>T: dispatch to registered handler
    T->>G: GLib.idle_add(update)
    G->>W: redraw
```

Modules poll on timers where there is no event (e.g. `sysmon` every
`interval`s, `kbstate` every `poll_ms`). `proc.bootstrap_environment()` puts
`~/.local/bin` on the bar's PATH and exports `HYPRTK_WAL` at startup
(`src/hyprtk_bar/__main__.py:273`).

---

## Layout and modules

The bar is a `Bar` (a `Gtk.Box`) holding three `SectionBox`es — **left**,
**centre**, **right** — in that order (`src/hyprtk_bar/layout.py:19`). Each
section hosts its module widgets and owns right-click-on-empty-space → the bar
menu (`src/hyprtk_bar/layout.py:30`).

Module widgets are built once and cached in `Bar._widgets`, keyed by module id
(`src/hyprtk_bar/bar.py:121`). The settings window moves them between sections by
id, so no drag-and-drop is needed.

```mermaid
graph LR
    BAR["Bar (Gtk.Box)"] --> L["SectionBox left"]
    BAR --> C["SectionBox center"]
    BAR --> R["SectionBox right"]
    L --> M1["start_button · quicklinks · workspaces · tasklist · window"]
    C --> M2["workspaces (centered)"]
    R --> M3["updates · sysmon · kbstate · clock · notifications · tray · quicksettings"]
```

The full module list and options live in **[Modules](Modules)**.

---

## Dependencies, in three layers

From `PORTABILITY.md:10`:

1. **GI typelibs** (system, required): `Gtk-4.0`, `Gdk-4.0`,
   `Gtk4LayerShell-1.0`, `GLib-2.0`, `Pango-1.0`, `GdkPixbuf-2.0`, `cairo`.
   The bar loads GTK through PyGObject's GI, so the **typelib** packages matter,
   not `-dev` headers (except on Void/Alpine, where typelibs live in
   `-devel`/`-dev`).
2. **Python bindings**: `pygobject`, `pycairo` (from the distro — **no binary
   wheels exist**, so pip would need a compiler), and `dbus-next` (pure Python,
   pip-installed into the venv).
3. **Subprocess tools** (on demand, each feature degrades gracefully):
   `hyprctl` (required), `nmcli`, `bluetoothctl`, `wpctl`, `brightnessctl`,
   `dmidecode`, `lsblk`/`lspci`, `rocminfo`, `pkexec`, `xdg-settings`, …

This is why the venv is created with `--system-site-packages` and why the
installer never pip-builds PyGObject/pycairo (`PORTABILITY.md:140`).

---

## Project layout

```
src/hyprtk_bar/
├── __main__.py        entry point (single-instance lock, per-monitor windows, signals)
├── app.py             layer-shell window, monitor selection, Hyprland wiring
├── bar.py             the bar itself: sections, modules, menu actions
├── layout.py          left/center/right SectionBoxes
├── bar_settings.py    the floating settings window
├── bar_menu.py        the bar's right-click menu
├── config.py          config load / validate / defaults / migration
├── colors.py          colour parsing / contrast / blending
├── theme.py           palette resolution + GTK CSS generation
├── theme_import.py    imported-theme parsing (former waybar_theme.py)
├── themer.py          the Theme Manager dialogue
├── arcmenu.py         the arc menu overlay (FAB + fan-out)
├── menu/              the in-bar start menu (hyprtk-menu merged in)
│   ├── menu_window.py layer-shell start menu (layouts, power bar)
│   ├── apps.py        .desktop scan, categories, search, launch
│   ├── theme.py       menu CSS assembly
│   └── config.py      menu config block read/write
├── desktop/           desktop widgets (own layer-shell surfaces)
│   ├── base.py        DesktopWidgetWindow — surface, placement, snap, theming
│   ├── manager.py     build/reload, snap groups, drag, usable-area clamping
│   ├── control.py     Super+Shift widget-move FIFO
│   ├── theme.py       per-widget, scale-aware scoped CSS
│   ├── sampled.py     SampledWidget base (periodic sample + render)
│   ├── clock.py / clock_theme.py / weather.py / visualizer.py
│   └── disk.py / network.py / resources.py / sysinfo.py
├── ipc.py             hyprctl queries + Hyprland event socket
├── popup.py           layer-shell popups (calendar, previews, panels)
├── dbusmenu.py        com.canonical.dbusmenu client
├── notifications.py   notification daemon, toasts, center
├── tray.py            StatusNotifier tray + watcher
├── tasklist.py        pinned + running app buttons with previews
├── workspaces.py      workspace chips
├── quicklinks.py      quick-link buttons + clipboard dialogue
├── clipboard.py       in-bar clipboard history
├── quicksettings.py   quick-settings flyout
├── sysmon.py          CPU / RAM / disk monitoring
├── monitor.py         the Mission-Center-style system monitor dialog
├── monitor_data.py    monitor data sources (proc/sys/lspci/rocminfo)
├── clock.py           clock widget + calendar popup
├── kbstate.py         Caps/Num Lock indicators
├── updates.py         distro-agnostic update indicator
├── graphs.py          cairo graph widgets
├── widgets.py         shared widget helpers (HoverButton, …)
└── window.py          active-window title module
```

---

## See also

- **[Configuration](Configuration)** — the JSON the whole thing is driven by
- **[Modules](Modules)** — the widget catalogue
- **[Installer Internals](Installer-Internals)** — how it gets installed
