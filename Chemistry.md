# Multi-Physics Document — Lithium-Ion Battery System

Applying Innovis

| Section | Laptop | Smartphone | Notes |
|---------|:------:|:----------:|-------|
| **1. Electrochemistry** | ✅ | ✅ | Both use Li-ion / Li-Po cells; Nernst, Butler-Volmer, Thevenin model apply directly |
| **2.1 Joule Heating** | ✅ | ✅ | $I^2R$ loss in cells + power delivery path |
| **2.2 Fourier Conduction** | ✅ | ✅ | Phone: through-graphite/copper sheet to chassis; Laptop: through cell → heat pipe → fan |
| **2.3 Transient Heat Eq.** | ✅ | ✅ | Phone: 1D/2D (thin slab); Laptop: 3D (volumetric pack) |
| **2.4 Newton Cooling** | ✅ | ⚠️ | Laptop: forced convection (fan, $h$ = 25–250); Phone: **natural** convection + radiation ($h$ = 5–25) |
| **2.5 Arrhenius** | ✅ | ✅ | $R_{\text{int}}(T)$ affects both; phone more sensitive (smaller thermal mass) |
| **2.6 Thermal Runaway** | ✅ | ⚠️ | Laptop: multi-cell pack (propagation risk); Phone: single cell (containment by frame) |
| **2.7 Biot Number** | ✅ | ✅ | Phone: $Bi \approx 0.01$ (lumped); Laptop pack: $Bi \approx 0.1$ (borderline) |
| **3.1 Hooke's Law** | ✅ | ⚠️ | Laptop: Al/Mg frame stress; Phone: glass + frame (less battery-specific) |
| **3.2 Thermal Stress (CTE)** | ✅ | ✅ | Phone: battery vs glass back vs Al frame (critical); Laptop: cell vs Al tray |
| **3.3 Von Mises** | ✅ | ⚠️ | Laptop: pack under mechanical load (hinge, drop); Phone: less |
| **3.4 Fatigue (Basquin)** | ✅ | ⚠️ | Laptop: hinge + pack bracket cycles; Phone: less cyclic loading |
| **3.5 Swelling Pressure** | ✅ | ✅ | **Critical for phones** — swelling pushes glass back (bulge); Laptop: less visible |
| **3.6 Euler Buckling** | ⚠️ | ❌ | Laptop: cell-to-cell spacers; Phone: N/A (single cell, no spacers) |
| **4.1 Faraday / Inductor** | ✅ | ✅ | BMS inductors, charging coil (Qi wireless in both) |
| **4.2 Skin Effect** | ✅ | ✅ | High-frequency switching in charger ICs (both) |
| **4.3 EMI Shielding** | ✅ | ✅ | Phone: **more critical** (antennas close to BMS); Laptop: metal chassis helps |
| **4.4 Shunt (Manganin)** | ✅ | ⚠️ | Laptop: discrete shunt in BMS; Phone: often integrated in PMIC (on-die sense) |
| **4.5 PCB Trace Inductance** | ✅ | ✅ | Both; phone: more critical (tighter layout, higher $f_{sw}$) |
| **5.1 Navier-Stokes** | ✅ | ❌ | Laptop: fan-driven airflow; Phone: **no forced fluid flow** (passive only) |
| **5.2 Reynolds** | ✅ | ❌ | Laptop: $Re$ = 1000–10,000 (fan duct); Phone: N/A |
| **5.3 Nusselt** | ✅ | ⚠️ | Laptop: forced convection $Nu$ = 50–500; Phone: natural convection $Nu$ ≈ 1–5 |
| **5.4 Darcy-Weisbach** | ✅ | ❌ | Laptop: pressure drop in fan duct; Phone: N/A |
| **5.5 Dielectric Fluid** | ⚠️ | ❌ | Laptop: some use liquid cooling (gaming); Phone: N/A (too small) |
| **6.1 SEI Growth** | ✅ | ✅ | Identical chemistry; phone ages faster (higher $T_{\text{avg}}$ due to small thermal mass) |
| **6.2 Li Plating** | ✅ | ✅ | Phone: more prone (higher C-rate in small volume, faster charging) |
| **6.3 Calendar Aging** | ✅ | ✅ | Phone: higher $T$ → faster $\tau_{\text{cal}}$ decay |
| **6.4 Cycle Aging** | ✅ | ✅ | Phone: more cycles/year (daily full charge/discharge) |
| **6.5 Combined Aging** | ✅ | ✅ | Both; phone typically hits 80% in ~2 years vs laptop ~3–4 years |
| **7.1 Total Energy (Wh)** | ✅ | ✅ | Laptop: 40–100 Wh; Phone: 10–25 Wh |
| **7.2 Round-Trip Efficiency** | ✅ | ✅ | 88–96% (same chemistry) |
| **7.3 Power Density** | ✅ | ✅ | Phone: higher W/kg (small cell, high peak current for 5G/charging) |
| **7.4 Energy Density** | ✅ | ✅ | Same chemistry table applies |
| **8. Coupled System** | ✅ | ✅ | Laptop: full 6-physics; Phone: simplified (electro + thermal + structural only) |
| **9. Numerical (COMSOL)** | ✅ | ✅ | Laptop: 3D FEM (thermal + structural + fluid); Phone: 2D/3D thermal + structural (no fluid) |
| **10. Dimensionless Numbers** | ✅ | ⚠️ | Laptop: all 9 apply; Phone: skip $Re$, $Pe$ (no flow); keep $Bi$, $Fo$, $Nu$, $Pr$, $Da$, $\delta$ |

