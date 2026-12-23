---
layout: project
title: "Robotic Arm Wrist Redesign"
category: research
description: DGIST Motion Control Lab internship – a lighter, modular two-joint wrist for a human-skill-learning robot arm
image: /assets/images/dgist-v2-assembly.jpg
imagealt: CAD model of the final wrist design, two identical motor housings joined by forks
show_hero: false
technologies: [SolidWorks, SolidWorks Simulation (FEA), Design for manufacturing, Design for assembly, 3D print preparation]
---

*Research internship, Summer 2026. Motion Control Lab, DGIST (Daegu Gyeongbuk Institute of Science and Technology), South Korea.*

![Final wrist design: two identical motor housings, each carried by a solid fork.]({{ '/assets/images/dgist-v2-assembly.jpg' | relative_url }})
*The final design: two identical motor housings (joints J6 and J7), each carried by a solid fork.*

I redesigned the last two links of a robotic arm, the wrist joints **J6 and J7**, so that the arm moves more like a human's and carries less weight at its far end. I took the design through two CAD prototypes, with a round of feedback in between, and checked the final version with finite element analysis.

| At a glance | |
|---|---|
| Link mass, without motors | 4 kg → 2.25 kg (about 44% lighter) |
| Joint layout | Pitch–yaw → pitch–roll |
| Modularity | Identical housings and connections for J6 and J7 |
| Materials | Aluminum 7075-T6 links, mostly AISI 4130 bolts |
| Peak motor torque case | About 22 MPa or less across nearly all of the part, 64 MPa local peak, minimum factor of safety about 8 with 7075-T6 |
| 10,000 N impact case | 345 MPa peak stress, factor of safety about 1.5 with 7075-T6, 0.32 mm displacement |

