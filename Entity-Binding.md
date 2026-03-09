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

## Binding Syntax

Type binding expressions directly into any bindable field using curly-brace syntax. The expression resolves live at runtime and updates whenever the referenced entity changes.

### Simple — State and Attributes

```
{entity_id}                              → entity state (e.g. "21.5", "on")
{entity_id.state}                        → same as above (explicit)
{entity_id.attributes.attribute_name}   → any entity attribute
{entity_id.ts}                           → last_updated as milliseconds timestamp
{entity_id.lc}                           → last_changed as milliseconds timestamp
```

**Examples:**

| Expression | Returns |
|---|---|
| `{sensor.temperature}` | State of `sensor.temperature` (e.g. `21.5`) |
| `{light.bedroom.brightness}` | The `brightness` attribute |
| `{input_text.my_label}` | The text stored in an `input_text` helper |
| `{sensor.temperature.ts}` | Last updated time as a Unix ms timestamp |

---

### Operation Pipeline

Chain operations after the entity path using semicolons. Operations are applied left to right.

```
{entity_id;operation}
{entity_id;op1;op2;op3}
```

| Operation | Description | Example |
|---|---|---|
| `round` | Round to nearest integer | `{sensor.temp;round}` |
| `round(N)` | Round to N decimal places | `{sensor.temp;round(1)}` |
| `*(N)` | Multiply | `{sensor.temp;*(1.8);+(32)}` |
| `+(N)` | Add | `{sensor.temp;+(5)}` |
| `-(N)` | Subtract | `{sensor.temp;-(273.15)}` |
| `/(N)` | Divide | `{sensor.brightness;/(255);*(100)}` |
| `min(N)` | Clamp to minimum | `{sensor.x;min(0)}` |
| `max(N)` | Clamp to maximum | `{sensor.x;max(100)}` |
| `floor` | Round down | `{sensor.temp;floor}` |
| `ceil` | Round up | `{sensor.temp;ceil}` |
| `sqrt` | Square root | `{sensor.x;sqrt}` |
| `pow(N)` | Raise to power N | `{sensor.x;pow(2)}` |
| `hex` / `HEX2` | Convert to hex string | `{sensor.x;/(100);*(255);HEX2}` |
| `date(fmt)` | Format timestamp as date/time | `{sensor.ts;date(hh:mm)}` |
| `array(a,b,c)` | Map numeric index to label | `{light.x.state;array(off,on)}` |
| `json(key.sub)` | Navigate a JSON value | `{sensor.data;json(nested.key)}` |
| `formatValue(N)` | Locale decimal formatting | `{sensor.x;formatValue(2)}` |

**Example — Celsius to Fahrenheit:**
```
{sensor.outdoor_temp.state;*(1.8);+(32);round(1)}°F
```

**Example — Battery percentage clamped to 0–100:**
```
{sensor.battery.state;min(0);max(100)}%
```

---

### Multi-Variable JS Expression

Bind multiple entity values into a single JavaScript expression. Variables are declared as `name:entity.path` separated by semicolons before the JS expression.

```
{varA:entity_a.state;varB:entity_b.state;js expression here}
```

**Examples:**
```
{h:sensor.height.state;w:sensor.width.state;Math.sqrt(h*h+w*w)}

{t:sensor.temp.state;Math.round(t*1.8+32)}°F

{a:sensor.wh.state;b:sensor.wh_daily.state;((a/b)*100).toFixed(1)}%
```

---

### Mixed Text (Multiple Bindings in One String)

Multiple `{...}` expressions can appear anywhere in a single string value:

```
Temp: {sensor.temp.state;round(1)}°C  Humidity: {sensor.humidity.state}%
Outside: {sensor.outdoor_temp} / Inside: {sensor.indoor_temp}
```

---

## Universal Style Bindings (All 28 Widgets)

Every widget's **Style** tab properties accept `{...}` binding expressions. This means you can drive widget appearance entirely from HA entity states or `input_text`/`input_select` helpers — no flows needed for dynamic theming.

The following style properties support binding on **every widget**:

| Style Property | What it controls | Example binding |
|---|---|---|
| `backgroundColor` | Widget background fill | `{input_text.accent_color}` |
| `backgroundImage` | Background image URL | `{input_text.wallpaper_url}` |
| `borderColor` | Border / outline color | `{input_text.border_color}` |
| `borderStyle` | `solid`, `dashed`, `dotted`, `double` | `{input_select.border_type}` |
| `backgroundSize` | `cover`, `contain`, pixel size | `{input_select.bg_size}` |
| `backgroundPosition` | `center`, `top left`, etc. | `{input_text.bg_position}` |
| `backgroundRepeat` | `no-repeat`, `repeat`, etc. | `{input_select.bg_repeat}` |

> **Tip:** Create an `input_select` helper with options `solid` / `dashed` / `dotted` and bind it to `borderStyle` to let HA automations visually highlight any widget.

---

## Content Property Bindings (Per Widget)

Beyond universal style, specific widget fields also accept binding expressions:

| Widget | Bindable Content Fields |
|---|---|
| **Button** | `label`, `backgroundColor`, `textColor`, `iconColor` |
| **Slider** | `label`, `value` |
| **Knob** | `value` |
| **Text** | `text` (full pipeline + mixed text support) |
| **Value** | `value` |
| **Icon** | `icon`, `color` |
| **Progress Bar** | `value` |
| **Progress Circle** | `value` |
| **Scrolling Text** | `text` |
| **Input Text** | `entity_id` (two-way sync with `input_text.*`) |
| All others | Entity ID field for state/control + universal style |

---

## How to Enter a Binding in the Inspector

1. Click the widget to select it
2. Open the **Inspector** panel
3. Find the field you want to bind
4. Type the binding expression directly — e.g. `{sensor.temperature}` or `{sensor.temp.state;round(1)}°C`
5. For **color fields**, type the expression in the text box next to the color swatch. The 🔗 icon appears when a binding is detected, and the color picker button is disabled while a binding is active.

---

## Conditional Colors and States

A common pattern is changing widget appearance based on entity state. The **Icon Widget** does this natively with **Active Color** vs **Color** — it automatically switches to Active Color when the linked entity state is `on`, `open`, `home`, or `unlocked`.

For more complex condition-based styling, use the [Flow System](Flow-System) to set widget properties based on entity state conditions.

---

## Entity Binding vs. the Entity ID Field

Most widgets have a dedicated **Entity ID** field. This handles the main entity relationship for that widget type:

- A Gauge's Entity ID controls what value the needle shows
- A Switch's Entity ID controls what is toggled
- A Value widget's Entity ID controls what number is displayed

Entity binding in text/color fields is an *additional* layer for cases where you want to drive a property that isn't the main displayed value. For example, a Button widget can use **Entity ID** to control what service is called *and* have a binding in its **label** field to show dynamic text from a different entity.

---

## Live Update Behavior

- Bindings update the moment the entity state changes in HA — typically within 1–2 seconds of the real-world change
- Updates come over the Home Assistant WebSocket connection — no polling
- If HA is disconnected, bound properties fall back to their last known value until connection is restored

---

## Tips

- Use `input_text` helpers to store display strings (labels, status messages) that HA automations update — then bind them to widget properties
- Use `input_number` helpers to store values that flow into Gauge or Value widgets
- Use `input_select` helpers for properties like `borderStyle` or `backgroundSize` where the value is one of a fixed set
- The [Variable System](Variable-System) is a Canvas-side alternative to input helpers for values that only need to exist in the dashboard
- Combine pipeline operations for powerful computed displays: `{sensor.power.state;round(0)} W` or `{sensor.battery;min(0);max(100)}%`
