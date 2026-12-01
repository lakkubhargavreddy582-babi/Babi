# CardioLab — 3D Heart Pump Simulation

An interactive, browser-based 3D educational model of the human heart.

## Run locally
Open `index.html` through a local static server (recommended) or host this folder on GitHub Pages. The app imports Three.js and OrbitControls from jsDelivr, so an internet connection is required.

For example:
```bash
python -m http.server 8000
```
Then visit `http://localhost:8000/heart-pump/`.

## Features
- Procedural 3D heart model with chambers, great vessels and stylised coronary vessels.
- Orbit, zoom and pan controls.
- Animated cardiac contraction and moving blood-flow particles.
- Adjustable heart rate (40–180 bpm) and stroke volume (40–120 mL).
- Live cardiac output and cardiac-cycle phase indicators.
- Responsive layout and reduced-motion support.

## Model notes
This is a simplified educational visualization, not a patient-specific anatomical model, haemodynamic simulator, ECG, diagnostic device or substitute for anatomy/physiology references. Cardiac output is calculated as heart rate × stroke volume. The geometry and phase timing are illustrative.

## Technology
- HTML, CSS and vanilla JavaScript
- Three.js 0.164.1
- Three.js OrbitControls
