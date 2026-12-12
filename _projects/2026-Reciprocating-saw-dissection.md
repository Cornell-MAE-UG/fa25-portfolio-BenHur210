---
layout: project
title: Reciprocating Saw Dissection
description: MAE 3260 final project – teardown and system modeling of a Ryobi RJ162V reciprocating saw
image: /assets/images/saw-teardown-side.jpg
imagealt: Opened Ryobi RJ162V reciprocating saw with labeled components
technologies: [Oscilloscope measurement, High-speed video (120 fps), State-space modeling, Kinematic analysis]
---

*MAE 3260 (System Dynamics), Fall 2026. Completed in collaboration with Will Wood and Nora Mullen.*

## Overview

The goal of this project was to take apart a mechanical system we didn't yet understand and work out how its inputs relate to its outputs, so that we could model it. We chose a **Ryobi RJ162V reciprocating saw**: it packs AC power electronics, a universal motor, a gear reduction and a linkage into one handheld tool.

**Power path:** 120 V AC → potentiometer + RC circuit + triac → universal motor → gear reduction → Scotch yoke → blade

The project has two halves: **electrical** (how speed setting and motor voltage set the stroke rate) and **mechanical** (teardown, mechanism identification and blade kinematics).

| Key result | Value |
|---|---|
| Speed modes tested | 6 |
| Peak measured stroke rate | 47.62 Hz |
| Difference from rated 2800 SPM | +2.04% |
| Peak blade velocity | 4.51 m/s |
| Peak blade acceleration | 1350 m/s² |
| Linear voltage–speed fit | R² = 0.965 |

![Opened saw with labeled components]({{ '/assets/images/saw-teardown-side.jpg' | relative_url }})
*The opened saw, with the speed control board, brushes, guide blocks and shoe assembly labeled.*

---

## Part 1: Motor Output vs. Voltage

### Method

We filmed the Scotch yoke at 120 fps and counted 10 revolutions against elapsed time to get the output frequency (strokes per second) at each speed setting. At the same time, an oscilloscope across the motor terminals recorded the peak-to-peak voltage of the AC supply signal.

![Peak-to-peak voltage vs. speed mode]({{ '/assets/images/saw-chart-voltage-vs-mode.png' | relative_url }})
*Peak-to-peak voltage vs. speed mode.*

![Output frequency vs. speed mode]({{ '/assets/images/saw-chart-output-vs-mode.png' | relative_url }})
*Output frequency vs. speed mode.*

![Output vs. voltage with linear fit]({{ '/assets/images/saw-chart-output-vs-voltage-fit.png' | relative_url }})
*Output vs. voltage with linear fit: f = 0.124·V<sub>pp</sub> + 4.2, R² = 0.965.*

### Results

| Speed mode | V<sub>p-p</sub> (V) | Output (Hz) | Est. resistance (Ω)* |
|---|---|---|---|
| 1 | 221.25 | 30.30 | 34.04 |
| 2 | 221.25 | 33.33 | 34.04 |
| 3 | 262.50 | 35.71 | 40.38 |
| 4 | 307.50 | 43.48 | 47.31 |
| 5 | 341.88 | 45.45 | 52.60 |
| 6 | 345.00 | 47.62 | 53.08 |

*\*Supply frequency was 60 Hz in every mode. Resistance is V<sub>p-p</sub> / 6.5 A, which assumes the motor's rated current stays constant. In reality it doesn't. We couldn't find a spec sheet for this exact motor.*

### Discussion

Every relationship came out close to linear. That makes sense, because the speed wheel is a potentiometer: it varies resistance linearly, and the speed detents are spaced at equal angles, so the voltage steps should be roughly evenly spaced too. Higher voltage gave higher output, as expected. The apparent resistance also rose with voltage. The most likely cause is back-EMF, which grows as the motor spins faster.

The odd part is the ends of the range: modes 1/2 and 5/6 show almost no difference in peak-to-peak voltage. We think that's because we measured the main signal wave. A second, higher-frequency component riding on the signal had a clearly larger amplitude in mode 2 than in mode 1.

