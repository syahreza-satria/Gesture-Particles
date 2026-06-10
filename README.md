# 🌌 Ultimate Gesture Particles

An interactive, real-time WebGL particle experience that morphs 3D shapes dynamically based on hand gestures captured by your webcam. Powered by **Three.js** for high-performance 3D rendering and **Google MediaPipe** for on-device AI hand tracking.

---

## 🚀 Live Demo & How it Works

The application accesses your webcam stream locally to analyze hand movements and finger extensions. As your hand changes gestures, the particle system triggers a shockwave explosion and morphs the particles into the corresponding 3D geometry in real-time. The position of the hand also affects the positioning and tilt of the active 3D shape, offering a tactile, physics-based interaction.

### 🎮 Gesture Library

| Gesture | Icon | Target Shape | Color | UI Display Name |
| :--- | :---: | :--- | :--- | :--- |
| **No Hand / Idle** | 🌌 | Galaxy | Purple (`#8800ff`) | `GALAXY` |
| **V-Sign** (`✌️`) | ✌️ | 2D Text Shape | Pink (`#ff00cc`) | `BALIKAN YUK` |
| **Index Pointer** (`☝️`) | ☝️ | Heart | Red (`#ff0000`) | `HEART` |
| **Fist** (`✊`) | ✊ | Cube | Orange (`#ff8800`) | `CUBE` |
| **Open Palm** (`✋`) | ✋ | Sphere | Cyan (`#00ffff`) | `SPHERE` |
| **Rock-on / Horns** (`🤘`) | 🤘 | Parametric Star | Yellow (`#ffff00`) | `ROCK STAR` |
| **OK Sign** (`👌`) | 👌 | Torus (Donut) | Green (`#00ff88`) | `PORTAL` |
| **Shaka Sign** (`🤙`) | 🤙 | Double-Helix DNA | Blue (`#0088ff`) | `DNA` |
| **Thumbs Up** (`👍`) | 👍 | Diamond | White (`#ffffff`) | `DIAMOND` |

---

## 🛠️ Technology Stack

- **Core Structure:** HTML5 Canvas, Vanilla ES Modules
- **Graphics Engine:** [Three.js (r136)](https://threejs.org/) (WebGL rendering, BufferGeometry, Points material, Additive blending, Fog effects)
- **Machine Learning:** [Google MediaPipe Tasks Vision (v0.10.0)](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) (Hand Landmarker Model running with GPU delegate)
- **Styling:** CSS Custom Properties, Glassmorphism panels, CSS backdrop filters, and responsive design.

---

## ⚡ Setup & Installation

Since the project uses pure ES modules and accesses the webcam (which requires a secure context like `localhost` or `https`), you should run it using a local development server.

### 1. Pre-requisites
Make sure you have Node.js installed to run a local dev server (e.g., `npx http-server` or Vite).

### 2. Launching Locally
Open your terminal in the project directory and run one of the following commands:

**Using Vite (Recommended):**
```bash
npx -y create-vite-app@latest . --template vanilla
# Or simply run a local static server:
npx -y http-server .
```

Alternatively, if you already have Python installed, you can run:
```bash
python -m http.server 8000
```

Open your browser and navigate to the local URL (usually `http://localhost:8080` or `http://localhost:8000`). Grant webcam access when prompted, and start experimenting with hand gestures!

---

## 🧠 Architectural & Implementation Details

### 1. Hand Detection Pipeline
The application uses MediaPipe's `HandLandmarker` running at camera framerates:
- **Landmark Extraction:** Extracts 21 3D hand coordinates.
- **Gesture Classification:** Custom heuristics check the relative positions of finger tips (e.g., tip $Y$ position vs knuckle $Y$ position to determine if a finger is extended) and distances between tips (e.g., Thumb-to-Index distance for `pinch`).
- **Debouncing:** A stability counter ensures a gesture must be active for at least 5 consecutive frames before triggering a shape change, avoiding rapid flickering.

### 2. Particle Morphing & Animation Loop
- **Buffer Attributes:** The Three.js particle system uses `BufferGeometry` with `12,000` particles. Position and color attributes are updated dynamically in the render loop.
- **Vector Interpolation (Lerp):** When the target shape changes, the particles do not snap instantly. Instead, they interpolate using linear interpolation (`lerp`) toward their new target coordinates:
  $$\vec{p}_{current} = \vec{p}_{current} + (\vec{p}_{target} - \vec{p}_{current}) \times \text{speed}$$
- **Dynamic Math/Physics Modifiers:**
  - **Heart:** Pulsates using a powered sine wave over elapsed time.
  - **Torus:** Adds a radar ring ripple effect by applying a sine wave to the Z-axis based on particle distance from center.
  - **DNA:** Twists the double-helix strand over time.
  - **Shockwave:** When transitioning shapes, a decay factor adds random noise offsets to disperse particles, creating an explosion effect before they settle into the new shape.
