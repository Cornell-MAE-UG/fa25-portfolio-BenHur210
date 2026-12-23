---
layout: project
title: "SWATR: Robotic Lanternfly Removal Arm"
description: MAE 2250 robot-mounted gripper for removing spotted lanternflies from grapevines
image: /assets/images/swattr-prototype-assembled.jpg
imagealt: 3D-printed SWATR gripper prototype with brass rods and servo-driven paddles
show_hero: false
technologies: [Client discovery, Concept design, Rapid mock-ups, CAD, 3D printing, Servo actuation, Benchtop testing]
---

*MAE 2250, Spring 2026. Team: The Bug Busting Crew (Group W6): Roman Bicknell, Grant Corso, Benjamin Hur, Monna Li and Gwendolyn Simon.*  
*Client(s): Cornell CALS Extension / E&J Gallo Winery / National Grape*

**My role:** I did the CAD and 3D printing for the arm's two bottom-most "wrist" joints.

<nav class="section-nav" markdown="1">
**On this page**
1. [Showcase](#showcase)
2. [Defining the problem](#defining-the-problem)
3. [Client proposal](#client-proposal)
4. [Concept and mock-up](#concept-and-mock-up)
5. [Prototype design](#prototype-design)
6. [Testing and results](#testing-and-results)
7. [Conclusion and next steps](#conclusion-and-next-steps)
</nav>

## Showcase

{% include youtube.html id="SD3u_meq2mY" title="The SWATR prototype in action." short=true %}

Robots that autonomously patrol vineyard rows already exist. Our question was simple: *what if we put an arm on one and let it pluck the lanternflies off the vines by itself?* SWATR is the end of that arm: a compact, two-degree-of-freedom gripper, modelled on a surgeon's laparoscopic forceps, that can reach into a cluttered grape canopy, close on an insect and pull back out.

| At a glance | |
|---|---|
| Degrees of freedom | 2 (grip open/close + telescoping) |
| Actuation | 3 × MG90S metal-gear micro servos |
| Structure | 3D-printed chassis, brass guide rods, McMaster hardware |
| Telescoping travel | 1 in (25 mm), meeting the ≥ 1 in target |
| Objects held while moving | 4 of 5 test objects, from 0.5 g to 14 g |
| Design target payload | ≤ 5 g (an adult lanternfly is ~0.12 g) |

---

## Defining the problem

The spotted lanternfly is not a single, static target. Its form, behaviour and location change over its life cycle:

- **Eggs** are small, camouflaged clumps stuck to bark and posts. They are stationary and easy to remove once found, but very hard to find.
- **Adults** are easy to see but mobile, resilient to wind and shaking (more so than the grapes), and quick to jump away from capture.
- **Inside a harvester**, collected insects are often crushed into "juice", which is hard to separate from the crop at all.

A tool that works at one stage is often useless at another, so trying to design one system for every stage is inefficient and overly complex. We framed the core challenge as choosing **where, when and how to intervene**: pick one life stage and optimise a solution for it.

We first explored a second framing, *practicality for the average grape farmer* (little oversight, low cost, easy to store). After a group sharing session we set it aside as a problem definition. It was too solution-constrained, and farm-specific assumptions about equipment, workflow and risk varied too widely between groups to define something broadly useful. Practicality came back later as a **design constraint** instead: the final system should need little to no farmer oversight once it is set up.

![Our brainstorming poster comparing the two candidate sub-problems, with early prototype ideas: a tree scraper, a bug trap, a bug-catching rover and a sorter on the harvester.]({{ '/assets/images/swattr-brainstorm-poster.jpg' | relative_url }})
*Our brainstorming poster comparing the two candidate sub-problems, with early prototype ideas: a tree scraper, a bug trap, a bug-catching rover and a sorter on the harvester.*

---

## Client proposal

We pitched the direction below to our clients before building anything.

### Problem statement

Spotted lanternflies (SLF) cause major damage to vineyards, but current control methods do not scale. Adult SLFs frequently jump to evade capture when approached, making them difficult to remove by hand even once spotted ([A](https://extension.psu.edu/spotted-lanternfly-management-guide)). Growers often require **2–6+ pesticide applications per season** due to continual reinfestation, indicating high labor and input costs ([B](https://projects.sare.org/sare_project/gne22-288/)). In heavy infestations, SLF densities can exceed **10 per vine and reach hundreds per vine**, making manual control impractical ([C](https://plant-pest-advisory.rutgers.edu/slf-current-management-recommendations-in-vineyards-2/)). Meanwhile, agricultural mobile robots already exist for transport and patrol, but **lack tools for targeted pest removal**. The result is a technology gap: growers have mobile platforms and labor, but no **scalable, purpose-built physical removal tool** that integrates with these systems to target SLF at a specific life stage.

### Impact

A robotic removal tool integrated into existing field robots would reduce labor spent on manual scouting and removal, increase coverage across large areas, and allow growers to leverage platforms they already use instead of purchasing new systems - directly improving operational efficiency and crop protection.

### Proposed direction

#### Concept: **SWATR Modular Removal Arm**

**What it is:** A lightweight, modular robotic arm with a specialized end-effector to **physically remove adult SLFs or egg masses** from surfaces, designed to mount on existing agricultural mobile robots.

**How it would be used:** A field robot patrols rows; when a target is detected or flagged, the arm positions itself, removes the insect, and stores it in a small onboard container.

**Why it’s better:** Builds on existing robots, automates a repetitive task, and supports future tool swaps.

**End-of-semester proof-of-concept:** A bench or small mobile demo showing a working end-effector removing mock targets from vertical surfaces, basic containment, and a simple approach–remove–retract sequence.

### Key risks / unknowns

- **Tool effectiveness:** If insects are dislodged but not retained, impact is low
- **Robot compatibility:** Payload, power, and mounting limits may constrain design 
- **Cycle time:** If removal is too slow, field throughput may be worse than manual labor
- **Surface variability:** Bark, posts, and trellises vary in roughness, curvature, and form;

*De-risking plan:* We will address these risks through benchtop prototyping and testing of the end-effector across representative surfaces, payload constraints, and timed removal cycles.


### Questions for the client

1. **Are mobile or robotic platforms already part of your day-to-day workflow? If so, which ones and what tasks do they perform?**  
   *Decision affected:* Whether we design for integration (mounting, power) or assume a standalone system.

2. **Is any active SLF removal happening today, or is it largely impractical at scale? If it is happening, where does it consume the most time?**  
   *Decision affected:* Replace an existing task vs. enable a new one, which surfaces/use cases to prioritize.

3. **Would you prefer a few high-capability tools or many simpler tools distributed across the field - and what constraints drive that?**  
   *Decision affected:* System architecture (single high-performance attachment vs. scalable, low-complexity fleet).

---

## Concept and mock-up

### Choosing a mechanism

We sketched three gripper families: a scissor linkage with plastic paddles (simple but flimsy), a claw (cheap, but too bulky to reach into vines), and a **laparoscopic forceps**. Laparoscopic tools are built to reach far into tight, sensitive spaces in the body through a long, slender shaft. A grapevine canopy is also a tight, sensitive space, so the forceps became our starting point. We added a telescoping axis, and planned for wrist rotation, to cope with the sprawl of the vines.

The key idea borrowed from surgery is **remote actuation**. All motors and electronics sit at the back of the tool and drive the jaws through tendons or linkages, so the tip stays as small as possible.

<div class="figure-row">
  <figure>
    <img src="{{ '/assets/images/swattr-mockup-ideation.jpg' | relative_url }}" alt="Mock-up brainstorm: scissor, laparoscopic forceps and claw options." loading="lazy">
    <figcaption>Mock-up brainstorm: scissor, laparoscopic forceps and claw options.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/swattr-concept-sketch.jpg' | relative_url }}" alt="Detailed concept sketch with estimated masses, motors and a ballscrew telescope." loading="lazy">
    <figcaption>Detailed concept sketch with estimated masses, motors and a ballscrew telescope.</figcaption>
  </figure>
</div>

### Cardboard mock-up

In lab we built a cardboard, string and elastic mock-up two days ahead of our March 6 target. It demonstrated every degree of freedom we wanted: the forearm telescopes, the wrist articulates, and pulling the strings springs the jaws open. It also showed us what to fix. Cardboard is too flimsy for the real thing, so complex mounts would be 3D printed. The joints bound in places, so pivots needed pins and bushings. And the elastic holding the jaws shut sat right in the grabbing zone, so it had to move out to the sides.

<div class="figure-row">
  <figure>
    <img src="{{ '/assets/images/swattr-cardboard-mockup.jpg' | relative_url }}" alt="Cardboard mock-up of the gripper jaws" loading="lazy">
    <figcaption>The jaws, tensioned shut by an elastic, with string tendons running back to where the actuators would sit.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/swattr-cardboard-mockup-top.jpg' | relative_url }}" alt="Top view of the cardboard mock-up" loading="lazy">
    <figcaption>Top view of the full mock-up, showing the telescoping forearm.</figcaption>
  </figure>
</div>

### Design estimates

Before ordering parts we sized the system from first principles:

| Parameter | Target | Basis |
|---|---|---|
| Head diameter | 25–35 mm | Small enough to slip between stems and leaves |
| Rigid reach | 150–250 mm | Long slender shaft, as in laparoscopic tools |
| Telescoping travel | 50–150 mm | Extra reach while the host robot keeps its distance |
| End-effector mass | 0.2–0.6 kg | Structure + servos + linear module + electronics |
| Payload | ≤ 5 g | ~0.12 g insect plus any leaf or twig caught with it |
| Grip (normal) force | 0.4–0.7 N | 0.05 N weight × 3–5 safety factor ÷ μ ≈ 0.3–0.5 |
| Telescoping force | 5–20 N | Internal friction plus incidental vine contact |
| Telescoping speed | 20–60 mm/s | A 100 mm stroke in 1.7–5 s |
| Average power / energy | ~10 W / ~20 Wh | Two-hour session |

Since the forceps needs very little force, the main electronics concern was **controllability** rather than strength. Most motions are small back-and-forth angles, which suit micro hobby servos.

---

## Prototype design

### Design intent

The final prototype is a **2-DOF end-effector**:

- **Grip:** two upper servos open and close the paddles. Sliders running along brass rods keep the arms from binding.
- **Telescope:** a lower servo shifts the pivot point of the grippers through a slotted servo horn, giving telescoping motion without a ballscrew assembly.

Driving every motion with the same kind of servo keeps the control simple and lets us program precise, rapid motion without more elaborate parts.

![Annotated CAD. Yellow marks motion, blue marks parts not modelled, green describes function, and red labels McMaster parts.]({{ '/assets/images/swattr-cad-design-intent.jpg' | relative_url }})
*Annotated CAD. Yellow marks motion, blue marks parts not modelled, green describes function, and red labels McMaster parts.*

<div class="figure-row">
  <figure>
    <img src="{{ '/assets/images/swattr-prototype-assembled.jpg' | relative_url }}" alt="Assembled prototype with gripper paddles fitted." loading="lazy">
    <figcaption>Assembled prototype with gripper paddles fitted.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/swattr-prototype-chassis.jpg' | relative_url }}" alt="Printed chassis with the brass guide rods and retaining collar." loading="lazy">
    <figcaption>Printed chassis with the brass guide rods and retaining collar.</figcaption>
  </figure>
</div>

<div class="figure-row">
  <figure>
    <img src="{{ '/assets/images/swattr-prototype-servo-link.jpg' | relative_url }}" alt="Servo horn and link driving a slider collar on the brass rod." loading="lazy">
    <figcaption>Servo horn and link driving a slider collar on the brass rod.</figcaption>
  </figure>
  <figure>
    <img src="{{ '/assets/images/swattr-prototype-paddles.jpg' | relative_url }}" alt="Slider collars on the parallel brass rods." loading="lazy">
    <figcaption>Slider collars on the parallel brass rods.</figcaption>
  </figure>
</div>

### Bill of materials

| Part | McMaster # | Fabrication |
|---|---|---|
| Ultra-machinable 360 brass rod, 3 ft | 8953K101 | Cut to 2 × 150 mm and 1 × 35 mm |
| Set-screw shaft collar, 1/8" bore | 9414T3 | — |
| M3 × 4 mm socket head screws | 91292A109 | — |
| M2 × 12 mm socket head screws | 91292A834 | — |
| MG90S 9 g metal-gear micro servos | (Amazon) | — |
| Chassis, sliders and paddles | — | 3D printed |

---

## Testing and results

Our servos did not arrive in time for the first round of testing, so we actuated the mechanisms by hand and extrapolated what the motors would do.

### Test 1: Telescoping range

**Goal:** at least 1 inch of travel, so the gripper can extend into small, tight spaces. We pushed the main pivot to each end of its travel and measured the distance.

| Target travel | 0.25 in | 0.5 in | 0.75 in | 1 in | 1.25 in | 1.5 in |
|---|---|---|---|---|---|---|
| Reached? | Yes | Yes | Yes | **Yes** | No | No |

**Result: pass.** We did find friction at some points of the travel and play at others. The printed chassis supported only one end of the pivot, so the other end flexed. The fix is to fix both ends (or add a spring to take up play) and add a nylon washer between the retaining collar and the chassis.

### Test 2: Grip on different shapes

We gripped five objects of about 3–5 g with different shapes and scored how hard each was to hold, from 1 (about 30 g of squeeze force) to 5 (about 150 g), calibrated on a scale. The target was a score of 3 or below.

| Object | Mass (g) | Difficulty (1–5) |
|---|---|---|
| Hot glue stick | 4 | 1 |
| Tape ball | 3 | 2 |
| Allen key | 4 | 3 |
| Cough drop | 4 | 4 |
| Nut | 5 | 5 |

Objects that were **wider along the gripping direction** tended to roll out, because small flat paddles push objects outward as they open wider. That pointed us to redesigned paddles: teeth, curvature, or a frame with a compliant mesh, which gives a bug nothing to push against.

### Test 3: Holding while moving

With the final prototype we tested whether the grabber could hold objects of different shapes and masses both at rest and while the arm was moving.

| Object | Mass (g) | Static hold | Dynamic hold | Notes |
|---|---|---|---|---|
| Washer | 0.5 | Yes | Yes | Held vertically and horizontally, so thin objects work in both orientations |
| Hex nut | 2 | Yes | Yes | Easy: small and light |
| Eraser | 4 | Yes | Yes | Easiest by far, thanks to its grippy surface |
| Screw | 14 | Yes | Yes | Struggled in motion due to its asymmetry |
| Keys | 46 | Yes | No | Too heavy for the paddles to close when held horizontally |

**Result:** the gripper held everything up to 14 g in motion, roughly 100 times the mass of an adult lanternfly, and only failed on a 46 g load far beyond its design payload.

---

## Conclusion and next steps

Our sub-problem was a solution that needs **little to no oversight**. Grape farmers are busy and short on labour, and a tool that needs constant supervision or a steep learning curve would not get used. SWATR is the physical removal piece of that system: a compact gripper that reliably holds small, irregular objects and reaches into tight spaces.

Recommended next steps:

1. **Improve the paddles** with teeth, curvature or a compliant mesh so round or wide targets cannot roll out.
2. **Stiffen the telescoping pivot** by supporting both ends and adding a nylon washer to cut friction and play.
3. **Integrate with outside tools:** an AI vision model to detect lanternflies and a rover-style robot to carry the arm through the rows.

The goal was to build the framework of a solution effective enough that farmers would be willing to invest in those surrounding tools.

---

## References

- A: https://extension.psu.edu/spotted-lanternfly-management-guide
- B: https://projects.sare.org/sare_project/gne22-288/
- C: https://plant-pest-advisory.rutgers.edu/slf-current-management-recommendations-in-vineyards-2/

- Burro Autonomous Field Robot - burro.ai (autonomous transport and patrol robot used in agriculture)  
- Bonsai Amiga - bonsairobotics.ai (modular agricultural mobile robot platform)  
- Naïo Technologies Agricultural Robots - naio-technologies.com (weeding and field robots)  
- Clearpath Robotics Husky UGV - clearpathrobotics.com (common research UGV platform used in outdoor robotics)
