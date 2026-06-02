# 🧪 Experiment Plan

<p align="center">
  <img src="../assets/experiment_pipeline.svg" alt="Experiment pipeline" width="100%">
</p>

## 🧭 1. Testing Philosophy

Every test should answer one clear question. Every test should also have a clear abort rule.

The project uses staged risk:

```text
propeller-off checks
        ↓
captive propeller-on tests
        ↓
tethered spinning tests
        ↓
short outdoor tests
        ↓
data-driven redesign
```

No stage should be skipped just because the aircraft "looks ready".

---

## 🔌 2. Phase A: Propeller-Off Bench Tests

Goal: verify electronics, firmware, servo limits, and failsafe behavior before any propeller is installed.

| Test | Method | Pass condition |
| --- | --- | --- |
| 🔋 Power check | Use a multimeter for battery, BEC, controller, and servo voltage | Stable voltage, no abnormal heat |
| 📡 RC link | Check channel mapping, arming, kill switch, and mode switch | RC loss enters safe state |
| 🧭 IMU direction | Rotate the aircraft by hand and observe attitude estimate | Roll, pitch, yaw directions are correct |
| ⚙️ Servo limit | Sweep servo range with and without arm load | No binding, no hard limit impact |
| 🚀 Motor order | Run one motor at a time with no propellers | Motor number and direction match the mixer |
| 🧾 Logging | Record a complete power-on, arm, mode-switch, and disarm sequence | Required fields are present |

---

## ⚙️ 3. Phase B: Captive Propeller-On Tests

Goal: verify the powered aircraft while it is fixed or strongly constrained.

| Test | Method | Pass condition |
| --- | --- | --- |
| 🚀 Low-throttle thrust | Increase throttle slowly on a rigid test stand | No abnormal vibration or overcurrent |
| ⚙️ Servo under load | Move pitch mechanism at low throttle | No servo jitter, binding, or overheating |
| 🌀 Spin initiation | Attempt very short low-power spin trend | Spin is controllable and repeatable |
| 🛑 Kill switch | Trigger emergency stop in multiple modes | Motors and servo enter expected safe behavior |
| 🌡️ Thermal check | Measure ESC, motor, BEC, and servo temperature after each run | Below team-defined limits |

Start with very short runs, such as 3 to 10 seconds. Increase duration only when the previous test is clean.

---

## 🪢 4. Phase C: Tethered Tests

Goal: generate low-risk lift and spinning-mode data.

Recommended order:

1. 🛩️ Normal tricopter low-height tethered hover.
2. 📏 Height-hold or manual low-height stabilization.
3. 🌀 Low spin-rate spinning-mode entry and exit.
4. ⚡ Power comparison between normal mode and spinning mode.
5. ⚙️ Servo-angle sweep at limited throttle.
6. 📊 Repeat test with at least three logs for consistency.

Required data:

| Field | Why |
| --- | --- |
| voltage and current | power and efficiency |
| motor commands | control effort and saturation |
| servo command | pitch schedule |
| IMU gyro data | spin rate and vibration |
| height data | lift and control behavior |
| video | safety review and failure analysis |

---

## 🌤️ 5. Phase D: Outdoor Tests

Outdoor tests must happen in an isolated area with supervisor approval.

Restrictions:

- 🌬️ low wind only for first tests;
- 🧍 no people inside the safety boundary;
- 🌳 no trees, poles, buildings, roads, or overhead wires nearby;
- 👀 visual line of sight only;
- 📝 one changed variable per test;
- 🛑 pre-briefed abort conditions.

Recommended outdoor matrix:

| ID | Goal | Main risk | Abort condition |
| --- | --- | --- | --- |
| O-01 | Normal tricopter short hover | Wrong control direction | drift or height exceeds boundary |
| O-02 | Normal low-speed forward flight | mode confusion | unstable steering or current spike |
| O-03 | Low spin-rate spinning mode | structural vibration | uncontrolled spin, vibration, drift |
| O-04 | Spinning-mode height behavior | lift mismatch | height error exceeds threshold |
| O-05 | Direction command while spinning | phase estimate error | command response is inconsistent |
| O-06 | Simulated degradation | insufficient control authority | any unstable attitude or height loss |

Real motor shutdown tests should not be attempted in the first outdoor campaign. Use simulation or software limiting first.

---

## 📊 6. Data Analysis

<p align="center">
  <img src="../assets/data_dashboard.svg" alt="Data dashboard" width="100%">
</p>

Each serious test should produce:

- ⚡ voltage, current, and power plot;
- 🌀 spin rate or yaw rate plot;
- 📏 height and height error plot;
- 🚀 motor command plot;
- ⚙️ servo command plot;
- 📳 vibration or gyro-noise summary;
- 🧾 configuration record.

Write conclusions in three sentences:

1. 🎯 What did we try to prove?
2. 📊 What did the data show?
3. 🔁 What should change next?

---

## 🛑 7. Go/No-Go Rules

<p align="center">
  <img src="../assets/safety_envelope.svg" alt="Safety envelope" width="100%">
</p>

Do not move to the next stage if any of these are true:

- structure check is incomplete;
- kill switch or failsafe has not been tested;
- logs are unavailable;
- propeller-on tests show unexplained vibration, overcurrent, overheating, or wrong control direction;
- students cannot explain the test objective and abort conditions;
- no supervisor or safety lead is present for high-risk tests.
