# CLAUDE.md — AoACalc

## Project Overview

AoACalc is a golf-themed Streamlit web application that predicts a golfer's **Angle of Attack (AoA)** from launch monitor metrics. It uses a pre-trained scikit-learn model serialized with `skops`.

**Inputs:** Ball Speed (mph), Launch Angle (°), Spin Rate (rpm)  
**Output:** Predicted Angle of Attack (degrees)

---

## Repository Structure

```
AoACalc/
├── aoa_streamlit_golf_themed.py   # Main app — all UI and prediction logic
├── aoa_model.skops                # Pre-trained ML model (skops format, ~2.4 MB)
├── requirements.txt               # Python dependencies
├── render.yaml                    # Render.com deployment config
├── startup.sh                     # Entrypoint called by Render
├── favicon.ico                    # Browser tab icon
├── public/
│   └── apple-touch-icon.png       # iOS home-screen icon
└── .streamlit/
    └── config.toml                # Streamlit theme + server settings
```

---

## Running the App

```bash
pip install -r requirements.txt
streamlit run aoa_streamlit_golf_themed.py
```

The app runs on `http://localhost:8501` by default.

### Dev Container (GitHub Codespaces / VS Code)

The `.devcontainer/devcontainer.json` configures a Python 3.11 Bullseye image. On attach it automatically installs `requirements.txt` and launches the Streamlit server with CORS and XSRF protection disabled (dev only). Port 8501 is forwarded and opened as a preview.

---

## Dependencies

| Package | Purpose |
|---|---|
| `streamlit` | Web UI framework |
| `pandas` | DataFrame construction for model input |
| `scikit-learn` | Required at runtime to deserialize the skops model |
| `skops` | Safe ML model serialization/deserialization |

No pinned versions — always resolves to latest compatible releases.

---

## ML Model

- **File:** `aoa_model.skops`
- **Loaded with:** `skops.io.load("aoa_model.skops")`
- **Input schema:** DataFrame with columns `["BallSpeed", "LaunchAngle", "SpinRate"]`
- **Output:** Single float (degrees)
- The model file is binary and committed directly to the repo (no Git LFS). Do not regenerate or replace it without revalidating predictions across the full input range.

---

## Streamlit Theme

Defined in `.streamlit/config.toml`:

- **Primary color:** `#009e60` (golf green)
- **Background:** `#eafbea`
- **Text:** `#033500`
- **Toolbar:** minimal; sidebar navigation hidden
- **Server:** headless mode enabled (required for deployment)

---

## Deployment

The app is deployed on **Render.com** (free tier, Python web service).

| Setting | Value |
|---|---|
| Build command | `pip install -r requirements.txt` |
| Start command | `bash startup.sh` |
| `startup.sh` | `streamlit run aoa_streamlit_golf_themed.py` |

The `render.yaml` file fully specifies the service — no environment variables are required.

### Alternative: Streamlit Community Cloud

1. Push repo to GitHub
2. Connect at [streamlit.io/cloud](https://streamlit.io/cloud)
3. Set main file to `aoa_streamlit_golf_themed.py`

---

## Key Conventions

- **Single-file app:** All logic lives in `aoa_streamlit_golf_themed.py`. Do not split into modules unless the file grows substantially.
- **Dual input pattern:** Every parameter has both a slider and a `number_input` with a unique `key`. The `number_input` overrides the slider value — preserve this UX pattern when adding new inputs.
- **Input ranges:**
  - Ball Speed: 150–200 mph
  - Launch Angle: 2.0–18.0°, step 0.1
  - Spin Rate: 1500–3600 rpm
- **Static assets:** Place static files in `public/`. The `apple-touch-icon.png` is served from there. Inject custom `<link>` tags via `streamlit.components.v1.html(..., height=0)`.
- **Golf theme:** Maintain the golf aesthetic (green palette, golf emojis, background image). The background image is loaded from an external Wikipedia URL.

---

## What to Avoid

- Do not alter `aoa_model.skops` — it is the trained artifact and there is no training script in the repo.
- Do not add unnecessary dependencies; the requirements file is intentionally minimal.
- Do not enable `server.enableCORS = false` or `enableXsrfProtection = false` in `.streamlit/config.toml`; those flags are only used in the dev container launch command.
- Do not add authentication or secrets — this is a public, stateless app with no user data.
