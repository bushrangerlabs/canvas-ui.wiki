# Widget: Button

A clickable button that can trigger Home Assistant services, navigate between views, open URLs, publish MQTT messages, or any combination of these.

**Category:** Basic | **Default size:** 200 × 80px

---

## Quick Start

1. Add a Button widget to the canvas
2. In the Inspector, set **Entity ID** to a light, switch, or other entity
3. Leave **Action Type** as `auto` — the button will automatically toggle the entity
4. Exit Edit Mode and click the button to test

---

## Action Types

| Action Type | What it does |
|---|---|
| **auto** | Automatically detects the entity domain and calls the appropriate service (toggle for lights/switches, etc.) |
| **toggle** | Calls `homeassistant.toggle` on the entity |
| **turn_on** | Calls `homeassistant.turn_on` on the entity |
| **turn_off** | Calls `homeassistant.turn_off` on the entity |
| **custom** | Call any HA service with custom domain, service name, and data JSON |
| **navigation** | Switch to a different Canvas UI view |
| **url** | Open a URL in a new tab (or same tab) |
| **mqtt** | Publish a message to an MQTT topic |

---

## Properties Reference

### Layout
| Property | Type | Default | Description |
|---|---|---|---|
| Width | number | 200 | Widget width in pixels |
| Height | number | 80 | Widget height in pixels |

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Button Text | text | `"Button"` | Label shown on the button. Supports entity binding. |
| Entity ID | entity | — | Entity to act on |
| Action Type | select | `auto` | See Action Types above |
| Service Domain | text | — | *(custom only)* e.g. `light` |
| Service Name | text | — | *(custom only)* e.g. `turn_on` |
| Service Data (JSON) | text | `{}` | *(custom only)* Extra service data, e.g. `{"brightness": 128}` |
| Target View ID | text | — | *(navigation only)* ID of the view to navigate to |
| URL | text | — | *(url only)* Full URL to open |
| URL Target | select | `_blank` | *(url only)* `_blank` = new tab, `_self` = same tab |
| MQTT Topic | text | — | *(mqtt only)* Topic to publish to |
| MQTT Payload | text | — | *(mqtt only)* Payload to publish |
| MQTT QoS | select | `0` | *(mqtt only)* 0, 1, or 2 |
| MQTT Retain | checkbox | false | *(mqtt only)* Set retain flag |
| Require Confirmation | checkbox | false | Show a confirmation dialog before executing the action |
| Confirmation Message | text | `"Are you sure?"` | Text shown in the confirmation dialog |
| Haptic Feedback | checkbox | false | Vibrate mobile device on press |

### Icon
| Property | Type | Default | Description |
|---|---|---|---|
| Show Icon | checkbox | false | Display an icon on the button |
| Icon | icon | `mdi:lightbulb` | Icon to display |
| Icon Position | select | `left` | `left`, `right`, `top`, `bottom`, or `only` (icon only, no text) |
| Icon Size | number | 24 | Icon size in pixels |
| Icon Spacing | number | 8 | Gap between icon and text |
| Icon Color | color | — | Override icon color (leave blank to inherit text color) |

### Click Feedback
| Property | Type | Default | Description |
|---|---|---|---|
| Click Feedback | select | `scale` | Visual effect on click: `none`, `scale`, `highlight`, `ripple`, `shadow`, `color` |
| Feedback Duration (ms) | number | 200 | How long the feedback effect lasts |
| Feedback Intensity | slider | 1.0 | Scale factor for the effect strength (0.5–2.0) |
| Click Background Color | color | `#1976d2` | *(color mode only)* Background color while pressed |
| Click Border Color | color | `#ffffff` | *(color mode only)* Border color while pressed |
| Click Border Width | number | 2 | *(color mode only)* Border width while pressed |

### Style
| Property | Type | Default | Description |
|---|---|---|---|
| Background Color | color | `#2196f3` | Button background. Supports entity binding. |
| Text Color | color | `#ffffff` | Label text color. Supports entity binding. |
| Font Family | font | Arial | Font for the label text |
| Font Size | number | 16 | Label font size in pixels |
| Font Weight | select | `normal` | `normal`, `bold`, `300`, `500` |
| Border Radius | number | 4 | Corner rounding in pixels (0 = sharp corners) |
| Border Width | number | 0 | Border thickness |
| Border Color | color | `#ffffff` | Border color |
| Border Style | select | `solid` | `solid`, `dashed`, `dotted`, `double` |

---


## Entity Binding

The following fields support `{entity_id}` / `{entity_id.attribute}` binding expressions:

- **Button Text (label)** — show a dynamic label from an entity state. Example: `{light.bedroom.state;array(Turn Off,Turn On)}`
- **Background Color** — change button color from an entity (entity must return a CSS color value)
- **Text Color** — change label color from an entity
- **Icon Color** — change icon tint from an entity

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

## Tips

- Set **Action Type** to `auto` for most light, switch, and input_boolean entities — it handles the service detection for you
- Use **Require Confirmation** on buttons that call destructive actions (restart, alarm arm, etc.)
- The `icon only` icon position + a borderless transparent button = a clickable icon anywhere on the canvas
- Use **Navigation** action type to build multi-view dashboards with button navigation between pages
- **Custom** action type with `{"entity_id": "light.all"}` in service data lets you control groups
