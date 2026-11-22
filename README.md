<div align="center">

# Sentinel Swarm v2: Multi-Modal Biometric Attendance System

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black) ![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white) ![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat-square&logo=raspberrypi&logoColor=white)

</div>

> **This is v2.** The complete, latest system is **[smart-attendance-management-system_v_3](https://github.com/MeshanNawod/smart-attendance-management-system_v_3)**.


An integrated, multi-modal biometric attendance and access control system developed for the **CSC2052** project. The system combines edge hardware nodes (ESP32 microcontrollers and Raspberry Pi face recognition modules) with a centralized PHP web dashboard and MySQL database backend to automate real-time attendance tracking.

---

## 🚀 Key Features

* **Multi-Modal Verification:** Supports both fingerprint verification (via microcontroller-integrated biometric sensors) and face recognition.
* **Edge Processing & Microcontroller Integration:** Utilizes ESP32 expansion boards to handle local sensor polling, card/fingerprint reading, and real-time network communication.
* **Centralized Web Dashboard:** A robust PHP-backed management interface for viewing live attendance logs, managing user profiles, and generating reports.
* **Secure Database Schema:** Normalized MySQL architecture designed to securely store user credentials, device states, and attendance logs.

---

## 🛠️ Tech Stack & Hardware Components

### **Software & Backend**
* **Backend:** PHP, MySQL
* **Microcontroller Firmware:** C / C++ (Arduino IDE / ESP-IDF)
* **Computer Vision / Edge Node:** Python (OpenCV / face recognition libraries on Raspberry Pi)

### **Hardware Components**
* ESP32 30-pin Development Board / Expansion Adapter
* FM10A Fingerprint Sensor / RC522 RFID Reader
* Raspberry Pi (for camera-based facial recognition nodes)
* DS3231 Real-Time Clock (RTC) & I2C LCD Display
* XL6009 Step-Down DC-DC Converters & MOSFET Power Switching Modules

---

## 📂 Repository Structure

```text
├── index.php, login.php, logout.php       # entry, sign-in and sign-out
├── students.php, teachers.php, lecture.php
├── student_dashboard.php, teacher_dashboard.php
├── device.php, instructions.php, export_csv.php
├── api/                # endpoints for devices and the dashboard (RFID, face, heartbeat, OTA, logs, schedule ...)
├── includes/           # config, database connection, auth, headers and helpers
├── js/                 # dashboard scripts and in-browser face recognition (face-api.js)
├── css/                # styles
├── models/, weights/   # face-api.js model weights
├── esp32_firmware/     # ESP32 attendance node firmware (.ino)
└── sql/                # database migrations
```

## ⚙️ Getting Started

1. **Database:** create a MySQL database named `csc2052` and run the scripts in `sql/`. Set the user and password in `includes/db.php`.
2. **Secrets:** set the `SS_HEARTBEAT_SECRET` and `SS_HARDWARE_API_KEY` environment variables (see `includes/config.php`).
3. **Web dashboard:** serve the folder with Apache or Nginx and PHP, or run `php -S localhost:8000` for a quick test, then open `http://localhost:8000`.
4. **ESP32:** open `esp32_firmware/esp32_firmware.ino` in the Arduino IDE, set your Wi-Fi and server address, select **ESP32 Dev Module** and upload.

## 👥 Author

**Meshan Nawod** (S/22/314), Faculty of Science, University of Peradeniya · [Portfolio](https://meshannawod.github.io/)

## 📄 License

GPL-2.0-or-later. See [LICENSE](LICENSE).
