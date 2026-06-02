# 🔗 References

This page collects the sources for baseline reproduction and future prototype design. Students should separate **build references**, **controller references**, **media demonstrations**, and **our own data**.

---

## 🧭 1. Project Documentation Style Reference

- [ControlSystemLab-UNNC-UG/SEP-OmniCopter-2026](https://github.com/ControlSystemLab-UNNC-UG/SEP-OmniCopter-2026)

This repository inspired our documentation style: visual README, project roadmap, safety rules, evaluation metrics, and structured research deliverables.

Important distinction:

| Reference project | Our project |
| --- | --- |
| Omnicopter | Spinning VTOL |
| Fully actuated 6-DoF control | Whole-airframe rotation and spinning-wing lift |
| Allocation matrix focus | Phase-aware mixing and mode transition focus |

<p align="center">
  <img src="../assets/spinning_vs_omni.svg" alt="Spinning VTOL versus Omnicopter" width="100%">
</p>

---

## 🌀 2. Main Spinning VTOL References

- [The "Cyclone-Rotor" UFO Drone](https://hackaday.io/project/186410-the-cyclone-rotor-ufo-drone)
- [Turn Drone Into A Large Propeller To Increase Hover Efficiency](https://hackaday.com/2022/07/24/turn-drone-into-a-large-propeller-to-increase-hover-efficiency/)
- [Clever Control Loop Makes This Spinning Drone Fault-Tolerant](https://hackaday.com/2022/11/09/clever-control-loop-makes-this-spinning-drone-fault-tolerant/)
- [Maxi-efficient spinning drone concept from DroneDJ](https://dronedj.com/2022/11/10/maxi-efficient-spinning-drone-concept-from-dronedjs-favorite-mad-scientist/)

Key ideas to extract:

| Topic | Notes to capture |
| --- | --- |
| 🧱 Airframe | hub, arms, airfoils, motor placement, battery placement |
| ⚙️ Pitch mechanism | servo type, linkage, range, mechanical limits |
| 🧠 Control | spin phase, thrust modulation, mode switching |
| ⚡ Efficiency | how power was measured and compared |
| 🛡️ Fault tolerance | which failures are demonstrated and which are only claimed |
| 🧪 Testing | bench setup, tethering, outdoor conditions, safety distance |

---

## 🎬 3. Videos Provided by the Project Brief

<table>
<tr>
<td width="33%" align="center">
  <a href="https://www.youtube.com/watch?v=7JH1_ZKV7t4">
    <img src="https://img.youtube.com/vi/7JH1_ZKV7t4/hqdefault.jpg" alt="Reference video 1" width="100%">
  </a>
  <br>
  <b>Reference Video 1</b>
</td>
<td width="33%" align="center">
  <a href="https://www.youtube.com/watch?v=I3D559DNa04">
    <img src="https://img.youtube.com/vi/I3D559DNa04/hqdefault.jpg" alt="Reference video 2" width="100%">
  </a>
  <br>
  <b>Reference Video 2</b>
</td>
<td width="33%" align="center">
  <a href="https://www.youtube.com/watch?v=Lg53qtmgPnY">
    <img src="https://img.youtube.com/vi/Lg53qtmgPnY/hqdefault.jpg" alt="Reference video 3" width="100%">
  </a>
  <br>
  <b>Reference Video 3</b>
</td>
</tr>
</table>

Suggested viewing checklist:

- 🧱 What is the mechanical layout?
- 🔋 Where are the battery and electronics placed?
- ⚙️ How is arm pitch changed?
- 🌀 How does the aircraft enter and exit spinning mode?
- 🧭 How does it respond to direction commands?
- 📊 What data is shown, and what data is missing?
- 🛑 What safety precautions are visible?

---

## 🧠 4. Flight Controller Reference

- [nickrehm/dRehmFlight](https://github.com/nickrehm/dRehmFlight)

dRehmFlight is useful for teaching and rapid VTOL prototyping because students can inspect and modify the mixing logic more directly than in larger autopilot stacks.

Possible use in our project:

| Use | Why |
| --- | --- |
| 🧪 baseline reproduction | match the public prototype workflow |
| 🧠 custom mixer | implement phase-aware thrust modulation |
| 🧾 logging | record variables needed for test analysis |
| 🔁 later migration reference | compare with PX4 or ArduPilot if needed |

---

## 🏭 5. Commercial and IP Awareness

- [Angel Aerial Systems Trio overview](https://insideunmannedsystems.com/angel-aerial-systems-unveils-innovative-trio-airframe-at-exponential-24/)

Public videos and open-source repositories are useful for education and research. They do not automatically guarantee commercial freedom to operate.

If the project moves toward competition, publication, patent filing, or commercialization, the team should check:

- license terms;
- attribution requirements;
- patent status;
- university policy;
- export-control or aviation restrictions.

---

## 🧾 6. How to Cite Our Internal Results

Use this format for future experiment evidence:

```text
Experiment ID: OUT-2026-XX-XX-01
Vehicle version: baseline-v1
Firmware version: drehmflight-mod-commit-or-date
Configuration: wing chord, arm length, propeller, battery, AUW
Main result: hover power, spin rate, altitude error, observed issue
Artifact path: experiments/outdoor_tests/...
```