_____________________________________________________________________

## 1. Electrochemistry

### 1.1 Nernst Equation (Open-Circuit Voltage)

The equilibrium potential of a half-cell reaction is:

$$V_{OCV} = V^0 - \frac{RT}{nF}\ln\frac{a_{\text{red}}}{a_{\text{ox}}}$$

Where:
- $V^0$ = standard electrode potential (V)
- $R = 8.314\ \text{J·mol}^{-1}\text{·K}^{-1}$
- $T$ = absolute temperature (K)
- $n$ = number of electrons transferred
- $F = 96485\ \text{C·mol}^{-1}$ (Faraday constant)
- $a_{\text{red}}$, $a_{\text{ox}}$ = activities of reduced and oxidized species

For a Li-ion cell with concentration $c$ in the electrolyte:

$$V_{OCV}(SOC) = V^0 + \frac{RT}{F}\ln\frac{c_{Li^+}(x_{\text{anode}})}{c_{Li^+}(x_{\text{cathode}})}$$

### 1.2 Butler-Volmer Kinetics (Activation Overpotential)

The charge-transfer current density at the electrode-electrolyte interface:

$$j = j_0\left[\exp\left(\frac{\alpha_a F\eta}{RT}\right) - \exp\left(-\frac{\alpha_c F\eta}{RT}\right)\right]$$

Where:
- $j_0$ = exchange current density (A·m⁻²)
- $\alpha_a$, $\alpha_c$ = anodic/cathodic transfer coefficients ($\alpha_a + \alpha_c = 1$)
- $\eta = V - V_{OCV}$ = overpotential (V)

For small $\eta$ (linear regime):

$$j \approx \frac{4F^2j_0}{RT}\cdot\eta$$

### 1.3 Concentration Overpotential (Nernst Diffusion)

$$\eta_{\text{conc}} = \frac{RT}{nF}\ln\frac{c_{\text{surf}}}{c_{\text{bulk}}}$$

Where $c_{\text{surf}}$ is the Li⁺ concentration at the electrode surface and $c_{\text{bulk}}$ in the electrolyte.

### 1.4 Ohmic (Activation) Loss

$$\eta_{\text{ohm}} = I \cdot R_{\text{int}}$$

Where internal resistance decomposes as:

