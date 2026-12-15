# Parametric Nose Cone CAD & Code Generation Prompts

This document contains comprehensive, copy-pasteable prompts engineered for CAD scripting assistants (OpenSCAD, CadQuery, Fusion 360 API, FreeCAD) or generative 3D modeling AI tools. Each prompt defines the exact mathematical profile from the **Nose Cone Design** reference alongside the requested editable user parameters.

---

## Global Editable Parameters (Master Prompt Header)

Include this parameter block at the top of any single-shape prompt—or use the **All-in-One Master Prompt** below—to enforce consistent dimensions, wall thickness, and shoulder geometry across all models.

```markdown
### Editable User Parameters
- `fineness_ratio` (Length-to-Width Ratio, $L / D$): `3.0` (where $D = \text{bodytube\_od}$, so total nose cone length $L = \text{fineness\_ratio} \times \text{bodytube\_od}$, and base radius $R = \text{bodytube\_od} / 2$)
- `shoulder_length`: `40.0` mm (length of the cylindrical coupler section extending aft from the nose cone base $x = L$)
- `bodytube_id`: `50.8` mm (inner diameter of the airframe body tube; defines the outer diameter of the nose cone shoulder for a slip fit)
- `bodytube_od`: `54.0` mm (outer diameter of the airframe body tube; defines the outer base diameter $2R$ of the nose cone at $x = L$)
- `wall_thickness`: `2.0` mm (optional hollow shell thickness; set to `0` for a solid part)
```

---

## All-in-One Master Parametric Prompt

Use this prompt if you want a single parametric script (e.g., in **OpenSCAD** or **Python/CadQuery**) with a dropdown selector for every nose cone geometry listed in the reference.

