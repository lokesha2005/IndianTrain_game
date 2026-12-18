# Indian Railways – 3D Train Simulator
## Run
    npm install
    npm start        # http://localhost:3000  (PORT env var supported)
Open in two browser tabs/devices, choose Online Multiplayer, create a room in one and enter its code in the other.
## Notes
- All models are procedural Three.js geometry; sounds are synthesized with Web Audio (no asset files needed). `assets/` is empty by design.
- Server validates reported speed/position per train and sends corrections; players run on separate parallel tracks (max 4 per room).
- Route distances are scaled (2.5 km between stations), not real-world distances.
