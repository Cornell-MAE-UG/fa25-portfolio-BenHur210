---
layout: project
title: "Fluid Mechanical Dissection: Gas-Powered Tiller"
description: MAE 3230 teardown of a 43cc two-stroke tiller, following the fuel, air and energy from tank to tines
technologies: [Mechanical teardown, Bernoulli / Venturi analysis, Compressible flow, Forced convection, Video production]
---

*MAE 3230 (Fluid Mechanics), Fall 2026. Completed with Brandon Chiang, Ashlyn Roeder, Nora Mullen and Will Wood; I presented the spark timing and clutch sections.*

<nav class="section-nav" markdown="1">
**On this page**
1. [Videos](#videos)
2. [Overview](#overview)
3. [Carburetor](#carburetor)
4. [Engine and piston](#engine-and-piston)
5. [Impeller and flywheel](#impeller-and-flywheel)
6. [Centrifugal clutch](#centrifugal-clutch)
7. [Conclusion](#conclusion)
</nav>

## Videos

{% include youtube.html id="IUVB7JUiBcw" title="Explanation video: following the fuel, air and energy through the tiller, component by component." %}

{% include youtube.html id="NBsFNF1ilQ0" title="Teardown: a photo sequence of us taking the tiller apart, from the outer housing down to the crankshaft." %}

| At a glance | |
|---|---|
| Device | Garden tiller with a 43cc gasoline engine |
| Engine type | Single-cylinder, two-stroke (one power stroke per revolution) |
| Fuel | 50:1 gasoline/oil premix |
| Fuel metering | Diaphragm carburetor (Venturi) |
| Ignition | Flywheel magneto, keyed to the crankshaft |
| Cooling | Forced air from the flywheel/impeller fan |
| Drive | Centrifugal clutch to the tilling tines |

---

## Overview

For our fluid mechanical dissection we took apart a garden tiller powered by a 43cc gasoline engine. The tiller converts the chemical energy stored in gasoline into rotational mechanical energy, which spins the tines that break up the soil. Almost every step of that conversion is a fluid mechanics problem: pressure differentials, fuel and air mixing, compressible flow and forced-air cooling.

The path through the machine looks like this:

**Fuel tank → fuel lines → carburetor (mixes with air) → cylinder (compression, ignition, expansion) → crankshaft → tines, cooling fan and ignition, with exhaust gases leaving through the muffler**

A 50:1 mixture of gasoline and oil flows from the tank through the fuel lines into the carburetor, where it mixes with atmospheric air before entering the engine. The mixture is compressed and ignited, and the resulting pressure rise drives the piston and turns the crankshaft. That rotation does several jobs at once: it drives the tines, spins a fan that cools the engine, and times the spark for the next cycle. The rest of this page follows the fluid and the energy through each component in turn, starting with the carburetor.

---

## Carburetor

### The Venturi principle

A carburetor is a Venturi: a converging–diverging passage that draws a secondary fluid (here, fuel) into an airstream. It does this by raising the air's dynamic pressure, which lowers its static pressure. For steady, incompressible, inviscid flow along a streamline, Bernoulli's equation says the total (stagnation) pressure stays constant:

<p style="text-align:center"><em>p</em> + &frac12;<em>&rho;V</em><sup>2</sup> = <em>p</em><sub>0</sub> = constant</p>

Far upstream of the carburetor the air is essentially at rest, so its stagnation pressure is atmospheric. As the passage narrows toward the throat, continuity forces the air to speed up; dynamic pressure rises, so static pressure must fall below atmospheric. That pressure difference pulls fuel in through a small port normal to the flow, where it is broken up and mixed into the airstream.

The geometry resembles a rocket nozzle, with a converging section followed by a diverging one. The throat area sets how far the pressure drops, and therefore how much fuel is drawn in. On our tiller this is adjustable with the **choke**, a plate that slides over the carburetor inlet to change the effective throat area and, with it, the air–fuel ratio. After the throat, the diverging section slows the mixture and recovers pressure gradually on its way to the cylinder, reducing losses and keeping the throat pressure low.

### Diaphragm metering

The carburetor on our tiller is a **diaphragm carburetor**: two flexible diaphragms regulate how much fuel reaches the airstream.

**Metering diaphragm.** The first diaphragm sits under the fuel (primer) bulb and is attached to a small metal lever that rests on a needle valve. When the low pressure in the Venturi draws fuel out of the metering chamber, it also pulls the diaphragm down; the lever pushes the valve open and lets more fuel into the chamber. If the chamber refills too quickly, the fuel pushes the diaphragm back up, closing the valve and cutting the flow. The result is a self-regulating fuel supply that tracks the engine's demand.

**Pulse diaphragm.** The second diaphragm sits in a network of small passages between the fuel inlet and the bulb. It separates a pocket of fuel from a pocket of air connected to the engine. As the piston compresses, air is pushed into the air pocket, flexing the diaphragm and pushing extra fuel toward the airstream ahead of ignition. When the piston retracts, a brief low-pressure region forms and air is pulled back out, flexing the diaphragm the other way and opening up space for fuel, which reduces the flow to the airstream. The net effect is that the mixture is richest right when the engine is about to fire, which helps maximise power.

---

## Engine and piston

The engine is a single-cylinder **two-stroke**. The upstroke handles intake and compression, and the downstroke handles power and exhaust, so there is one power stroke for every revolution of the crankshaft. The clearest evidence is the 50:1 oil premix: a two-stroke has no oil sump, so its crankshaft and cylinder are lubricated by oil carried in the fuel, while a four-stroke runs on straight gasoline. The ignition setup agrees, since the magneto fires the spark plug once per revolution (more on this below), which matches a two-stroke's one power stroke per revolution.

The air–fuel mixture from the carburetor enters the cylinder through the intake port, passing through a short diverging section that slows the flow and recovers pressure to reduce losses. Near the top of the stroke, with the mixture most compressed, the spark plug ignites it. The rapid pressure rise from combustion is a compressible-flow process: the hot gas expands, drives the piston down and turns the crankshaft, and the spent gases leave through the exhaust port.

The crankshaft then does four jobs at once: it drives the tines (through the clutch), spins the cooling fan, acts as a flywheel, and times the spark for the next cycle.

---

## Impeller and flywheel

### Spark timing

Because combustion has to happen right as the piston reaches maximum compression, the timing of the spark is critical, and on this engine it is handled by the impeller. Part of the impeller is magnetized, and when the engine is assembled a **flywheel magneto** (an ignition coil) sits just beside it. Each time the magnets sweep past the coil they induce a pulse that fires the spark plug, once per revolution and at the right point in the piston's cycle.

This also explains how the engine starts. Pulling the recoil starter (the ripcord) spins the entire crankshaft and impeller assembly, which both turns the engine over and generates the first sparks.

One detail we noticed during the teardown: the flywheel is fixed to the crankshaft with a **key**, not just threads. The key guarantees that the magnets always sit in the same angular position relative to the piston, so ignition timing stays correct after reassembly and over the tiller's lifetime.

### Forced-air cooling

The impeller's fins also make it a fan. Acting like a pump, it pushes air over the cylinder and around the shaft, and the shroud guides that flow across the engine's cooling fins. This turns what would be weak natural convection into much stronger **forced convection**, carrying away the heat that combustion leaves in the cylinder walls.

### Flywheel inertia

Finally, the impeller's mass gives it a large moment of inertia, so it works as a flywheel. Combustion delivers torque in pulses, and when the clutch engages or the tines hit hard soil the load can spike. The flywheel absorbs and releases energy across those spikes, smoothing out the crankshaft's speed.

---

## Centrifugal clutch

The tiller connects the engine to the tines through a **centrifugal clutch**. Two crescent-shaped **shoes** are mounted on the crankshaft side and held together by a spring. At idle the spring keeps them pulled in, clear of the drum. As the throttle opens and the crankshaft speeds up, centrifugal force on the shoes overcomes the spring, they swing outward and grip the drum (the hub that drives the tilling mechanism), and power flows to the tines.

What we liked about this design is that it needs no control input at all. The engagement speed is set entirely by the crankshaft speed, the spring stiffness and the mass of the shoes, which is why the tines stop when the engine idles and start when you throttle up.

---

## Conclusion

Taking the tiller apart showed us how the fluid mechanics from class shows up in a real, everyday machine. The Venturi effect meters the fuel in the carburetor, compressible flow drives the piston, and forced convection from the impeller fan keeps the engine cool. Each principle plays a part in keeping the tiller running.
