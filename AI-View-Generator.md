# AI View Generator

Canvas UI includes a built-in AI assistant that can generate complete dashboards from a natural language description. Describe what you want, and the AI produces a full widget layout with positions, sizes, colors, and entity bindings.

---

## Supported AI Backends

Canvas UI works with several AI providers. All configuration is done inside Canvas UI — no changes to `configuration.yaml` are needed.

| Backend | Description | Cost |
|---|---|---|
| **GitHub Copilot Proxy** | Use your existing GitHub Copilot subscription via a self-hosted proxy | GitHub Copilot subscription required |
| **Open WebUI** | Connect to a running Open WebUI instance on your network | Free (self-hosted) |
| **Ollama** | Connect to a local Ollama instance (LLaMA, Mistral, etc.) | Free (local GPU/CPU) |
| **Groq** | Groq's cloud API — very fast inference | Free tier available |
| **OpenAI** | OpenAI API (GPT-4, GPT-4o, etc.) | Pay per use |

---

## Initial Setup

1. Open **Canvas UI** in your HA sidebar
2. Click **⚙️ Settings** in the toolbar → select **AI Settings**
3. Choose your AI backend from the dropdown
4. Enter the required connection details for your chosen backend:

### GitHub Copilot Proxy
- **Endpoint URL**: URL of your running [copilot-proxy](https://github.com/nicholasgasior/copilot-proxy) instance
- **Token**: Your GitHub Copilot token (handled by the proxy)

### Open WebUI
- **Base URL**: e.g. `http://192.168.1.100:3000`
- **Model**: The model name as shown in Open WebUI (e.g. `llama3.1:8b`)
- **API Key**: If you have authentication enabled in Open WebUI

### Ollama
- **Base URL**: e.g. `http://192.168.1.100:11434`
- **Model**: e.g. `llama3.1`, `mistral`, `codellama`

### Groq
- **API Key**: Your Groq API key from [console.groq.com](https://console.groq.com)
- **Model**: e.g. `llama-3.3-70b-versatile`, `mixtral-8x7b-32768`

### OpenAI
- **API Key**: Your OpenAI API key
- **Model**: e.g. `gpt-4o`, `gpt-4-turbo`

5. Click **Test Connection** to verify the setup
6. Click **Save**

---

## Generating a View

1. Click the **🤖 AI** button in the toolbar to open the AI chat panel
2. Select a model from the dropdown at the top of the panel
3. *(Optional)* Add context to help the AI (see below)
4. Type your prompt in the message box and press **Enter** or click **Send**
5. The AI processes your prompt through a multi-stage self-validating pipeline
6. After each validation pass you can **Accept** the result or let it keep refining
7. Clicking **Accept** places all generated widgets onto the canvas immediately

---

### Adding Entities

Click the **Entities** button (list icon) to the left of the message box. An entity picker dialog opens where you can search and select any entities from your Home Assistant instance. The selected entities — including their friendly names, domains, current states, and attributes — are automatically included in the AI prompt as structured context, so the AI knows exactly what data it is working with without you having to type entity IDs manually.

---

### Referencing Selected Widgets

If you want the AI to modify or work with specific widgets that already exist on your canvas, select those widgets first (click to select one, hold **Shift** or drag to select multiple). Then open the AI tab — the **widget list button** (list icon with a red badge showing the count) next to the message box becomes active. Click it to append the names of your selected widgets as text into the message box. You can then type your instruction around them, e.g.:

> *"Resize the 'Temperature Gauge' and 'Humidity Gauge' to be the same height and align them to the top"*

---

### Attaching an Image Reference

Click the **paperclip (attach) button** to the right of the message box to upload an image. Use this to give the AI a visual reference — for example:

- Take a screenshot of an existing dashboard you want to recreate
- Attach a mockup or sketch of a layout you designed
- Use a photo of a physical panel you want to digitise

The image is sent alongside your text prompt. The AI will use it as a layout and style reference when generating the view. The attach button turns green when an image is loaded; click the **×** on the preview thumbnail to remove it before sending.

> **Note:** Image understanding requires a multimodal model (e.g. GPT-4o, LLaMA 3.2 Vision, or a vision-capable Ollama model). Text-only models will ignore the image.

---

### Example prompts

```
Create a bathroom control panel with:
- Brightness slider for light.bathroom_light
- Temperature display for sensor.bathroom_humidity
- Fan switch for switch.bathroom_fan
Use a dark blue theme with rounded corners.
```

```
Create a security overview showing all door and window binary sensors.
List them in a column on the left, with a large icon on the right 
that shows a lock or unlock based on whether everything is secure.
```

```
Build a media control panel for media_player.living_room_tv.
Include play/pause, volume slider, and source selector.
Jarvis from Iron Man theme.
```

---

## Tips for Better Results

- **Name your entities explicitly**: `sensor.kitchen_temperature` is better than "kitchen temp"
- **Describe layout**: "three columns", "centered large gauge", "stacked vertically on the left"
- **Specify sizes**: "a large 400px wide gauge" gives the AI something to work with
- **Mention the theme**: "dark", "light", "neon blue and black", "minimalist white"
- **Iterate**: Accept the result, then select individual widgets and adjust them in the Inspector — AI gives you an 80% start, you refine the last 20%

---

## What the AI Can and Cannot Do

### The AI can:
- Place and size widgets on the canvas
- Configure widget properties (colors, fonts, labels, display modes)
- Set entity IDs for widgets
- Create a cohesive layout from a description

### The AI cannot:
- Access your actual HA entity list (provide entity IDs in your prompt)
- Create flows or automations
- Upload files or configure integrations
- Guarantee pixel-perfect layouts — some manual adjustment is always expected

---

## Privacy Note

Your prompt text and the generated canvas configuration JSON are sent to the AI backend you configured. Canvas UI does **not** send your HA credentials, entity states/history, or any other HA data to AI providers.
