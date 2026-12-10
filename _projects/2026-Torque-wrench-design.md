---
layout: project
title: Torque Wrench Design and FEM Analysis
description: MAE 3270 design project – 600 in-lbf indicating torque wrench
image: /assets/images/torque-cad.png
imagealt: CAD model of the revised torque wrench
technologies: [MATLAB, Autodesk Fusion, Ansys Mechanical, Ansys Granta]
---

*MAE 3270 (Mechanics of Engineering Materials), Fall 2026. Completed in collaboration with Will.*

## Overview

The goal of this project was to design a non-ratcheting, 3/8 in drive, horizontally indicating torque wrench rated for **600 in-lbf**. The torque is read from the bending deflection of the handle, so the design aims to **maximize deflection** (sensitivity) while making sure the wrench does not fail from static loading, crack growth or fatigue.

**Requirements**

| Requirement | Target |
|---|---|
| Load-point deflection at 600 in-lbf | ≥ 1 in |
| Safety factor, yield / brittle failure | X<sub>o</sub> ≥ 2 |
| Safety factor, crack growth (0.04 in initial crack) | X<sub>K</sub> ≥ 2 |
| Fatigue safety factor (±600 in-lbf, 10<sup>5</sup> cycles) | X<sub>S</sub> ≥ 1.5 |

Secondary goals were low cost, good machinability, low weight, recyclability and corrosion resistance.

**Process:** hand calculations (beam theory) in MATLAB → FEM of a provided baseline design in Ansys → iterate material and dimensions by hand → CAD of the improved design in Fusion → FEM of the improved design in Ansys.

---

## Part 1: Baseline Design

The baseline design is an M42 steel handle, 16 in long, 0.45 in wide and 0.5 in thick.

### Results

| | Hand calculation | FEM (Ansys) |
|---|---|---|
| Max normal stress | 35.6 ksi | 96.2 ksi tension / −81.3 ksi compression (peak at the drive junction) |
| Load-point deflection | 0.421 in | 0.467 in |

![Baseline design, normal stress along the handle]({{ '/assets/images/torque-baseline-normal-stress.png' | relative_url }})
*Baseline design, normal stress along the handle axis (Pa). Peaks of 6.63 × 10<sup>8</sup> Pa (96.2 ksi) and −5.61 × 10<sup>8</sup> Pa (−81.3 ksi) occur where the handle meets the drive.*

![Baseline design, lateral deflection]({{ '/assets/images/torque-baseline-deformation.png' | relative_url }})
*Baseline design, lateral (X) deflection (m). Maximum 0.01185 m (0.467 in) at the load point.*

![Baseline design, equivalent stress]({{ '/assets/images/torque-baseline-stress.png' | relative_url }})
*Baseline design, equivalent (von Mises) stress, for reference.*

### Discussion

**How do the FEM and hand-calculated maximum normal stresses compare?**
The FEM peak normal stress (96.2 ksi) is almost three times the 35.6 ksi from beam theory, but it occurs at the junction between the drive and the handle, not in the handle itself. Three effects that beam theory ignores combine there: the drive carries the full torque in torsion, the change in cross-section creates a stress concentration, and the edge of the fixed support acts as a stress *singularity* whose peak keeps rising as the mesh is refined. Away from the drive, along the handle, the FEM stress agrees closely with the hand calculation.

**How do the FEM and hand-calculated displacements compare?**
They agree reasonably well: the FEM load-point deflection (0.467 in) is about 11% larger than the hand calculation (0.421 in). The hand calculation treats the handle as a cantilever perfectly clamped at the drive. In the FEM model, only the upper 0.4 in of the drive is fixed, so the drive itself bends and twists slightly, and the model also captures shear deformation. Both effects make the FEM deflection somewhat larger than the beam-theory value.

---

## Part 2: Revised Design

The baseline fails the deflection (0.421 in) and crack-growth (X<sub>K</sub> = 1.06) requirements. Switching from steel to aluminum lowers the stiffness (E drops from 32 Msi to about 10 Msi), which increases deflection, and a longer handle increases it further. The cross-section was then sized so every safety factor still passes.

### CAD Model

![CAD model of the revised torque wrench]({{ '/assets/images/torque-cad.png' | relative_url }})
*Revised design in Autodesk Fusion.*

![Dimensioned drawing of the revised torque wrench]({{ '/assets/images/torque-drawing.png' | relative_url }})
*Dimensioned drawing (inches).*

**Key dimensions**

| Dimension | Value |
|---|---|
| Length, drive center to end of handle (L) | 32 in |
| Handle width, in the bending direction (b) | 0.6 in |
| Handle height, parallel to the drive axis (h) | 1.1 in |
| Drive | 0.38 in (3/8 in) square, 0.4 in tall |
| Fillet, drive to handle | R 0.1 in |

### Material: Aluminum 296.0, Permanent Mold Cast, T6