> **Prompt:**
> Write a clean, fully parametric 3D CAD script (in OpenSCAD / CadQuery) that generates an aerodynamic rocket nose cone with an integrated cylindrical shoulder coupler.
>
> **1. Editable Top-Level Parameters:**
> - `shape_type`: Selector (`"conic"`, `"blunted_conic"`, `"bi_conic"`, `"tangent_ogive"`, `"blunted_tangent_ogive"`, `"secant_ogive"`, `"elliptical"`, `"parabolic"`, `"power_series"`, `"haack_series"`)
> - `fineness_ratio` ($L/D$ ratio): Default `3.0`
> - `shoulder_length`: Default `40.0` mm
> - `bodytube_id`: Default `50.8` mm
> - `bodytube_od`: Default `54.0` mm
> - `wall_thickness`: Default `2.0` mm (hollow interior with uniform wall thickness, or solid if `0`)
> - Shape-specific sub-parameters (blunt tip radius $r_n$, ogive radius $
ho$, parabolic constant $K'$, power exponent $n$, Haack constant $C$, bi-conic ratios).
>
> **2. Derived Dimensions:**
> - Outer Base Radius: $R = \text{bodytube\_od} / 2$
> - Nose Cone Length: $L = \text{fineness\_ratio} \times \text{bodytube\_od}$
> - Shoulder Outer Radius: $R_{\text{shoulder}} = \text{bodytube\_id} / 2$
> - Axial coordinate $x$ runs from $0$ (nose tip) to $L$ (base), revolved $360^\circ$ around the centerline.
> - Attach a cylindrical shoulder of radius $R_{\text{shoulder}}$ and length `shoulder_length` extending from $x = L$ to $x = L + \text{shoulder\_length}$, including a clean step/ledge where the outer radius transitions from $R$ to $R_{\text{shoulder}}$.
>
> **3. Exact Profile Equations ($0 \le x \le L$):**
> Implement high-resolution polyline revolution (minimum 150 axial steps) using the exact analytical equations for each selected `shape_type`.

---

## Individual Shape Prompts

### 1. Conic Nose Cone
> **Prompt:**
> Generate a parametric 3D CAD model of a **Conic Nose Cone** with a cylindrical shoulder.
> - **Editable Parameters:** `fineness_ratio` ($L/D$), `shoulder_length`, `bodytube_id`, `bodytube_od`, `wall_thickness`.
> - **Derived Geometry:** Base radius $R = \text{bodytube\_od} / 2$, nose length $L = \text{fineness\_ratio} \times \text{bodytube\_od}$, half-cone angle $\phi = \arctan(R / L)$.
> - **Profile Equation ($0 \le x \le L$):**
>   $$y(x) = x \frac{R}{L} = x \tan(\phi)$$
> - **Shoulder:** Extrude a cylinder of outer diameter `bodytube_id` and length `shoulder_length` from the base ($x = L$).

---

### 2. Spherically Blunted Conic Nose Cone
> **Prompt:**
> Generate a parametric 3D CAD model of a **Spherically Blunted Conic Nose Cone** with a cylindrical shoulder.
> - **Editable Parameters:** `fineness_ratio` ($L/D$), `shoulder_length`, `bodytube_id`, `bodytube_od`, `nose_tip_radius` ($r_n$), `wall_thickness`.
> - **Derived Geometry:** Base radius $R = \text{bodytube\_od} / 2$, nominal length $L = \text{fineness\_ratio} \times \text{bodytube\_od}$.
> - **Tangency & Sphere Center Equations:**
>   - Tangency point: $x_t = \frac{L^2}{R}\sqrt{\frac{r_n^2}{R^2 + L^2}}$, $\quad y_t = x_t \frac{R}{L}$
>   - Sphere center: $x_o = x_t + \sqrt{r_n^2 - y_t^2}$
>   - Physical apex offset: $x_a = x_o - r_n$
> - **Profile Equation ($x_a \le x \le L$):**
>   - Spherical cap ($x_a \le x \le x_t$): $y(x) = \sqrt{r_n^2 - (x - x_o)^2}$
>   - Conical frustum ($x_t < x \le L$): $y(x) = x \frac{R}{L}$
> - **Shoulder:** Extrude a cylinder of outer diameter `bodytube_id` and length `shoulder_length` at $x = L$.

---

### 3. Bi-Conic Nose Cone
> **Prompt:**
> Generate a parametric 3D CAD model of a **Bi-Conic Nose Cone** (two stacked conical sections) with a cylindrical shoulder.
> - **Editable Parameters:** `fineness_ratio` ($L/D$), `shoulder_length`, `bodytube_id`, `bodytube_od`, `stage1_length_ratio` ($L_1 / L$, default `0.5`), `stage1_radius_ratio` ($R_1 / R$, default `0.65`), `wall_thickness`.
> - **Derived Geometry:** Total base radius $R_2 = R = \text{bodytube\_od} / 2$, total length $L = \text{fineness\_ratio} \times \text{bodytube\_od}$, $L_1 = \text{stage1\_length\_ratio} \times L$, $L_2 = L - L_1$, $R_1 = \text{stage1\_radius\_ratio} \times R$.
> - **Profile Equation ($0 \le x \le L$):**
>   - Forward cone ($0 \le x \le L_1$): $y(x) = x \frac{R_1}{L_1}$
>   - Aft frustum ($L_1 < x \le L$): $y(x) = R_1 + \frac{(x - L_1)(R_2 - R_1)}{L_2}$
> - **Shoulder:** Extrude a cylinder of outer diameter `bodytube_id` and length `shoulder_length` at $x = L$.

---

### 4. Tangent Ogive Nose Cone
> **Prompt:**
> Generate a parametric 3D CAD model of a **Tangent Ogive Nose Cone** with a cylindrical shoulder.
> - **Editable Parameters:** `fineness_ratio` ($L/D$), `shoulder_length`, `bodytube_id`, `bodytube_od`, `wall_thickness`.
> - **Derived Geometry:** Base radius $R = \text{bodytube\_od} / 2$, nose length $L = \text{fineness\_ratio} \times \text{bodytube\_od}$, ogive radius $
ho = \frac{R^2 + L^2}{2R}$.
> - **Profile Equation ($0 \le x \le L$):**
>   $$y(x) = \sqrt{
ho^2 - (L - x)^2} + R - 
ho$$
> - **Shoulder:** Extrude a cylinder of outer diameter `bodytube_id` and length `shoulder_length` at $x = L$.

---

### 5. Spherically Blunted Tangent Ogive Nose Cone
> **Prompt:**
> Generate a parametric 3D CAD model of a **Spherically Blunted Tangent Ogive Nose Cone** with a cylindrical shoulder.
> - **Editable Parameters:** `fineness_ratio` ($L/D$), `shoulder_length`, `bodytube_id`, `bodytube_od`, `nose_tip_radius` ($r_n$), `wall_thickness`.
> - **Derived Geometry:** Base radius $R = \text{bodytube\_od} / 2$, theoretical sharp length $L = \text{fineness\_ratio} \times \text{bodytube\_od}$, ogive radius $
ho = \frac{R^2 + L^2}{2R}$.
> - **Tangency & Sphere Center Equations:**
>   - Sphere center: $x_o = L - \sqrt{(
ho - r_n)^2 - (
ho - R)^2}$
>   - Tangency point: $y_t = \frac{r_n(
ho - R)}{
ho - r_n}$, $\quad x_t = x_o - \sqrt{r_n^2 - y_t^2}$
>   - Physical apex offset: $x_a = x_o - r_n$
> - **Profile Equation ($x_a \le x \le L$):**
>   - Spherical tip ($x_a \le x \le x_t$): $y(x) = \sqrt{r_n^2 - (x - x_o)^2}$
>   - Tangent ogive body ($x_t < x \le L$): $y(x) = \sqrt{
ho^2 - (L - x)^2} + R - 
ho$
> - **Shoulder:** Extrude a cylinder of outer diameter `bodytube_id` and length `shoulder_length` at $x = L$.

---

### 6. Secant Ogive Nose Cone
> **Prompt:**
> Generate a parametric 3D CAD model of a **Secant Ogive Nose Cone** with a cylindrical shoulder.
> - **Editable Parameters:** `fineness_ratio` ($L/D$), `shoulder_length`, `bodytube_id`, `bodytube_od`, `ogive_radius_multiplier` (multiplier $k \ge 1.0$ applied to tangent ogive radius, or direct $
ho > \frac{L}{2}$), `wall_thickness`.
> - **Derived Geometry:** Base radius $R = \text{bodytube\_od} / 2$, nose length $L = \text{fineness\_ratio} \times \text{bodytube\_od}$, $
ho_{\text{tangent}} = \frac{R^2 + L^2}{2R}$, $
ho = k \cdot 
ho_{\text{tangent}}$, and angle $\alpha = \arctan\left(\frac{R}{L}
ight) - \arccos\left(\frac{\sqrt{R^2 + L^2}}{2
ho}
ight)$.
> - **Profile Equation ($0 \le x \le L$):**
>   $$y(x) = \sqrt{
ho^2 - (x - 
ho \cos\alpha)^2} + 
ho \sin\alpha$$
> - **Shoulder:** Extrude a cylinder of outer diameter `bodytube_id` and length `shoulder_length` at $x = L$.

---

### 7. Elliptical Nose Cone
> **Prompt:**
> Generate a parametric 3D CAD model of an **Elliptical Nose Cone** with a cylindrical shoulder.
> - **Editable Parameters:** `fineness_ratio` ($L/D$), `shoulder_length`, `bodytube_id`, `bodytube_od`, `wall_thickness`.
> - **Derived Geometry:** Base radius $R = \text{bodytube\_od} / 2$, nose length $L = \text{fineness\_ratio} \times \text{bodytube\_od}$.
> - **Profile Equation ($0 \le x \le L$):**
>   $$y(x) = R \sqrt{1 - \left(1 - \frac{x}{L}
ight)^2} = \frac{R}{L}\sqrt{x(2L - x)}$$
> - **Shoulder:** Extrude a cylinder of outer diameter `bodytube_id` and length `shoulder_length` at $x = L$.

---

### 8. Parabolic Series Nose Cone
> **Prompt:**
> Generate a parametric 3D CAD model of a **Parabolic Series Nose Cone** with a cylindrical shoulder.
> - **Editable Parameters:** `fineness_ratio` ($L/D$), `shoulder_length`, `bodytube_id`, `bodytube_od`, `parabolic_k` ($K' \in [0, 1]$, where `0` = Cone, `0.5` = Half Parabola, `0.75` = Three-Quarter Parabola, `1.0` = Full Parabola), `wall_thickness`.
> - **Derived Geometry:** Base radius $R = \text{bodytube\_od} / 2$, nose length $L = \text{fineness\_ratio} \times \text{bodytube\_od}$.
> - **Profile Equation ($0 \le x \le L$):**
>   $$y(x) = R \left( \frac{2\left(\frac{x}{L}
ight) - K'\left(\frac{x}{L}
ight)^2}{2 - K'} 
ight)$$
> - **Shoulder:** Extrude a cylinder of outer diameter `bodytube_id` and length `shoulder_length` at $x = L$.

---

### 9. Power Series Nose Cone
> **Prompt:**
> Generate a parametric 3D CAD model of a **Power Series Nose Cone** with a cylindrical shoulder.
> - **Editable Parameters:** `fineness_ratio` ($L/D$), `shoulder_length`, `bodytube_id`, `bodytube_od`, `power_n` ($n \in (0, 1]$, where `0.5` = Half Power/Parabola, `0.75` = Three-Quarter Power, `1.0` = Cone), `wall_thickness`.
> - **Derived Geometry:** Base radius $R = \text{bodytube\_od} / 2$, nose length $L = \text{fineness\_ratio} \times \text{bodytube\_od}$.
> - **Profile Equation ($0 \le x \le L$):**
>   $$y(x) = R \left(\frac{x}{L}
ight)^n$$
> - **Shoulder:** Extrude a cylinder of outer diameter `bodytube_id` and length `shoulder_length` at $x = L$.

---

### 10. Haack Series / Von Kármán Ogive Nose Cone
> **Prompt:**
> Generate a parametric 3D CAD model of a **Haack Series Nose Cone** (including the **Von Kármán Ogive**) with a cylindrical shoulder.
> - **Editable Parameters:** `fineness_ratio` ($L/D$), `shoulder_length`, `bodytube_id`, `bodytube_od`, `haack_c` ($C$, where `0` = LD-Haack / Von Kármán Ogive for minimum drag at given length and diameter; `1/3` = LV-Haack for minimum drag at given length and volume; `2/3` = Tangent Haack), `wall_thickness`.
> - **Derived Geometry:** Base radius $R = \text{bodytube\_od} / 2$, nose length $L = \text{fineness\_ratio} \times \text{bodytube\_od}$.
> - **Parametric Profile Equations ($0 \le \theta \le \pi$, or $\theta = \arccos(1 - 2x/L)$ for $0 \le x \le L$):**
>   $$x(\theta) = \frac{L}{2}(1 - \cos\theta)$$
>   $$y(\theta, C) = \frac{R}{\sqrt{\pi}} \sqrt{\theta - \frac{\sin(2\theta)}{2} + C \sin^3(\theta)}$$
> - **Shoulder:** Extrude a cylinder of outer diameter `bodytube_id` and length `shoulder_length` at $x = L$.

---

### 11. Aerospike-Tipped Nose Cone
> **Prompt:**
> Generate a parametric 3D CAD model of a **Nose Cone with a Drag-Reducing Aerospike** and a cylindrical shoulder.
> - **Editable Parameters:** `fineness_ratio` ($L/D$), `shoulder_length`, `bodytube_id`, `bodytube_od`, `spike_length_ratio` (length of forward spike relative to $L$, e.g. `0.35`), `spike_radius_ratio` (radius of spike shaft relative to $R$, e.g. `0.06`), `aerodisk_radius_ratio` (radius of spherical/blunt tip disk at the spike tip relative to $R$, e.g. `0.10`), `main_body_shape` (e.g., `"blunted_conic"`, `"elliptical"`, or `"von_karman"`), `wall_thickness`.
> - **Derived Geometry:** Base radius $R = \text{bodytube\_od} / 2$, main forebody length $L = \text{fineness\_ratio} \times \text{bodytube\_od}$, spike length $L_{\text{spike}} = \text{spike\_length\_ratio} \times L$, spike shaft radius $r_{\text{spike}} = \text{spike\_radius\_ratio} \times R$.
> - **Profile Geometry:**
>   1. **Aerodisk Tip ($-L_{\text{spike}} \le x < -L_{\text{spike}} + r_{\text{disk}}$):** Hemisphere or rounded cap of radius $r_{\text{disk}} = \text{aerodisk\_radius\_ratio} \times R$ centered at the forward end of the spike.
>   2. **Spike Shaft ($-L_{\text{spike}} + r_{\text{disk}} \le x \le 0$):** Cylinder of radius $r_{\text{spike}}$ joining smoothly into the main nose cone apex at $x = 0$.
>   3. **Main Nose Cone Forebody ($0 \le x \le L$):** Revolved profile transitioning from $r_{\text{spike}}$ (or blunted nose) to base radius $R$.
> - **Shoulder:** Extrude a cylinder of outer diameter `bodytube_id` and length `shoulder_length` at $x = L$.
