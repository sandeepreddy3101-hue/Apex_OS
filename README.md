# 🏗️ STRUX OS — AI Construction & 3D Digital Twin Studio

**STRUX OS** is an all-in-one, single-file web application for **architectural blueprint drafting**, **3D BIM visualization**, **construction material estimation (₹ INR)**, and **AI-powered engineering assistance**. It runs directly in any modern browser with zero build steps or external backend dependencies.

---

## ✨ Key Features

### 1. Minimal Rainy Dashboard (`Let's Construct Together`)
* **Dynamic Time-Based Greeting:** Automatically switches between *Good Morning 🌞*, *Good Afternoon 🌤️*, *Good Evening 🌇*, and *Good Night 🌙* based on the user's local time.
* **Animated Monsoon Scene:** Features a 3-layer diagonal rain engine, glowing vintage streetlamp with volumetric light cone, distant skyline with pulsing tower cranes, drifting bokeh lights, puddle ripples, and an interactive waving old man under an umbrella.

### 2. 3D BIM & Blueprint Studio (19 Pre-Built Plots)
* **Single Source of Truth:** Both the 2D CAD Blueprint and the 3D WebGL model are generated from the exact same coordinate specification (`BLUEPRINT_SPECS`).
* **3 Blueprint Modes:**
  * **3D Blueprint (Default):** Deep navy drafting backdrop with translucent cyan hologram meshes, crisp white/cyan wireframe edges (`EdgesGeometry`), CAD ground grid, and corner datum poles (full 360° orbit).
  * **2D CAD Plan:** Pure top-down architectural drafting sheet with setbacks, exact `FT` dimension arrows, North arrow (`▲ N`), scale bar, door swing arcs, columns, and zone labels (pan + wheel/pinch zoom).
  * **Split View:** 3D Wireframe Blueprint on the main canvas paired with a synced 2D CAD Plan PiP card.
* **Interactive 19-Plot Catalog:** Includes *Vidyalaya K-12 School*, *Andhra Institute of Technology*, *Bhogapuram International Airport* (with Jet Takeoff/Landing), *Sriharikota Launch Complex LC-39A* (Smoke → 3-2-1 → Liftoff sequence), *Visakhapatnam Central Junction*, *ACA-VDCA Cricket Stadium*, *Sovereign 3BHK Residence*, *Coastal Glass Villa*, *Hospital*, *Temple*, *Tech Tower*, *Mall*, *Warehouse*, and more.
* **Studio Controls:** Live 2D→3D build animation, X-Ray mode, Floor Cutaway slider, Exterior Material Swapper, Sun-Hour lighting, Walk Inside first-person camera, 3D Measure Tape, 360° Auto-Orbit, and HD PNG snapshots.

### 3. AI Copilot Chat (Dual-Tab Blueprint vs 3D Model)
* **Smart Intent Detection:**
  * Asking for a **blueprint / floor plan / 2D plan** returns an interactive **Dual-Tab Blueprint Card** (`3D Blueprint` & `2D CAD Plan`) with direct PNG download.
  * Asking for a **3D model** or specific building returns an animated **2D→3D Preview Card** and ₹ INR cost estimate.
* **Multi-Conversation History:** Saved locally in `localStorage` with quick switching and deletion.
* **Vertex AI Express Mode (`AQ.` Key):** Supports live streaming chat and image vision analysis directly from the browser.

### 4. Construction Materials Estimator & BOQ (₹ INR)
* Indian civil thumb-rule calculations for **Cement, Bricks, Concrete (RCC), Sand, Wood/Timber, Iron/TMT Steel, Aggregate (Jelly), and Finishing/Labour**.
* Editable market rates, finish grade presets (*Economy / Standard / Premium*), cost-share bar charts, and one-click **Sync to BOQ** with **CSV Export**.

### 5. Additional Built-In Tools
* **Architectural Image Generator:** Prompt-matched HD visuals via Gemini image models (when supported) or the local HD canvas engine.
* **Site Safety & Quality Inspector:** Upload site photos for PPE and quality audit overlays (supports live Gemini Vision).
* **Reports & DSIR:** Planned vs Actual S-Curve chart, Bill of Quantities table, and printable/downloadable Daily Site Inspection Report (`.md` / PDF).
* **Saved Builds Library:** Bookmark and reload custom plot dimensions and styles anytime.

---

## 🚀 Deployment (GitHub Pages)

1. Rename the downloaded HTML file (e.g., `STRUX_OS_index_5.html`) to **`index.html`**.
2. Upload **`index.html`** and this **`README.md`** to your GitHub repository.
3. Go to **Settings → Pages → Build and deployment**.
4. Select your branch (e.g., `main`) and folder (`/root`), then click **Save**.
5. Open the generated **`https://`** GitHub Pages URL.

> **Important:** While the visual UI and 3D Studio work offline, opening the app via **`https://`** (such as GitHub Pages) is recommended for live **`AQ.`** API calls to avoid browser `file://` CORS restrictions.

---

## 🔑 API Configuration

1. Click **Demo Mode** in the top navigation bar to open **API & Hosting Settings**.
2. Paste your **Vertex AI Express Mode** API key (starts with **`AQ.`**).
3. Click **Save & Test Connection** (auto-selects the best available Flash model).
4. Keys are stored strictly in your browser's `localStorage` and are never sent to any third party.

*Security Note: Never hardcode personal API keys inside a public repository.*

---

## 🛠️ Tech Stack

* **Core:** Vanilla HTML5, CSS3, ES6+ JavaScript (Zero build tools)
* **3D Engine:** Three.js (Multi-CDN auto-loader) + built-in zero-dependency **Isometric 2D→3D CAD Canvas** fallback
* **AI Integration:** Google Cloud Vertex AI Express Mode (`AQ.` keys)
* **Persistence:** Browser `localStorage`

---

## 📄 License

Created for architectural visualization, education, and project planning. Feel free to customize and extend for your projects.