Properties from Ansys Granta. Where Granta gives a range, the design uses the conservative (lower) value.

| Property | Granta range | Value used |
|---|---|---|
| Young's modulus, E | 9.95 – 10.4 × 10<sup>6</sup> psi | 9.95 × 10<sup>6</sup> psi |
| Yield strength | 24.7 – 27.3 ksi | 24.7 ksi |
| Tensile strength | 40 – 44 ksi | – |
| Poisson's ratio | 0.322 – 0.338 | – |
| Fracture toughness, K<sub>IC</sub> | 24.3 – 28.1 ksi·√in | 24.3 ksi·√in |
| Fatigue strength (10<sup>5</sup> cycles, R = −1) | ≈ 14 – 20 ksi (Granta fatigue model) | 14.0 ksi |
| Density | 0.100 – 0.102 lb/in³ | 0.101 lb/in³ |
| Price | $1.41 – 1.56 /lb | – |

Aluminum was chosen because its low modulus gives a large deflection without an excessively long handle, and its fracture toughness easily clears the crack-growth requirement. It is also inexpensive and roughly a third the density of steel. Fatigue strength is the limiting requirement for this design.

### Hand Calculations

Treating the handle as a cantilever loaded at its end by P = T/L:

- Bending stress: σ = Mc/I, with I = hb³/12 and c = b/2
- Load-point deflection: δ = PL³ / (3EI)
- Crack growth: K = Yσ√(πa), with Y = 1.12 and a = 0.04 in

| Check | Result | Requirement | |
|---|---|---|---|
| Max normal stress | 9.09 ksi | – | |
| Load-point deflection | **1.04 in** | ≥ 1 in | ✅ |
| Yield safety factor | **2.72** | ≥ 2 | ✅ |
| Crack-growth safety factor | **6.73** | ≥ 2 | ✅ |
| Fatigue safety factor | **1.54** | ≥ 1.5 | ✅ |

<details markdown="1">
<summary><strong>MATLAB code</strong> (click to expand)</summary>

{% highlight matlab %}
clear; clc;

%%% Define variables %%%
T = 600;             % bending moment (lbf-in)
h = 1.1;             % Height (in)
b = 0.6;             % Width (in)
L = 32;              % Length (in)
c = b/2;             % Neutral axis to outermost fiber (in)
I = (h * b^3)/12;    % Area moment of inertia (in^4)
N = 100000;          % Loading cycles
E = 9950000;         % Young's modulus (psi)

%%% Normal failure %%%
sign = 24700 / 2;    % Allowable normal stress (psi)
T_normal = sign * I/c;

%%% Crack failure %%%
a = 0.04;            % Crack length (in)
Y = 1.12;            % Geometry correction factor
KI = 24300 / 2;      % Allowable fracture toughness
sig_crack = KI / (Y * sqrt(pi*a));
T_crack = sig_crack * I/c;

%%% Fatigue failure %%%
sigf = 14000 / 1.5;  % Allowable fatigue stress (psi)
T_cycle = sigf * I/c;

%%% Deflection %%%
P = T/L;             % Applied force (lbf)
Delta = (P * L^3)/(3 * E * I);

%%% Results %%%
T_allow = min([T_normal, T_crack, T_cycle]);

fprintf('Normal failure: %.2f lbf-in\n', T_normal);
fprintf('Crack failure: %.2f lbf-in\n', T_crack);
fprintf('Fatigue failure: %.2f lbf-in\n', T_cycle);
fprintf('Allowable moment: %.2f lbf-in\n', T_allow);
fprintf('Deflection: %.4f in\n', Delta);

%%% Design requirements %%%
Normal_pass = T_normal >= T;
Crack_pass = T_crack >= T;
Fatigue_pass = T_cycle >= T;
Deflection_pass = Delta >= 1;

Design_pass = Normal_pass && Crack_pass && ...
    Fatigue_pass && Deflection_pass;
{% endhighlight %}

**Output**

```
Normal failure: 815.10 lbf-in
Crack failure: 2019.75 lbf-in
Fatigue failure: 616.00 lbf-in
Allowable moment: 616.00 lbf-in
Deflection: 1.0395 in
```

</details>

The script divides each material limit by its required safety factor and reports the largest torque the wrench can carry for each failure mode. Every allowable torque is above the 600 in-lbf rating, so the design passes. Fatigue governs at 616 in-lbf.

### FEM Setup

- **Geometry:** STEP export from Fusion, split into handle, fillet region and drive bodies, joined with bonded contacts
- **Material:** Aluminum 296.0
- **Mesh:** body sizing, refined at the drive
- **Boundary conditions:** fixed support on the upper 0.4 in of the drive; lateral force F = T/L = 18.75 lbf at the end of the handle

