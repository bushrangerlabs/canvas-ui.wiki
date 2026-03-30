# Widget: Scrollable Container

A layout container that hosts other widgets in a configurable CSS grid with optional scrolling. Ideal for grouping related controls, creating scrollable card lists, and building dashboard panels with many widgets in a constrained area.

Category: Layout | Default size: 500 × 400px

---

## Quick Start

1. Add a Scrollable Container widget to the canvas
2. In the Inspector, use the **Container Grid Editor** to define your column and row sizes
3. Click **Add Widget** inside the grid editor to pick a widget type and place it in a cell
4. In Edit Mode, click any child cell to select that child and edit its own settings in the Inspector
5. Click the **←** back arrow in the Inspector to return to the container's settings

---

## How It Works

The Scrollable Container renders a CSS grid internally. You define:
- **Columns** — an array of pixel widths (e.g. `[250, 250]` = two 250 px columns)
- **Rows** — an array of pixel heights (e.g. `[150, 150, 150]` = three 150 px rows)

Child widgets are placed into specific grid cells using `row`, `col`, `colspan`, and `rowspan` values. The entire grid can scroll vertically, horizontally, both, or not at all.

In **Edit Mode** the container draws a blue grid outline. Clicking a populated cell selects that child widget and opens its inspector settings — identical to selecting a standalone widget on the canvas. Use the **←** back arrow to return to the container's own settings.

---

## Container Properties

### Layout

| Property | Type | Default | Description |
|---|---|---|---|
| Width | number | 500 | Container width in pixels |
| Height | number | 400 | Container height in pixels |

### Behavior

| Property | Type | Default | Description |
|---|---|---|---|
| Scroll Direction | select | vertical | Direction the grid can scroll: `vertical`, `horizontal`, `both`, `none` |

### Style

| Property | Type | Default | Description |
|---|---|---|---|
| Cell Gap (px) | number | 4 | Pixel gap between grid cells |
| Padding (px) | number | 8 | Inner padding around the entire grid |
| Empty Cell Color | color | rgba(255,255,255,0.04) | Background fill for unoccupied cells |

---

## Container Grid Editor

The Inspector panel shows a dedicated **Container Grid Editor** accordion when the container itself is selected (no child selected). This table-based UI lets you:

- Add and remove columns (set each column's pixel width)
- Add and remove rows (set each row's pixel height)
- Add child widgets into the grid (choose widget type, row, column, colspan, rowspan)
- Remove existing child widgets

Changes take effect immediately on the canvas.

---

## Child Widgets

Each child widget has:

| Property | Type | Description |
|---|---|---|
| Widget Type | string | Type key of the embedded widget (e.g. `button`, `gauge`, `lovelacecard`) |
| Row | number | 0-based row index in the grid |
| Column | number | 0-based column index in the grid |
| Col Span | number | Number of columns the child spans (default 1) |
| Row Span | number | Number of rows the child spans (default 1) |
| Config | object | The child widget's own settings, same as a standalone widget of that type |

### Clicking a Child in Edit Mode

In Edit Mode, clicking a child cell:
1. Highlights the cell with a blue ring
2. Opens that child widget's own inspector settings in the panel on the right — including all its fields, entity binding, and style options
3. Shows a breadcrumb (`← Scrollable Container`) in the Inspector header

Click the **←** button to go back to the container's settings.

### Supported Child Widget Types

Any widget type can be embedded except another `scrollablecontainer` (nesting is not supported):

`button`, `text`, `gauge`, `camera`, `slider`, `switch`, `image`, `icon`,
`progressbar`, `progresscircle`, `inputtext`, `flipclock`, `digitalclock`,
`knob`, `border`, `value`, `radiobutton`, `colorpicker`, `weather`, `html`,
`graph`, `calendar`, `scrollingtext`, `iframe`, `lovelacecard`, `keyboard`, `shape`

---

## Example JSON

```json
{
  "id": "container_1",
  "type": "scrollablecontainer",
  "position": {
    "x": 100,
    "y": 100,
    "width": 600,
    "height": 400,
    "zIndex": 1
  },
  "config": {
    "scrollDirection": "vertical",
    "columns": [280, 280],
    "rows": [180, 180, 180],
    "gap": 8,
    "padding": 8,
    "cellBackground": "rgba(255,255,255,0.04)",
    "children": [
      {
        "id": "child-abc123",
        "widgetType": "button",
        "row": 0,
        "col": 0,
        "colspan": 1,
        "rowspan": 1,
        "config": {
          "label": "Living Room Light",
          "entity_id": "light.living_room",
          "actionType": "toggle"
        }
      },
      {
        "id": "child-def456",
        "widgetType": "gauge",
        "row": 0,
        "col": 1,
        "colspan": 1,
        "rowspan": 1,
        "config": {
          "entity_id": "sensor.temperature",
          "min": 0,
          "max": 40
        }
      },
      {
        "id": "child-ghi789",
        "widgetType": "lovelacecard",
        "row": 1,
        "col": 0,
        "colspan": 2,
        "rowspan": 1,
        "config": {
          "cardType": "entities",
          "cardConfig": "entities:\n  - light.living_room\n  - switch.fan\ntitle: Living Room"
        }
      }
    ]
  },
  "bindings": {}
}
```

---

## Entity Binding

The container itself has no entity bindings. Child widgets support all the same entity bindings as their standalone equivalents — configure them via the child's own Inspector settings.

### Universal Style Bindings

All properties in the container's Style tab accept `{...}` binding expressions:

| Property | Example |
|---|---|
| backgroundColor | `{input_text.accent_color}` |
| backgroundImage | `{input_text.wallpaper_url}` |
| borderColor | `{input_text.border_color}` |
| borderStyle | `{input_select.border_type}` |

See [Entity Binding](Entity-Binding) for full binding syntax.

---

## Tips

- Use `colspan`/`rowspan` > 1 to make a child widget span multiple cells — great for a large clock or camera spanning two columns
- Set `scrollDirection` to `none` to create a fixed panel with no scrollback (effectively a group/frame)
- The Lovelace Card widget works well as a child — embed Mushroom cards, entity lists, or any custom card
- Child widget dimensions are automatically calculated from the column/row sizes and gap — you don't set `width`/`height` inside the child config
- To quickly duplicate a layout, export the view as JSON, copy the `children` array, and paste it into a new container
