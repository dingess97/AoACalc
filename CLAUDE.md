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
├── favicon.ico                    # Browser tab icon (not wired via st.set_page_config)
├── public/
│   └── apple-touch-icon.png       # iOS home-screen icon (~1 MB)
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
- The model is loaded at **module level** (line 21), not wrapped in `@st.cache_resource`. Streamlit re-executes the script on each user interaction, so adding `@st.cache_resource` would eliminate repeated disk reads if performance becomes a concern.
- The model file is binary and committed directly to the repo (no Git LFS). Do not regenerate or replace it without revalidating predictions across the full input range.

---

## App Structure and Import Order

The file has an intentional, non-standard import ordering:

1. `os`, `streamlit`, `streamlit.components.v1.html` are imported first.
2. `html(...)` is called immediately to inject iOS meta tags before any other Streamlit output.
3. `pandas` and `skops` are imported after — this ordering must be preserved so the `<link>` tags appear at the top of the page DOM.

Note: `import os` (line 1) is present but currently unused.

---

## Input Defaults and Ranges

| Parameter | Min | Max | Default | Step |
|---|---|---|---|---|
| Ball Speed (mph) | 150 | 200 | 165 | 1 |
| Launch Angle (°) | 2.0 | 18.0 | 14.0 | 0.1 |
| Spin Rate (rpm) | 1500 | 3600 | 1950 | 1 |

---

## Streamlit Theme

Defined in `.streamlit/config.toml`:

- **Primary color:** `#009e60` (golf green)
- **Background:** `#eafbea`
- **Secondary background:** `#ffffff`
- **Text:** `#033500`
- **Font:** sans serif
- **Toolbar:** minimal; sidebar navigation hidden
- **Server:** headless mode enabled (required for deployment)

The background image is injected via `st.markdown(..., unsafe_allow_html=True)` using a fixed Wikipedia URL:
`https://upload.wikimedia.org/wikipedia/commons/thumb/e/e7/Golf_course_view.jpg/1280px-Golf_course_view.jpg`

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
- **Dual input pattern:** Every parameter has both a slider and a `number_input` with a unique `key` (`"bs"`, `"la"`, `"sr"`). The `number_input` value overwrites the slider variable — preserve this pattern and key naming when adding new inputs.
- **No `st.set_page_config()`:** The app does not call `st.set_page_config()`, so there is no programmatic page title or favicon registration. `favicon.ico` is present in the root but served only by Streamlit's static file convention, not explicitly configured.
- **Static assets:** Place static files in `public/`. The `apple-touch-icon.png` is served from there. Inject custom `<link>` tags via `streamlit.components.v1.html(..., height=0)` at the very top of the script.
- **Golf theme:** Maintain the golf aesthetic (green palette, golf emojis, background image). The background image is an external Wikipedia URL — no local copy is stored.

---

## What to Avoid

- Do not alter `aoa_model.skops` — it is the trained artifact and there is no training script in the repo.
- Do not add unnecessary dependencies; the requirements file is intentionally minimal.
- Do not enable `server.enableCORS = false` or `enableXsrfProtection = false` in `.streamlit/config.toml`; those flags are only used in the dev container launch command.
- Do not add authentication or secrets — this is a public, stateless app with no user data.
- Do not move the `html(...)` call below the `pandas`/`skops` imports; the meta tag injection must happen before other Streamlit output.
- Do not rename the `public/` directory — Streamlit serves static files from that path by convention.