$$R_{\text{int}} = R_{\text{SEI}} + R_{\text{electrolyte}} + R_{\text{electrode}} + R_{\text{contact}}$$

### 1.5 Peukert's Law (Capacity Fade with Load)

$$C_{\text{eff}} = C_{\text{rated}}\cdot\left(\frac{I}{I_{\text{rated}}}\right)^{n-1}$$

Where $n$ = Peukert exponent (1.05–1.3 for Li-ion).

### 1.6 Thevenin Equivalent Circuit (2RC Model)

Terminal voltage:

$$V(t) = V_{OCV}(SOC) - I\cdot R_0 - V_{R1} - V_{R2}$$

With RC dynamics:

$$\tau_i = R_i C_i, \quad \frac{dV_{Ri}}{dt} + \frac{V_{Ri}}{\tau_i} = \frac{I}{C_i}$$

Solution for step current $I$:

$$V_{Ri}(t) = I\cdot R_i\left(1 - e^{-t/\tau_i}\right)$$

---

## 2. Thermal Physics

### 2.1 Joule Heating (Volumetric Heat Generation)

$$\dot{q}_{\text{gen}} = I^2 R_{\text{int}} + I\cdot V_{OCV}\cdot\left(\frac{\partial V_{OCV}}{\partial T}\right)$$

Decomposed:

| Term | Expression | Sign |
|------|-----------|------|
| Irreversible (Joule) | $I^2 R_{\text{int}}$ | Always + (heating) |
| Reversible (Entropic) | $IT\frac{\partial V_{OCV}}{\partial T}$ | ± (heating or cooling) |
| Overpotential (Butler-Volmer) | $I\cdot\eta_{\text{act}}$ | Always + |

### 2.2 Fourier's Law of Heat Conduction

$$\vec{q} = -k\nabla T$$

In 1D (through battery cell thickness $L$):

$$\frac{dT}{dx} = -\frac{q''}{k}$$

Where $k$ = thermal conductivity (W·m⁻¹·K⁻¹):

| Material | $k$ (W·m⁻¹·K⁻¹) |
|----------|-----------------|
| Graphite anode | ~150 (axial), ~5 (radial) |
| NMC cathode | ~2–5 |
| Electrolyte | ~0.1–0.2 |
| Aluminized pouch | ~0.1 |

### 2.3 Transient Heat Equation (3D)

$$\rho c_p \frac{\partial T}{\partial t} = \nabla\cdot\left(k\nabla T\right) + \dot{q}_{\text{gen}}$$

Where:
- $\rho$ = density (kg·m⁻³)
- $c_p$ = specific heat capacity (J·kg⁻¹·K⁻¹)

For a prismatic cell (1D approximation, thickness $L$):

$$\frac{\partial T}{\partial t} = \alpha \frac{\partial^2 T}{\partial x^2} + \frac{\dot{q}_{\text{gen}}}{\rho c_p}$$

Where $\alpha = k/(\rho c_p)$ = thermal diffusivity (m²·s⁻¹).

### 2.4 Newton's Law of Cooling (Convection Boundary)

$$q''_{\text{conv}} = h(T_s - T_\infty)$$

Where:
- $h$ = convective heat transfer coefficient (W·m⁻²·K⁻¹)
- $T_s$ = surface temperature
- $T_\infty$ = ambient temperature

Typical $h$ values:

| Mode | $h$ (W·m⁻²·K⁻¹) |
|------|-----------------|
| Natural convection (air) | 5–25 |
| Forced air | 25–250 |
| Liquid cooling (water) | 500–10,000 |
| Dielectric fluid (NOVEC) | 1,000–5,000 |

### 2.5 Arrhenius Equation (Reaction Rate vs Temperature)

$$k(T) = A\exp\left(-\frac{E_a}{RT}\right)$$

Where:
- $A$ = pre-exponential factor
- $E_a$ = activation energy (J·mol⁻¹)
- $R$ = gas constant

For Li-ion internal resistance:

