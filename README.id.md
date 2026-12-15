# ⚛️ Simulator 3D Fusi Nuklir

🌐 **Bahasa:** [English](README.md) | **Bahasa Indonesia**

![Three.js](https://img.shields.io/badge/Three.js-v0.170.0-0a84ff?style=flat-square&logo=threedotjs&logoColor=white)
![WebGL2](https://img.shields.io/badge/WebGL2-MSAA_%2B_SMAA_%2B_IBL-38bdf8?style=flat-square)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-Graphite_Pro_HUD-0ea5e9?style=flat-square&logo=tailwindcss&logoColor=white)
![Bilingual](https://img.shields.io/badge/Bahasa-ID%20%2F%20EN-10b981?style=flat-square)
![Single File](https://img.shields.io/badge/Build-Single--file_HTML-f59e0b?style=flat-square)

![Tokamak](assets/tokamak.png)
*Tokamak (`ITER`, `SPARC`, `JET`, `ST-E1`) — Torus berbentuk-D, garis medan & potongan cutaway 240°*

![Stellarator](assets/stellarator.png)
*Stellarator (`W7-X`, `HELIAS 5-B`) — Plasma 5-periode & 50 kumparan non-planar*

![NIF ICF](assets/nif_icf.png)
*NIF Laser ICF (`N221204`, `Hybrid-E`, `IFE DPSSL`) — Hohlraum, kapsul & kaskade energi 5 tahap*

![FRC Aneutronic](assets/aneutronic.png)
*FRC Aneutronic (`D-³He`, `p-¹¹B`) — Penggabungan dua plasmoid, injektor NBI & konversi energi langsung*

Simulator WebGL (**Three.js**) interaktif yang memvisualisasikan empat arsitektur reaktor fusi dalam 3D beserta fisika plasma 0D real-time: **Tokamak**, **Stellarator**, **NIF Inertial Confinement (ICF)**, dan **FRC Aneutronik**. Pindah antar modul, ubah parameter plasma lewat slider, dan lihat telemetri (Q, neraca daya, batas stabilitas) berubah langsung. Dwibahasa penuh (**Indonesia / Inggris**), dengan HUD netral **Graphite Pro** yang responsif di desktop dan mobile.

🔗 **Demo Langsung:** https://kenzohikari.github.io/3d-nuclear-fusion-simulator/

> [!TIP]
> Tekan **`1`–`4`** untuk berpindah reaktor, **`C`** untuk potongan cutaway 240°, **`Z`** untuk mode Fokus 3D (sembunyikan HUD), dan **`?`** untuk membuka panduan pintasan.

---

## 🔬 Empat Modul Reaktor

| # | Modul | Preset | Sorotan fisika |
| :-: | :--- | :--- | :--- |
| `1` | **Tokamak** | `ITER (Baseline Q=10)`, `SPARC (Kompak HTS)`, `JET (Termal 0D — Tanpa Beam-Target)`, `ST-E1 (Spherical)` | Batas densitas Greenwald, batas β<sub>N</sub> Troyon, faktor keselamatan `q95`, loop RK4, torus berbentuk-D, garis medan & panduan dimensi R₀/a |
| `2` | **Stellarator** | `W7-X Standard`, `W7-X High-Ripple (Non-QI, Hipotetis)`, `HELIAS 5-B (Konsep D-T)` | 50 koil non-planar, batas densitas radiatif Sudo, penampang Poincaré, penelusuran garis medan |
| `3` | **NIF ICF** | `NIF N221204 (Ignition Des 2022)`, `NIF Hybrid-E (Feb 2024 • 5.2 MJ)`, `Konsep Pembangkit IFE (DPSSL)` | Scrubber waktu implosi (`timeNs`), geometri hohlraum & kapsul, perhitungan gain target & rekayasa |
| `4` | **FRC Aneutronik** | `D-³He Pulsed`, `p-¹¹B Hot-Ion (EDC + Thermal)`, `p-¹¹B Termal (Batas Bremsstrahlung)` | Animasi injeksi & penggabungan dua plasmoid (play/pause + scrubber), T<sub>e</sub> self-consistent, rugi Bremsstrahlung, konversi energi langsung **EDC Venetian-Blind** + siklus termal, neraca `Net Total` vs `Net Direct-Only`, model 3D unit injektor NBI dengan beam duct berflensa dan tiang penyangga menapak lantai |

---

## ✨ Fitur Utama

* **🏭 Lingkungan Fasilitas:** Mode ruangan **Off / Dark Lab / Cleanroom** dengan figur skala insinyur, pagar pengaman, dan overhead crane; tampilan bejana **`Cutaway 240°`**; spektrum **Warna Semu** vs **Optik**; transisi kamera halus.
* **🖥️ Rendering:** WebGL2 dengan anti-aliasing **MSAA + SMAA**, pencahayaan berbasis gambar `RoomEnvironment`, bloom dan output pass, serta badge telemetri anti-aliasing adaptif.
* **🎛️ UI Graphite Pro:** Panel kaca arang netral, dock bawah kontekstual, bottom sheet mobile (tab Telemetri / Kontrol / Tampilan), pemilih reaktor segmented ringkas di layar kecil.
* **📊 Perbandingan & Referensi:** Modal matriks perbandingan lintas-reaktor dan modal referensi ilmiah yang menjelaskan persamaan serta batasan model 0D.
* **🌐 Dwibahasa (`ID / EN`):** Ganti bahasa instan (`L`), tersimpan otomatis.
* **💾 Penyimpanan:** Preferensi disimpan otomatis di `localStorage`; **Simpan State** menyimpan sesi dan posisi kamera ke **IndexedDB** dan memulihkannya pada kunjungan berikutnya.
* **⚡ Jeda Hemat Render:** Menjeda (`Space`) menghentikan render loop WebGL sehingga GPU hampir idle.

---

## 🎮 Pintasan Keyboard

| Tombol | Aksi |
| :--- | :--- |
| `F` | Toggle layar penuh browser |
| `Space` | Jeda / lanjut simulator |
| `Z` | Mode Fokus 3D (sembunyikan / tampilkan HUD) |
| `R` | Reset kamera ke sudut default |
| `1` – `4` | Pindah modul (Tokamak, Stellarator, NIF, FRC) |
| `C` | Toggle potongan cutaway bejana 240° |
| `M` | Siklus mode ruangan (Off → Dark Lab → Cleanroom) |
| `V` | Ganti spektrum (Warna Semu ↔ Optik / X-Ray) |
| `L` | Ganti bahasa (ID ↔ EN) |
| `?` / `H` | Buka / tutup panduan pintasan |
| `Esc` | Keluar Fokus 3D / tutup modal |

---

## 💻 Menjalankan Secara Lokal

Proyek ini adalah **satu file HTML** (`index_fusion.html`) tanpa langkah build. Karena memakai `<script type="module">` dengan import map, jalankan lewat server HTTP lokal, bukan dibuka langsung via `file://`:

1. **Clone repositori:**
   ```bash
   git clone https://github.com/kenzohikari/3d-nuclear-fusion-simulator.git
   cd 3d-nuclear-fusion-simulator
   ```
2. **Jalankan server HTTP lokal** *(pilih salah satu)*:
   ```bash
   # Python 3
   python -m http.server 8080

   # atau Node.js
   npx serve -p 8080
   ```
3. **Buka di browser:**
   Kunjungi `http://localhost:8080/index_fusion.html` di browser modern yang mendukung **WebGL2** (Chrome, Edge, Brave, Firefox, Safari).

> [!NOTE]
> Koneksi internet dibutuhkan saat pertama kali memuat untuk mengambil **Three.js** (`esm.sh`) dan **Tailwind CSS** dari CDN.

---

## 🛠️ Tech Stack

* **Three.js (`v0.170.0`)** via import map: rendering WebGL2, `EffectComposer` dengan `RenderPass`, `SMAAPass`, `SSAARenderPass`, `UnrealBloomPass`, `OutputPass`, `OrbitControls`, `RoomEnvironment`.
* **Tailwind CSS (CDN)** plus CSS kustom untuk tema Graphite Pro, segmented control, dan animasi spring.
* **IndexedDB (`FusionSuiteDB`) & `localStorage`** untuk penyimpanan sesi dan preferensi.
* **Modul JavaScript vanilla** (`TokamakModule`, `StellaratorModule`, `NIFModule`, `FRCModule`) dengan `ResourceTracker` GPU bersama untuk pembersihan resource saat pindah modul.

---

## 📚 Referensi Ilmiah

* **Reaktivitas fusi:**
  * D-T, D-³He, D-D: H.-S. Bosch & G. M. Hale, *Improved formulas for fusion cross-sections and thermal reactivities*, Nuclear Fusion **32**, 611 (1992).
  * p-¹¹B (fit empiris): W. M. Nevins & R. Swain, *The thermonuclear fusion rate coefficient for p-¹¹B reactions*, Nuclear Fusion **40**, 865 (2000); S. V. Putvinski, D. D. Ryutov & P. N. Yushmanov (2019).
* **Tokamak (`ITER`, `SPARC`, `JET`, `ST-E1`):**
  * ITER Physics Basis, *Nuclear Fusion* **39**, 2175 (1999) — skala kurungan `IPB98(y,2)`.
  * M. Greenwald, *Density limits in toroidal plasmas*, Plasma Phys. Control. Fusion **44**, R27 (2002).
  * F. Troyon et al., *MHD-limits to plasma confinement*, Plasma Phys. Control. Fusion **26**, 209 (1984).
  * A. J. Creely et al., *Overview of the SPARC tokamak*, J. Plasma Phys. **86**, 865860502 (2020).
* **Stellarator (`W7-X`, `HELIAS`):**
  * H. Yamada et al., *Characterization of energy confinement in net-current free plasmas using the extended International Stellarator Database* (`ISS04`), Nuclear Fusion **45**, 1684 (2005).
  * S. Sudo et al., *Scalings of energy confinement and density limit in stellarator/heliotron devices*, Nuclear Fusion **30**, 11 (1990).
  * R. C. Wolf et al., *Major results from the first plasma campaign of the Wendelstein 7-X stellarator*, Nuclear Fusion **57**, 102020 (2017).
* **NIF ICF:**
  * J. D. Lindl, *Development of the indirect-drive approach to inertial confinement fusion and the target physics basis for ignition and gain*, Physics of Plasmas **2**, 3933 (1995).
  * H. Abu-Shawareb et al. (Indirect Drive ICF Collaboration), *Lawson criterion for ignition exceeded in an inertial fusion experiment*, Phys. Rev. Lett. **129**, 075001 (2022) — pencapaian kriteria Lawson pada eksperimen Agustus 2021.
  * H. Abu-Shawareb et al., *Achievement of target gain larger than unity in an inertial fusion experiment*, Phys. Rev. Lett. **132**, 065102 (2024) — eksperimen ignisi `N221204` (`G > 1`) Desember 2022.
* **FRC aneutronik (`D-³He`, `p-¹¹B`):**
  * T. H. Rider, *Fundamental limitations on plasma fusion systems not in thermodynamic equilibrium*, Physics of Plasmas **4**, 1039 (1997).
  * S. V. Putvinski, D. D. Ryutov & P. N. Yushmanov, *Fusion reactivity of the pB11 plasma revisited*, Nuclear Fusion **59**, 076018 (2019).
  * R. W. Moir & W. L. Barr, *Venetian-blind direct energy converter for fusion reactors*, Nuclear Fusion **13**, 35 (1973).

> [!NOTE]
> **Catatan desain:** Seluruh geometri 3D dibuat secara prosedural di Three.js, dirancang dari foto fasilitas fusi nyata lalu diterjemahkan ke kode. Tidak ada foto atau aset 3D pihak ketiga yang disertakan. Ini proyek edukasi independen dan tidak berafiliasi dengan ITER, Max Planck IPP, LLNL/NIF, Tokamak Energy, atau organisasi lain yang disebut di sini.

> [!NOTE]
> **Kejujuran ilmiah:** Ini adalah model edukasi **0D / orde-tereduksi**. Nilai dikalibrasi ke titik desain yang dipublikasikan, namun bukan pengganti kode transport, MHD, atau neutronik penuh. Geometri distilisasi demi keterbacaan.
