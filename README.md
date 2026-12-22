# WaistHAR

**WaistHAR: A Waist-Mounted 6-Axis IMU Dataset for Locomotion Activity Recognition **

WaistHAR is a waist-worn 6-axis IMU dataset collected by researchers at the School of Electrical and Electronic Engineering (SEEE), Hanoi University of Science and Technology (HUST). It focuses on three fundamental dynamic locomotion activities: **walking**, **jumping**, and **running**.

---

## 📊 Dataset Overview

- **Activities (3 classes):** `walk`, `jump`, `run`
- **Sensor Placement:** Waist-mounted (elastic strap, at the hip / waist level)
- **Sensor Hardware:** 6-axis IMU (triaxial accelerometer + triaxial gyroscope) — MPU-6050 integrated with ESP32-C3 microcontroller
- **Native Sampling Rate:** `50 Hz` *(Lưu ý: 100 Hz được dùng trong bước hiệu chuẩn tĩnh)* (Gravity included in raw signals)
- **Participants:** `15` healthy volunteers (`9` males, `6` females)
