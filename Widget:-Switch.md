# Widget: Switch

A toggle switch for binary entities — lights, switches, input booleans, and similar on/off entities.

**Category:** Control | **Default size:** 200 × 60px

---

## Quick Start

1. Add a Switch widget
2. Set **Entity ID** to any `switch.*`, `light.*`, `input_boolean.*`, or similar binary entity
3. The switch reflects the current state — green=on, grey=off by default
4. Click the switch (in View Mode) to toggle the entity

---

## Properties Reference

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Label | text | `"Switch"` | Text label displayed alongside the switch |
| Label Position | select | `left` | `left`, `right`, `top`, or `bottom` |
| Service Domain | text | `homeassistant` | Domain for the toggle service call. Leave as `homeassistant` for auto-detection. |
| Entity ID | entity | — | Entity to control |

### Style
| Property | Type | Default | Description |
|---|---|---|---|
| On Color | color | `#4caf50` | Track color when entity is on |
| Off Color | color | `#757575` | Track color when entity is off |
| Text Color | color | `#ffffff` | Label text color |
| Font Family | font | Arial | |
| Font Size | number | 14 | |

---


## Entity Binding

- **Entity ID** — the switch reads the entity's current state (`on`/`off`) and toggles it when pressed. This is the primary binding for Switch.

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

- The switch shows the **live entity state** at all times — it stays in sync even if the entity is controlled from another device
- Setting **Service Domain** to something other than `homeassistant` (e.g. `switch`) forces a specific service call; leave it as `homeassistant` to let Canvas UI auto-detect the correct domain
- For visual toggle buttons with more customisation, use the [Button](Widget:-Button) widget with **Action Type: toggle**
