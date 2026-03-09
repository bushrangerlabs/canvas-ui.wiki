# Widget: Knob

A custom SVG rotary control with 5 skins and full marker/angle customization. Drag the knob to control any numeric HA entity.

**Category:** Control | **Default size:** 150 × 150px

---

## Quick Start

1. Add a Knob widget
2. Set **Entity ID** to a light, cover, fan, climate, or input_number entity — the range is auto-configured
3. Choose a **Knob Style** (P1–P5) and color
4. Drag the knob (in View Mode) to set the value

---

## Knob Styles (Skins)

| Style | Appearance |
|---|---|
| `p1` | Circular dial face with pointer indicator |
| `p2` | Arc with arrow pointer |
| `p3` | Arc only (no center dial) |
| `p4` | Circular dial with tick marks around the perimeter |
| `p5` | Arc with a pointed marker |

---

## Properties Reference

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Label | text | `"Knob"` | Label displayed below the knob |
| Entity ID | entity | — | Entity to control |
| Minimum Value | number | 0 | |
| Maximum Value | number | 100 | |
| Step | number | 1 | |
| Initial Value | number | 50 | |
| Show Value | select | `Show` | `Show` or `Hide` — displays value in center |
| Value Prefix | text | — | Text before the value |
| Value Suffix | text | — | Text after the value (e.g. `%`, `°C`) |

### Angle Configuration
| Property | Type | Default | Description |
|---|---|---|---|
| Angle Offset (°) | number | 220 | Start angle of the knob range (0–360°) |
| Angle Range (°) | number | 280 | Total sweep angle (0–360°). 280° is the typical "almost full circle" knob feel. |

### Style
| Property | Type | Default | Description |
|---|---|---|---|
| Knob Style | select | `p1` | P1 through P5 — see skins above |
| Content Scale (%) | number | 100 | Scale internal content (20–150%) |
| Knob Color | color | `#2196f3` | Primary knob/arc color |
| Text Color | color | `#ffffff` | Value and label text |
| Accent Color | color | `#1976d2` | Secondary/contrast color |

### Marker
| Property | Type | Default | Description |
|---|---|---|---|
| Marker Type | select | `triangle` | `triangle`, `rect`, `dot`, or `none` |
| Marker Size | number | 12 | Marker size in pixels (4–50) |
| Marker Color | color | `#ffeb3b` | |

---

## Auto-Detected Services

| Entity domain | Service called | Value field |
|---|---|---|
| `light.*` | `light.turn_on` | `brightness` |
| `cover.*` | `cover.set_cover_position` | `position` |
| `climate.*` | `climate.set_temperature` | `temperature` |
| `fan.*` | `fan.set_percentage` | `percentage` |
| `input_number.*` | `input_number.set_value` | `value` |

---

## Flow Integration

Like the Slider, the Knob publishes its value to the Flow System via `widgetRuntimeStore`. Trigger flows on **Widget Event → Knob → value_change**.

---


## Entity Binding

- **Value** — set the knob position from a live entity state. Example: `{input_number.fan_speed}` or `{sensor.temperature;round(0)}`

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

- **Angle Offset: 180, Angle Range: 180** = a semicircle knob (like a classic thermostat)
- **Angle Offset: 270, Angle Range: 90** = a quarter-circle control, great for a corner-mounted dial
- The **Dial Step** field (not listed above — it appears in the inspector as "Dial Step (number spacing)") controls the numeric spacing of tick labels on P4 style
- Service calls are debounced 300ms — dragging smoothly doesn't flood HA with requests