![Loads and boundary conditions]({{ '/assets/images/torque-revised-bcs.png' | relative_url }})
*Loads and boundary conditions. A: fixed support on the upper 0.4 in of the drive. B: 83.4 N (18.75 lbf) lateral force at the end of the handle, giving 600 in-lbf about the drive.*

### FEM Results

![Revised design, total deformation]({{ '/assets/images/torque-revised-deformation.png' | relative_url }})
*Revised design, total deformation. Maximum 1.26 in at the end of the handle.*

![Revised design, equivalent stress]({{ '/assets/images/torque-revised-stress.png' | relative_url }})
*Revised design, equivalent (von Mises) stress.*

![Revised design, normal stress along the handle]({{ '/assets/images/torque-revised-normal-stress.png' | relative_url }})
*Revised design, normal stress along the handle axis (psi). Peaks of 64.3 ksi and −64.8 ksi occur at the drive junction. Along the handle, the stress stays within roughly ±7 to 21 ksi.*

![Revised design, lateral deflection]({{ '/assets/images/torque-revised-directional-deformation.png' | relative_url }})
*Revised design, lateral (X) deflection. Maximum 1.26 in at the load point.*

| | Hand calculation | FEM (Ansys) |
|---|---|---|
| Max normal stress | 9.09 ksi | 64.3 ksi tension / −64.8 ksi compression (peak at the drive junction) |
| Load-point deflection | 1.04 in | **1.26 in** ✅ |

The FEM confirms the deflection requirement: the wrench deflects 1.26 in at the rated torque, which is above the 1 in target.

The FEM deflection is about 20% larger than the hand calculation. Beam theory assumes the handle is rigidly clamped at the center of the drive, while in the model the drive itself flexes above the fixed region, which adds rotation at the base of the handle. The model also includes shear deformation, which beam theory neglects. Both effects make the real wrench more compliant, which helps sensitivity.

The peak stress in the model sits at the base of the drive, not in the handle. The 3/8 in square drive carries the full 600 in-lbf as **torsion**, which gives a shear stress of roughly τ = T / (0.208 a³) ≈ 53 ksi, or about 90 ksi equivalent stress, before any concentration from the fillet and the edge of the fixed support. That is well above the yield strength of aluminum, and beam theory for the handle doesn't capture it at all. In a real wrench, the drive would be a hardened steel insert pressed or pinned into the aluminum handle, which is how commercial beam-type torque wrenches are built. The handle itself, which is what the hand calculations design, stays well below the allowable stresses.

### Weight, Cost and Sustainability

| | |
|---|---|
| Weight | ≈ 2.1 lb (volume ≈ 21.1 in³ × 0.100 – 0.102 lb/in³) |
| Material cost | ≈ $3.00 – 3.35 (2.1 lb × $1.41 – 1.56/lb) |
| Recyclable | Yes. About 34% of current supply is recycled. It can't be functionally recycled back into the same alloy grade. |
| Machinability | Machining speed 190 sfm. Weldability is poor (post-weld heat treatment required). |
| Corrosion resistance | Fresh water: excellent. Salt water: acceptable. Susceptible to stress corrosion cracking. |
| Critical materials | Contains > 5 wt% critical elements (Granta flag) |

Aluminum 296.0 is cheap, light and holds up well against fresh water, which suits a hand tool. The main drawbacks are its susceptibility to stress corrosion cracking under sustained load, which matters for a part that is repeatedly stressed, and the critical-materials flag.

---

## Reflection

**What other environmental, economic, safety or aesthetic factors would you consider in a design you were going to manufacture and sell?**
**[DRAFT – edit to your own words]** Ergonomics matter a lot: a 32 in handle is long, so grip comfort, overall size and storage would need attention. Safety would include how the wrench fails if overloaded (bending rather than snapping), calibration drift over time, and readability of the scale. On the economic side, I would consider manufacturing method and volume (casting vs. machining from bar stock), finishing, and packaging. Environmentally, I would look at the energy used in production, the use of recycled aluminum, and end-of-life recycling.

**What additional information, knowledge and skills would you need to fully design, cost and manufacture this wrench?**
**[DRAFT]** I would need to understand manufacturing processes and their tolerances, real cost quotes from suppliers, design for manufacturing and assembly, the indicator mechanism and calibration, and relevant standards such as ISO 6789 for hand torque tools. I would also need test data on real parts, since material properties from a database don't capture variation from processing.

**Beyond Google and AI, how would you acquire that knowledge?**
**[DRAFT]** I would talk to experienced engineers and machinists, contact material suppliers and manufacturers for data and quotes, read standards and technical handbooks (ASM handbooks, Machinery's Handbook), take relevant courses, and build and test prototypes to check my assumptions.

**Why is lifelong learning essential for engineers, and how will you approach it?**
**[DRAFT]** Tools, materials and standards keep changing, and this project showed how much a first-cut design leaves out. I plan to keep learning through project teams and hands-on work, asking more experienced people for feedback, and taking on projects slightly outside what I already know.
