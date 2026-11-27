# System Tray

> **Archived.** hyprtk-bar is retired — the desktop's bar is now **[hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt/wiki)**. This page documents the GTK4 bar and is kept for reference.

The tray implements the **StatusNotifier (SNI)** spec and renders registered
StatusNotifier items as icons in the bar (`README.md:27`).

---

## The watcher

The bar implements the `org.kde.StatusNotifierWatcher` service
(`src/hyprtk_bar/tray.py:60`). It **cooperates with other watchers**: if another
process already owns the watcher name (e.g. waybar), the bar *adopts* that
watcher's items instead of fighting over it — so the tray works alongside it
(`src/hyprtk_bar/tray.py:3`).

Only the **primary bar** hosts the tray, so there is a single SNI watcher even on
a multi-monitor setup (`README.md:415`).

---

## Native DBusMenu

Tray items that export a `com.canonical.dbusmenu` menu get their menu rendered
**natively in the bar** — with icons, separators, check/radio toggles and nested
submenus — instead of asking the applet to draw its own popup. Activation and
menu events are forwarded back to the applet over D-Bus (`README.md:396`).

```mermaid
sequenceDiagram
    autonumber
    participant App as StatusNotifierItem
    participant Tray as hyprtk-bar tray
    participant Menu as dbusmenu client
    participant User
    App->>Tray: RegisterStatusNotifierItem
    User->>Tray: right-click icon
    Tray->>Menu: GetLayout
    Menu-->>Tray: menu tree
    Tray->>User: render native menu
    User->>Tray: click item
    Tray-->>App: Event / Activate over D-Bus
```

The client lives in `src/hyprtk_bar/dbusmenu.py`.

---

## Interactions

| Action | Result |
| --- | --- |
| Left-click | Activate the item |
| Middle-click | Secondary action |
| Right-click | Menu (native DBusMenu if exported, otherwise the app's own context menu) |

(`README.md:320`)

---

## Configuration

```json
"tray": {
  "enabled": true,
  "icon_size": 20,
  "reset_nm_applet": true
}
```

- `icon_size` — tray icon size in px.
- `reset_nm_applet` — restart `nm-applet` on startup so it re-registers with
  **this** bar's tray watcher (some applets only register after a host announces
  itself) (`README.md:305`).

---

## Troubleshooting

**Tray icons missing** — some applets only register after a host announces
itself. `tray.reset_nm_applet` restarts `nm-applet`; restart other applets the
same way if needed (`README.md:430`).

---

## See also

- **[Modules](Modules)** — the `tray` module
- **[Notifications](Notifications)** — the other D-Bus service the bar owns
- **[Troubleshooting](Troubleshooting)**
