# GENESIS Alpha 2

Alpha 1 remains on main and the original engine and Android branches. Alpha 2 engine: gaby401/EarthCraft genesis-alpha2; Android adapter: gaby401/artcraft-android genesis-alpha2.

## Implemented first slice (CI pending)
- Dedicated top and bottom mobile HUD; no mapping menus or modern political labels by default.
- Food, wood, construction, starvation, population and save defaults.
- Screen-space village drawings, NOT 3D models.

## Resource gates
- Planet Explorer: wgpu 29, license not located; reference only.
- GeorgeQLe/assets-3d-medieval: README declares CC0; confirm per-pack LICENSES before import.
- Holokat: MIT root license; check per-asset exceptions and attribution before import.
- gltf-rs/gltf: MIT OR Apache-2.0; test GLB decoding and wgpu upload separately.
- Rapier: Apache-2.0; local simulation only; test Android build.
- Kira: license and Android backend verification pending.
- Meshoptimizer: MIT; offline preprocessing first.
- God Sandbox: license not located; independent architecture only.
- Perfetto and Emulator Runner: Apache-2.0; verify device trace and emulator ABI support.

## Acceptance gates
1. CI core tests, desktop check, signed ARM64 APK.
2. Physical touch and lifecycle test, old-save migration, no modern map chrome, construction visible.
3. Add actual instanced 3D asset rendering and local terrain view; check individual asset licenses and include notices.
4. Add deterministic kingdom diplomacy and optional validated LLM commands. Offline simulation remains authoritative.
5. Profile frame times, memory and package size. Test targets are not measured outcomes.

Do not claim full Alpha 2 delivery until runtime validation. Preserve provider attribution; satellite imagery rights must be verified before public distribution.
