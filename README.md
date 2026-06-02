<p align="center">
  <img src="assets/spinning_vtol_banner.svg" alt="Spinning VTOL Prototype banner" width="100%">
</p>

<h1 align="center">🌀 Spinning VTOL Prototype</h1>

<p align="center">
  <b>Baseline Reproduction · Lab Debugging · Outdoor Testing · Next-Gen Prototype Design</b><br>
  A student research platform for efficient spinning-wing VTOL aircraft.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Spinning%20VTOL-00B8D9?style=for-the-badge" alt="platform">
  <img src="https://img.shields.io/badge/status-No%20Prototype%20Yet-FFB000?style=for-the-badge" alt="status">
  <img src="https://img.shields.io/badge/phase-Reproduce%20First-36CFC9?style=for-the-badge" alt="phase">
  <img src="https://img.shields.io/badge/focus-Efficiency%20%7C%20Control%20%7C%20Safety-8A63D2?style=for-the-badge" alt="focus">
</p>

<p align="center">
  <a href="#-start-here">Start Here</a> ·
  <a href="#-project-at-a-glance">At a Glance</a> ·
  <a href="#-media-gallery">Media</a> ·
  <a href="#-what-are-we-building">Concept</a> ·
  <a href="#-development-roadmap">Roadmap</a> ·
  <a href="#-deliverables">Deliverables</a> ·
  <a href="#-references">References</a>
</p>

---

## 🧭 Start Here

This repository documents our plan to build a **spinning VTOL drone prototype**.

We do **not** have our own prototype yet. The first mission is for students to reproduce a known public design, complete safe lab debugging and outdoor tests, then use the evidence to design our own new aircraft.

Recommended reading order:

| Step | Document | Why it matters |
| --- | --- | --- |
| 1 | [Technical Background](docs/technical_background.md) | Understand spinning VTOL, Cyclone-Rotor logic, and control challenges |
| 2 | [Reproduction Plan](docs/reproduction_plan.md) | Follow a practical path from parts to first baseline aircraft |
| 3 | [Experiment Plan](docs/experiment_plan.md) | Run bench, tethered, and outdoor tests safely |
| 4 | [Student Tasks](docs/student_tasks.md) | Split work into roles, milestones, and deliverables |
| 5 | [Safety Checklist](hardware/safety_checklist.md) | Use before every powered test |

---

## ✨ Project at a Glance

| Item | Description |
| --- | --- |
| 🛩️ Vehicle type | Spinning VTOL / Cyclone-Rotor-style tricopter prototype |
| 🎯 Near-term goal | Reproduce a public spinning tricopter baseline before inventing our own aircraft |
| 🧱 Current hardware status | No project prototype yet |
| 🧠 Core research problem | Use whole-airframe rotation, winged arms, phase-aware thrust modulation, and pitch control for efficient VTOL |
| 🧪 Validation path | Documentation → reproduction → bench tests → tethered tests → outdoor tests → redesign |
| 🧾 Main student outcome | A tested baseline aircraft plus a data-driven next-generation prototype proposal |

<p align="center">
  <img src="assets/reproduction_roadmap.svg" alt="Reproduction to research roadmap" width="100%">
</p>

---

## 🎬 Media Gallery

These references define the first learning target. Students should watch them while taking engineering notes, not just as demos.

<table>
<tr>
<td width="33%" align="center">
  <a href="https://www.youtube.com/watch?v=7JH1_ZKV7t4">
    <img src="https://img.youtube.com/vi/7JH1_ZKV7t4/hqdefault.jpg" alt="Spinning VTOL reference video 1" width="100%">
  </a>
  <br>
  <b>Reference Video 1</b>
  <br>
  <sub>Baseline spinning VTOL concept and flight behavior.</sub>
</td>
<td width="33%" align="center">
  <a href="https://www.youtube.com/watch?v=I3D559DNa04">
    <img src="https://img.youtube.com/vi/I3D559DNa04/hqdefault.jpg" alt="Spinning VTOL reference video 2" width="100%">
  </a>
  <br>
  <b>Reference Video 2</b>
  <br>
  <sub>Useful for observing mode transition and control behavior.</sub>
</td>
<td width="33%" align="center">
  <a href="https://www.youtube.com/watch?v=Lg53qtmgPnY">
    <img src="https://img.youtube.com/vi/Lg53qtmgPnY/hqdefault.jpg" alt="Spinning VTOL reference video 3" width="100%">
  </a>
  <br>
  <b>Reference Video 3</b>
  <br>
  <sub>Useful for understanding test setup and aircraft response.</sub>
</td>
</tr>
</table>

<table>
<tr>
<td width="50%" align="center">
  <a href="https://hackaday.io/project/186410-the-cyclone-rotor-ufo-drone">
    <img src="assets/cyclone_geometry.svg" alt="Cyclone-Rotor geometry concept" width="100%">
  </a>
  <br>
  <b>Cyclone-Rotor baseline geometry</b>
  <br>
  <sub>Three winged rotating arms, tip motors, and a center pitch mechanism.</sub>