![Speed mode 1 oscilloscope trace]({{ '/assets/images/saw-scope-mode1.jpg' | relative_url }})
*Speed mode 1 oscilloscope trace.*

![Speed mode 2 oscilloscope trace]({{ '/assets/images/saw-scope-mode2.jpg' | relative_url }})
*Speed mode 2 oscilloscope trace. The superimposed component is larger.*

### How the speed control works: triac phase control

Tracing the circuit showed that the speed wheel drives a potentiometer. That potentiometer is the resistor in an RC circuit feeding the gate of a **triac**. Resistance sets how fast the capacitor charges, and the charge time sets how late in each AC half-cycle the triac turns on. At low speed settings the triac fires late and most of each half-cycle is cut off. That's why the low-speed waveforms look like someone switched off half of the sine wave.

### Toward a state-space model

An empirical fit to our data gives a simple linear model, ω ≈ C·V with C = 0.124. A universal motor on AC is more complicated than that, though. With field flux that is linear in current:

- Electrical: L·di/dt + R·i + e<sub>b</sub> = v(t)
- Mechanical: J·dω/dt = T<sub>e</sub> − T<sub>load</sub>(ω)
- Back-EMF: e<sub>b</sub> = K<sub>e</sub>·ω·i
- Electromagnetic torque: T<sub>e</sub> = K<sub>m</sub>·i²

Taking the states x<sub>1</sub> = i and x<sub>2</sub> = ω gives a nonlinear state-space model:

- ẋ<sub>1</sub> = (1/L)·(u(t) − R·x<sub>1</sub> − K<sub>e</sub>·x<sub>1</sub>·x<sub>2</sub>)
- ẋ<sub>2</sub> = (1/J)·(K<sub>m</sub>·x<sub>1</sub>² − b·x<sub>2</sub> − τ<sub>L</sub>)

We had no way to measure the motor's inductance L, so we couldn't fit this model to our measurements. The linear fit describes the data well, but it doesn't capture the physics.

---

## Part 2: Mechanical Teardown

We disassembled the saw to find the parts that turn the armature's rotation into the blade's reciprocating motion. Each part was checked against the manufacturer's exploded parts diagram, which let us map the mechanism, its motion constraints, and what contributes to the system's inertia.

<div style="display:flex;gap:12px;">
  <img src="{{ '/assets/images/saw-teardown-motor.jpg' | relative_url }}" alt="Motor field, armature and bearing retainer" style="width:50%;border-radius:8px;">
  <img src="{{ '/assets/images/saw-teardown-yoke.jpg' | relative_url }}" alt="Drive head with yoke plate, guide blocks and saw bar assembly" style="width:50%;border-radius:8px;">
</div>
*Left: motor field, armature and bearing retainer. Right: drive head with the gear, pin, roller bearing, saw bar assembly and guide blocks.*

| Component | Ref # | Function |
|---|---|---|
| Armature (rotor) | 34 | Rotational input to the mechanical system |
| Gear assembly | 14 | Transfers rotation and reduces angular velocity |
| Pin assembly | 14 | Carries motion from the gear to the saw bar assembly |
| Gear shaft | 18 | Supports the gear assembly's rotation |
| Roller bearing | 13 | Cuts friction between the pin and the saw bar slot |
| Saw bar assembly (SBA) | 10 | Transmits reciprocating motion to the blade |
| Guide block | 9 | Constrains the SBA to linear motion |
| Yoke plate | 11 | Supports and aligns the mechanism |
| Block front cover | 1 | Secures the front guide block |
| Plate rear cover | 8 | Secures the second guide block |
| Shoe assembly | 29 | Braces the saw against the workpiece |
| Saw blade | 30 | Does the cutting and takes the external cutting forces |

### The Scotch yoke

The saw converts rotation into linear motion with a **Scotch yoke**. The armature drives the gear assembly, which swings the pin around the gear shaft. A roller bearing on the pin rides in a transverse slot in the saw bar, and the guide blocks only let the bar move in a straight line.

The result: **one gear revolution produces exactly one full stroke cycle**, and at constant speed the bar's displacement is a pure sinusoid. That means the whole mechanism can be described by the gear's angular position, velocity and acceleration. Those in turn give the inertial forces on the reciprocating parts and the equivalent inertia reflected back to the armature.

