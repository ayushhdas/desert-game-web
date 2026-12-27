# Desert Ridge — mobile Three.js desert scene

Live: https://ayushhdas.github.io/desert-game-web/

Three.js **0.188.0** (exact pin, local files: `three.module.js` + `three.core.js`, plus vendored
addons from the same release). ACES Filmic tone mapping, sRGB output, soft shadows.
Touch-drag to look around, **SCOPE** button to zoom. On-screen FPS counter and Low/High
quality toggle (shadow resolution, rock count, truck LOD).

## Assets & licenses

All third-party assets are CC0 or MIT (commercial use allowed, no attribution required).

| Asset | Source | License | Notes |
|---|---|---|---|
| Armored truck (`assets/truck_armored.glb`) | **Quaternius** — "Truck Armored" vehicle model, via Poly Pizza (https://poly.pizza/m/VvX8nmoCN5), mirrored on the Cinevva CDN | **CC0 1.0 / Public Domain** | 16,134 tris as authored. Decimated at load (meshoptimizer via Three.js `SimplifyModifier`, vertex-clustering fallback): **High 14,498 tris**, **Low / distance-LOD 4,806 tris**. Distance LOD swaps at 30 m (`THREE.LOD`); Low quality forces the low version. |
| Rocks (4 variants) | Procedurally generated in `index.html` — seeded 3D FBM-displaced subdivided icospheres, welded + smooth-shaded | Original code, no third-party asset | Normal + detail maps also procedural (canvas noise → Sobel normal map). 1,280 tris each, smooth shading (no flat facets). |
| Sand diffuse + normal + ripple textures | Procedurally generated in `index.html` (tileable canvas value noise; ripples in the height field; Sobel-derived normal map) | Original code | No external texture files. |
| Three.js 0.188.0 (`three.module.js`, `three.core.js`) | https://threejs.org (npm `three@0.188.0`) | MIT | Pinned locally; not loaded from a CDN. |
| Three.js addons (`addons/loaders/GLTFLoader.js`, `addons/modifiers/SimplifyModifier.js`, `addons/utils/BufferGeometryUtils.js`, `addons/utils/SkeletonUtils.js`, `addons/libs/meshopt_simplifier.module.js`) | Same three@0.188.0 release | MIT (Three.js); meshoptimizer © Arseny Kapoulkine, MIT | Vendored so the page is fully self-contained. |
