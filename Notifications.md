# Notifications

> **Archived.** hyprtk-bar is retired — the desktop's bar is now **[hyprtk-bar-qt](https://github.com/hyprtk/hyprtk-bar-qt/wiki)**. This page documents the GTK4 bar and is kept for reference.

hyprtk-bar ships its **own notification daemon**. It owns the
`org.freedesktop.Notifications` bus name and renders desktop notifications as
floating toasts — **no separate daemon needed** (`README.md:24`,
`src/hyprtk_bar/notifications.py:40`).

---

## Toasts

Toasts appear above the bar, right-aligned to the bar's edge
(`README.md:365`):

- Auto-dismiss after `notifications.default_timeout` ms; **urgent** notifications
  and ones with **action buttons** persist until acted on.
- **Hovering pauses** a toast.
- Action buttons invoke the notification's action and report it back to the
  sending app via `ActionInvoked` (`src/hyprtk_bar/notifications.py:206`).

## The notification centre

The **bell** module opens the centre (its unread badge resets on open). The centre
lists history **newest-first**, with per-item action buttons, a dismiss button,
and **Clear all** (`README.md:373`). Closing a notification emits
`NotificationClosed` to the sending app (`src/hyprtk_bar/notifications.py:202`).

```mermaid
sequenceDiagram
    autonumber
    participant App as Sending app
    participant Svc as NotificationService
    participant Ctl as NotificationController
    participant UI as Toast / Center
    App->>Svc: Notify(...)
    Svc->>Ctl: store + show
    Ctl->>UI: render toast (auto-dismiss after timeout)
    UI->>Svc: ActionInvoked(id, key)
    Svc-->>App: ActionInvoked signal
    UI->>Svc: NotificationClosed(id, reason)
    Svc-->>App: NotificationClosed signal
```

The service implements the standard methods — `Notify`, `GetCapabilities`,
`GetServerInformation`, `CloseNotification` — and the
`NotificationClosed` / `ActionInvoked` signals
(`src/hyprtk_bar/notifications.py:182`, `src/hyprtk_bar/notifications.py:333`).

---

## Configuration

```json
"notifications": {
  "enabled": true,
  "max_stored": 50,        // history kept in the centre
  "default_timeout": 5000  // toast duration in ms (0 = persist)
}
```

`max_stored` caps the centre history (`src/hyprtk_bar/notifications.py:218`).

---

## Important

Because the bar provides the daemon, **do not run another notification daemon**
(mako, swaync, xfce4-notifyd, dunst) at the same time — only one process can own
the bus name (`README.md:377`).

On **[multi-monitor](Configuration)** setups, only the **primary bar** hosts the
notification daemon, so there is a single bus owner
(`src/hyprtk_bar/__main__.py:133`).

---

## Testing

```bash
notify-send -a "Test" -i dialog-information "Hello" "From hyprtk-bar"
```

If notifications don't show, another daemon probably holds the bus name — see
**[Troubleshooting](Troubleshooting)**.

---

## See also

- **[Modules](Modules)** — the `notifications` module
- **[Configuration](Configuration)** — the config block
- **[Troubleshooting](Troubleshooting)** — "notifications don't show"
