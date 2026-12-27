# Desert Ridge — Convoy Run

Live: https://ayushhdas.github.io/desert-game-web/

A playable arcade driving game in the browser (Three.js 0.188.0, exact pin, local files).
Blast the armored truck through 8 checkpoint beacons across the dunes against the clock,
manage fuel by grabbing the red drums, and dodge the rocks. Medals for gold/silver/bronze
times; best time is saved on-device.

- **Drive:** WASD / arrow keys or the touch pedals (GAS / BRAKE / ◀ ▶). Space = handbrake.
- **Camera:** drag to orbit the chase cam; CAM button cycles NEAR/MID/FAR; C key.
- **Sound:** synthesized engine/checkpoint/pickup audio (WebAudio, no files); M or SOUND button.
- **Restart:** R key or RESET button. Low/High toggle: shadow resolution, rock count, truck LOD.
- Rendering: ACES Filmic tone mapping, sRGB output, soft shadows, gradient sky + horizon fog.

## Assets & licenses

All third-party assets are CC0 or MIT (commercial use allowed, no attribution required).

| Asset | Source | License | Notes |
|---|---|---|---|
| Armored truck (`assets/truck_armored.glb`) | **Quaternius** — "Truck Armored" vehicle model, via Poly Pizza (https://poly.pizza/m/VvX8nmoCN5), mirrored on the Cinevva CDN | **CC0 1.0 / Public Domain** | 16,134 tris as authored. Decimated at load (meshoptimizer via Three.js `SimplifyModifier`, vertex-clustering fallback): **High 14,498 tris**, **Low / distance-LOD 4,806 tris**. Distance LOD swaps at 30 m (`THREE.LOD`); Low quality forces the low version. Wheels spin and front wheels steer. |
| Fuel drums (`assets/props/barrel.glb`) | **Quaternius** — barrel from the zombie-apocalypse vehicle/prop kit, via Cinevva CDN | **CC0 1.0 / Public Domain** | 882 tris, embedded texture. Used as collectible fuel pickups + start-pad dressing. |
| Cacti + scrub bush (`assets/props/kenney/cactus_tall.glb`, `cactus_short.glb`, `plant_bushSmall.glb`) | **Kenney** — Nature Kit (https://kenney.nl/assets/nature-kit) | **CC0 1.0 / Public Domain** | Scattered desert dressing; vertex-colored, no texture files needed. |
| Start gantry + barriers (`assets/props/kenney/overhead.glb`, `barrierRed.glb`) | **Kenney** — Racing Kit (https://kenney.nl/assets/racing-kit) | **CC0 1.0 / Public Domain** | Start-line arch and marker blocks. |
| Rocks (4 variants) | Procedurally generated in `index.html` — seeded 3D FBM-displaced subdivided icospheres, welded + smooth-shaded | Original code, no third-party asset | Normal + detail maps also procedural (canvas noise → Sobel normal map). Rocks are placed beside the racing line as hazards, with driving collisions. |
| Sand diffuse + normal + ripple textures | Procedurally generated in `index.html` (tileable canvas value noise; ripples in the height field; Sobel-derived normal map) | Original code | No external texture files. |
| Dust particles, engine/checkpoint/pickup audio | Procedurally generated (canvas sprite; WebAudio oscillators/noise) | Original code | No audio files. |
| Three.js 0.188.0 (`three.module.js`, `three.core.js`) | https://threejs.org (npm `three@0.188.0`) | MIT | Pinned locally; not loaded from a CDN. |
| Three.js addons (`addons/loaders/GLTFLoader.js`, `addons/modifiers/SimplifyModifier.js`, `addons/utils/BufferGeometryUtils.js`, `addons/utils/SkeletonUtils.js`, `addons/libs/meshopt_simplifier.module.js`) | Same three@0.188.0 release | MIT (Three.js); meshoptimizer © Arseny Kapoulkine, MIT | Vendored so the page is fully self-contained. |

## Game systems

- Arcade vehicle physics on the dune heightfield (slope gravity, drag, handbrake turns,
  terrain-following pitch/roll, spinning/steering wheels).
- 8-checkpoint time trial with countdown start, medal thresholds, persistent best time.
- Fuel management: distance/throttle-based drain; 6 red drums on/near the course refill 42%.
- Rock collisions (speed loss + camera shake + dust burst + thud), soft world boundary.
- Chase camera with drag-orbit + speed FOV kick, GPS-style rotating minimap,
  navigation arrow with distance to the next checkpoint.
- Debug hooks for automated tests: `window.__game` (`getState`, `debugStart`,
  `debugInput`, `debugStep`, `debugRender`, `getRenderStats`, `getTruckInfo`).
