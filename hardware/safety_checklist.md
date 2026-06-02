# 🛡️ Safety Checklist

Spinning VTOL testing is high-risk. In spinning mode, the whole aircraft becomes a rotating structure. Treat every propeller-on test as an experiment that can fail suddenly.

<p align="center">
  <img src="../assets/safety_envelope.svg" alt="Safety envelope" width="100%">
</p>

---

## 🚫 1. General Rules

- Do not perform propeller-on tests alone.
- Do not perform outdoor tests without supervisor or safety-lead approval.
- Do not test near people, vehicles, buildings, trees, roads, or overhead wires.
- Do not run propeller-on tests if logs, kill switch, or failsafe behavior are unverified.
- Do not skip propeller-off checks.
- Do not continue testing if a structural part cracks, loosens, rubs, or makes unexplained noise.

---

## 🔋 2. Before Power-On

| Check | Pass/Fail | Notes |
| --- | --- | --- |
| Battery has no swelling, damage, or over-discharge history |  |  |
| Battery polarity, BEC output, controller supply, and servo supply checked |  |  |
| Flight controller, receiver, ESCs, and servo are secured |  |  |
| Arms, motor mounts, airfoils, hub cover, and battery mount are secure |  |  |
| Wires cannot interfere with arm motion |  |  |
| Servo mechanical limits and software limits are verified |  |  |
| Kill switch location is known to all team members |  |  |
| Test ID, objective, and abort conditions are recorded |  |  |

---

## 🔌 3. Propeller-Off Checks

| Check | Pass/Fail | Notes |
| --- | --- | --- |
| IMU orientation is correct |  |  |
| RC channel directions are correct |  |  |
| Arming and disarming behavior are correct |  |  |
| RC failsafe sends motors and servo to the expected safe state |  |  |
| Servo command cannot hit hard mechanical limits |  |  |
| Motor order and controller outputs match the mixer |  |  |
| Logs are saved correctly |  |  |

---

## ⚙️ 4. Propeller-On Checks

| Check | Pass/Fail | Notes |
| --- | --- | --- |
| All people are outside the safety boundary |  |  |
| Operator wears eye protection |  |  |
| Aircraft is fixed, captive, or tethered according to the test stage |  |  |
| Initial throttle limit is set |  |  |
| Test duration limit is set |  |  |
| Kill-switch operator is ready |  |  |
| Fire-safe LiPo handling equipment is present |  |  |

---

## 🛑 5. Immediate Abort Conditions

Stop immediately if any of these occur:

- arm, airfoil, motor mount, or battery loosens;
- vibration, noise, or spin rate becomes abnormal;
- current exceeds the test threshold;
- motor, ESC, servo, or BEC temperature rises unexpectedly;
- RC link becomes unstable;
- control direction does not match expectation;
- height, drift, or spin rate becomes uncontrollable;
- anyone enters the safety boundary.

---

## 🧾 6. After Each Test

- Disarm and disconnect power before approaching the aircraft.
- Check all fasteners and structural parts.
- Record battery voltage and temperatures.
- Save logs, videos, parameters, and photos.
- Write whether the next test is allowed and why.
