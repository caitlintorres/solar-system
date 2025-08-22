# Solar System Model (Three.js)

This project is a simple **Solar System simulation** built with [Three.js](https://threejs.org/).  
It demonstrates key 3D concepts like groups, orbital motion, textures/colors, scaling, tilts, and lighting.

## 🚀 Features

- **Sun with glow** (procedural radial gradient sprite)
- **Planets with colors** (distinct colors for each planet)
- **Moons** (Earth has the Moon orbiting)
- **Rings** (Saturn and Uranus, with realistic tilts)
- **Axial Tilts** (each planet spins at its approximate tilt angle)
- **Axis Lines** (thin white poles to visualize tilt clearly)
- **Orbits** (ring guides for each planet)
- **Lighting**: ambient, hemisphere, and point light from the Sun
- **Stars**: random starfield background
- **Camera Controls**: orbit, zoom, pan with mouse

## 🎮 Controls

- **Left mouse drag** → orbit the camera
- **Right mouse drag** → pan the camera
- **Mouse wheel** → zoom in/out
- **Spacebar** → pause/unpause simulation
- **]** → increase simulation speed
- **[** → decrease simulation speed

## 📦 Setup

1. Clone or download this project.

2. Open `index.html` in a local server (recommended).  
   Example with Python:

   ```bash

   python -m http.server 8000

   ```

   Then visit [http://localhost:8000](http://localhost:8000).


## 📝 Notes

- This demo is **offline-only** (no external textures), so it works anywhere.
- Planet colors are simple materials, but you can extend with real textures.
- Distances and sizes are **not to scale**, but chosen for clarity.

## 🔧 Next Steps

- Add textures for realism (Earth map, Jupiter bands, etc.).
- Improve starfield (use a cube map or HDR background).
- Add labels for planets.
- Add more moons and dwarf planets.

---

Enjoy exploring the Solar System in 3D! 🌍🪐☀️
