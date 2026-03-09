# Widget: Color Picker

A compact color swatch that opens a full HSV color picker dialog when tapped. Sends color values to HA lights (as RGB) or input entities (as hex).

**Category:** Control | **Default size:** 80 × 80px

---

## Quick Start

1. Add a Color Picker widget
2. Set **Entity ID** to a `light.*` entity
3. In View Mode, tap the swatch to open the color picker
4. Select a color — it's sent directly to the light via `light.turn_on` with `rgb_color`

---

## Properties Reference

### Behavior
| Property | Type | Default | Description |
|---|---|---|---|
| Entity ID | entity | — | Entity to control |
| Output Format | select | `auto` | How the color value is sent to HA |
| Custom Service | text | — | Override the service to call (e.g. `input_text.set_value`) |
| Custom Field Name | text | — | Override the service data field name |

### Output Formats

| Format | Sent value | Best for |
|---|---|---|
| `auto` | RGB for `light.*`, hex for others | Most use cases |
| `rgb` | `[r, g, b]` array | Lights, custom RGB services |
| `hex` | `#rrggbb` string | Input text, template entities |
| `hex_no_hash` | `rrggbb` string | Services expecting colors without `#` |

### Swatch Appearance
| Property | Type | Default | Description |
|---|---|---|---|
| Swatch Width | number | 60 | Width of the visible color swatch (20–500) |
| Swatch Height | number | 60 | Height of the visible color swatch (20–500) |
| Swatch Border Radius | number | 4 | Corner rounding (0–50) |

---

## The Color Picker Dialog

Opening the swatch shows:
- **HSV canvas** — drag to pick hue and saturation
- **Hue slider** — horizontal slider for hue
- **Saturation slider** — adjusts color intensity
- **18 preset color swatches** — commonly used colors for quick selection
- **Current color preview**

---

## Reading the Current Color

When the entity changes color (from another controller, an automation, etc.), the swatch updates to show the current color:
- For `light.*` entities: reads the `rgb_color` attribute
- For other entities: reads the state as a hex color string

---

## Tips

- Make the swatch large (100×100 or bigger) for touch screens — the small default size is designed for mouse-operated dashboards
- Use **Custom Service** + **Custom Field Name** to send colors to any HA service, not just lights
- For WLED and similar RGB controllers, use `hex_no_hash` format if they expect bare hex strings
