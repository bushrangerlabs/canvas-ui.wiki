# Variable System

Variables are canvas-scoped named values that any widget or flow on the current view can read or write. They act as a shared clipboard for your dashboard, letting widgets communicate with each other without going through Home Assistant.

---

## Variables vs. HA Entities

| | Canvas Variables | HA Input Helpers (input_text, input_number…) |
|---|---|---|
| **Where stored** | In memory, browser only | In Home Assistant, persistent |
| **Survives page reload** | No — resets to default | Yes |
| **Accessible from HA automations** | No | Yes |
| **Modification overhead** | Instant, no WebSocket round-trip | Requires a service call |
| **Best for** | Temporary UI state, counters, selected items, display flags | Values that need to persist or be accessed by HA |

Use variables when the value only matters for what's currently visible on the canvas. Use HA entities when you need persistence or cross-system access.

---

## Opening the Variable Manager

Click **📦 Variables** in the toolbar.

The Variable Manager shows a list of all defined variables for the current view. Each variable has:
- **Name** — the key you use to reference it (e.g. `selected_room`)
- **Type** — String, Number, Boolean
- **Default Value** — the value set when the page loads or the view is entered
- **Current Value** — live, shows the runtime value

---

## Creating a Variable

1. Open the Variable Manager (📦 toolbar)
2. Click **+ Add Variable**
3. Enter a name (no spaces — use underscores, e.g. `selected_floor`)
4. Choose a type: String, Number, or Boolean
5. Set a default value
6. Click **Save**

---

## Using Variables in Flows

Variables are most commonly set and read via the [Flow System](Flow-System).

### Setting a variable in a flow

Add a **Set Variable** action node:
- Variable: `selected_room`
- Value: `Living Room` (static) or `{{trigger.value}}` (dynamic from trigger)

### Reading a variable in a flow

In any action value field or condition, reference variables with:
```
{{variables.selected_room}}
```

Example condition: "only continue if `selected_floor` equals `upstairs`"
- Condition type: Variable Comparison
- Variable: `selected_floor`
- Operator: equals
- Value: `upstairs`

---

## Using Variables in Widget Properties

You can bind a widget property directly to a variable using the same `{{variables.name}}` syntax in any bindable text/value field in the Inspector.

Example: Have a Text widget display the current value of `selected_room`:
1. Add a Text widget
2. In the Inspector, set **Static Text** to: `Room: {{variables.selected_room}}`
3. Every time the `selected_room` variable changes (from a flow), the text widget updates instantly

---

## Variable Scope

Variables are **per-view**. Each view has its own set of variables. Switching views does not carry variable values across (unless you explicitly pass them via a "Run Flow → Set Variable on new view load" pattern).

---

## Resetting Variables

- **Page reload**: All variables reset to their default values
- **From a flow**: Use a Set Variable action to explicitly reset a variable to its default
- **From the Variable Manager**: Click the reset icon next to any variable to reset it to default at runtime

---

## Common Patterns

### Navigation tracker
Create a `current_page` string variable. When a button widget is pressed, a flow sets `current_page` to `"settings"`. Other widgets bind their visibility to whether `current_page` matches a string.

### Counter
Create a `click_count` number variable with default `0`. A Button's flow increments it: `{{variables.click_count + 1}}`.

### Selected item / filter
One set of radio button / button widgets writes to `selected_category`. Grid or list widgets use `{{variables.selected_category}}` in their entity ID or display logic to show relevant content.