<nav class="section-nav" markdown="1">
**On this page**
1. [Why redesign the wrist](#why-redesign-the-wrist)
2. [Design criteria](#design-criteria)
3. [Prototype 1: clamped housings](#prototype-1-clamped-housings)
4. [What had to change](#what-had-to-change)
5. [Prototype 2: a modular fork](#prototype-2-a-modular-fork)
6. [Simulation](#simulation)
7. [Outcome and next steps](#outcome-and-next-steps)
8. [Design notes](#design-notes)
</nav>

---

## Why redesign the wrist

The starting point was **ExSLeR**, a robotic arm the lab developed for [learning and reproducing human skills](https://dgist.elsevierpure.com/en/publications/exsler-development-of-a-robotic-arm-for-human-skill-learning/). Its wrist had two problems.

**It did not move like a wrist.** ExSLeR used a pitch–yaw wrist, with another yaw joint further up the arm near the elbow. Feedback was that this felt unnatural to coordinate with a human operator. A human arm is closer to pitch–roll at the wrist, with the yaw staying in the elbow.

**It was heavy in the worst place.** The wrist sits at the end of the kinematic chain, so every gram there acts through a long lever arm back to the base (**τ** = **r** × **F**). Extra wrist mass means higher torque at the base-side joints and higher stress in the links.

![The original ExSLeR wrist with its joint axes marked in red.]({{ '/assets/images/dgist-exsler-before.jpg' | relative_url }})
*The original ExSLeR wrist, with its joint axes marked in red. Photo: Motion Control Lab, DGIST.*

---

## Design criteria

1. **New configuration:** pitch–roll at the wrist.
2. **Light:** as little distal mass as possible.
3. **Structurally sound:** survives peak motor torque and accidental impacts.
4. **Easy to assemble:** the motors and bearings have to go in, and come back out.

---

## Prototype 1: clamped housings

My first design clamped a two-piece housing around the J6 motor (blue) and supported the J7 housing (orange) on both sides. One of the two support arms was a removable subassembly (green and gray), so the joint could be closed up last.

<div class="figure-row">
  <figure>
    <img src="{{ '/assets/images/dgist-v1-assembly.jpg' | relative_url }}" alt="Prototype 1 assembled, with blue J6 housing, orange J7 housing and green and gray removable arm">
    <figcaption>Prototype 1, assembled.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/dgist-v1-exploded.jpg' | relative_url }}" alt="Exploded view of Prototype 1 showing the motor between two blue housing halves">
    <figcaption>Exploded: the J6 housing halves close around the motor, and the arm goes on last.</figcaption>
  </figure>
</div>

To save weight I cut trusses into the housings and joined the output flange with slim lofted pillars. I also left extra material around the bolt holes to guard against bolt tear-out.

---

## What had to change

Two problems came out of the feedback, and I had two more of my own:

- **Hard to machine.** The trusses and lofts saved weight, but not enough to justify the difficulty of manufacturing them.
- **Expensive failures.** The likely break points were part of large pieces, so one cracked pillar would mean replacing a whole housing.
- **Not modular.** The J6 and J7 housings were unique and fitted to each other, with no interchangeable parts.
- **Prone to growing.** Any change in clearance propagated through the design and made it larger.

![Prototype 1 housings with the likely fracture paths drawn in black.]({{ '/assets/images/dgist-v1-failure.jpg' | relative_url }}){: style="max-height: 460px; width: auto;"}
*Likely failure locations in Prototype 1. A break at either one would scrap a much larger part.*

---

## Prototype 2: a modular fork

I went back to reference designs and took a direction closer to Boston Dynamics' Atlas: compact and modular. The new wrist is built from one repeated unit, a cylindrical motor housing held on both sides by a **solid fork**. J6 and J7 use **identical housings and connections**.

![The J6 and J7 units separated, showing that they share the same housing and connections.]({{ '/assets/images/dgist-v2-modular.jpg' | relative_url }})
*J6 and J7 are the same unit, repeated.*

### Assembly

The motor and bearing are enclosed by a housing and cap, with a connection block at each end. The fork then slides over both blocks in one motion and is bolted in place. To service a joint, you unbolt its fork and slide it back off.

<div class="figure-row">
  <figure>
    <img src="{{ '/assets/images/dgist-v2-exploded.jpg' | relative_url }}" alt="Exploded view of one Prototype 2 joint with motor, bearing, housing, cap, connection blocks and fork">
    <figcaption>One joint, exploded.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/dgist-v2-slide-on.jpg' | relative_url }}" alt="Fork aligned with the housing, with arrows showing the slide-on direction">
    <figcaption>The fork slides onto both ends of the housing.</figcaption>
  </figure>
</div>

### Saving weight and space

**Fork:** instead of trusses, the fork borrows from an I-beam. Material stays at the top and bottom, where it does the most to resist bending from the motor torque, and comes out of the middle. This keeps the strength of the part while leaving simple shapes to machine.

**Clamp:** the cap now bolts to the housing *normal* to the cylindrical surface, replacing the ring of bolt bosses that made Prototype 1 wide.

<div class="figure-row">
  <figure>
    <img src="{{ '/assets/images/dgist-v2-fork.jpg' | relative_url }}" alt="Fork with an I-beam-like cross-section">
    <figcaption>The fork, with its I-beam-like section.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/dgist-v2-clamp.jpg' | relative_url }}" alt="Housing and cap separated, showing tabs bolted through the side of the cylinder">
    <figcaption>The housing and cap, bolted through the side.</figcaption>
  </figure>
</div>

Together these changes brought the wrist links from **4 kg on ExSLeR to 2.25 kg**, not counting the motors. Each joint's aluminum parts come to 1.13 kg:

| Part (one joint) | Mass | Share |
|---|---|---|
| Fork | 0.541 kg | 48% |
| Motor housing | 0.295 kg | 26% |
| Housing cap | 0.150 kg | 13% |
| Two connection blocks | 0.133 kg | 12% |
| Retaining ring | 0.012 kg | 1% |
| **Total** | **1.131 kg** | |

The fork is nearly half of the total, so it is the first place to look for more weight savings.

---

## Simulation

I ran two static studies in SolidWorks Simulation: one on a single fork at peak motor torque, and one on the full two-joint wrist under a severe impact.

| Setup | Case 1: peak torque | Case 2: impact |
|---|---|---|
| Model | One fork and its two connection blocks | Full J6 and J7 assembly, 12 aluminum parts |
| Load | About 1,000 N at the end of the fork | 10,000 N at the free end, plus gravity |
| Supports | Fixed at the rotor, hinged at the bearing | Fixed at the J6 mounting face |
| Part interaction | Surface-to-surface contact | Bonded |
| Connectors | 4 bolts | 49 bolts, 2 bearings |
| Element size | 1.6 to 7.8 mm | 0.8 to 16.9 mm |

Both studies are linear elastic. Factors of safety are against yield of the 7075-T6 links, about 505 MPa.

### Case 1: peak motor torque

The previous wrist motors were rated for a peak of 70 N·m, which I applied as a force of about 1,000 N at the end of the fork.

![Von Mises stress in the fork under peak motor torque, mostly dark blue with small hot spots near the bolts and inner corners.]({{ '/assets/images/dgist-sim-torque.jpg' | relative_url }})
*Case 1: von Mises stress. Nearly all of the part is dark to light blue, with small hot spots at the joint and inner corners.*

Stress stays below about 22 MPa across nearly all of the part. Hiding everything below that level leaves only small patches, around the bolted joint and at the inner corners of the fork:

![The same study with everything below about 22 MPa hidden, leaving small patches near the bolts and at the fork's inner corners.]({{ '/assets/images/dgist-sim-torque-iso.jpg' | relative_url }})
*Case 1, iso-clipped at about 22 MPa. Only the colored patches exceed that level.*

The localized peak is about 64 MPa, for a minimum factor of safety of about 8. That leaves room to remove more material.

### Case 2: strong impact

A robot arm that works near people and objects will eventually hit something. I used a hammer strike, roughly 3,000 to 10,000 N, as the reference for a severe hit and applied the upper end, **10,000 N**, to the end of the full two-joint assembly.

![Displacement of the wrist assembly under a 10,000 N load, largest at the free end.]({{ '/assets/images/dgist-sim-impact-displacement.jpg' | relative_url }})
*Case 2: displacement, exaggerated about 73 times. The maximum is 0.32 mm, at the free end.*

![Von Mises stress in the wrist assembly under a 10,000 N load.]({{ '/assets/images/dgist-sim-impact-stress.jpg' | relative_url }})
*Case 2: von Mises stress, peaking at 345 MPa.*

The wrist stays below yield, with a factor of safety of about 1.5.

### What these studies leave out

Case 2 treats the impact as a static load, so it is a first check and not a full dynamic analysis. The bolts were modeled without preload, and in Case 2 the parts were bonded together, so the bolts carried very little of the load. The bolted joints would need their own check before the wrist is built.

---

## Outcome and next steps

The internship ended with a complete CAD design checked in simulation; no physical prototype was built. Afterward, the lab asked me for the CAD files.

The next steps I proposed were to:

- 3D print a prototype and rework the tolerances from it.
- Take more weight out of the fork and housing, since the torque case has margin to spare.
- Add countersunk holes, chamfers and fillets.

I would also follow the static impact case with an energy-based one: a drop test or explicit dynamic simulation with a set hammer mass and speed. The real peak force depends on how long the contact lasts and how stiff both parts are, which a static load cannot capture.

![The motor housing loaded in a 3D-printing slicer.]({{ '/assets/images/dgist-print-slicer.jpg' | relative_url }}){: style="max-height: 340px; width: auto;"}
*The housing set up in a 3D-printing slicer.*

---

## Design notes

**Wire routing.** The bottom of each housing leaves open space below the motor, with a window in the side wall for the cables.

![Section view through a joint showing the motor and the open space for wires beneath it.]({{ '/assets/images/dgist-v2-section.jpg' | relative_url }}){: style="max-height: 460px; width: auto;"}
*Section view: the motor (gray), with wire clearance underneath.*

**A linkage I decided against.** Some arms, OpenArm among them, couple J6 and J7 with a linkage. Carrying the J7 motor out at a distance *R* adds *mR*² to the inertia that J6 has to accelerate, and a linkage avoids that term. I left it out because it would have cost modularity and ease of assembly, but it is worth another look.

**Why not support the joint on one side?** Atlas moved from double-supported joints in its prototypes to single-supported joints in the commercial version, which made me curious. In a [Boston Dynamics talk on humanoid design](https://bostondynamics.com/webinars/form-function-enterprise-humanoid-design/), the team describes aiming for gaps of at least 1 inch wherever fingers could be pinched. It was a good reminder that structure is only one of the things that shapes a joint.