</td>
<td width="50%" align="center">
  <a href="https://github.com/nickrehm/dRehmFlight">
    <img src="assets/control_stack.svg" alt="Spinning VTOL control stack" width="100%">
  </a>
  <br>
  <b>Prototype control stack</b>
  <br>
  <sub>Useful path for student firmware experiments and custom mixing.</sub>
</td>
</tr>
</table>

---

## 🌀 What Are We Building?

A conventional multirotor creates lift mainly through several small propellers. A spinning VTOL uses the entire rotating airframe as part of the lifting system. In the public Cyclone-Rotor-style reference, the aircraft is a heavily modified tricopter:

- 🧩 three carbon-fiber arms rotate around the center hub;
- 🪶 lightweight airfoils are mounted on the arms;
- ⚙️ a center servo changes the arm pitch angle;
- 🚀 tip motors drive the rotation and provide thrust;
- 🧭 the controller modulates motor output based on rotation phase.

<p align="center">
  <img src="assets/system_overview.svg" alt="Spinning VTOL system overview" width="100%">
</p>

The idea is attractive because a large effective rotor disk can reduce hover power. But it also introduces difficult engineering problems: structural loads, vibration, high yaw rate sensing, phase estimation, mode switching, and safe emergency shutdown.

---

## 🔍 Spinning VTOL vs. Omnicopter

