<p align="center">
  <img src="assets/nose_cone_gallery.png" alt="Parametric SolidCraft Nose Cone Library" width="760">
</p>

# Parametric Nose Cones

A collection of **11 fully parametric, 3D-printable rocket nose cones** in native **[SolidCraft](https://solidcraft.io)** (`.sc`) format, complete with an integrated cylindrical shoulder coupler, lip-free internal reinforcement for FDM printing, and inline parameter documentation.

> **[Launch Interactive 3D Viewer](https://thesaltyengineer.github.io/parametric-nose-cones/)** — Inspect every `.sc` nose cone directly in your browser (orbit, wireframe, X-ray, and dimensions) with zero `.stl` duplicates.

---

## Why Strictly `.sc` Files?

This repository intentionally stores **only native SolidCraft (`.sc`) source files** — no static STL/STEP exports. Every sketch in every `.sc` file is fully constrained (`dof = 0`) using named expressions, so you can open any file in [SolidCraft](https://solidcraft.io), change your airframe diameter (`bodytube_od` / `bodytube_id`), fineness ratio, wall thickness, or shape factor, and export `.3mf` or `.stl` directly for your printer.

The bundled web viewer reads the `.sc` archive format directly in the browser (and lets you drag-and-drop your own `.sc` files to preview them in 3D).

---

## Nose Cone Catalog

All models default to a standard **54 mm airframe** (`bodytube_od = 54.0 mm`, `bodytube_id = 50.8 mm`, `fineness_ratio = 3.0`, `shoulder_length = 40.0 mm`, `wall_thickness = 2.0 mm`).

| # | Shape | SolidCraft File | Key Shape-Specific Parameter(s) | Default Height (`Z`) | Interactive 3D |
| :---: | :--- | :--- | :--- | :---: | :---: |
| 1 | **Conic** | [`models/01_conic.sc`](models/01_conic.sc) | — | 202.0 mm | [View in 3D](https://thesaltyengineer.github.io/parametric-nose-cones/?model=01_conic) |
| 2 | **Spherically Blunted Conic** | [`models/02_blunted_conic.sc`](models/02_blunted_conic.sc) | `nose_tip_radius` (`5.0 mm`) | 176.59 mm | [View in 3D](https://thesaltyengineer.github.io/parametric-nose-cones/?model=02_blunted_conic) |
| 3 | **Bi-Conic** | [`models/03_bi_conic.sc`](models/03_bi_conic.sc) | `stage1_length_ratio` (`0.5`), `stage1_radius_ratio` (`0.65`) | 202.0 mm | [View in 3D](https://thesaltyengineer.github.io/parametric-nose-cones/?model=03_bi_conic) |
| 4 | **Tangent Ogive** | [`models/04_tangent_ogive.sc`](models/04_tangent_ogive.sc) | — | 202.0 mm | [View in 3D](https://thesaltyengineer.github.io/parametric-nose-cones/?model=04_tangent_ogive) |
| 5 | **Blunted Tangent Ogive** | [`models/05_blunted_tangent_ogive.sc`](models/05_blunted_tangent_ogive.sc) | `nose_tip_radius` (`5.0 mm`) | 190.86 mm | [View in 3D](https://thesaltyengineer.github.io/parametric-nose-cones/?model=05_blunted_tangent_ogive) |
| 6 | **Secant Ogive** | [`models/06_secant_ogive.sc`](models/06_secant_ogive.sc) | `ogive_radius_multiplier` (`1.5`) | 202.0 mm | [View in 3D](https://thesaltyengineer.github.io/parametric-nose-cones/?model=06_secant_ogive) |
| 7 | **Elliptical** | [`models/07_elliptical.sc`](models/07_elliptical.sc) | — | 202.0 mm | [View in 3D](https://thesaltyengineer.github.io/parametric-nose-cones/?model=07_elliptical) |
| 8 | **Parabolic Series** | [`models/08_parabolic.sc`](models/08_parabolic.sc) | `parabolic_k` (`0.75`) | 202.0 mm | [View in 3D](https://thesaltyengineer.github.io/parametric-nose-cones/?model=08_parabolic) |
| 9 | **Power Series** | [`models/09_power_series.sc`](models/09_power_series.sc) | `power_n` (`0.75`) | 202.0 mm | [View in 3D](https://thesaltyengineer.github.io/parametric-nose-cones/?model=09_power_series) |
| 10 | **Haack Series / Von Kármán** | [`models/10_haack_series.sc`](models/10_haack_series.sc) | `haack_c` (`0.0`) | 202.0 mm | [View in 3D](https://thesaltyengineer.github.io/parametric-nose-cones/?model=10_haack_series) |
| 11 | **Aerospike-Tipped** | [`models/11_aerospike.sc`](models/11_aerospike.sc) | `spike_length_ratio` (`0.35`), `spike_radius_ratio` (`0.06`), `aerodisk_radius_ratio` (`0.10`) | 258.7 mm | [View in 3D](https://thesaltyengineer.github.io/parametric-nose-cones/?model=11_aerospike) |

---

## How to Use & Change Parameters in SolidCraft

<p align="center">
  <img src="assets/solidcraft_ui_viewport.png" alt="SolidCraft Desktop UI with 10_haack_series.sc open" width="760">
</p>

1. **Open a model:** Download or launch **[SolidCraft](https://solidcraft.io)** (macOS, Windows, Linux, or Web) and open any `.sc` file from [`models/`](models/) via **File → Open**.
2. **Open Parameters:** In the **Model** ribbon at the top, click **Configure → Parameters** (`fx` icon).
3. **Edit top-level parameters:** Change any editable parameter value (e.g., `bodytube_od`, `bodytube_id`, `fineness_ratio`, `wall_thickness`, or shape-specific factors like `haack_c`). Every parameter includes an inline **Comment** explaining its units, role, and presets.
4. **Leave `Derived:` parameters alone:** Intermediate parameters whose comments start with `Derived:` (`R`, `R_sh`, `L`, `R_sh_in`, `rho`, `alpha`, `L1`, `R1`, `xt`, `yt`, `xo`, `xa`, etc.) recalculate automatically from your edits.
5. **Live rebuild:** Confirm your edits—SolidCraft immediately re-solves the `Profile` sketch (`dof = 0`) and regenerates `Revolve1`.

<p align="center">
  <img src="assets/parameter_comparison.png" alt="Live Parametric Rebuild of 10_haack_series.sc" width="760">
</p>

### Parameter Reference

#### Global Parameters (All 11 Models)

| Parameter | Default | Description |
| :--- | :---: | :--- |
| `fineness_ratio` | `3.0` | Length-to-diameter ratio ($L / \text{bodytube\_od}$). Sets total forebody length $L$. |
| `bodytube_od` | `54.0 mm` | Airframe outer diameter; defines the nose cone base outer diameter. |
| `bodytube_id` | `50.8 mm` | Airframe inner diameter; defines the shoulder coupler outer diameter for a slip fit. |
| `shoulder_length` | `40.0 mm` | Length of the cylindrical coupler section extending aft from the nose base. |
| `wall_thickness` | `2.0 mm` | Shell wall thickness at the shoulder and nose cone. |

#### Shape-Specific Parameters

| Parameter | Model(s) | Default | Options / Notes |
| :--- | :--- | :---: | :--- |
| `haack_c` | `10_haack_series.sc` | `0.0` | `0` = **LD-Haack / Von Kármán** (min drag for given $L$ & $D$), `1/3` = **LV-Haack** (min drag for given $L$ & volume), `2/3` = **Tangent Haack** |
| `parabolic_k` | `08_parabolic.sc` | `0.75` | $K' \in [0, 1]$: `0` = Cone, `0.5` = Half Parabola, `0.75` = 3/4 Parabola, `1.0` = Full Parabola |
| `power_n` | `09_power_series.sc` | `0.75` | Exponent $n \in (0, 1]$: `0.5` = Half Power/Parabola, `0.75` = 3/4 Power, `1.0` = Cone |
| `ogive_radius_multiplier` | `06_secant_ogive.sc` | `1.5` | Multiplier $k \ge 1.0$ applied to tangent ogive radius (`1.0` = Tangent Ogive) |
| `nose_tip_radius` | `02_blunted_conic.sc`, `05_blunted_tangent_ogive.sc` | `5.0 mm` | Spherical blunt tip radius $r_n$ (must be $< \text{bodytube\_od} / 2$) |
| `stage1_length_ratio` | `03_bi_conic.sc` | `0.5` | Forward cone length fraction $L_1 / L$ ($0 < \text{ratio} < 1$) |
| `stage1_radius_ratio` | `03_bi_conic.sc` | `0.65` | Forward cone transition radius fraction $R_1 / R$ ($0 < \text{ratio} < 1$) |
| `spike_length_ratio` | `11_aerospike.sc` | `0.35` | Forward aerospike length relative to $L$ ($L_{\text{spike}} / L$) |
| `spike_radius_ratio` | `11_aerospike.sc` | `0.06` | Aerospike shaft radius relative to $R$ ($r_{\text{spike}} / R$) |
| `aerodisk_radius_ratio` | `11_aerospike.sc` | `0.10` | Hemispherical aerodisk tip radius relative to $R$ ($r_{\text{disk}} / R$) |

---

## 3D Printing & Exporting

<p align="center">
  <img src="assets/cross_section_no_lip.png" alt="Cross-section showing smooth, lip-free internal shoulder wall" width="520">
</p>

- **Lip-free internal shoulder:** Instead of stepping the inside wall outward at the shoulder-to-cone junction (which leaves a thin, weak neck prone to layer-line delamination), the inner shoulder wall (`R_sh_in = R_sh - wall_thickness`) flows directly into the inner nose cone wall. This eliminates internal overhangs and reinforces the shoulder joint for vertical FDM printing.
- **Exporting to slice:** Once you have set your airframe dimensions in SolidCraft, go to **File → Export** and choose **`.3mf`** or **`.stl`** (Fine/Finest quality recommended for smooth curved ogive and Haack profiles).

---

## Mathematical Reference

All analytical nose cone profile equations, tangency relations, and parameter definitions are documented in [`parametric_nose_cone_prompts.md`](parametric_nose_cone_prompts.md).

## License

MIT License — see [LICENSE](LICENSE).
