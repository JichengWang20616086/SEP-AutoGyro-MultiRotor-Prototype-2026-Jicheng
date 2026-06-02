# 📦 Baseline Bill of Materials

This BOM is a starting point for the first reproduction aircraft. It does **not** lock the team to specific brands. Update it after checking lab inventory, budget, local availability, and safety requirements.

<p align="center">
  <img src="../assets/cyclone_geometry.svg" alt="Cyclone-Rotor geometry concept" width="100%">
</p>

---

## 🧱 1. Airframe and Mechanical Parts

| Item | Qty | Requirement | Notes |
| --- | ---: | --- | --- |
| Center hub printed parts | 1 set | Holds bearings, servo, gears, and three arm joints | Use public files or functionally equivalent custom parts |
| Hub cover / battery mount | 1 set | Secures battery and protects mechanism | Must prevent battery movement during spin |
| Carbon-fiber tubes | 3 | Same length and similar mass | Record diameter, length, and mass |
| Bearings | 6+ | Support rotating arm joints | At least two support points per arm recommended |
| Servo gear and arm gears | 1 set | Match the center servo | Check backlash and tooth wear |
| Motor mounts | 3 | Rigidly hold tip motors | Must resist vibration |
| Airfoil material | 3 | Foam board, balsa, or lightweight printed sections | Record chord, span, pitch angle, and mass |
| Fasteners | many | screws, nuts, washers, threadlocker | Inspect before every propeller-on test |

---

## 🚀 2. Propulsion and Power

| Item | Qty | Requirement | Notes |
| --- | ---: | --- | --- |
| Brushless motors | 3 | Matched thrust and KV | Record exact model |
| ESCs | 3 | Current margin above expected peak | Record firmware and calibration method |
| Propellers | multiple sets | Matched to motor and battery | Keep spares for testing |
| LiPo batteries | multiple | Sufficient discharge current | Record cell count, capacity, C rating |
| BEC | 1 to 2 | Stable supply for controller and servo | Servo supply should be checked separately |
| Voltage/current sensor | 1 | Required for power comparison | Serious efficiency tests need power data |

---

## 🧠 3. Control and Sensors

| Item | Qty | Requirement | Notes |
| --- | ---: | --- | --- |
| Teensy 4.x or equivalent controller | 1 | Supports dRehmFlight or custom code | Recommended for baseline reproduction |
| IMU | 1 | At least 6-DoF | Confirm gyro range for expected spin rate |
| RC receiver | 1 | Supports mode switch and kill switch | Failsafe must be tested |
| Center servo | 1 | Enough torque and speed for arm pitch | PWM range must be software-limited |
| Optional lidar | 1 | Low-altitude ranging | Useful for height and power experiments |
| Optional phase/RPM sensor | 1 | Measures spin phase or spin rate | Valuable for direction control research |

---

## 🧪 4. Tools and Test Equipment

| Tool | Use |
| --- | --- |
| Multimeter | power and wiring checks |
| Power meter or current probe | hover power measurement |
| IR thermometer or thermal camera | motor, ESC, servo, and BEC temperature |
| Threadlocker and torque notes | reduce fastener loosening |
| Safety stand or tether frame | propeller-on lab testing |
| Safety glasses and LiPo fire bag | basic safety equipment |
| Camera | test evidence and failure analysis |

---

## ❓ 5. Open Decisions

- 🎯 What is the target all-up weight for baseline-v1?
- 🚀 Which motor, propeller, and battery combination will be used?
- ⚙️ Is the center servo torque margin enough?
- 🌀 Does the IMU gyro range cover the expected spinning rate?
- 🧪 Does the lab already have a safety stand, power meter, and lidar?
- 🧾 How will large videos and logs be stored after outdoor tests?
