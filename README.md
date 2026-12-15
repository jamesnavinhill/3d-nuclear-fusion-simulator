# ⚛️ 3D Nuclear Fusion Simulator

🌐 **Language:** **English** | [Bahasa Indonesia](README.id.md)

![Three.js](https://img.shields.io/badge/Three.js-v0.170.0-0a84ff?style=flat-square&logo=threedotjs&logoColor=white)
![WebGL2](https://img.shields.io/badge/WebGL2-MSAA_%2B_SMAA_%2B_IBL-38bdf8?style=flat-square)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-Graphite_Pro_HUD-0ea5e9?style=flat-square&logo=tailwindcss&logoColor=white)
![Bilingual](https://img.shields.io/badge/Language-EN%20%2F%20ID-10b981?style=flat-square)
![Single File](https://img.shields.io/badge/Build-Single--file_HTML-f59e0b?style=flat-square)

![Tokamak](assets/tokamak.png)
*Tokamak (`ITER`, `SPARC`, `JET`, `ST-E1`) — 3D D-shaped torus, field lines & 240° cutaway*

![Stellarator](assets/stellarator.png)
*Stellarator (`W7-X`, `HELIAS 5-B`) — 5-period plasma & 50 non-planar coils*

![NIF ICF](assets/nif_icf.png)
*NIF Laser ICF (`N221204`, `Hybrid-E`, `IFE DPSSL`) — Hohlraum, capsule & 5-stage energy cascade*

![FRC Aneutronic](assets/aneutronic.png)
*FRC Aneutronic (`D-³He`, `p-¹¹B`) — Dual plasmoid merger, NBI injectors & direct energy conversion*

An interactive WebGL (**Three.js**) nuclear fusion simulator that visualizes four fusion reactor architectures in 3D alongside real-time 0D plasma physics: **Tokamak**, **Stellarator**, **NIF Inertial Confinement (ICF)**, and **Aneutronic FRC**. Switch between modules, tweak plasma parameters with sliders, and watch telemetry (Q, power balance, stability limits) update live. Fully bilingual (**English / Indonesian**), with a neutral **Graphite Pro** HUD that is responsive on desktop and mobile.

🔗 **Live Demo:** https://kenzohikari.github.io/3d-nuclear-fusion-simulator/

> [!TIP]
> Press **`1`–`4`** to switch reactors, **`C`** for the 240° cutaway, **`Z`** for 3D Focus mode (hide the HUD), and **`?`** to open the shortcuts guide.

---

## 🔬 Four Reactor Modules

| # | Module | Presets | Physics highlights |
| :-: | :--- | :--- | :--- |
| `1` | **Tokamak** | `ITER (Baseline Q=10)`, `SPARC (Compact HTS)`, `JET (0D Thermal — No Beam-Target)`, `ST-E1 (Spherical)` | Greenwald density limit, Troyon β<sub>N</sub> limit, safety factor `q95`, RK4 time-stepping loop, D-shaped torus, field lines & R₀/a dimension guides |
| `2` | **Stellarator** | `W7-X Standard`, `W7-X High-Ripple (Non-QI, Hypothetical)`, `HELIAS 5-B (D-T concept)` | 50 non-planar coils, Sudo radiative density limit, Poincaré sections, field-line tracing |
| `3` | **NIF ICF** | `NIF N221204 (Dec 2022 ignition)`, `NIF Hybrid-E (Feb 2024 • 5.2 MJ)`, `IFE power-plant concept (DPSSL)` | Implosion time scrubber (`timeNs`), hohlraum & capsule geometry, target & engineering gain |
| `4` | **FRC Aneutronic** | `D-³He Pulsed`, `p-¹¹B Hot-Ion (EDC + Thermal)`, `p-¹¹B Thermal (Bremsstrahlung Limit)` | Two-plasmoid injection & merging animation (play/pause + scrubber), self-consistent T<sub>e</sub>, Bremsstrahlung losses, **Venetian-Blind EDC** direct energy conversion + thermal cycle, `Net Total` vs `Net Direct-Only` balance, 3D NBI injector units with flanged beam ducts and floor-standing supports |

---

## ✨ Key Features

* **🏭 Facility Environment:** Room modes **Off / Dark Lab / Cleanroom** with engineer-scale human figures, safety railings and an overhead crane; **`Cutaway 240°`** vessel view; **False Color** vs **Optical** spectrum; smooth camera transitions.
* **🖥️ Rendering:** WebGL2 with **MSAA + SMAA** anti-aliasing, `RoomEnvironment` image-based lighting, bloom and output pass, with an adaptive anti-aliasing telemetry badge.
* **🎛️ Graphite Pro UI:** Neutral charcoal glass panels, contextual bottom dock, mobile bottom sheet (Telemetry / Controls / View tabs), compact segmented reactor switch on small screens.
* **📊 Comparison & Reference:** Cross-reactor comparison matrix modal and a scientific reference modal describing the equations and the limits of the 0D model.
* **🌐 Bilingual (`ID / EN`):** Instant language switch (`L`), persisted automatically.
* **💾 Persistence:** Preferences auto-saved to `localStorage`; **Save State** stores the session and camera position in **IndexedDB** and restores it on the next visit.
* **⚡ Idle Render Pause:** Pausing (`Space`) stops the WebGL render loop so the GPU stays near-idle.

---

## 🎮 Keyboard Shortcuts

| Key | Action |
| :--- | :--- |
| `F` | Toggle browser fullscreen |
| `Space` | Pause / resume simulator |
| `Z` | 3D Focus mode (hide / show HUD) |
| `R` | Reset camera to default framing |
| `1` – `4` | Switch module (Tokamak, Stellarator, NIF, FRC) |
| `C` | Toggle 240° vessel cutaway |
| `M` | Cycle room mode (Off → Dark Lab → Cleanroom) |
| `V` | Toggle spectrum (False Color ↔ Optical / X-Ray) |
| `L` | Switch language (ID ↔ EN) |
| `?` / `H` | Open / close the shortcuts guide |
| `Esc` | Exit 3D Focus / close modals |

---

## 💻 Running Locally

The project is a **single HTML file** (`index_fusion.html`) with no build step. Because it uses `<script type="module">` with an import map, serve it over a local HTTP server instead of opening it via `file://`:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/kenzohikari/3d-nuclear-fusion-simulator.git
   cd 3d-nuclear-fusion-simulator
   ```
2. **Start a local HTTP server** *(pick one)*:
   ```bash
   # Python 3
   python -m http.server 8080

   # or Node.js
   npx serve -p 8080
   ```
3. **Open in browser:**
   Visit `http://localhost:8080/index_fusion.html` in a modern browser with **WebGL2** support (Chrome, Edge, Brave, Firefox, Safari).

> [!NOTE]
> An internet connection is required on first load to fetch **Three.js** (`esm.sh`) and **Tailwind CSS** from their CDNs.

---

## 🛠️ Tech Stack

* **Three.js (`v0.170.0`)** via import map: WebGL2 rendering, `EffectComposer` with `RenderPass`, `SMAAPass`, `SSAARenderPass`, `UnrealBloomPass`, `OutputPass`, `OrbitControls`, `RoomEnvironment`.
* **Tailwind CSS (CDN)** plus custom CSS for the Graphite Pro theme, segmented controls and spring animations.
* **IndexedDB (`FusionSuiteDB`) & `localStorage`** for session and preference persistence.
* **Vanilla JavaScript modules** (`TokamakModule`, `StellaratorModule`, `NIFModule`, `FRCModule`) sharing a GPU `ResourceTracker` for clean disposal when switching modules.

---

## 📚 Scientific References

* **Fusion reactivity:**
  * D-T, D-³He, D-D: H.-S. Bosch & G. M. Hale, *Improved formulas for fusion cross-sections and thermal reactivities*, Nuclear Fusion **32**, 611 (1992).
  * p-¹¹B (empirical fit): W. M. Nevins & R. Swain, *The thermonuclear fusion rate coefficient for p-¹¹B reactions*, Nuclear Fusion **40**, 865 (2000); S. V. Putvinski, D. D. Ryutov & P. N. Yushmanov (2019).
* **Tokamak (`ITER`, `SPARC`, `JET`, `ST-E1`):**
  * ITER Physics Basis, *Nuclear Fusion* **39**, 2175 (1999) — `IPB98(y,2)` confinement scaling.
  * M. Greenwald, *Density limits in toroidal plasmas*, Plasma Phys. Control. Fusion **44**, R27 (2002).
  * F. Troyon et al., *MHD-limits to plasma confinement*, Plasma Phys. Control. Fusion **26**, 209 (1984).
  * A. J. Creely et al., *Overview of the SPARC tokamak*, J. Plasma Phys. **86**, 865860502 (2020).
* **Stellarator (`W7-X`, `HELIAS`):**
  * H. Yamada et al., *Characterization of energy confinement in net-current free plasmas using the extended International Stellarator Database* (`ISS04`), Nuclear Fusion **45**, 1684 (2005).
  * S. Sudo et al., *Scalings of energy confinement and density limit in stellarator/heliotron devices*, Nuclear Fusion **30**, 11 (1990).
  * R. C. Wolf et al., *Major results from the first plasma campaign of the Wendelstein 7-X stellarator*, Nuclear Fusion **57**, 102020 (2017).
* **NIF ICF:**
  * J. D. Lindl, *Development of the indirect-drive approach to inertial confinement fusion and the target physics basis for ignition and gain*, Physics of Plasmas **2**, 3933 (1995).
  * H. Abu-Shawareb et al. (Indirect Drive ICF Collaboration), *Lawson criterion for ignition exceeded in an inertial fusion experiment*, Phys. Rev. Lett. **129**, 075001 (2022) — August 2021 burning-plasma / Lawson milestone.
  * H. Abu-Shawareb et al., *Achievement of target gain larger than unity in an inertial fusion experiment*, Phys. Rev. Lett. **132**, 065102 (2024) — December 2022 `N221204` (`G > 1`) ignition experiment.
* **FRC aneutronic (`D-³He`, `p-¹¹B`):**
  * T. H. Rider, *Fundamental limitations on plasma fusion systems not in thermodynamic equilibrium*, Physics of Plasmas **4**, 1039 (1997).
  * S. V. Putvinski, D. D. Ryutov & P. N. Yushmanov, *Fusion reactivity of the pB11 plasma revisited*, Nuclear Fusion **59**, 076018 (2019).
  * R. W. Moir & W. L. Barr, *Venetian-blind direct energy converter for fusion reactors*, Nuclear Fusion **13**, 35 (1973).

> [!NOTE]
> **Design note:** All 3D geometry is procedurally generated in Three.js, designed from photographs of real fusion facilities and translated into code. No photos or third-party 3D assets are bundled. This is an independent educational project, not affiliated with ITER, Max Planck IPP, LLNL/NIF, Tokamak Energy, or any other organization named here.

> [!NOTE]
> **Scientific honesty:** This is an educational **0D / reduced-order** model. Values are calibrated to published design points but are not a substitute for full transport, MHD, or neutronics codes. Geometry is stylized for readability.
