# Portability

hyprtk-bar targets **Hyprland sessions on any Linux distribution**. It is **not**
cross-compositor — the bar drives Hyprland through `hyprctl` and the Hyprland
event socket, so it will not run under GNOME/KDE/X11/sway
(`PORTABILITY.md:3`).

This page scopes what it takes to install the bar on a non-Arch distro, and what
still assumes Arch or the full hyprtk dotfiles tree. (The dotfiles' own
cross-distro story is in the
**[hyprtk dots wiki ↗](https://github.com/hyprtk/dotfiles/wiki/Supported-Distributions)**.)

---

## Dependency model

The bar's dependencies split into **three layers** (`PORTABILITY.md:10`):

1. **GObject-Introspection typelibs** — system packages, required to run. The bar
   loads GTK through PyGObject's GI, not direct C linking, so the *typelib*
   packages matter, not `-dev` headers — except on **Void and Alpine**, where the
   typelibs live in the `-devel`/`-dev` subpackages.
2. **Python bindings** — `pygobject`, `pycairo` (no binary wheels; installed from
   the distro) and `dbus-next` (pure Python, pip-installed into the venv).
3. **Subprocess tools** — called on demand; each feature degrades gracefully when
   its tool is missing.

### GI typelibs

| Typelib | Used by |
| --- | --- |
| `Gtk-3.0` | everything |
| `Gdk-3.0` | windows / pixbuf |
| `GtkLayerShell-0.1` | layer-shell anchoring |
| `GLib-2.0` | proc / GObject |
| `Pango-1.0` | font + glyph sizing |
| `GdkPixbuf-2.0` | themer image handling |
| `cairo` | graphs + swaylock preview |

### Subprocess tools

| Tool | Feature |
| --- | --- |
| `hyprctl` | **required** (compositor IPC) |
| `nmcli` | quick settings network + tray |
| `bluetoothctl` | quick settings bluetooth + tray |
| `wpctl` | volume / mic (wireplumber) |
| `brightnessctl` | brightness (no backlight → hidden) |
| `dmidecode` | memory DIMM readout (sudo) |
| `lsblk` / `lspci` | disks / GPU identity |
| `rocminfo` | AMD GPU clocks |
| `pkexec` | SDDM/GRUB update, system kill |
| `xdg-settings` | default-browser resolution |
| `gtk-update-icon-cache` / `update-desktop-database` | icon/desktop caches |

---

## Feature availability

Each feature degrades gracefully when its backing binary is absent — the bar
never crashes and never requires a binary that isn't installed
(`PORTABILITY.md:56`).

| Feature | Backing | Arch | Debian/Ubuntu | Fedora | openSUSE | Void | Alpine |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Bar / window control | `hyprctl` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Workspaces / tasklist | `hyprctl` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Notifications | in-bar (D-Bus) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| System tray | in-bar (SNI) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Volume / mic | `wpctl` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Network | `nmcli` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Bluetooth | `bluetoothctl` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Brightness | `brightnessctl` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| System monitor | `/proc`+`/sys`+`lsblk`+`lspci` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Clipboard history | `cliphist`+`wl-clipboard` | ✅ | ✅ | ✅ | ✅ | ✅ | ✗ (edge) |
| Pywal colours | bundled `vendor/pywal16` | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Wallpaper daemon | `awww`/`swww` | AUR | ✗ | ✗ | ✗ | ✅ | ✅ (3.24+) |
| Gamma (no backlight) | `hyprsunset` | ✅ | backports | ✗ | Factory | ✗ | edge |
| Folder-icon colour | `papirus-folders` | AUR | ✗ | ✗ | ✗ | ✗ | ✗ |
| SDDM & GRUB | `sddm/update.sh` | ✅* | ✗ | ✗ | ✗ | ✗ | ✗ |
| Screenshot | `ssdetect.sh` | ✅* | ✗ | ✗ | ✗ | ✗ | ✗ |

`✅*` = **dotfiles-owned** (needs the full hyprtk tree, not a standalone install).

The **theming wall** — the wallpaper daemon (`awww`/`swww`) and folder-icon
colouring (`papirus-folders`) — degrades to the bar's built-in default palette.
pywal colours are **bundled**, so palette generation always works; without a
wallpaper daemon the bar keeps a fixed accent rather than dynamic colours
(`PORTABILITY.md:89`).

---

## Distro support matrix

| Family | Package manager | Status |
| --- | --- | --- |
| Arch / Manjaro | pacman | Supported (baseline) |
| Debian / Ubuntu | apt | Supported (needs `python3-venv`) |
| Fedora / RHEL | dnf | Supported |
| openSUSE | zypper | Supported |
| Void Linux | xbps | Supported (needs bash; typelibs in `-devel`) |
| Alpine | apk | Supported (needs bash; typelibs in `-dev`) |
| Gentoo | emerge | Manual (packages listed) |
| NixOS | nix | Flake (`flake.nix` + `derivation.nix`) |

The CI matrix (`.github/workflows/install-matrix.yml`) runs the installer in a
container per family to keep these rows honest — see
**[Development](Development)**.

---

## Package mapping

`install.sh` installs these automatically per detected manager
(`install.sh:113`). Manual reference for the rest:

| Dep | pacman | Debian/Ubuntu | Fedora | openSUSE | Void | Alpine |
| --- | --- | --- | --- | --- | --- | --- |
| GTK3 typelib | `gtk3` | `gir1.2-gtk-3.0` | `gtk3` | `typelib-1_0-Gtk-3_0` | `gtk+3` | `gtk+3.0` |
| layer-shell | `gtk-layer-shell` | `gir1.2-gtklayershell-0.1` | `gtk-layer-shell` | `gtk-layer-shell` | `gtk-layer-shell` | `gtk-layer-shell` |
| PyGObject | `python-gobject` | `python3-gi` + `python3-gi-cairo` | `python3-gobject` | `python3-gobject` + `python3-gobject-Gdk` | `python3-gobject` | `py3-gobject3` |
| venv tooling | built-in | `python3-venv` + `python3-pip` | `python3-pip` | built-in | built-in | `py3-pip` + `py3-virtualenv` |

---

## Gotchas

### venv / ensurepip
Debian & Ubuntu split `ensurepip` out of the base interpreter, so
`python3 -m venv` fails without `python3-venv`. Alpine additionally needs
`py3-virtualenv`. The installer installs these automatically. The venv is created
with `--system-site-packages` so the distro's own PyGObject/pycairo are used;
only `dbus-next` is pip-installed into it (`PORTABILITY.md:130`).

### PyGObject / pycairo have no wheels
**Neither publishes binary wheels at all** — pip can only build them from source,
needing a C compiler plus GI/cairo headers on *every* distro. `install.sh`
therefore **never pip-installs them**; it uses the package manager's copies and
runs in a `--system-site-packages` venv. No compiler is required anywhere
(`PORTABILITY.md:140`).

### gtk-layer-shell age
Every family packages `gtk-layer-shell`, but older LTS releases ship ancient
versions. Use **≥ 0.9**. Families below it: Debian ≤ 12 (0.8.0), Ubuntu ≤ 24.04
(0.8.2; 20.04 ships 0.1.0, unusable), Fedora ≤ 40, openSUSE Leap 15.x, Alpine
≤ 3.20, nixpkgs ≤ 24.05 (`PORTABILITY.md:172`).

### `~/hyprtk/...` assumptions
Several paths assume the full hyprtk dotfiles at `~/hyprtk`, not a standalone bar
(`PORTABILITY.md:160`): `themer.py` (wallpaper/icons/rofi/SDDM scripts), some
`config.py` quicklink defaults, and `menu/hypr_animations.py`. The bar resolves
these **bundled-first** and skips gracefully when absent.

### Updates are distro-agnostic
The `updates.sh` / `installupdates.sh` scripts are **bundled with the bar** and
detect the package manager (pacman, apt, dnf, zypper, xbps, apk, emerge, nix)
(`PORTABILITY.md:150`).

---

## Remaining work

1. `yum` (RHEL/CentOS 7) detection is folded into `dnf`.
2. Auto-build `gtk-layer-shell` when it is present but < 0.9 (currently warns).
3. Validate the Void/Alpine `-devel`/`-dev` and openSUSE `typelib-1_0-*` names
   via the CI matrix (`PORTABILITY.md:186`).

---

## See also

- **[Installation](Installation)** — the installer itself
- **[Bundling](Bundling)** — what is vendored to make this portable
- **[Development](Development)** — the CI matrix
