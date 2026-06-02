# 🌀 Technical Background

<p align="center">
  <img src="../assets/system_overview.svg" alt="Spinning VTOL system overview" width="100%">
</p>

## 🧭 1. Core Idea

A conventional multirotor creates lift mainly through several small propellers. A **spinning VTOL** uses the rotating airframe itself as part of the lifting system.

The public Cyclone-Rotor-style reference aircraft can be understood as a modified tricopter:

| Component | Function |
| --- | --- |
| 🧊 Center hub | Holds the pitch mechanism, flight controller, battery, and rotating arm joints |
| 🪶 Winged arms | Create additional lift when the aircraft spins |
| 🚀 Tip motors | Produce thrust and drive whole-airframe rotation |
| ⚙️ Pitch mechanism | Changes the arm/airfoil angle, often with a single center servo in the baseline |
| 🧠 Controller | Modulates motor thrust based on spin phase and flight mode |

<p align="center">
  <img src="../assets/cyclone_geometry.svg" alt="Cyclone-Rotor baseline geometry" width="100%">
</p>

---

## ⚡ 2. Why It Might Be Efficient

Hover power is strongly related to the effective area of air that the aircraft can accelerate downward. A larger effective disk area can reduce induced velocity for the same lift.

Simplified intuition:

```text
larger effective disk area
        ↓
lower induced velocity
        ↓
potentially lower hover power
```

The spinning VTOL concept is attractive because the rotating winged arms behave more like a large lifting disk than three isolated propellers.

But efficiency is not guaranteed. Real prototypes lose energy through:

- 🪶 airfoil drag and arm drag;
- 🧱 hub, wiring, battery, and motor-body drag;
- 📳 vibration and structural flex;
- ⚙️ pitch mechanism friction;
- 🧠 control losses during spin-up, mode transition, and thrust modulation.

That is why our project must measure power, spin rate, height, and vibration instead of assuming the public demo results will transfer to our build.

<p align="center">
  <img src="../assets/data_dashboard.svg" alt="Experiment data dashboard" width="100%">
</p>

---

## 🧠 3. Control Challenge

The hard part is simple to state: **the aircraft's body frame is continuously rotating**.

If a pilot commands "move forward", the controller cannot always increase the same motor. It must know the current spin phase and apply a cyclic modulation pattern.

Simplified mixing idea:

```text
motor_i = collective
        + roll_command  * sin(phase_i)
        + pitch_command * cos(phase_i)
```

Where `phase_i` is the angular position of motor `i` relative to a reference direction.

Key control questions:

| Question | Why it matters |
| --- | --- |
| 🧭 How do we estimate spin phase? | Direction commands depend on it |
| 📈 How fast should the aircraft spin? | Lift, power, vibration, and safety all change with spin rate |
| ⚙️ How should pitch angle be scheduled? | Arm pitch affects lift and drag |
| 🔁 How do we switch modes? | Normal tricopter mode and spinning mode have different dynamics |
| 🛑 What is the emergency behavior? | A whole rotating airframe must shut down predictably |

<p align="center">
  <img src="../assets/control_stack.svg" alt="Control stack" width="100%">
</p>

---

## 🔍 4. Difference From Omnicopter

This repository borrows the visual and documentation style of the Omnicopter reference project, but the vehicle is different.

<p align="center">
  <img src="../assets/spinning_vs_omni.svg" alt="Spinning VTOL versus Omnicopter" width="100%">
</p>

| Topic | Omnicopter | Spinning VTOL |
| --- | --- | --- |
| Main objective | Fully actuated 6-DoF force/torque control | Efficient spinning-wing VTOL and mode transition |
| Main model | Allocation matrix from desired wrench to rotor thrusts | Spin dynamics, phase-aware thrust, pitch schedule |
| Main actuator logic | Multiple tilted thrust axes | Whole-airframe rotation plus tip propulsion |
| First student goal | Build and tune a 6-DoF platform | Reproduce a public spinning tricopter baseline |

Useful Omnicopter ideas we can still borrow:

- 📊 clear evaluation metrics;
- 🧪 staged experiment design;
- 🧠 model-based thinking;
- 🛡️ robust and fault-aware control;
- 🧾 disciplined documentation.

---

## 🎯 5. Research Questions for Our Baseline

The reproduction aircraft should answer real engineering questions.

| Research question | Required evidence |
| --- | --- |
| ⚡ Is spinning mode more efficient than normal hover for our build? | Power, thrust/height, aircraft mass, spin rate |
| 🌀 What spin rate is useful and safe? | rpm/rev/s, vibration, current, temperature |
| ⚙️ Is a single center servo enough? | pitch response, binding, servo temperature, mechanical wear |
| 🧭 Can direction control work while spinning? | command response, drift, phase estimate |
| 🛡️ Does the geometry provide fault-tolerance potential? | simulated motor limiting, recovery behavior, safe landing evidence |

The answers should directly drive our second-generation prototype design.
