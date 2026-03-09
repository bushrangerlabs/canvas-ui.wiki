# Widget: Slider

An interactive slider for controlling numeric HA entities. Automatically detects the correct service to call based on the entity domain.

**Category:** Control | **Default size:** 300 × 60px

---

## Quick Start

1. Add a Slider widget
2. Set **Entity ID** — the slider auto-configures its range and service:
   - `light.*` → brightness (0–255), calls `light.turn_on` with `brightness`
   - `cover.*` → position (0–100), calls `cover.set_cover_position`
   - `climate.*` → temperature, calls `climate.set_temperature`
   - `fan.*` → percentage (0–100), calls `fan.set_percentage`
   - `input_number.*` → value within configured range, calls `input_number.set_value`
3. The slider reflects the entity's current value and updates live

---

## Properties Reference

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Label | text | `"Slider"` | Optional label displayed above the slider |
| Entity ID | entity | — | Entity to control |
| Minimum Value | number | 0 | Slider scale minimum |
| Maximum Value | number | 100 | Slider scale maximum |
| Step | number | 1 | Increment per tick |
| Initial Value | number | 50 | Value shown when no entity is set |
| Show Value | checkbox | true | Display the current numeric value |
| Orientation | select | `horizontal` | `horizontal` or `vertical` |

### Thumb Icon
| Property | Type | Default | Description |
|---|---|---|---|
| Thumb Icon | icon | — | Optional icon displayed on the slider thumb |
| Thumb Icon Size | number | 20 | (12–48px) |
| Thumb Icon Offset X | number | -50 | Fine-tune horizontal icon position (%) |
| Thumb Icon Offset Y | number | -50 | Fine-tune vertical icon position (%) |

### Style
| Property | Type | Default | Description |
|---|---|---|---|
| Track Color | color | `#424242` | Unfilled track |
| Fill Color | color | `#2196f3` | Filled portion |
| Thumb Color | color | `#2196f3` | Thumb/handle color |
| Text Color | color | `#ffffff` | Label and value text |
| Font Size | number | 14 | |

---

## Flow Integration

The Slider publishes its current value to the **Flow System** runtime store. Use a flow with trigger **Widget Event → Slider → value_change** to react to slider movements and update other widgets or call services.

---


## Entity Binding

- **Label** — display dynamic text from an entity. Example: `{input_text.slider_label}`
- **Value** — drive the slider's displayed position from a live entity state. Example: `{input_number.brightness}`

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

- For a light dimmer without an entity, set min=0, max=255, and use a custom action via a flow
- Vertical sliders work well for volume controls and tank level setpoints
- Add a sun/brightness icon as the **Thumb Icon** for a more visual dimmer control
- The slider both reads and writes the entity — dragging it sends the command, and state changes from HA (e.g. someone using a physical dimmer) update the slider position
