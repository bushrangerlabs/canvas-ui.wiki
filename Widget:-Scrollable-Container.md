# Widget: Scrollable Container

A CSS-grid-based container that hosts other widgets in a configurable rows × columns layout. The grid scrolls when content overflows — ideal for dashboards that show more information than fits on screen, or for building tabular layouts with multiple widgets.

**Category:** Layout | **Default size:** 500 × 400px

---

## Properties Reference

| Property | Type | Default | Description |
|---|---|---|---|
| Scroll Direction | select | `Vertical` | Which axis scrolls: Vertical, Horizontal, Both, or None |
| Cell Gap (px) | number | `4` | Space between cells (0–40) |
| Padding (px) | number | `8` | Inner padding around the grid (0–80) |
| Empty Cell Color | color | `rgba(255,255,255,0.04)` | Background color of empty cells |

---

## Grid Configuration

Rows and columns are configured via the **Container Grid Editor** in the inspector. Select the widget and click **Edit Grid** to:

- Add or remove rows and columns
- Drag to resize individual row heights and column widths
- Assign child widgets to specific grid cells
- Set a child widget's **col span** and **row span** to have it occupy multiple cells

---

## Adding Child Widgets

1. Select the Scrollable Container on the canvas
2. In the inspector, click **Add Child Widget**
3. Choose a widget type from the picker
4. The new widget appears inside the grid
5. Click a child widget to select it and edit its properties independently

Child widgets support the same configuration as stand-alone widgets, including entity binding, flows, and all style properties.

---

## Scroll Direction Options

| Option | Behaviour |
|---|---|
| `Vertical` | Grid scrolls up/down when rows overflow the container height |
| `Horizontal` | Grid scrolls left/right when columns overflow the container width |
| `Both` | Scrolls in both directions |
| `None` | No scrolling — content is clipped at the container edge |

---

## Usage Examples

### Status board (vertical scroll)
- Scroll Direction: `Vertical`
- Columns: 2 equal columns (e.g. 240px each)
- Rows: as many as needed — add sensor value widgets to each row
- Gap: `8px`, Padding: `12px`

### Horizontal tabular layout
- Scroll Direction: `Horizontal`
- Rows: 1 row
- Columns: one per data point (e.g. 10 × 120px)
- Use [Value](Widget:-Value) widgets in each cell

### Fixed grid (no scroll)
- Scroll Direction: `None`
- Match grid dimensions to the container size exactly
- Useful as a sub-layout within a larger canvas

---

## Notes

- Child widgets are fully independent — each has its own entity binding, flows, and configuration
- The container itself can be moved, resized, and layered like any other widget
- In edit mode, clicking a child widget shows handles and the inspector for that child; clicking outside returns focus to the container
- For very large grids with many entity-bound widgets, consider enabling only the scroll directions you need to avoid unnecessary repaints