This repository is inspired by the documentation style of [SEP-OmniCopter-2026](https://github.com/ControlSystemLab-UNNC-UG/SEP-OmniCopter-2026), but our aircraft is different.

| Capability | Omnicopter | Spinning VTOL |
| --- | --- | --- |
| Main goal | Fully actuated 6-DoF force and torque control | Efficient hover, spinning-wing lift, mode transition, fault tolerance |
| Geometry logic | Tilted rotors form a 6D wrench allocation matrix | Whole airframe rotates like a large propeller-like lifting system |
| Control focus | Constrained allocation, robust 6-DoF tracking, fault reallocation | Phase-aware thrust modulation, pitch control, spin-rate management |
| First student task | Build a multi-rotor 6-DoF platform | Reproduce a known spinning tricopter baseline |
| Research value | Aerial manipulation and fully actuated flight | Efficiency, unconventional VTOL control, and resilient airframe behavior |

<p align="center">
  <img src="assets/spinning_vs_omni.svg" alt="Spinning VTOL and Omnicopter comparison" width="100%">
</p>

---

## 🧱 Development Roadmap

We will follow a conservative research path: **reproduce first, measure carefully, redesign with evidence**.

<p align="center">
  <img src="assets/prototype_evolution.svg" alt="Baseline reproduction to original prototype evolution" width="100%">
</p>

| Phase | Goal | Exit criteria |
| --- | --- | --- |
| 🧭 Phase 0 | Documentation, literature review, safety planning | Students can explain the design, risks, and test plan |
| 🧱 Phase 1 | Baseline reproduction | Airframe assembled, wiring checked, firmware loaded |
| 🧪 Phase 2 | Lab debugging | Prop-off tests, servo tests, motor direction tests, limited thrust tests |
| 🪢 Phase 3 | Tethered tests | Safe low-power spinning tests with usable logs |
| 🌤️ Phase 4 | Outdoor tests | Short controlled flights in normal and spinning modes |
| 📊 Phase 5 | Modeling and analysis | Power, spin rate, lift, vibration, and drift data summarized |
| 🚀 Phase 6 | Our own prototype | New design proposal approved from baseline evidence |

<p align="center">
  <img src="assets/experiment_pipeline.svg" alt="Experiment pipeline" width="100%">
</p>

---

## 🛠️ Baseline Reproduction Target

The first baseline aircraft should stay close to the public Cyclone-Rotor-style design, because the goal is learning and measurement.

| Subsystem | Baseline choice | Why |
| --- | --- | --- |
| 🧊 Airframe | Center hub plus three rotating carbon arms | Matches public reference and keeps geometry understandable |
| 🪶 Winged arms | Lightweight foam or printed airfoil sections | Lets the spinning frame generate lift |
| 🚁 Tip propulsion | Three brushless motors and propellers | Provides thrust and drives airframe rotation |
| ⚙️ Pitch mechanism | One center servo coupled to all three arms | Simple enough for the first reproduction |
| 🧠 Flight controller | dRehmFlight / Teensy-style rapid prototype path | Easier for students to modify custom mixing |
| 📡 Sensors | IMU, receiver, voltage/current sensing, optional lidar | Minimum data for safe debugging and efficiency comparison |
| 📦 Logging | Serial logs, video, power data, configuration notes | Every test must be reproducible |

---

## 🧪 Experiment Strategy

The aircraft should earn permission step by step. No free flight before the lower-risk tests are passed.

<p align="center">
  <img src="assets/safety_envelope.svg" alt="Spinning VTOL safety envelope" width="100%">
</p>

| Stage | Test type | Main question |
| --- | --- | --- |
| A | Propeller-off bench tests | Are wiring, firmware, failsafe, IMU, servo limits, and motor order correct? |
| B | Captive propeller-on tests | Does the aircraft produce thrust without vibration, overheating, or overcurrent? |
| C | Tethered tests | Can it enter low-risk spinning mode and record useful data? |
| D | Outdoor low-altitude tests | Can it fly safely in normal mode and short spinning-mode trials? |
| E | Data analysis | Is spinning mode more efficient for our hardware, not just in videos? |

<p align="center">
  <img src="assets/data_dashboard.svg" alt="Example data dashboard for spinning VTOL experiments" width="100%">
</p>

---

## 📦 Deliverables

Students should produce engineering evidence, not just a flying demo.

| Deliverable | Expected content |
| --- | --- |
| 📐 Reproduction design package | BOM, CAD source, printed parts, assembly photos, mass and center-of-gravity records |
| 🔌 Electronics package | Wiring diagram, power budget, receiver mapping, ESC and servo notes |
| 🧠 Firmware package | Controller version, custom mixing logic, safety limits, parameter files |
| 🧪 Lab test report | Prop-off checks, servo limits, motor direction, current, vibration, temperature |
| 🪢 Tethered test report | Short spinning tests, video, logs, spin rate, power, height behavior |
| 🌤️ Outdoor test report | Flight plan, safety boundary, logs, abort reasons, lessons learned |
| 📊 Data report | Hover power, spin rate, drift, vibration, failure modes, design constraints |
| 🚀 Next prototype proposal | Our own geometry, expected improvement, risk matrix, budget, validation plan |

---

## 🧰 Repository Structure

```text
Auto-Gyro MultiRotor Prototype/
├── README.md
├── assets/
│   ├── spinning_vtol_banner.svg
│   ├── system_overview.svg
│   ├── cyclone_geometry.svg
│   ├── control_stack.svg
│   ├── reproduction_roadmap.svg
│   ├── experiment_pipeline.svg
│   ├── safety_envelope.svg
│   ├── data_dashboard.svg
│   └── prototype_evolution.svg
├── docs/
│   ├── technical_background.md
│   ├── reproduction_plan.md
│   ├── experiment_plan.md
│   ├── student_tasks.md
│   └── references.md
├── hardware/
│   ├── bom.md
│   └── safety_checklist.md
└── experiments/
    └── logbook_template.md
```

Planned future folders:

```text
hardware/cad/
hardware/wiring/
firmware/drehmflight/
firmware/px4_or_ardupilot_notes/
simulation/python/
simulation/matlab/
experiments/bench_tests/
experiments/tethered_tests/
experiments/outdoor_tests/
```

---

## ✅ Safety Rules

Spinning VTOL aircraft are high-risk prototypes. In spinning mode, the whole airframe becomes a rotating structure.

- 🧤 Remove propellers for firmware, wiring, receiver, and motor-order tests.
- 🛑 Test the physical kill switch and RC failsafe before every powered run.
- 🪢 Use captive and tethered tests before outdoor free flight.
- 🔋 Monitor current, voltage sag, motor temperature, ESC temperature, and servo temperature.
- 🧍 Keep all people outside the safety boundary.
- 📝 Log every test, including failed tests and aborted tests.
- 🚫 Do not perform single-person propeller-on testing.

---

## 📊 Evaluation Metrics

| Category | Metrics |
| --- | --- |
| Efficiency | hover power, W/N, estimated endurance, power in normal mode vs. spinning mode |
| Spin dynamics | rpm or rev/s, spin-rate stability, spin-up time, spin-down time |
| Control | height error, horizontal drift, response to direction commands, phase error |
| Structure | vibration spectrum, hub temperature, arm-root stress signs, fastener loosening |
| Electrical system | current peak, voltage sag, ESC temperature, servo current, BEC stability |
| Fault tolerance | behavior under motor limiting, simulated actuator faults, controlled landing quality |
| Safety | abort count, failsafe correctness, test boundary violations, post-test damage |

---

## 🔗 References

### Core project style reference

- [ControlSystemLab-UNNC-UG/SEP-OmniCopter-2026](https://github.com/ControlSystemLab-UNNC-UG/SEP-OmniCopter-2026)

### Spinning VTOL and Cyclone-Rotor references

- [The "Cyclone-Rotor" UFO Drone](https://hackaday.io/project/186410-the-cyclone-rotor-ufo-drone)
- [Turn Drone Into A Large Propeller To Increase Hover Efficiency](https://hackaday.com/2022/07/24/turn-drone-into-a-large-propeller-to-increase-hover-efficiency/)
- [Clever Control Loop Makes This Spinning Drone Fault-Tolerant](https://hackaday.com/2022/11/09/clever-control-loop-makes-this-spinning-drone-fault-tolerant/)
- [Maxi-efficient spinning drone concept from DroneDJ](https://dronedj.com/2022/11/10/maxi-efficient-spinning-drone-concept-from-dronedjs-favorite-mad-scientist/)

### Flight controller reference

- [nickrehm/dRehmFlight](https://github.com/nickrehm/dRehmFlight)

### Provided videos

- [Reference Video 1](https://www.youtube.com/watch?v=7JH1_ZKV7t4)
- [Reference Video 2](https://www.youtube.com/watch?v=I3D559DNa04)
- [Reference Video 3](https://www.youtube.com/watch?v=Lg53qtmgPnY)
