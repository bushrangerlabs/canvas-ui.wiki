# Widget: Screensaver

Activates a screensaver after a configurable idle timeout. Supports two modes: a dim overlay on the current view, or navigation to a dedicated screensaver view that returns to the original view on user activity.

**Category:** Display | **Default size:** 80 × 80px  
**Note:** Screensaver mechanics only activate in **Kiosk Mode**. In the editor or preview mode the widget shows a placeholder tile only.

---

## Modes

| Mode | Description |
|---|---|
| **Dim overlay** | Fades the current view to a dark overlay after the idle timeout. Any user activity (touch, click, or key) dismisses it. |
| **Navigate to view** | Navigates to a designated screensaver view (e.g. a clock or ambient display) after the idle timeout. Returns to the original view on any user activity. |

---

## Quick Start — Dim Mode

1. Add a Screensaver widget anywhere on your canvas (it has no visible presence at runtime)
2. Set **Mode** to `Dim overlay`
3. Set **Idle Timeout** to the number of seconds of inactivity before activation (e.g. `120` for 2 minutes)
4. Launch in Kiosk Mode — after the timeout, the screen dims. Touch or any key to dismiss.

---

## Quick Start — Navigate Mode

1. Create a separate view to use as your screensaver (e.g. a large clock or slideshow)
2. Add a Screensaver widget on your main view
3. Set **Mode** to `Navigate to view`
4. Set **Screensaver View** to the name or ID of your screensaver view
5. Set **Idle Timeout**
6. Launch in Kiosk Mode — after the timeout, Canvas UI navigates to the screensaver view. Any user activity returns to the original view automatically.

---

## Properties Reference

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Mode | select | `dim` | `Dim overlay` or `Navigate to view` |
| Idle Timeout (s) | number | 120 | Seconds of inactivity before activation. Set to `0` to disable the timer (manual/flow activation only). |
| Dismiss on Touch | checkbox | true | Dismiss the screensaver on touch or click |
| Dismiss on Keyboard | checkbox | true | Dismiss the screensaver on any key press |

### Dim Mode
| Property | Type | Default | Description |
|---|---|---|---|
| Dim Opacity % | slider | 85 | Opacity of the black overlay (0 = transparent, 100 = fully black) |

### Navigate Mode
| Property | Type | Default | Description |
|---|---|---|---|
| Screensaver View | text | — | View name or ID to navigate to. Spaces and hyphens both work (e.g. `My Clock` or `my-clock`). |

---

## Flow Integration

The screensaver can be triggered and dismissed programmatically via the [Flow System](Flow-System):

| Flow Action | Effect |
|---|---|
| **Activate Screensaver** | Immediately activates the screensaver, ignoring the idle timer |
| **Dismiss Screensaver** | Dismisses an active screensaver and returns to the origin view (navigate mode) or removes the dim overlay |

Both actions can optionally target a specific Screensaver widget by ID, or broadcast to all Screensaver widgets on the current view.

---

## Tips

- The widget itself is **invisible at runtime** — place it anywhere convenient on the canvas (a corner works well)
- You can have **multiple Screensaver widgets** on one view with different idle timeouts for different effects
- For **Navigate mode**, the screensaver view can contain its own widgets (clocks, weather, ambient graphics) — it behaves like any normal view
- **Dim Opacity 100%** with a bright `Dim Color` creates a custom solid-color screensaver without needing a separate view
- Use **Idle Timeout 0** + a Flow trigger (e.g. a time schedule) for precise screensaver timing independent of mouse/touch activity
