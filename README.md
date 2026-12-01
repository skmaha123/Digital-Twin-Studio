# TwinLab — Digital Twin Studio

Seven live digital twins (turbofan engine, robot arm, smart city, electric grid, smart factory, physical-AI balancing robot, artificial pancreas) plus a builder to create your own from engineering blocks, tables/JSON, or AI description. Parameter-sweep experiments and CSV export. AI building and 'Ask AI' work when opened inside Claude; everything else works standalone. The health twin is educational only, not for clinical use.

## Run
Open `index.html` in Chrome, Edge or Firefox (internet needed once for the Three.js library and fonts from CDN).
Or serve locally: `python -m http.server 8000` → http://localhost:8000

## Host on GitHub Pages
1. Create a repository and upload `index.html` and this README.
2. Settings → Pages → Deploy from a branch → `main` / root → Save.
3. Open the URL GitHub shows.

CSV/PNG exports download through the browser. Educational / research-planning simulation built with reduced-order models.
