# Installation

## Requirements

- Home Assistant **2024.1 or later**
- HACS (recommended) *or* manual file copy access to your HA config directory
- A modern browser (Chrome, Firefox, Edge, Safari — all supported)

---

## Method 1 — Install via HACS (Recommended)

1. Open Home Assistant and go to **HACS** in the sidebar
2. Click **Integrations**
3. Click the **+ Explore & Download Repositories** button (bottom right)
4. Search for **Canvas UI**
5. Click **Canvas UI** in the results → click **Download**
6. When prompted, confirm the download and select the latest version
7. **Restart Home Assistant** (Developer Tools → Restart or Settings → System → Restart)

---

## Method 2 — Manual Installation

1. Download the latest release from the [GitHub Releases page](https://github.com/bushrangerlabs/canvas-ui/releases)
2. Extract the archive
3. Copy the `canvas_ui` folder into your HA `config/custom_components/` directory:
   ```
   config/
     custom_components/
       canvas_ui/         ← put it here
         __init__.py
         manifest.json
         frontend/
         ...
   ```
4. **Restart Home Assistant**

---

## First-Time Setup

After installation and restart:

1. Go to **Settings → Devices & Services → Add Integration**
2. Search for **Canvas UI** and click it
3. Complete the setup — no API keys required for basic use
4. Canvas UI will add a **Canvas UI** entry to your sidebar

> If the sidebar entry doesn't appear, clear your browser cache with a hard refresh (**Ctrl+Shift+R** / **Cmd+Shift+R**) and try again.

---

## Updating Canvas UI

### Via HACS (recommended)

1. HACS → Integrations → find **Canvas UI** → click **Update** (if shown) or open it → **Redownload**
2. After download completes, **restart Home Assistant**
3. Hard refresh your browser (**Ctrl+Shift+F5**)

### Manual update

Repeat the manual installation steps above, overwriting the existing `canvas_ui` folder, then restart HA.

---

## Uninstalling

1. HACS → Integrations → Canvas UI → click the 3-dot menu → **Remove**  
   *(or manually delete `config/custom_components/canvas_ui/`)*
2. Restart Home Assistant
3. Remove the integration: Settings → Devices & Services → Canvas UI → Delete

Your saved views and configuration are stored separately at `/config/www/canvas-ui/canvas-ui-config.json` — delete this file if you want a clean slate.

---

## Optional: AI Configuration

If you want to use the [AI View Generator](AI-View-Generator), you'll need to configure an AI backend. This is done entirely inside Canvas UI — no changes to `configuration.yaml` are needed. See [AI View Generator](AI-View-Generator) for details.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Canvas UI doesn't appear in sidebar | Hard refresh browser (Ctrl+Shift+F5), then check Settings → Dashboard |
| "Integration not found" in HACS | Make sure HACS is updated to the latest version |
| White screen after update | Hard refresh browser — old JS is cached |
| Panel loads but widgets are missing | Re-download via HACS and restart HA |
| Seeing a "connection" error banner | HA WebSocket connection failed — check HA is running and try refreshing |
