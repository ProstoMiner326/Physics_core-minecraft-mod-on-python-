# ⚙️ Physics Core — v0.1.0 Alpha

> *"Physics_core has been installed! Heating the core, killing unrealisticment and computing the Joules."*

**Physics Core** is an experimental, sandbox-safe physics and conservation engine for Minecraft (built for **Python MOD**, API v1).

Instead of treating falling blocks as simple visual entities, **Physics Core** runs an isolated physical solver (`PhysicsCore`) in metric units (**metric tons** and **kilojoules**) and projects its verdicts onto the voxel world (`WorldEngine`).

---

## 🏗️ Architecture: Law → World

1. **`PhysicsCore` & `EnergyModule` (The Solver):**
   * Engine-agnostic physics core operating in metric units ($1\text{ m}^3\text{ stone} \approx 2.7\text{ t}$, energy in **kJ**).
   * Tracks potential energy ($E_p$), kinetic energy ($E_k$), internal thermal energy ($U$), heat diffusion between adjacent chunks, and chunk mass balances.
2. **`WorldEngine` & `AntiDupeGuard` (The Bridge):**
   * Reads terrain boundaries, runs bounded BFS connectivity checks, projects moving matter onto the grid, and protects containers, redstone components, and multi-block structures from duplication or erasure.

---

## ⚙️ Implemented Mechanics (v0.1.0 Alpha)

### 1. Classical Mechanics (Newton's II & III Laws)
* **Mass & Inertia ($\mathbf{a} = \sum\mathbf{F} / m$):** Supported materials have individual densities (leaves `0.15 t`, planks `0.65 t`, dirt `1.5 t`, sand `1.6 t`, stone `2.7 t`, iron `7.87 t`, gold `19.32 t`) and linear air drag (`0.05`).
* **Mutual Impulses ($\mathbf{F}_{12} = -\mathbf{F}_{21}$):** Active bodies collide in mid-air using spatial grid hashing, exchanging equal and opposite impulses inversely proportional to mass.
* **Elastic Rebounds:** Materials have individual restitution coefficients—slime blocks bounce (`0.85`), planks rebound (`0.45`), while sand (`0.08`) and gravel (`0.10`) absorb impact.

### 2. Surface Penetration & Structural Collapses
* **Impact Penetration:** Terrain blocks have structural yield thresholds in **kJ** (leaves `6 kJ`, glass `8 kJ`, ice `10 kJ`, sand `12 kJ`, dirt/grass `16 kJ`, stone `55 kJ`, deepslate `75 kJ`, obsidian `500 kJ`; bedrock is indestructible). Impacts exceeding this threshold punch through the block, spend energy fracturing it, and continue falling. Impacts above `85 kJ` also break weak horizontal neighbors.
* **Cluster & Overhang Detection:** Breaking a support triggers a bounded BFS scan (`MAX_BFS = 96`, `MAX_TREE_BFS = 220`) to detach floating trees and unsupported cave overhangs (up to 24 blocks without a 3-block vertical pillar).
* **Background Instability Inspector:** Every second (`20 ticks`), one active chunk is checked for unsupported blocks with no vertical or lateral pillars, collapsing them automatically.

### 3. Conservation Laws & Environmental Effects
* **Energy Conservation ($E_p + E_k + U = \text{const}$):** Potential energy ($mgh$ relative to `Y = -64`) converts into kinetic energy during a fall. Air drag, inelastic collisions, and rock fractures convert lost mechanical energy into the chunk's internal thermal energy ($U$), which slowly diffuses to neighboring chunks (`diff_rate = 0.04`) and cools down (`0.9985` per tick).
* **Seismic Energy Surges:** If a chunk's internal energy exceeds `450.0 kJ`, it discharges 35% of $U$—applying a radial shockwave force to entities within 12 blocks and fracturing weak rock in a `3×2×3` epicenter.
* **Chunk Mass Conservation & 4-Probe Cave Surveying:** On first inspection, 4 virtual probes at `(3,3)`, `(12,3)`, `(3,12)`, and `(12,12)` sample surface height and underground air voids down to `Y = -64` to compute baseline chunk mass:
  $$M_0 = 16 \times 16 \times (H_{\text{avg}} - Y_{\text{min}} - 3) \times K_{\text{eff}} \times 2.55$$
  where $K_{\text{eff}}$ is the biome factor adjusted by detected cave air voids.
* **Chunk Desertification:** Chunks with mass deficit (`> 0.8%`) or elevated internal energy (`U > 180 kJ`) gradually degrade (`grass_block` $\rightarrow$ `dirt` $\rightarrow$ `sand`) and shed surface foliage.

### 4. Anti-Dupe & World Protection (`AntiDupeGuard`)
* **Protected Blocks:** Containers (`chest`, `barrel`, `furnace`, `shulker_box`, `hopper`), pistons, redstone components, rails, portals, beds, doors, signs, and two-block plants cannot be detached or overwritten.
* **Safe Pass-Through:** Falling blocks can only pass through safe non-solid media (`air`, `water`, `lava`, `fire`, `short_grass`, `snow`, `vine`).
* **Cooldowns & Active Voxel Tracking:** Broken block coordinates are locked for `40 ticks` (2 seconds) to prevent multi-tick break triggers, and active voxel coordinates are tracked during flight.

---

## 🎮 In-Game Usage

* **Break Blocks:** Deducts block mass from the chunk and triggers structural collapse checks.
* **Right-Click (`Use`) Any Block:** Scans adjacent cells for newly placed blocks to update chunk mass and displays live telemetry in the actionbar:
  `[biome] STATUS | M = current / base (т) | E = total (кДж)`

---

## 📦 Installation & Sandbox Compatibility

1. Requires **Minecraft 1.21.1+** with **Python MOD** (`api_version: 1`).
2. Compatible with `Permissions: none — fully sandboxed` (uses only `collections`, `math`, `random`, and `pythonmod`).
3. Package `pymod.json` and `src/main.py` into `physics_core.pymod` and place it inside `.minecraft/pymods/`.

---

## 📝 Notes & Limitations

* **Language:** The author is Russian; in-game actionbar telemetry (`Падает`, `ШАТКИЙ`, `ВСПЛЕСК`, `кДж`, `т`) and code comments are in Russian.
* **Alpha Status:** Block placement mass tracking relies on `@events.block_use` (since `Python MOD` API v1 lacks a dedicated `block_place` event). BFS scans are capped to preserve server TPS.
