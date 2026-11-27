# Troubleshooting

> **Archived.** hyprtk-bar is retired — the desktop's bar is now **[hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt/wiki)**. This page documents the GTK4 bar and is kept for reference.

Common problems and their fixes. The bar's own troubleshooting list is in
[`README.md`](https://github.com/hyprtk/hyprtk-bar/blob/main/README.md#troubleshooting).

---

## The bar doesn't appear after login

1. **Is it on PATH?** The launcher lives in `~/.local/bin`. If that isn't on your
   PATH, the installer links it into `/usr/local/bin`
   (`install.sh:623`) — check with `command -v hyprtk-bar`.
2. **Did autostart run?** The installer adds a block to
   `~/.config/hypr/autostart.lua` (`install.sh:524`). Confirm it's there.
3. **Run it verbosely from a terminal:**

   ```bash
   hyprtk-bar --verbose
   ```

   and read the output / the session journal (`README.md:422`).

---

## "another hyprtk-bar is already running"

The bar locks itself to a single instance (an `flock` in `$XDG_RUNTIME_DIR`) and
a second launch exits by design (`src/hyprtk_bar/__main__.py:47`). Restart the
running one:

```bash
pkill -f "python3 -m hyprtk_bar" && hyprtk-bar &
```

(`README.md:425`)

---

## Notifications don't show

Another daemon (mako, swaync, xfce4-notifyd, dunst) may hold
`org.freedesktop.Notifications`. **Only one process can own the bus name.** Stop
it and restart the bar (`README.md:428`). See **[Notifications](Notifications)**.

Test with:

```bash
notify-send -a "Test" "Hello" "From hyprtk-bar"
```

---

## Tray icons are missing

Some applets only register after a host announces itself. `tray.reset_nm_applet`
restarts `nm-applet` on startup so it re-registers with this bar's watcher;
restart other applets the same way (`README.md:430`). See
**[System Tray](System-Tray)**.

---

## The bar is on the wrong monitor

With `monitors: "all"` or a name list, make sure the names match your
`hyprctl monitors` output (connector names like `DP-1`, or model names)
(`README.md:433`). See **[Configuration](Configuration)**.

---

## The bar vanished after a long session lock

Hyprland can drop the bar's `wl_surface` while the process keeps running. The bar
has a **surface watchdog** that polls `hyprctl layers` and restarts itself after
two consecutive misses (`src/hyprtk_bar/__main__.py:66`). If it doesn't recover,
restart it manually (see above).

---

## The install self-test failed

```
:: ERROR: the bar cannot import GTK — the install is incomplete.
```

This is usually the missing **xlib typelib**. On Arch:

```bash
sudo pacman -S gobject-introspection-runtime
```

It provides the xlib/xfixes/xrandr typelibs GDK needs (`install.sh:602`).

---

## gtk4-layer-shell is too old or missing

The bar needs **≥ 1.0** (`Gtk4LayerShell-1.0`). Debian and Ubuntu ≤ 24.04 ship no
GI package at all; elsewhere the installer warns and prints the source-build
steps (`install.sh:190`):

```bash
git clone https://github.com/wmww/gtk4-layer-shell
cd gtk4-layer-shell && meson setup build -Dintrospection=true \
  && ninja -C build && sudo ninja -C build install
```

---

## venv creation failed

Debian/Ubuntu split `ensurepip` out of the base interpreter, so `python3 -m venv`
needs `python3-venv` (Alpine needs `py3-virtualenv`). The installer installs
these, but if you're running by hand:

```bash
sudo apt install python3-venv python3-pip
```

(`PORTABILITY.md:130`)

---

## `wal` / pywal theming unavailable

The bar vendors pywal16 and drops a `wal` launcher
(`install.sh:515`). If it's missing, the install printed a warning. Check:

```bash
~/.local/bin/wal -v
```

The themer falls back to the built-in palette when `wal` can't run
(`PORTABILITY.md:89`).

---

## Logs

- **Verbose run:** `hyprtk-bar --verbose` (debug logging to stderr)
- **Self-test error file:** `~/.local/share/hyprtk-bar/self-test.err` (removed on
  success)
- **Config backup:** `~/.config/hyprtk-bar/config.json.bak`

---

## FAQ

**How do I reload the config?**
*Reload config* in the bar's right-click menu — it **restarts the bar process**
(a plain reload can't pick up new modules) (`README.md:324`).

**How do I inspect the resolved config?**
`hyprtk-bar --print-config`.

**How do I uninstall?**
`./install.sh --uninstall` (see **[Installation](Installation)**).

**Where is the config?**
`~/.config/hyprtk-bar/config.json` (see **[Configuration](Configuration)**).

---

## See also

- **[Installation](Installation)** — install/uninstall
- **[Portability](Portability)** — the dependency model
- **[Notifications](Notifications)** / **[System Tray](System-Tray)** — the D-Bus services