$$R_{\text{int}}(T) = R_{\text{ref}}\exp\left[\frac{E_a}{R}\left(\frac{1}{T} - \frac{1}{T_{\text{ref}}}\right)\right]$$

Typical $E_a \approx 0.3$–$0.5$ eV for Li-ion.

### 2.6 Thermal Runaway (Self-Heating Criterion)

Critical condition (Frank-Kamenetskii):

$$\delta_{\text{crit}} = \frac{Q\cdot k\cdot L^2}{\lambda\cdot T_0^2} \approx 0.88$$

Where:
- $Q$ = adiabatic temperature rise
- $\lambda$ = thermal conductivity
- $L$ = characteristic length
- $T_0$ = initial temperature

When $\delta > 0.88$, self-heating outpaces dissipation → thermal runaway.

### 2.7 Biot Number (Lumped vs Distributed Analysis)

$$Bi = \frac{hL_c}{k}$$

- $Bi < 0.1$: Lumped capacitance (uniform temperature)
- $Bi > 0.1$: Distributed (spatial gradient significant)

For a 7 mm thick pouch cell: $Bi \approx \frac{25 \times 0.0035}{1} \approx 0.09$ → borderline lumped.

---

## 3. Structural Mechanics

### 3.1 Hooke's Law (Linear Elasticity)

$$\sigma = E\cdot\varepsilon$$

Where:
- $\sigma$ = stress (Pa)
- $E$ = Young's modulus (Pa)
- $\varepsilon$ = strain (dimensionless)

| Material | $E$ (GPa) |
|----------|-----------|
| Aluminum (pack housing) | 69 |
| Steel (structural frame) | 200 |
| Graphite (anode) | 1000 (axial) |
| NMC (cathode) | 100–150 |
| PEEK (VICTREX) | 9.5 |
| PPS (Ryton) | 5.5 |
| Kapton (PI) | 3.4 |

### 3.2 Thermal Stress (Bimetallic / CTE Mismatch)

$$\sigma_{\text{th}} = \frac{E\cdot\Delta\alpha\cdot\Delta T}{1 - \nu}$$

Where:
- $\Delta\alpha = \alpha_1 - \alpha_2$ (CTE mismatch, K⁻¹)
- $\Delta T$ = temperature change (K)
- $\nu$ = Poisson's ratio

For Al housing + Li-ion cell during charge (expansion ~3%):

$$\sigma_{\text{th}} = \frac{69\times10^9 \times (23-10)\times10^{-6} \times 40}{1-0.33} \approx 320\ \text{MPa}$$

### 3.3 Von Mises Yield Criterion

$$\sigma_{\text{vm}} = \sqrt{\frac{(\sigma_1 - \sigma_2)^2 + (\sigma_2 - \sigma_3)^2 + (\sigma_3 - \sigma_1)^2}{2}} \leq \sigma_y$$

### 3.4 Fatigue Life (Basquin Equation)

$$N_f = C\cdot\Delta\sigma^{-m}$$

Where:
- $N_f$ = cycles to failure
- $C$, $m$ = material constants
- $\Delta\sigma$ = stress amplitude

For Al 6061 (battery housing): $C \approx 1.2\times10^{12}$, $m \approx 9$.

### 3.5 Swelling Pressure (Pouch Cell)

$$P_{\text{swell}} = \frac{E_{\text{pouch}}\cdot\Delta\varepsilon}{1-\nu}\cdot\frac{t}{R}$$

Where:
- $\Delta\varepsilon$ = volumetric expansion strain (~2–5% for NMC)
- $t$ = wall thickness
- $R$ = radius of curvature

### 3.6 Euler Buckling (Cell-to-Cell Spacer)

$$P_{\text{crit}} = \frac{\pi^2 E I}{(KL)^2}$$

Where $I$ = second moment of area, $K$ = end-condition factor.

---

## 4. Electromagnetic (BMS)

### 4.1 Faraday's Law (Inductor in BMS)

$$V_L = L\frac{dI}{dt}$$

