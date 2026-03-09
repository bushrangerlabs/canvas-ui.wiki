# The Editor

Canvas UI has two modes: **Edit Mode** for building and configuring your dashboard, and **View Mode** for using it. This page covers everything in Edit Mode.

---

## Switching Modes

| Action | Result |
|---|---|
| Click the **✏️ pencil icon** in the toolbar | Toggle between Edit and View mode |
| Press **Escape** | Exit Edit Mode (return to View Mode) |

In **Edit Mode**, widgets show resize handles and can be moved, resized, and configured.  
In **View Mode**, the canvas is interactive — buttons, sliders, and other controls work normally.

---

## The Canvas

The canvas is a **free-form infinite plane**. There are no columns, rows, or cell sizes. Widgets can be placed anywhere at any size, and they can overlap.

### Navigating the Canvas

| Action | How |
|---|---|
| **Pan** | Middle-click + drag, or Space + drag |
| **Zoom in/out** | Ctrl + scroll wheel |
| **Fit to screen** | Press **F** or use the Fit button in toolbar |
| **Reset zoom** | Ctrl + 0 |

### Canvas Grid

- Toggle the grid overlay via the toolbar grid icon
- Grid snapping can be enabled/disabled — when on, widgets snap to the nearest grid point when dragged
- Grid size is configurable in Canvas Settings

---

## The Toolbar

The toolbar runs along the top of the screen. Key sections:

### Left side
| Button | Action |
|---|---|
| **Views** | Open the view switcher / manager |
| **Widget Library** | Open the widget picker panel |
| **Grid** | Toggle grid overlay |
| **Snap** | Toggle grid snapping |
| **Undo / Redo** | Ctrl+Z / Ctrl+Y |

### Center
| Button | Action |
|---|---|
| **✏️ Edit/View toggle** | Switch between Edit and View mode |
| **View name** | Click to rename the current view |

### Right side
| Button | Action |
|---|---|
| **Align** | Opens alignment tools panel |
| **⚡ Flows** | Opens the Flow Editor |
| **📦 Variables** | Opens the Variable Manager |
| **📁 Files** | Opens the File Manager |
| **🤖 AI** | Opens the AI View Generator |
| **⚙️ Settings** | Canvas and application settings |
| **Export** | Export current view as JSON |

---

## The Widget Library

Open it via the toolbar Widgets button. Widgets are organised by category:

- **Basic** — Text, Button, Value, Scrolling Text
- **Display** — Gauge, Progress Bar, Progress Circle, Icon, Graph, Weather, Calendar, Digital Clock, Flip Clock, HTML
- **Control** — Slider, Switch, Knob, Input Text, Radio Button, Color Picker, Keyboard
- **Media** — Camera, Image
- **Containers** — IFrame, Border, Lovelace Card, Resolution

**To add a widget:** Drag it from the library onto the canvas, or double-click it to add at the center.

You can search by name using the search box at the top of the library.

---

## Selecting Widgets

| Action | How |
|---|---|
| **Select one** | Click it |
| **Select multiple** | Shift+click each widget, or drag a selection box around them |
| **Select all** | Ctrl+A |
| **Deselect** | Click on the empty canvas |

When a widget is selected, it shows blue resize handles and the Inspector panel opens on the right.

When multiple widgets are selected, the Inspector shows only shared properties (position/size deltas) and the alignment tools activate.

---

## Moving Widgets

- **Mouse**: Click and drag anywhere on the widget body
- **Keyboard**: Arrow keys move the selected widget(s) by 1px; **Shift + Arrow** moves by 10px
- **Inspector**: Type exact X and Y values in the position fields

---

## Resizing Widgets

- **Mouse**: Drag the blue handle at the bottom-right corner
- **Inspector**: Type exact Width and Height values
- Widgets have a minimum size — you cannot resize below it

---

## Grouping and Alignment

With multiple widgets selected:

### Alignment (toolbar → Align)
| Button | Effect |
|---|---|
| Align Left | Line up left edges |
| Align Center (H) | Center horizontally |
| Align Right | Line up right edges |
| Align Top | Line up top edges |
| Align Middle (V) | Center vertically |
| Align Bottom | Line up bottom edges |
| Distribute Horizontal | Equal spacing left-to-right |
| Distribute Vertical | Equal spacing top-to-bottom |

### Grouping
- **Ctrl+G** — Group selected widgets. A group moves and resizes as one unit.
- **Ctrl+Shift+G** — Ungroup
- Click a group to select it, then double-click to enter the group and select individual widgets

---

## Z-Order (Layering)

Widgets are layered front-to-back. By default, later-added widgets appear on top.

Right-click a widget →
- **Bring to Front**
- **Bring Forward**
- **Send Backward**
- **Send to Back**

You can also set the **Z-Index** value directly in the Inspector under the Layout category.

---

## Copy, Paste, Duplicate, Delete

| Action | Shortcut |
|---|---|
| Copy | Ctrl+C |
| Paste | Ctrl+V |
| Duplicate | Ctrl+D |
| Delete | Delete or Backspace |
| Cut | Ctrl+X |

Pasted widgets appear offset by 10px from the original. All configuration is copied.

---

## The Inspector Panel

The Inspector opens on the right when a widget is selected. It shows all configurable properties of that widget, grouped into tabs or sections:

- **Layout** — X, Y position, Width, Height
- **Behavior** — Entity ID, action type, service configuration
- **Style** — Colors, fonts, borders, shadows
- **Advanced** — Z-index, visibility conditions, bindings

### Field Types

| Icon/Style | Field type |
|---|---|
| Text box | Text or number input |
| Color swatch | Color picker (opens color dialog) |
| Dropdown | Select from a list of options |
| Toggle | On/off checkbox |
| Slider | Drag to set a value within a range |
| Entity picker | Search and select a HA entity |
| Icon picker | Browse and select an icon |
| File picker | Select an uploaded file |

### Conditional Fields

Some fields only appear when another field has a specific value. For example, the **Confirmation Message** field only shows when **Require Confirmation** is enabled. This keeps the Inspector clean and relevant.

---

## Right-Click Context Menu

Right-clicking any widget in Edit Mode opens a context menu:

- **Copy / Paste / Duplicate / Delete**
- **Bring to Front / Send to Back**
- **Group / Ungroup**
- **Lock** — prevent the widget from being moved or resized accidentally (still configurable)
- **Properties** — jump to Inspector

---

## Guides and Rulers

- **Smart guides** appear automatically when dragging widgets near the edges or centers of other widgets, helping you align precisely
- **Ruler** toggle is in Canvas Settings

---

## Keyboard Shortcuts Reference

| Shortcut | Action |
|---|---|
| Ctrl+Z | Undo |
| Ctrl+Y / Ctrl+Shift+Z | Redo |
| Ctrl+C | Copy selected |
| Ctrl+V | Paste |
| Ctrl+D | Duplicate selected |
| Ctrl+A | Select all |
| Ctrl+G | Group selected |
| Ctrl+Shift+G | Ungroup |
| Delete / Backspace | Delete selected |
| Arrow keys | Move selected 1px |
| Shift+Arrow | Move selected 10px |
| Escape | Deselect / exit Edit Mode |
| F | Fit canvas to screen |
| Ctrl+0 | Reset zoom to 100% |
| Space+drag | Pan canvas |
| Ctrl+scroll | Zoom in/out |
