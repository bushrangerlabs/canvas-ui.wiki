# Kiosk Mode

Kiosk Mode displays a Canvas UI view in full-screen, with all navigation chrome, toolbar, and HA sidebar hidden. It's designed for wall-mounted tablets, dedicated display screens, and always-on dashboards.

---

## Accessing Kiosk Mode

### Method 1 — Kiosk URL

Navigate directly to the kiosk URL for any view:

```
http://YOUR_HA_ADDRESS:8123/canvas-kiosk#VIEW_NAME
```

Replace `VIEW_NAME` with your view's name or ID. View names with spaces can be written with hyphens — both work (e.g. `My Dashboard` → `#My Dashboard` or `#my-dashboard`).

### Method 2 — Kiosk Panel (Sidebar)

Canvas UI adds a dedicated kiosk panel to your HA sidebar. Navigate to it and select the view to display full-screen.

### Method 3 — From the Editor

Within Canvas UI, use the **View menu → Launch Kiosk** to open the current view in a new tab in kiosk mode.

---

## Kiosk Mode vs. Normal Mode

| | Normal Mode | Kiosk Mode |
|---|---|---|
| HA sidebar | Visible | Hidden |
| Canvas UI toolbar | Visible | Hidden |
| Edit mode access | Yes | No |
| Widget interactivity | Yes | Yes (full) |
| URL bar | Visible (browser) | Hidden if in standalone PWA mode |

---

## Recommended Setup for Wall Panels

### Option 1 — Browser in Fullscreen

1. Open a browser on the display device and navigate to the kiosk URL
2. Press **F11** (or your device's fullscreen shortcut) to enter fullscreen
3. Configure the browser to start on boot and auto-open the URL

On Android tablets: use **Fully Kiosk Browser** for the best experience — it handles startup, screen wake, and auto-refresh automatically.

### Option 2 — Progressive Web App (PWA)

1. Navigate to the kiosk URL in Chrome/Edge
2. Click the install icon in the address bar → **Install**
3. The Canvas UI kiosk launches as a standalone app (no browser chrome)
4. Configure your device to auto-launch this app on boot

---

## Auto-Rotating Views on a Kiosk

Use the [Flow System](Flow-System) to automatically switch views on a timer:

1. Create a flow with a **Time Schedule** trigger (e.g. every 30 seconds)
2. Add a **Switch View** action
3. Loop through your views as needed

This is useful for kiosk screens that cycle through several dashboards (weather, security, media, etc.).

---

## Brightness and Screen Management

Canvas UI doesn't directly control screen brightness or sleep. Use these HA integrations on your kiosk device:

- **Fully Kiosk Browser** (Android) — full screen management via HA integration
- **`screen` commands** via SSH on Linux/Pi displays
- **Android Debug Bridge (ADB)** via the HA ADB integration

---

## Touch Screen Considerations

All Canvas UI widgets are touch-friendly. For the best tablet experience:

- Use larger widget sizes (easier to tap)
- Increase font sizes for distant viewing
- Use the **Slider** widget's large touch target mode
- **Knob** widget responds to touch drag — works well on tablets
- The **Keyboard** widget is purpose-built for kiosk/touch input use cases

---

## Preventing Accidental Edits

In kiosk mode the Edit UI is completely hidden. However, if a user can navigate to the normal Canvas UI URL, they can enter Edit Mode.

To restrict this:
- Set HA user permissions to limit who can access the edit panel
- Use a dedicated HA user account for the kiosk display with restricted access

---

## Keeping Kiosk Displays Current

Canvas UI communicates with HA over WebSocket. If the connection drops:
- A reconnect banner briefly appears
- Widgets freeze at their last known values
- Reconnection is automatic — as soon as HA is back, widgets update

For maximum reliability on critical displays, ensure your HA instance and network are stable.
