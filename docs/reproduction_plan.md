# 🧱 Reproduction Plan

<p align="center">
  <img src="../assets/prototype_evolution.svg" alt="Prototype evolution" width="100%">
</p>

## 🎯 1. Reproduction Goal

The first aircraft is a **baseline reproduction**, not the final research aircraft.

Students should reproduce a public Cyclone-Rotor-style spinning tricopter closely enough to:

- 🧩 understand the geometry and mechanism;
- 🔌 debug the electronics and firmware safely;
- 🪢 run tethered spinning-mode tests;
- 🌤️ perform short outdoor tests;
- 📊 collect data for a new prototype proposal.

The baseline aircraft succeeds when it becomes a measurable platform, even if it is not elegant or high-performance.

---

## 🧭 2. Target Architecture

<p align="center">
  <img src="../assets/cyclone_geometry.svg" alt="Cyclone-Rotor geometry concept" width="100%">
</p>

| Subsystem | Baseline reproduction choice | Notes |
| --- | --- | --- |
| 🧊 Airframe | Center hub plus three carbon-fiber arms | Keep geometry close to the public reference |
| 🪶 Lifting surfaces | Foam-board or lightweight printed airfoil sections | Record chord, span, mass, and mounting angle |
| 🚀 Propulsion | Three tip motors with matched propellers | Avoid extreme thrust-to-weight choices at first |
| ⚙️ Pitch mechanism | One center servo coupled to all arms | Simpler than independent three-servo pitch |
| 🧠 Controller | dRehmFlight / Teensy-style path preferred | Easier for custom mixing and student learning |
| 📡 Sensors | IMU, receiver, voltage/current sensor, optional lidar | Power and height data are essential |
| 🧾 Logging | Serial logs, test video, power readings, configuration notes | No serious test without records |

---

## ✅ 3. Build Readiness

Before ordering parts or printing major structures, students must prepare:

| Required item | Acceptance standard |
| --- | --- |
| 📚 Literature notes | Explain the public reference aircraft and why it spins |
| 🧭 System diagram | Show battery, BEC, ESCs, servo, controller, receiver, and sensors |
| 📦 BOM v1 | Include alternatives and estimated cost |
| ⚖️ Mass estimate | Include airframe, battery, electronics, arms, motors, propellers |
| 🔋 Power estimate | Check motor current, servo current, BEC margin, battery capability |
| 🧱 Mechanical risk review | Identify hub, arm root, motor mount, and servo gear failure risks |
| 🛡️ Safety review | Approved by supervisor or lab safety lead before propeller-on tests |

---

## 🛠️ 4. Mechanical Build Sequence

Recommended order:

1. 🧊 Print or machine the center hub, hub cover, arm gears, servo gear, motor mounts, and limit stops.
2. 📏 Check bearing fit, arm alignment, gear mesh, servo range, and mechanical clearances.
3. ⚙️ Install the center servo and verify synchronized arm pitch motion.
4. 🚀 Install motor mounts and confirm all three motor angles are consistent.
5. 🪶 Mount airfoil sections and record chord, span, angle, glue/tape method, and mass.
6. ⚖️ Measure each arm mass and perform basic static balance.
7. 🔋 Mount battery and electronics, then record center of gravity.
8. 🧾 Photograph the build and write the vehicle version in the experiment logbook.

Do not rely on memory. Every structural change should appear in the repository.

---

## 🔌 5. Electronics and Firmware

<p align="center">
  <img src="../assets/control_stack.svg" alt="Control stack" width="100%">
</p>

Minimum integration sequence:

| Step | Test | Pass condition |
| --- | --- | --- |
| 1 | Flight controller powers on | Stable voltage, no overheating |
| 2 | IMU orientation check | Roll, pitch, and yaw directions match the airframe |
| 3 | Receiver mapping | Channels, arming, mode switch, and kill switch work |
| 4 | ESC and motor check | Correct motor order, direction, and response |
| 5 | Servo range check | No binding, no limit impact, safe PWM range |
| 6 | Propeller-off mixer test | Normal and spinning-mode commands behave as expected |
| 7 | Captive low-throttle test | No abnormal vibration, overcurrent, or heating |
| 8 | Logging test | Motor commands, servo command, IMU, voltage/current are recorded |

Recommended firmware safety limits:

- 🛑 maximum throttle;
- ⚙️ maximum servo angle and servo slew rate;
- 🌀 maximum spin rate or yaw rate;
- 🔋 low-voltage behavior;
- 📡 RC failsafe behavior;
- 🧯 kill-switch behavior.

---

## 🧪 6. First Prototype Acceptance Criteria

The first baseline aircraft can move to outdoor testing only after:

| Category | Required evidence |
| --- | --- |
| 🧱 Structure | No cracks, no loose arms, no loose airfoils, no loose battery mount |
| 🔌 Electronics | Voltage, current, ESC temperature, servo temperature, and BEC margin are safe |
| 🧠 Control | Propeller-off mixing direction and failsafe behavior are verified |
| 🧾 Logging | Time, motor command, servo command, IMU, voltage/current, and height if available |
| 🪢 Tethered tests | Low-power spinning-mode tests completed without unexplained faults |
| 👥 Team readiness | At least two students can explain the test goal, abort conditions, and emergency procedure |

---

## 🚀 7. Path to Our Own Prototype

<p align="center">
  <img src="../assets/reproduction_roadmap.svg" alt="Reproduction roadmap" width="100%">
</p>

After reproduction, students should propose a new prototype based on data.

| Possible design direction | Question to answer |
| --- | --- |
| ⚙️ Single-servo synchronized pitch | Is the simple mechanism reliable enough? |
| 🎛️ Three independent pitch servos | Does extra control authority justify mass and complexity? |
| 🧭 Dedicated phase sensor | Does better phase estimation improve direction control? |
| 🌀 Larger radius, lower spin rate | Does efficiency improve without excessive structural risk? |
| 🪶 Improved airfoil arms | Can lift increase without drag and vibration penalties? |
| 🛰️ Non-rotating payload module | Can the aircraft carry sensors without spinning the payload? |

The next-generation proposal must include:

- 🎯 clear improvement target;
- 📊 evidence from the baseline;
- 🧱 new geometry and risk matrix;
- 💰 cost and manufacturing plan;
- 🧪 validation experiments;
- 🔁 fallback plan if the new design fails.
