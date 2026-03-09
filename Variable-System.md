# Variable System

Variables are canvas-scoped named values that any widget or flow can read or write. They act as a shared clipboard for your dashboard — letting widgets communicate without going through Home Assistant — and their values persist across page reloads, browser switches, and HA restarts automatically.

---

## Variables vs. HA Input Helpers

| | Canvas Variables | HA Input Helpers (input_text, input_number…) |
|---|---|---|
| **Where stored** | In the canvas config file on HA (`www/canvas-ui/canvas-ui-config.json`) | In Home Assistant state machine |
| **Survives page reload** | ✅ Yes | ✅ Yes |
| **Synced across browsers/devices** | ✅ Yes — loaded from HA on every page open | ✅ Yes |
| **Accessible from HA automations** | No | Yes |
| **Modification overhead** | Near-instant UI update + async HA file write (debounced 2 s) | Requires a WebSocket service call |
| **Best for** | UI state, counters, selected items, display flags that only matter inside Canvas UI | Values that HA automations, scripts, or other integrations also need to read or write |

Use variables when the value belongs to the dashboard and doesn't need to trigger HA automations. Use HA input helpers when HA itself needs to read or write the value.

---

## How Persistence Works

When a variable is created or updated (by a flow or the Variable Manager), Canvas UI:

1. Updates the in-memory store immediately — widgets bound to the variable update in real time
2. Saves the new value to **localStorage** in the current browser — instant, works offline
3. Writes the updated config file to **HA** after a 2-second debounce — this makes the value available to every other browser or device that loads the dashboard

On page load, Canvas UI reads from the HA config file (authoritative). If HA is unavailable it falls back to localStorage. Variable values are therefore safe across:

- Page reloads in the same browser
- Opening the dashboard in a different browser or device
- Home Assistant restarts

> **Debounce note:** If a flow updates a variable rapidly (e.g. a calculator pressing 10 buttons per second), only one HA write happens — 2 seconds after the last change. The final value is always correct.

---

## Opening the Variable Manager

Click **📦 Variables** in the editor toolbar.

The Variable Manager shows all variables defined for the canvas. Each variable has:
- **Name** — the key used to reference it (e.g. `selected_room`)
- **Type** — String, Number, or Boolean
- **Value** — the current persisted value

Changes saved in the Variable Manager are written to HA immediately.

---

## Creating a Variable

1. Open the Variable Manager (**📦** toolbar button)
2. Click **+ Add Variable**
3. Enter a name — no spaces, use underscores (e.g. `selected_floor`)
4. Choose a type: String, Number, or Boolean
5. Enter an initial value
6. Click **Save**

The variable is saved to the HA config file immediately and is available to all flows and widgets from that point on.

---

## Using Variables in Flows

Variables are most commonly set and read via the [Flow System](Flow-System).

### Setting a variable in a flow

Add a **Set Variable** action node:
- Variable: `selected_room`
- Value: `Living Room` (static) or connected from another node (dynamic)

The value is written to HA within 2 seconds of the last change.

### Reading a variable in a flow

In any flow node value field or condition, reference variables with double-brace syntax:
```
{{variables.selected_room}}
```

Example condition — continue only if `selected_floor` equals `upstairs`:
- Node type: **Condition**
- Expression: `{{variables.selected_floor}} === "upstairs"`

---

## Using Variables in Widget Properties

Widget property fields that accept `{...}` entity binding expressions do **not** currently resolve canvas variables — they resolve Home Assistant entity state only. To drive a widget property from a variable at runtime, use a flow with a **Set Widget** action node that writes directly to the widget property.

For a text display of a variable value, the recommended pattern is:
1. Create a Text widget
2. Add a flow: **variable-change trigger** on `my_variable` → **Set Widget** → text widget's `config.text` property

---

## Variable Scope

Variables are **global to the entire canvas config** (not per-view). A variable set by a flow on View A is immediately available to flows and widgets on View B. Switching views does not reset variable values.

---

## Resetting a Variable

- **From the Variable Manager**: Edit the variable and set the value back to its default, then click Save — this persists the reset to HA
- **From a flow**: Use a **Set Variable** node with a hardcoded value to reset at runtime
- **Page reload**: Variable values are **not** reset on page reload — they load from the last persisted state

---

## Common Patterns

### Navigation tracker
Create a `current_page` string variable. When a Button widget is pressed, a flow sets `current_page` to `"settings"`. Other widgets use a **Set Widget visibility** node in a variable-change flow to show/hide based on the value.

### Counter
Create a `click_count` number variable with initial value `0`. A Button's flow uses a **Math** node (add 1 to `{{variables.click_count}}`) piped into a **Set Variable** node.

### Selected item / category filter
Radio buttons or Button widgets write to `selected_category` via flows. Other widgets react via variable-change triggered flows that update their displayed entity or text.

### Session flag
Create a `tour_seen` boolean variable. A flow sets it to `true` after an intro animation completes. On page load (startup trigger), a flow checks it and skips the intro if already set — the value persists across reloads so the intro only plays once.