![Scotch yoke schematic]({{ '/assets/images/saw-scotch-yoke-sketch.jpg' | relative_url }})
*Scotch yoke schematic: pin radius r, gear angle θ<sub>g</sub>, linear displacement x.*

**Manufacturer specifications**

| Parameter | Value |
|---|---|
| Stroke length, L | 1-3/16 in = 0.0302 m |
| Max stroke rate, n<sub>g</sub> | 2800 SPM = 46.67 Hz |
| Supply voltage | 120 V AC, 60 Hz |
| Rated current | 6.5 A |
| Total saw mass | 2.858 kg |

### Gear reduction

The armature drives the gear through a reduction with ratio G = N<sub>g</sub>/N<sub>m</sub> = ω<sub>m</sub>/ω<sub>g</sub>. Assuming negligible gear losses: θ<sub>g</sub> = θ<sub>m</sub>/G, ω<sub>g</sub> = ω<sub>m</sub>/G, α<sub>g</sub> = α<sub>m</sub>/G, and τ<sub>g</sub> = G·τ<sub>m</sub>. Since one gear revolution is one stroke, ω<sub>g</sub> = 2πf.

| Speed mode | f (Hz) | ω<sub>g</sub> (rad/s) |
|---|---|---|
| 1 | 30.30 | 190.38 |
| 2 | 33.33 | 209.42 |
| 3 | 35.71 | 224.37 |
| 4 | 43.48 | 273.19 |
| 5 | 45.45 | 285.57 |
| 6 | 47.62 | 299.20 |

The rated 2800 SPM corresponds to ω<sub>g,max</sub> = 2800·2π/60 = 293.22 rad/s. Our top measured speed was 299.20 rad/s, **2.04% above spec**. That's close agreement, and it gives us confidence in the high-speed-video method.

---

## Part 3: Blade Kinematics

The pin radius is half the stroke: r = L/2 = 0.01508 m. Measuring displacement from mid-stroke:

- x = r·cos θ<sub>g</sub>
- ẋ = −r·ω<sub>g</sub>·sin θ<sub>g</sub>
- ẍ = −r·ω<sub>g</sub>²·cos θ<sub>g</sub> − r·α<sub>g</sub>·sin θ<sub>g</sub>

During sustained cutting we assume constant speed (α<sub>g</sub> = 0, θ<sub>g</sub> = ω<sub>g</sub>t), so the bar undergoes simple harmonic motion: x(t) = r·cos(ω<sub>g</sub>t), with peak magnitudes |x|<sub>max</sub> = r, |ẋ|<sub>max</sub> = r·ω<sub>g</sub>, and |ẍ|<sub>max</sub> = r·ω<sub>g</sub>².

| Speed mode | Max velocity (m/s) | Max acceleration (m/s²) |
|---|---|---|
| 1 | 2.87 | 546.6 |
| 2 | 3.16 | 661.4 |
| 3 | 3.38 | 759.2 |
| 4 | 4.12 | 1125.6 |
| 5 | 4.31 | 1229.9 |
| 6 | 4.51 | 1350.1 |

![Normalized kinematic response]({{ '/assets/images/saw-kinematic-response.png' | relative_url }})
*Normalized displacement, velocity and acceleration over one gear revolution.*

Velocity peaks at mid-stroke and acceleration peaks at the stroke ends. Because acceleration scales with ω<sub>g</sub>², going from speed 1 to speed 6 raises blade speed by about 57% but nearly **2.5×** the peak acceleration, and with it the inertial loads on the pin, bearing and guide blocks.

---

## Limitations

- **Constant-current assumption:** the resistance estimates assume a constant 6.5 A, so they mix true resistance with back-EMF effects.
- **Unknown inductance:** without L, the nonlinear universal-motor model couldn't be fit to our data.
- **No motor spec sheet:** we couldn't find published motor parameters for this exact saw.

**Reference:** [Ryobi RJ162V manual](https://www.manualslib.com/manual/143120/Ryobi-Rj162v.html?page=7#manual)
