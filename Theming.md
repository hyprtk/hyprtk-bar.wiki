# Theming

> **Archived.** hyprtk-bar is retired — the desktop's bar is now **[hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt/wiki)**. This page documents the GTK4 bar and is kept for reference.

hyprtk-bar re-themes itself live. One wallpaper drives the whole palette via
**pywal16**, and the bar follows it with **zero restart** (`README.md:16`).

---

## Three theme sources

`theme.source` selects where the palette comes from (`src/hyprtk_bar/theme.py:63`):

| Source | What it does |
| --- | --- |
| **`pywal`** | Reads `~/.cache/wal/colors.json` and **tracks the whole `~/.cache/wal` directory** — the bar re-themes whenever the wallpaper changes (`README.md:210`) |
| **`imported`** | Uses a theme imported from a waybar-style CSS folder |
| **`manual`** | Uses the `background` / `foreground` / `accent` / `hover` / `running` values in the config |

Whatever the source, the **2px pill border** is drawn in the accent colour and
can animate (`theme.border_animation`), and **per-module glyph colours** always
come from the pywal palette so each icon renders distinctly
(`src/hyprtk_bar/theme.py:50`, `src/hyprtk_bar/theme.py:95`).

```mermaid
flowchart LR
    W["Wallpaper"] --> WAL["pywal16 → ~/.cache/wal/colors.json"]
    WAL --> P["resolve_palette()"]
    IMP["imported theme<br>(waybar-style CSS)"] --> P
    MAN["config manual colors"] --> P
    P --> CSS["build_css() → GTK CSS"]
    P --> MOD["per-module glyph colors"]
    CSS --> BAR["the bar + popups + menus"]
```

`build_css` (`src/hyprtk_bar/theme.py:215`) turns the resolved palette into the
GTK CSS for the pill, chips, task buttons, popups and menus.

---

## Desktop widgets

Desktop widgets follow the **pywal** palette by default, whatever the bar's own
`theme.source` is — `resolve_widget_palette` pulls the live wallpaper colours
(`src/hyprtk_bar/desktop/theme.py:1`). A widget can still pin its own
`background` / `foreground` / `accent`. See **[Desktop Widgets](Desktop-Widgets)**.

## Imported themes

A theme is a folder with a `style.css` (usually plus a `colors.css`) in the
waybar style. `theme_import.py` parses it into a bar palette — mapping
`background`/`foreground` to `window#waybar`, and so on — so **pywal and imported
themes render identically** (`src/hyprtk_bar/theme_import.py:1`).

The import dialog scans common locations for importable themes
(`src/hyprtk_bar/theme_import.py:61`):

- `~/.config/waybar` and `~/.config/waybar/themes`
- `~/hyprtk/configs/waybar/themes`
- `~/.local/share/waybar`
- any dotfiles repo's `waybar/themes` or `configs/waybar/themes`

Imported themes live in `~/.config/hyprtk-bar/themes/`.

### Bundled themes
The installer ships the **hyprtk\*** themes so a fresh install already has them
in *Theme Manager → Bar Themes* (`install.sh:465`):

`hyprtk` · `hyprtk-aero` · `hyprtk-clear` · `hyprtk-glass` · `hyprtk-inverse` ·
`hyprtk-light` · `hyprtk-liquid-glass` · `hyprtk-negative` · `hyprtk-reverse`

---

## The Theme Manager

Click the **wallpaper glyph** in the bar (or the wallpaper quick-link) to open
the Theme Manager — a layer-shell panel with a sidebar of theming pages
(`src/hyprtk_bar/themer.py:4`):

| Page | What it does |
| --- | --- |
| **Wallpaper** | Pick/apply a wallpaper from `themer.wallpaper_dir` |
| **Pywal** | The live pywal palette |
| **Rofi** | Switch the bundled rofi variant |
| **Bar Themes** | Choose/import an imported theme |
| **Matuwall** | Matuwall integration |
| **Swaylock** | Lock-screen theming |
| **Icons** | Folder-icon colouring (Papirus) |
| **SDDM & GRUB** | SDDM/GRUB theming (dotfiles-owned; needs `pkexec`) |

All system theming — wallpaper, pywal, rofi, icons, swaylock, SDDM/GRUB — lives
here. The rofi variants are **bundled** under `scripts/rofi/variants/` and
`themes/`, so they work on a standalone install.

> Some Theme Manager pages are **dotfiles-owned**: `sddm/update.sh`,
> wallpaper-colours and icon colouring need the full hyprtk tree
> (`PORTABILITY.md:160`). The bar toasts "not found" rather than crashing when a
> helper is absent. The dotfiles' pywal pipeline is documented in the
> **[hyprtk dots wiki ↗](https://github.com/hyprtk/dotfiles/wiki/Theming-and-pywal16)**.

---

## The "theming wall"

pywal colours are **bundled** (`vendor/pywal16`, exposed as `wal`), so palette
generation always works. The pieces that still assume Arch/niche binaries are the
**wallpaper daemon** (`awww`/`swww`) and **folder-icon colouring**
(`papirus-folders`). Without a wallpaper daemon the bar keeps a fixed accent
instead of re-tinting from the wallpaper (`PORTABILITY.md:89`).

---

## See also

- **[Configuration](Configuration)** — the `theme` block
- **[Portability](Portability)** — what degrades on which distro
- **[Bundling](Bundling)** — the vendored pywal16 and theme scripts