Energy stored:

$$E_L = \frac{1}{2}LI^2$$

### 4.2 Skin Effect (High-Frequency BMS Switching)

$$\delta = \sqrt{\frac{2}{\omega\mu\sigma}}$$

Where:
- $\omega = 2\pi f$ (rad/s)
- $\mu = \mu_0\mu_r$ (H/m)
- $\sigma$ = conductivity (S/m)

At 600 kHz in copper: $\delta \approx 0.084\ \text{mm}$

### 4.3 EMI Shielding (Mu-Metal / Invar Frame)

Shielding effectiveness:

$$SE = A + R + B \quad (\text{dB})$$

Where:
- $A$ = absorption loss
- $R$ = reflection loss
- $B$ = multiple reflection correction

For Mu-metal ($\mu_r \approx 100{,}000$): $SE > 60\ \text{dB}$ at 1–100 MHz.

### 4.4 Shunt Resistor (Manganin) — Precision Current Sense

$$V_{\text{shunt}} = I \cdot R_{\text{shunt}}$$

Temperature compensation:

$$R(T) = R_0[1 + \alpha(T - T_0)]$$

Manganin: $\alpha \approx 0.000017\ \text{K}^{-1}$ (near-zero over 0–50 °C).

### 4.5 PCB Trace Inductance (BMS Loop)

$$L_{\text{trace}} = \frac{\mu_0 l}{2\pi}\ln\left(\frac{2h}{w}\right)$$

Where $h$ = height above ground plane, $w$ = trace width, $l$ = trace length.

---

## 5. Fluid Dynamics (Thermal Management)

### 5.1 Navier-Stokes (Incompressible, Steady)

$$\rho(\vec{v}\cdot\nabla)\vec{v} = -\nabla p + \mu\nabla^2\vec{v} + \vec{f}$$

For laminar flow in a rectangular channel (coolant plate):

$$\vec{v} = \frac{1}{2\mu}\frac{dp}{dx}\left(y^2 - yh\right) \quad \text{(parabolic profile)}$$

### 5.2 Reynolds Number (Flow Regime)

$$Re = \frac{\rho v D_h}{\mu}$$

- $Re < 2300$: Laminar
- $2300 < Re < 4000$: Transitional
- $Re > 4000$: Turbulent

### 5.3 Nusselt Number (Convective Heat Transfer)

Laminar, fully developed, rectangular channel:

$$Nu = 7.54 \quad \text{(constant wall T)}$$

Turbulent (Dittus-Boelter):

$$Nu = 0.023\,Re^{0.8}\,Pr^{0.4}$$

Where $Pr = \frac{\mu c_p}{k}$ = Prandtl number.

### 5.4 Darcy-Weisbach (Pressure Drop)

$$\Delta p = f\frac{L}{D_h}\frac{\rho v^2}{2}$$

Where $f$ = Darcy friction factor:
- Laminar: $f = 64/Re$
- Turbulent (Blasius): $f = 0.316\,Re^{-0.25}$

### 5.5 Dielectric Fluid (NOVEC 7100) — Immersion Cooling

Properties at 25 °C:

| Property | Value |
|----------|-------|
| $\rho$ | 1,480 kg/m³ |
| $c_p$ | 1,330 J·kg⁻¹·K⁻¹ |
| $k$ | 0.058 W·m⁻¹·K⁻¹ |
| $\mu$ | 0.0013 Pa·s |
| $Pr$ | 29.5 |
| Boiling point | 49 °C (at 1 atm) |

Boiling heat transfer (Rohsenow):

$$q'' = h_{fg}^3 \rho_l^2 g \sigma \left(\frac{\Delta T_{sat}}{\mu_l}\right)^3$$

---

## 6. Materials Degradation

### 6.1 SEI Growth (Solid Electrolyte Interphase)

Thickness evolution (square-root model):

