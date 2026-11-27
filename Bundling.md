# Bundling

> **Archived.** hyprtk-bar is retired — the desktop's bar is now **[hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt/wiki)**. This page documents the GTK4 bar and is kept for reference.

hyprtk-bar aims to be **self-contained** — it should not depend on the `~/hyprtk`
dotfiles tree (or third-party installs) for its feature scripts. This page
describes what is vendored and how it resolves. The working plan is in
[`BUNDLING.md`](https://github.com/hyprtk/hyprtk-bar/blob/main/BUNDLING.md).

> For how the dotfiles vendor the bar in the other direction, see
> **[hyprtk-bar in the hyprtk dots wiki ↗](https://github.com/hyprtk/dotfiles/wiki/hyprtk-bar)**.

---

## Two axes

"Bundling" means two things (`BUNDLING.md:8`):

1. **Scripts** — the `.sh` files the bar shells out to.
2. **Dependencies** — the external binaries those scripts call, and the on-disk
   assets they read.

Scripts resolve **bundled-first** through `resolve_script()`
(`~/.local/share/hyprtk-bar/scripts/`), falling back to the `~/hyprtk` dotfiles
tree (`BUNDLING.md:21`, `src/hyprtk_bar/config.py:36`).

---

## Bundled scripts

`install.sh` copies the repo's `scripts/` into
`~/.local/share/hyprtk-bar/scripts/` (`install.sh:492`):

| Script | Used for |
| --- | --- |
| `wallpaper-colors.sh` | apply a wallpaper + regenerate pywal colours |
| `change-icons.sh` | recolour the Papirus folder icons |
| `sync-rofi-theme.sh` | sync the rofi variant to the palette |
| `appsmenu.sh` | the rofi app menu (quick-link) |
| `updatewal-awww.sh` | random wallpaper (quick-link right-click) |
| `wal-watcher.sh` | watch the wallpaper daemon and run pywal |
| `fix-imagemagick-policy.sh` | unblock pywal's ImageMagick TXT coder |
| `updates.sh` / `installupdates.sh` | distro-agnostic update check/upgrade |
| `hyprtk-bar-{menu,arc,clipboard}-toggle.sh` | signal the running bar |

The **rofi variants** are bundled too, under `scripts/rofi/variants/`
(10 `hyprtk*.rasi` files + `config-apps-menu.rasi`), so the Theme Manager's rofi
page works on a standalone install.

---

## Bundled pywal16 (`wal`)

pywal16 (MIT) is vendored under `vendor/pywal16/` — provenance and update steps
are recorded in `vendor/pywal16/VENDOR.md` (`BUNDLING.md:97`). `install.sh`
copies it into the install dir and drops a `wal` launcher
(`install.sh:515`):

- the real launcher is `venv/bin/wal`;
- `~/.local/bin/wal` (and `/usr/local/bin/wal` when needed) symlink to it;
- `python-pywal16-git` is **not** an AUR extra any more.

Resolution order for `wal`: `HYPRTK_WAL` → beside-install `../venv/bin/wal` →
`~/.local/bin` → `PATH` (`BUNDLING.md:101`). `proc.bootstrap_environment()`
prepends `~/.local/bin` to the bar's PATH and exports `HYPRTK_WAL`
(`src/hyprtk_bar/__main__.py:273`).

```mermaid
graph LR
    INSTALL["install.sh"] --> V["~/.local/share/hyprtk-bar/vendor/pywal16"]
    INSTALL --> VENV["venv/bin/wal"]
    VENV --> L["~/.local/bin/wal"]
    L --> BAR["bar + bundled scripts"]
    ENV["proc.bootstrap_environment()<br>HYPRTK_WAL + PATH"] --> BAR
```

`--wal-only` provisions just this (vendor tree + venv + `wal` launcher) and exits
— the hyprtk dotfiles' `1-install.sh` calls it early.

---

## Optional feature binaries

`install.sh` installs the feature binaries by default via an `EXTRAS` map per
package manager, plus `EXTRAS_AUR` for `papirus-folders` on Arch
(`install.sh:142`, `install.sh:154`). `--no-extras` skips them (and `--no-deps`
implies `--no-extras`).

---

## What stays in the dotfiles

The system-level, root, or Arch/AUR scripts **stay dotfiles-owned** and are not
vendored; the bar toasts "not found" / shows `?` when absent, and never crashes
(`BUNDLING.md:172`):

| Script | Why |
| --- | --- |
| `sddm/update.sh` | SDDM/GRUB theming, root via `pkexec` |
| `ssdetect.sh` (+ `screenshot.sh`, `sshot.sh`) | screenshot pipeline |
| `papirus-folders.sh` | third-party binary, installed as a dep |

---

## See also

- **[Theming](Theming)** — what the bundled scripts do
- **[Portability](Portability)** — the dependency model
- **[Installer Internals](Installer-Internals)** — where `install.sh` copies these
