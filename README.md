# WaistHAR

**WaistHAR: A Waist-Mounted 6-Axis IMU Dataset for Locomotion Activity Recognition and Cross-Dataset Validation**

WaistHAR is a waist-worn 6-axis IMU dataset collected by researchers at the School of Electrical and Electronic Engineering (SEEE), Hanoi University of Science and Technology (HUST). It focuses on three fundamental dynamic locomotion activities: **walking**, **jumping**, and **running**.

---

## 📊 Dataset Overview

- **Activities (3 classes):** `walk`, `jump`, `run`
- **Sensor Placement:** Waist-mounted (elastic strap, [TBD: front-right waist / belt / lower back])
- **Sensor Hardware:** 6-axis IMU (triaxial accelerometer + triaxial gyroscope) — [TBD: e.g., MPU-6050 / ESP32-C3]
- **Dynamic Range:** Accelerometer `[TBD: ±8g / ±16g]`, Gyroscope `[TBD: ±500°/s / ±2000°/s]`
- **Native Sampling Rate:** `[TBD: e.g., 50 Hz / 100 Hz]` (Gravity included in raw signals)
- **Participants:** `[TBD: N]` healthy volunteers (`[TBD: M]` males, `[TBD: F]` females)
- **Standardized Split (20 Hz, 5 s windows, 50% overlap):** 11,298 total windows partitioned strictly by subject (Train: 7,513 | Val: 1,790 | Test: 1,995)

---

## 📂 Repository Structure

Raw recordings are organized hierarchically by subject ID (`S01`–`S15`) and activity class:

```text
WaistHAR/
├── S01/
│   ├── jump.txt
│   ├── run.txt
│   └── walk.txt
├── ...
└── S15/
    ├── jump.txt
    ├── run.txt
    └── walk.txt
