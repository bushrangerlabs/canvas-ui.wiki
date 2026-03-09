# Widget: Border

A purely decorative widget — a resizable rectangle with configurable border, background, and shadow. Use it as a panel background, section separator, card container, or visual grouping element.

**Category:** Containers | **Default size:** 200 × 200px

---

## Quick Start

1. Add a Border widget
2. Resize it to cover the area you want to group or frame
3. Send it to back (right-click → Send to Back) and layer your other widgets on top

---

## Properties

The Border widget has no behavior properties (no entity, no service) — it is purely visual. All styling is applied through the universal style panel:

| Property | Description |
|---|---|
| **Background Color** | Fill color of the rectangle |
| **Border Width** | Stroke thickness in pixels |
| **Border Style** | `solid`, `dashed`, `dotted`, or `double` |
| **Border Color** | Stroke color |
| **Border Radius** | Corner rounding (0 = sharp, 50% = circle for square widgets) |
| **Box Shadow** | CSS box-shadow string for drop shadows, inner glow effects, etc. |
| **Opacity** | 0–100% transparency |

---

## Common Uses

### Panel / card background
Set background color to a slightly lighter or darker shade than the canvas background. Add padding by making the widget slightly larger than the content it frames. Send to back so widgets appear on top.

### Section divider
A thin horizontal Border widget (e.g. 100% width × 2px height) creates a visual separator line between sections.

### Highlight box
A Border widget with a colored border and transparent background draws attention to a group of widgets (like a red alert box around critical indicators).

### Rounded card
Set **Border Radius** to 12–16px and use a subtle **Box Shadow** (`0 4px 12px rgba(0,0,0,0.4)`) for a Material Design–style card look.

### Full-canvas background
Size a Border widget to cover the entire canvas and set a background image URL or solid color to theme the whole view.

---


## Entity Binding

Border has no content entity binding — it is a purely decorative widget. Use **Universal Style Bindings** (below) to drive border appearance from entity state.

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

- Use **Opacity** to create frosted-glass overlay effects
- A border with `border-radius: 50%` and no background but a colored border = a circle ring frame for icons
- The Box Shadow field accepts any valid CSS `box-shadow` value — for an inner glow: `inset 0 0 20px rgba(33, 150, 243, 0.5)`
