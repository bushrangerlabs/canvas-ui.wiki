# Flow System

The Flow System is Canvas UI's **frontend automation engine**. It lets you wire widgets together, react to entity changes, and control what happens on the canvas — all without writing any code.

> **Important:** Flows run entirely in the browser and are designed to control your **canvas UI** — showing/hiding widgets, updating displayed values, wiring one widget to another, and reacting to user interactions. They complement Home Assistant's automation system but do **not replace it**. For device automations, complex event-based triggers, or anything that should run when the dashboard is closed, continue to use HA Automations or Scripts.

---

## When to Use Flows vs. HA Automations

| Use Flows for... | Use HA Automations for... |
|---|---|
| Wiring a slider to update a text widget's display | Turning on a light when motion is detected |
| Showing a warning banner when a door entity is `open` | Running automations overnight when the dashboard isn't open |
| Switching views on a kiosk after a set time | Complex multi-device sequences |
| Updating canvas variable values | Persistent state that survives browser refresh |
| Reacting to a button press with multiple canvas updates | Sending notifications to a phone |

---

## Opening the Flow Editor

Click the **⚡ (lightning bolt)** icon in the toolbar. The Flow Editor opens as a full-screen panel.

The editor shows a node graph canvas. Each flow is a connected chain of nodes.

---

## Flow Anatomy

Every flow is a sequence of three node types:

```
[Trigger] → [Condition (optional)] → [Action]
```

### Trigger Nodes

What starts a flow. Available triggers:

| Trigger | Description |
|---|---|
| **Entity State Change** | Fires when a HA entity's state changes (optionally: only when it becomes a specific value) |
| **Entity State Value** | Continuously watches an entity and fires when the value crosses a threshold |
| **Widget Event** | Fires when a widget interaction occurs (button pressed, slider moved, switch toggled) |
| **Time Schedule** | Fires at a fixed time or on a cron-like schedule |
| **Variable Change** | Fires when a canvas variable is set to a new value |
| **Manual** | Only fires when you click "Run" in the Flow Editor — useful for testing |

### Condition Nodes

Optional logic gates. If a condition is not met, the flow stops. Available conditions:

| Condition | Description |
|---|---|
| **Entity State** | Check if an entity is in a specific state |
| **Entity Attribute** | Check an entity attribute value |
| **Variable Comparison** | Compare a canvas variable to a value |
| **Time Window** | Allow flow to continue only within a time range (e.g. 08:00–22:00) |
| **AND / OR** | Combine multiple conditions |

### Action Nodes

What happens when the flow runs. Available actions:

| Action | Description |
|---|---|
| **Set Widget Property** | Change any property of any widget on the canvas (text, color, visibility, position…) |
| **Show / Hide Widget** | Toggle a widget's visibility |
| **Set Variable** | Set a canvas variable to a static value or the result of an expression |
| **Call HA Service** | Issue a service call to Home Assistant (e.g. turn on a light) |
| **Switch View** | Navigate to a different canvas view |
| **Delay** | Wait a number of milliseconds before the next action |
| **Run Flow** | Trigger another flow by name |

---

## Building Your First Flow

### Example: Show a warning banner when the front door is open

1. Open the Flow Editor (⚡ toolbar button)
2. Click **+ New Flow** — give it the name `Door Warning`
3. **Add a Trigger node**: choose **Entity State Change**, set Entity to `binary_sensor.front_door`, set "to state" to `on`
4. **Add an Action node**: choose **Show / Hide Widget**, select your warning banner widget, set to **Show**
5. Connect the Trigger output to the Action input (drag from the dot on the right of Trigger to the dot on the left of Action)
6. **Add a second flow** for the reverse: trigger on `off`, action to **Hide** that widget
7. Click **Save** — the flow is now active

### Example: Wire a Slider to update a Text widget

1. Create a new flow: `Slider Display Sync`
2. **Trigger**: Widget Event → select your Slider widget → event: `value_change`
3. **Action**: Set Widget Property → select your Text widget → property: `text` → value: `{{trigger.value}}`
4. Connect and save

The Text widget will now update live as the slider moves.

---

## Using Template Expressions in Actions

Action values support a simple expression syntax using `{{ }}`:

| Expression | What it returns |
|---|---|
| `{{trigger.value}}` | The value that came from the trigger (entity state, slider value, etc.) |
| `{{trigger.entity_id}}` | The entity ID from the trigger |
| `{{variables.my_var}}` | The current value of a canvas variable named `my_var` |
| `{{entity('sensor.temp').state}}` | The current state of any entity |

---

## Managing Flows

In the Flow Editor:

- **Enable / Disable**: Toggle the switch on any flow to pause it without deleting it
- **Rename**: Click the flow name
- **Delete**: Click the trash icon
- **Duplicate**: Click the copy icon
- **Test / Run manually**: Click the ▶ Run button — useful for testing Action nodes

Flows are saved as part of your canvas view configuration and exported/imported with the view.

---

## Flow Execution Model

- Flows run in the browser — they are active only while the Canvas UI panel is open
- Flows run sequentially within a flow; multiple different flows can run concurrently
- A Delay node yields execution so other flows can run during the wait
- Flows have no persistent storage — if the page reloads, in-memory effects are lost (use HA entities or the HA automation system for persistence)

---

## Tips & Best Practices

- Keep flows focused on one clear purpose — one flow per behavior is easier to debug
- Use **Manual** trigger during development to test your actions without waiting for real entity changes
- Use **Variables** (see [Variable System](Variable-System)) to share state between multiple flows without polluting HA entities
- For anything that must survive a page refresh or run while the dashboard is closed, use HA Automations instead
