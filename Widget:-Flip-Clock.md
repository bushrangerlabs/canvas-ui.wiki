# Widget: Flip Clock

A mechanical-style flip clock with authentic 3D card-flip animation. Each digit is a pair of cards that flip with a satisfying animation every second.

**Category:** Display | **Default size:** 400 × 240px

---

## Properties Reference

| Property | Type | Default | Description |
|---|---|---|---|
| Time Format | select | `12` | 12-hour or 24-hour |
| Show Seconds | checkbox | true | Display a seconds pair of cards |

### Colors
| Property | Type | Default | Description |
|---|---|---|---|
| Background Color | color | `rgb(38,37,41)` | Overall widget background |
| Card Top Color | color | `rgb(48,49,53)` | Color of the top half of each card |
| Card Bottom Color | color | `rgb(57,58,63)` | Color of the bottom half of each card |
| Text Color | color | `#ffffff` | Digit color |

### Typography
| Property | Type | Default | Description |
|---|---|---|---|
| Font Family | font | Saira Extra Condensed | Font for the digits |
| Font Size Scale (%) | slider | 100 | Scale all text up or down (50–150%) |

### Details
| Property | Type | Default | Description |
|---|---|---|---|
| Show Gears | checkbox | true | Decorative gear icons between digit pairs |
| Show Card Borders | checkbox | true | Border shadow on each card |
| Show Container Border | checkbox | true | Outer border around the whole clock |

---


## Entity Binding

Flip Clock displays live system time — no entity content binding is required.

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

- The flip animation duration is 0.55 seconds — this is the authentic feel of a real Solari flip board
- This is a wall-clock widget — it shows the browser's local time, not a HA-sourced time
- For large wall displays, size the widget up to fill the available area — all elements scale proportionally
- The **Saira Extra Condensed** font is loaded from Google Fonts — requires internet access on the display device for the first load; subsequent visits use browser cache
- For offline/isolated HA setups, upload a local copy of the font via the [File Manager](File-Manager) and set Font Family to it
