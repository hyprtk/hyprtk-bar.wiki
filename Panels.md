# Panels

> **Archived.** hyprtk-bar is retired — the desktop's bar is now **[hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt/wiki)**. This page documents the GTK4 bar and is kept for reference.

Several modules open a **panel** or **popup** when clicked. They are layer-shell
surfaces (from `src/hyprtk_bar/popup.py`) clamped to the bar's monitor, so they
never spill onto another screen (`README.md:413`).

---

## Quick settings

Opened by clicking the quick-settings glyph. The flyout has
(`README.md:29`):

- **Wi-Fi** toggle (backed by `nmcli`)
- **Bluetooth** toggle (backed by `bluetoothctl`)
- **Volume** slider with mute (backed by `wpctl`)
- **Brightness** slider — **auto-hidden** when no backlight device exists
  (backed by `brightnessctl`)

Source: `src/hyprtk_bar/quicksettings.py`. Config:

```json
"quicksettings": { "enabled": true }
```

---

## System monitor

Click the CPU/RAM readout in the bar to open a **Mission-Center-style** dialog
(`README.md:31`) with live graphs and readouts on these pages
(`src/hyprtk_bar/config.py:215`):

| Page | Data |
| --- | --- |
| CPU | Usage + per-core |
| Memory | RAM + DIMM readout (`dmidecode`, sudo) |
| Disks | Usage + I/O (`lsblk`) |
| Network | Per-interface throughput (`network_iface`, `auto` by default) |
| GPU | Identity + clocks (`lspci`, `rocminfo`) |
| Apps | Per-process usage |

```json
"sysmon": {
  "enabled": true,
  "interval": 2,
  "disk_path": "/",
  "monitor": true,
  "data_points": 60,
  "network_iface": "auto",
  "pages": ["cpu", "memory", "disks", "network", "gpu", "apps"]
}
```

Source: `src/hyprtk_bar/monitor.py` + `src/hyprtk_bar/monitor_data.py` +
`src/hyprtk_bar/graphs.py`.

---

## Calendar

The clock module opens a **calendar popup**; the date shows on hover.

```json
"clock": { "enabled": true, "format": "%H:%M", "date_format": "%a %d %b", "calendar": true }
```

Source: `src/hyprtk_bar/clock.py`.

---

## Clipboard history

The clipboard quick-link opens an **in-bar clipboard dialogue** (there is no
external script — it was replaced by the in-bar manager, `BUNDLING.md:147`). It
is backed by `cliphist` + `wl-clipboard`; toggle it with `Super + Ctrl + C`
(`SIGHUP`).

> Clipboard history is unavailable on Alpine **edge** (the `cliphist` package is
> absent) (`PORTABILITY.md:75`).

Source: `src/hyprtk_bar/clipboard.py`, `src/hyprtk_bar/quicklinks.py`.

---

## Active window title

The `window` module shows the focused window's title, with a fixed `width` so
neighbours never shift and `max_length` truncation.

```json
"window": { "enabled": true, "max_length": 40, "width": 220 }
```

Source: `src/hyprtk_bar/window.py`.

---

## Updates indicator

The `updates` module polls for package updates and, on click, launches the
updater in a terminal. Its scripts are bundled with the bar and are
**distro-agnostic** (they detect the package manager).

```json
"updates": { "enabled": true, "interval": 60, "script": "…/updates.sh", "install_command": "…/installupdates.sh" }
```

Source: `src/hyprtk_bar/updates.py`.

---

## See also

- **[Modules](Modules)** — which module opens which panel
- **[Configuration](Configuration)** — the config blocks
- **[Portability](Portability)** — which panels degrade when a tool is missing
