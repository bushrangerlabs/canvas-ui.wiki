# Widget: Shape

A custom polygon widget with a visual shape editor. Draw any polygon — rectangles, diamonds, hexagons, arrows, T-shapes, L-shapes — with per-vertex corner control (sharp, rounded, or chamfered). Pure decoration; no entity binding.

**Category:** Containers | **Default size:** 200 × 200px

---

## Quick Start

1. Add a Shape widget from the Widget Library
2. Open the Inspector — click **Edit Shape** to open the visual shape editor
3. Choose a preset or drag vertices to build your polygon
4. Set fill/stroke via the **Background** and **Border** tabs in the Inspector

---

## Shape Editor

The **Edit Shape** button in the Inspector opens a live polygon editor:

- **Drag vertices** to reposition them
- **Per-vertex corner mode** — click a vertex to cycle through:
  - `sharp` — exact point (default)
  - `rounded` — quadratic Bézier curve at the corner
  - `chamfer` — a straight diagonal cut (sci-fi / military style)
- **Radius** — for `rounded` and `chamfer` modes, controls how large the curve or cut is (in pixels)
- **Add / Remove vertices** — right-click a vertex to delete it; click an edge to add a new vertex

---

## Presets

The editor includes 11 built-in presets:

| Preset | Description |
|---|---|
| **Rectangle** | Plain 4-corner rectangle |
| **Rounded** | Rectangle with all corners rounded (radius 20px) |
| **Chamfered (all)** | Rectangle with all corners chamfered (radius 24px) |
| **Single Cut (sci-fi)** | Opposite corners chamfered — classic HUD panel look |
| **Top-Left Cut** | Top-left corner chamfered only |
| **Diamond** | Rotated square |
| **Parallelogram** | Slanted rectangle |
| **Arrow Right** | Chevron/arrow pointing right |
| **T-Shape** | T-shaped polygon |
| **L-Shape** | L-shaped polygon |
| **Hexagon** | Regular-ish hexagon |

---

## Styling

Shape has no widget-specific style properties. All appearance is controlled by the universal tabs:

### Background tab
| Property | Effect |
|---|---|
| **Background Color** | SVG fill color of the shape |
| **Opacity** | Fill opacity (0–1) |

### Border tab
| Property | Effect |
|---|---|
| **Border Color** | SVG stroke color |
| **Border Width** | Stroke thickness in pixels (uses `vector-effect: non-scaling-stroke` — stays uniform even on non-square shapes) |
| **Border Style** | `solid`, `dashed` (8px dash / 4px gap), or `dotted` (2px dot / 4px gap) |

### Shadow tab
Box shadow is applied to the widget container (the SVG element's bounding box), not the polygon path itself.

---

## Vertex Data Format

The shape is stored as a `points` array in the widget config. Each entry is a `VertexPoint`:

```json
{
  "x": 0.5,
  "y": 0,
  "corner": "rounded",
  "radius": 20
}
```

| Field | Type | Description |
|---|---|---|
| `x` | `number` 0–1 | Horizontal position as fraction of widget width |
| `y` | `number` 0–1 | Vertical position as fraction of widget height |
| `corner` | `"sharp"` \| `"rounded"` \| `"chamfer"` | Corner treatment |
| `radius` | `number` (optional) | Curve/cut size in pixels — only used by `rounded` and `chamfer` |

---

## AI Generation

The AI view generator can create Shape widgets by specifying a `points` array in the generated view JSON. Use natural language like:

> *"Add a hexagonal badge shape in the top-right corner"*
> *"Add a sci-fi HUD panel background with chamfered corners"*
> *"Add a right-pointing arrow shape"*

The AI references the preset definitions but can also construct custom point arrays.

---

## Common Uses

### HUD / sci-fi panel backgrounds
Use the **Single Cut** or **Chamfered** preset with a dark semi-transparent fill and a colored stroke. Layer other widgets on top.

### Section dividers at an angle
A **Parallelogram** or **Diamond** shape creates angled visual separators.

### Highlight arrows
Use **Arrow Right** with a bright fill color to draw attention to a specific widget or data point.

### Decorative frames
A **Hexagon** or **Diamond** with transparent fill and a colored border frames an Icon or Value widget nicely.

---

## Tips

- Send Shape to back (right-click → **Send to Back**) and layer content widgets on top
- The `vectorEffect="non-scaling-stroke"` means stroke width is always in screen pixels regardless of how you resize the widget — no more thick corners on narrow shapes
- Combine with the **Visibility Condition** in the Behavior tab to show/hide shapes based on entity state
