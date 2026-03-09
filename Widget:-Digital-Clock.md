# Widget: Digital Clock

An LED-style digital clock with optional date display, blinking colon, and glow effect. Uses the DSEG7 Classic font by default for an authentic 7-segment display look.

**Category:** Display | **Default size:** 300 × 120px

---

## Properties Reference

| Property | Type | Default | Description |
|---|---|---|---|
| Time Format | select | `12` | 12-hour (with AM/PM) or 24-hour |
| Show Seconds | checkbox | true | Display seconds |
| Show Date | checkbox | true | Display the date below the time |
| Show Day of Week | checkbox | true | Display the day name (Mon, Tue, etc.) |
| Background Color | color | `#1a1a1a` | Widget background |
| Time Color | color | `#00ff00` | Color of the time digits |
| Date Color | color | `#00ff00` | Color of the date and day text |
| Time Font | font | DSEG7 Classic | Font for the time display |
| AM/PM & Date Font | font | Arial | Font for AM/PM indicator and date text |
| Font Size | number | 48 | Time digits font size (20–120) |
| Glow Effect | checkbox | true | Adds a soft glow to make digits look like lit LEDs |
| Blinking Colon | checkbox | true | The `:` separator blinks every second |

---

## Custom Look Examples

### Classic green CRT monitor
- Time Color: `#33ff33`
- Background Color: `#0a1a0a`
- Glow Effect: on
- Font: DSEG7 Classic

### Blue LED airport display
- Time Color: `#00aaff`
- Background Color: `#000011`
- Glow Effect: on

### Minimal white
- Time Color: `#ffffff`
- Background Color: transparent
- Glow Effect: off
- Font: Orbitron (upload via File Manager)

---


## Entity Binding

Digital Clock displays live system time — no entity content binding is required.

### Universal Style Bindings

All properties in the **Style** tab accept `{...}` binding expressions. These resolve live from entity state on every widget:

| Property | Example |
|---|---|
| `backgroundColor` | `{input_text.accent_color}` |
| `backgroundImage` | `{input_text.wallpaper_url}` |
| `borderColor` | `{input_text.border_color}` |
| `borderStyle` | `{input_select.border_type}` |
| `backgroundSize` | `{input_select.bg_size}` |
| `backgroundPosition` | `{input_text.bg_position}` |
| `backgroundRepeat` | `{input_select.bg_repeat}` |

See [Entity Binding](Entity-Binding) for full binding syntax reference.

---

## Notes

- The DSEG7 Classic font is bundled with Canvas UI — no download needed
- For other custom fonts (Orbitron, etc.), upload them via the [File Manager](File-Manager)
- This is a **wall-clock widget** — it displays the browser's local time, not a HA entity
- For large kiosk displays, set Font Size to 80–100 and size the widget accordingly
