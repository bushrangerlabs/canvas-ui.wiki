# Entity Binding

Entity binding lets you connect any widget property — text, color, icon, value — directly to a live Home Assistant entity state. When the entity changes in HA, the widget updates automatically without any flow or automation required.

---

## The Two Types of Entity Use

Canvas UI widgets can use entities in two different ways:

| Type | How | Example |
|---|---|---|
| **State display / control** | The widget reads or sets the entity's primary state | A Gauge showing `sensor.temperature` value |
| **Property binding** | An entity value is mapped to *any* widget property (text, color, icon…) | A Button whose label text comes from `input_text.button_label` |

The **Entity ID** field in most widgets handles the first type automatically. Entity binding (this page) handles the second type.

---

## How to Bind a Property to an Entity

In the Inspector, certain text fields support **entity binding** — you can tell them to use a live entity value instead of a static string.

### Template Syntax

Type directly in any bindable field using curly-brace syntax:

```
{entity_id.attribute}
```

| Template | What it returns |
|---|---|
| `{sensor.temperature}` | The state of `sensor.temperature` (e.g. `21.5`) |
| `{light.living_room.brightness}` | The `brightness` attribute of the light |
| `{input_text.my_label}` | The state (text) of an `input_text` entity |
| `{binary_sensor.door.state}` | The `state` attribute explicitly |

You can combine static text and templates:
```
Temperature: {sensor.kitchen_temp}°C
```

### Using the Binding Picker

Fields that support binding have a small **link icon** next to them. Click it to:
1. Search and select an entity
2. Optionally select a specific attribute (default is the primary state)
3. The template is inserted for you automatically

---

## Where Binding is Supported

### Text Widget
- **Static Text** field — show entity state as the widget text
- **Text Color** — change text color with an entity (use hex value entities)

### Button Widget
- **Button Text (label)** — dynamic button labels
- **Background Color** — change button color based on entity state
- **Text Color** — change text color based on entity state

### Icon Widget
- **Icon** — change which icon is shown (use `mdi:iconname` format in entity state)
- **Color** — change icon tint from entity
- **Fill Entity** — drive the icon's fill animation from a numeric entity (0–100 range)

### Slider Widget
- **Value** — set the initial displayed position from an entity

### Input Text Widget
- **Entity ID** — two-way sync with `input_text.*` entities

### Scrolling Text Widget
- **Text** — scroll live entity state as ticker text

---

## Conditional Colors and States

A common pattern is changing a widget's appearance based on whether an entity is `on` or `off`. The **Icon Widget** does this natively with **Active Color** vs **Color** — it automatically switches to Active Color when the linked entity state is `on`, `open`, `home`, or `unlocked`.

For more complex condition-based styling, use the [Flow System](Flow-System) to set widget properties based on entity state conditions.

---

## Entity Binding vs. the Entity ID Field

Most widgets have a dedicated **Entity ID** field. This handles the main entity relationship for that widget type:

- A Gauge's Entity ID controls what value the needle shows
- A Switch's Entity ID controls what is toggled
- A Value widget's Entity ID controls what number is displayed

Entity binding in text fields is an *additional* layer for cases where you want to drive a property that isn't the main displayed value. For example:
- A Button widget can have **Entity ID** to control what service is called *and* a binding in its **label** field to show a dynamic text from a different entity.

---

## Live Update Behavior

- Bindings update the moment the entity state changes in HA — typically within 1–2 seconds of the real-world change
- Updates come over the Home Assistant WebSocket connection — no polling
- If HA is disconnected, bound properties fall back to their last known value until connection is restored

---

## Tips

- Use `input_text` helpers in HA to store display strings (widget labels, status messages) that you want to update via HA automations and then bind to Canvas UI widgets
- Use `input_number` helpers to store values that flow into Gauge or Value widgets
- The **Variable System** provides a Canvas-side alternative to input helpers for values that only need to exist in the dashboard (not in HA)
