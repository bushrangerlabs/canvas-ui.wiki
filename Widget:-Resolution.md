# Widget: Resolution

Displays the current browser viewport dimensions and aspect ratio. Useful for designing layouts and ensuring your dashboard looks correct at a target resolution.

**Category:** Display | **Default size:** 200 × 150px

---

## Properties Reference

| Property | Type | Default | Description |
|---|---|---|---|
| Show Resolution | checkbox | true | Display width × height in pixels |
| Show Aspect Ratio | checkbox | true | Display the detected aspect ratio (e.g. 16:9, 4:3) |
| Show Label | checkbox | true | Show descriptive labels ("Resolution:", "Aspect:") |
| Text Color | color | `#ffffff` | |
| Label Color | color | `#cccccc` | Dimmer color for the label text |
| Background Color | color | `rgba(0,0,0,0.5)` | Semi-transparent by default |
| Font Size | number | 24 | Resolution value font size |
| Label Size | number | 14 | Label text font size |

---

## Detected Aspect Ratios

The widget automatically identifies common ratios:

| Ratio | Typical use |
|---|---|
| **16:9** | Full HD, 4K TVs, most monitors |
| **16:10** | MacBook, older widescreen laptops |
| **4:3** | Old monitors, iPad landscape |
| **21:9** | Ultrawide monitors |
| **3:2** | Surface, some tablets |
| **9:16** | Portrait phone/tablet |

Unusual ratios are displayed as calculated fractions.

---


## Entity Binding

Resolution is a reference-only widget that displays canvas dimensions — there are no entity content bindings.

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

## Usage

This widget is a **developer/designer tool** — add it temporarily to your canvas while positioning widgets for a specific screen size, then remove (or hide) it before deploying your view to users.

It's especially useful when:
- Designing a kiosk layout for a specific screen resolution
- Checking how a dashboard will look on a different device
- Troubleshooting why a layout that looked good in the editor looks wrong on the actual display device