$$\delta_{\text{SEI}}(t) = \sqrt{2k_{\text{SEI}}\int_0^t I\,dt'}$$

Where $k_{\text{SEI}}$ = SEI growth rate constant (m²·s⁻¹·A⁻¹).

Capacity fade:

$$\frac{dQ_{\text{loss}}}{dt} = \frac{A\cdot M_{\text{Li}}}{F}\cdot\frac{d\delta_{\text{SEI}}}{dt}$$

### 6.2 Lithium Plating (Anode)

Critical current density (Huang model):

$$j_{\text{crit}} = \frac{D_{\text{Li}}\,c_{\text{bulk}}}{\delta_{\text{SEI}}}$$

Plating rate:

$$\frac{d\delta_{\text{Li}}}{dt} = \frac{M_{\text{Li}}}{\rho_{\text{Li}}\,F}\cdot\max(0,\ j - j_{\text{crit}})$$

### 6.3 Calendar Aging (Arrhenius)

$$\Delta Q_{\text{cal}}(t) = Q_0\left[1 - \exp\left(-\frac{t}{\tau_{\text{cal}}}\right)\right]$$

Where:

$$\tau_{\text{cal}} = \tau_0\exp\left(\frac{E_a}{RT}\right)$$

### 6.4 Cycle Aging (C-rate dependent)

$$\Delta Q_{\text{cyc}}(N) = Q_0\left(\frac{N}{N_{80}}\right)^k$$

Where $N_{80}$ = cycles to 80% capacity, $k \approx 0.5$–$1.0$.

### 6.5 Combined Aging Model

$$Q_{\text{usable}}(t) = Q_{\text{rated}} - \Delta Q_{\text{cal}}(t) - \Delta Q_{\text{cyc}}(N) - \Delta Q_{\text{SEI}}(t) - \Delta Q_{\text{plate}}(t)$$

---

## 7. System-Level Energy Balance

### 7.1 Total Energy (Wh)

$$E = \int_0^t V_{\text{term}}(\tau)\cdot I(\tau)\,d\tau$$

For constant current $I$:

$$E = I\cdot\int_0^t V_{OCV}(SOC(\tau))\,d\tau - I^2 R_{\text{int}}\cdot t - \sum_i I^2 R_i C_i \tau_i\left(1-e^{-t/\tau_i}\right)$$

### 7.2 Round-Trip Efficiency

$$\eta_{\text{RT}} = \frac{E_{\text{discharge}}}{E_{\text{charge}}} = \frac{\int V_{\text{dis}}\,I\,dt}{\int V_{\text{chg}}\,I\,dt}$$

Typical: 88–96% for Li-ion at 1C.

### 7.3 Power Density

$$P_{\text{peak}} = \frac{V_{\text{nom}}\cdot I_{\text{max}}}{m_{\text{cell}}} \quad (\text{W/kg})$$

### 7.4 Energy Density

$$e = \frac{E_{\text{rated}}}{m_{\text{cell}}} \quad (\text{Wh/kg})$$

| Chemistry | $e$ (Wh/kg) | $P_{\text{peak}}$ (W/kg) |
|-----------|-------------|--------------------------|
| LFP | 90–160 | 300–600 |
| NMC 111 | 150–200 | 300–500 |
| NMC 811 | 200–260 | 400–700 |
| NCA | 200–270 | 300–600 |
| Li-S (R&D) | 400–500 | 100–300 |
| Li-Air (R&D) | 500–1100 | 50–200 |

---

## 8. Coupled Multi-Physics Summary

| Physics | Governing Equation | Coupling to |
|---------|-------------------|-------------|
| Electrochemical | Butler-Volmer + Nernst | Thermal (Joule heat), Structural (swelling) |
| Thermal | Fourier + Navier-Stokes | Electrochemical (Arrhenius), Structural (CTE) |
| Structural | Hooke + Von Mises + Fatigue | Thermal (stress), Electrochemical (mechanical degradation) |
| Electromagnetic | Maxwell + Faraday | Thermal (eddy current loss), Fluid (pump motor) |
| Fluid | Navier-Stokes + Darcy-Weisbach | Thermal (convection), Structural (vibration) |
| Materials | Arrhenius + SEI + Plating | Electrochemical (capacity fade), Thermal (runaway) |

### Full Coupled System (Weak Form)

Find $T(\vec{x},t)$, $\phi(\vec{x},t)$, $\vec{u}(\vec{x},t)$, $\vec{v}(\vec{x},t)$, $c_{\text{Li}^+}(\vec{x},t)$ such that:

$$\begin{cases}
\rho c_p \frac{\partial T}{\partial t} = \nabla\cdot(k\nabla T) + I^2 R_{\text{int}} + IT\frac{\partial V_{OCV}}{\partial T} \\[6pt]
\nabla\cdot(\sigma\nabla\phi) = 0 \quad \text{(electrode potential)} \\[6pt]
\rho\frac{\partial \vec{v}}{\partial t} + \rho(\vec{v}\cdot\nabla)\vec{v} = -\nabla p + \mu\nabla^2\vec{v} \\[6pt]
\rho c_p\left(\frac{\partial T}{\partial t} + \vec{v}\cdot\nabla T\right) = k\nabla^2 T \\[6pt]
\frac{\partial \sigma}{\partial t} = \lambda:\varepsilon \quad \text{(viscoelastic)} \\[6pt]
\frac{\partial c_{\text{Li}^+}}{\partial t} + \nabla\cdot(-D\nabla c_{\text{Li}^+}) = R_{\text{BV}}(c, \eta)
\end{cases}$$

With boundary conditions:
- $\vec{n}\cdot(k\nabla T) = h(T_s - T_\infty)$ (convection)
- $\vec{n}\cdot(-D\nabla c) = j/F$ (flux at electrode)
- $\vec{v} = 0$ (no-slip at walls)
- $\sigma\cdot\vec{n} = \vec{t}$ (traction on structural boundaries)

---

## 9. Numerical Solution Parameters

| Parameter | Value | Method |
|-----------|-------|--------|
| Time step ($\Delta t$) | 0.1–1 s | Explicit RK4 / Implicit BDF2 |
| Spatial mesh ($\Delta x$) | 0.1–1 mm | FEM (COMSOL / FEniCS) |
| Convergence tol | $10^{-6}$ | Newton-Raphson |
| Coupling scheme | Partitioned (electro-thermal-mechanical) | Dirichlet-Neumann iteration |
| Solver | MUMPS / PARDISO | Sparse direct |
| Nonlinear (Butler-Volmer) | Newton with line search | Damped iteration |
| Fluid (if conjugate) | SIMPLE / PISO | Pressure-velocity coupling |

---

## 10. Key Dimensionless Numbers (Battery Context)

| Number | Formula | Typical Value | Meaning |
|--------|---------|---------------|---------|
| Biot ($Bi$) | $hL_c/k$ | 0.01–0.5 | Lumped vs distributed |
| Fourier ($Fo$) | $\alpha t/L^2$ | 0.1–10 | Transient conduction |
| Nusselt ($Nu$) | $hL_c/k_{\text{fluid}}$ | 7–1000 | Convection strength |
| Reynolds ($Re$) | $\rho v D/\mu$ | 100–10,000 | Laminar vs turbulent |
| Prandtl ($Pr$) | $\mu c_p/k$ | 3–3000 | Momentum vs thermal diffusion |
| Damköhler ($Da$) | $k_{\text{rxn}}\tau_{\text{diff}}$ | 0.1–100 | Reaction vs diffusion |
| Péclet ($Pe$) | $vL/D$ | 0.01–10 | Advection vs diffusion |
| Biot-thermal ($Bi_T$) | $hL/\lambda$ | 0.01–10 | Surface vs internal resistance |
| Frank-Kamenetskii ($\delta$) | $QkL^2/(\lambda T_0^2)$ | <0.88 (stable) | Thermal runaway threshold |

