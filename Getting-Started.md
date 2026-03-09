# Getting Started

This guide walks you through creating your first Canvas UI dashboard from scratch. By the end you'll have a live canvas with a few working widgets connected to Home Assistant entities.

---

## Step 1 — Open Canvas UI

Click **Canvas UI** in your Home Assistant sidebar. You'll land on the main canvas view.

If this is your first time, the canvas will be empty. You should see:
- A dark toolbar along the top
- An empty canvas area
- A **drag handle** icon if any views exist in the sidebar

---

## Step 2 — Create a New View

A **view** is one canvas page. You can have multiple views (like tabs in a browser).

1. Click the **Views** button in the toolbar (or the sidebar panel)
2. Click **+ New View**
3. Give it a name, e.g. `Living Room`
4. Click **Create**

You are now in **Edit Mode** on your new empty canvas.

---

## Step 3 — Set the View Resolution

Before placing any widgets you must set the canvas resolution. Canvas UI uses a fixed-size pixel canvas — the resolution defines its dimensions, and widgets cannot be placed until this is configured.

The best way to determine the correct resolution for your display is to use the **Resolution Widget** — all newly created views include one automatically. Open the view in **Kiosk mode** in a browser on the device you plan to use, press **F11** to go full screen, and note the resolution shown in the Resolution Widget. You can then enter those exact values in the view settings.

1. In the toolbar, click **Views** to open the Views panel
2. Click the **Settings** (gear) icon next to your view name
3. Set the **Width** and **Height** to match your target screen — e.g. `1920 × 1080` for a 1080p display or `1280 × 800` for a 10" tablet
4. Click **Save**

The canvas resizes to your chosen dimensions and is now ready for widgets.

> **Tip:** Match the resolution to your actual display for pixel-perfect layouts. Common sizes: `1920 × 1080` (Full HD monitor / TV), `1280 × 800` (10" tablet), `800 × 480` (7" display).

---

## Step 4 — Add Your First Widget

1. Click the **Widgets** button (grid icon) in the toolbar — the Widget Library panel opens on the left
2. Browse the categories or use the search box
3. **Drag** any widget onto the canvas — try a **Text** widget first

The widget appears on the canvas and is immediately selected (blue handles around it).

---

## Step 5 — Configure the Widget (Inspector)

When a widget is selected, the **Inspector Panel** opens on the right. This is where you configure every property of the widget.

For the Text widget:
1. In the Inspector, change **Static Text** to something like `Living Room`
2. Adjust **Font Size**, **Text Color**, and **Alignment** as you like
3. Changes apply live — no save needed

---

## Step 6 — Connect a Widget to a Home Assistant Entity

Let's add a widget that shows a live entity value.

1. Add a **Value** widget from the Widget Library
2. In the Inspector, click the **Entity ID** field — an entity picker appears
3. Search for and select an entity, e.g. `sensor.living_room_temperature`
4. The widget immediately shows the current state of that entity
5. Every time the entity changes in HA, the widget updates automatically

---

## Step 7 — Control a Device

1. Add a **Switch** widget
2. In the Inspector, set **Entity ID** to a `switch.*`, `light.*`, or `input_boolean.*` entity
3. While still in Edit Mode, you can see the switch reflects the entity's current on/off state
4. **Exit Edit Mode** (click the pencil icon or press Escape) — now click the switch to toggle the entity in HA

---

## Step 8 — Move and Resize Widgets

While in **Edit Mode**:

- **Move**: Click and drag a widget to any position on the canvas
- **Resize**: Drag the blue handle at the bottom-right corner of a selected widget
- **Precise position**: Use the X and Y fields at the top of the Inspector
- **Precise size**: Use the Width and Height fields in the Inspector

There is no grid — widgets can be placed anywhere, including overlapping each other.

---

## Step 9 — Exit Edit Mode and View Your Dashboard

Click the **pencil/edit icon** in the toolbar (or press **Escape**) to exit Edit Mode.

In **View Mode**:
- Widgets are live and interactive
- No handles or selection UI is shown
- Control widgets (switches, sliders, buttons) respond to clicks

---

## Step 10 — Save Your Work

Canvas UI saves automatically as you make changes. You can also:
- Use **Export View** in the View menu to save a JSON backup
- View your config file at `/config/www/canvas-ui/canvas-ui-config.json`

---

## Next Steps

| Want to... | Read... |
|---|---|
| Understand the full editor interface | [The Editor](The-Editor) |
| Make widget text/colors react to entity values | [Entity Binding](Entity-Binding) |
| Connect widgets to each other | [Flow System](Flow-System) |
| Display on a kiosk or tablet | [Kiosk Mode](Kiosk-Mode) |
| Use AI to generate a whole dashboard | [AI View Generator](AI-View-Generator) |
| Learn about a specific widget | [Widget Reference](Home#widget-reference) |
