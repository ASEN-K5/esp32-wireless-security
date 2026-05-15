# ESP32 Wi-Fi Security Lab

![PlatformIO](https://img.shields.io/badge/PlatformIO-ESP32-orange)
![Purpose](https://img.shields.io/badge/Purpose-Education%20%26%20Lab-blue)
![Scope](https://img.shields.io/badge/Scope-Authorized%20Testing-green)
![License](https://img.shields.io/badge/License-GPL--3.0-lightgrey)

> **A PlatformIO-based ESP32 project for studying Wi-Fi management-frame behavior and wireless security awareness in a controlled lab environment.**
>
> This repository is intended for coursework, demonstration, and defensive security learning only. It must only be used on networks, devices, and access points that you own or have explicit permission to test.

---

## 📌 Overview

**ESP32 Wi-Fi Security Lab** is an embedded wireless security learning project built for the ESP32 platform. The project demonstrates selected Wi-Fi management-frame concepts in an isolated lab so students can better understand how wireless client connectivity works and why proper Wi-Fi security configuration matters.

This repository focuses on the ESP32 firmware component of a larger wireless security coursework topic. It is designed for academic explanation, controlled demonstration, and defensive awareness rather than real-world disruption.

The project does **not** provide credential capture, phishing pages, malware behavior, persistence mechanisms, or unauthorized MITM functionality.

---

## 🎯 Project Objectives

The main objectives of this project are:

1. Understand how ESP32 can be used as a low-cost embedded platform for wireless security education.
2. Study selected Wi-Fi management-frame concepts in a safe and controlled environment.
3. Demonstrate why wireless networks should be configured with strong security controls.
4. Support a university-level lab report with clear technical, ethical, and legal boundaries.
5. Encourage defensive thinking when evaluating wireless network reliability and exposure.

---

## 🧠 Learning Outcomes

After reviewing or running this project in an authorized lab, students should be able to explain:

- The role of access points and wireless clients in a Wi-Fi network.
- The purpose of management frames in IEEE 802.11 wireless communication.
- How wireless connectivity can be affected when management-frame behavior is not properly protected.
- Why testing must be restricted to owned or explicitly authorized lab networks.
- How defensive controls such as WPA2/WPA3 configuration and Protected Management Frames can reduce exposure in supported environments.

---

## 🧩 Main Components

The repository is organized as a PlatformIO ESP32 firmware project:

```text
ESP32-WiFi-Security-Lab/
├── include/
│   ├── deauth.h
│   ├── definitions.h
│   ├── types.h
│   └── web_interface.h
├── src/
│   ├── deauth.cpp
│   ├── general.cpp
│   ├── main.cpp
│   └── web_interface.cpp
├── platformio.ini
├── LICENSE
└── README.md
```

### Component Summary

| Component | Description |
|---|---|
| `src/main.cpp` | Main firmware entry point for ESP32 runtime initialization. |
| `src/web_interface.cpp` | Implements the local web interface used for controlled lab interaction and demonstration. |
| `src/deauth.cpp` | Contains the wireless management-frame demonstration logic for authorized lab testing. |
| `src/general.cpp` | Provides shared helper functions used by the firmware. |
| `include/` | Contains header files, shared definitions, and data structures. |
| `platformio.ini` | Defines the PlatformIO environment, board target, framework, and build configuration. |

---

## 🧰 Hardware Requirements

To use this project in a controlled lab, the following hardware is recommended:

- ESP32 development board
- USB cable for firmware flashing and serial output
- Private test router or access point
- One or more test client devices
- Isolated lab environment with explicit permission for wireless testing

---

## 💻 Software Requirements

Recommended software setup:

- [Visual Studio Code](https://code.visualstudio.com/)
- [PlatformIO IDE extension](https://platformio.org/install/ide?install=vscode)
- ESP32 board support through PlatformIO
- USB serial driver for the ESP32 board, if required by the device

---

## ⚙️ Build

This project uses PlatformIO.

Clone the repository:

```bash
git clone https://github.com/<your-username>/esp32-wifi-security-lab.git
cd esp32-wifi-security-lab
```

Build the firmware:

```bash
pio run
```

Upload the firmware to a connected ESP32 board only in an authorized lab environment:

```bash
pio run --target upload
```

Monitor serial output:

```bash
pio device monitor
```

> This repository intentionally avoids documenting offensive usage workflows. Any testing must be performed only in a private, isolated, and authorized lab environment.

---

## 🔬 Authorized Lab Scope

This project should only be used in environments such as:

- A private test router or access point owned by the student or lab
- A closed classroom lab network approved by the instructor
- Test ESP32/client devices used only for demonstration
- A shielded or separated environment where third-party users are not affected

Do **not** run this project against public Wi-Fi, campus Wi-Fi, company Wi-Fi, coffee shop Wi-Fi, neighbor networks, or any network without written permission.

---

## 🛡️ Defensive Learning Value

This project is useful for explaining several defensive security lessons:

- Why wireless management frames are important in Wi-Fi communication
- How wireless client connectivity can be disrupted in poorly protected environments
- Why network administrators should use strong WPA2/WPA3 configurations
- Why Protected Management Frames may help reduce the impact of certain management-frame abuse scenarios when supported and properly configured
- Why wireless testing must always follow authorization, containment, and responsible-use principles

---

## 🧪 Suggested Lab Environment

For coursework or demonstration, the recommended environment is:

```text
[ESP32 Board]  --->  [Private Test Access Point]  --->  [Test Client Device]
```

The lab should be isolated from production networks and should not include unrelated users or third-party devices.

Recommended lab rules:

- Use only owned or approved test equipment.
- Keep the test network separate from real users.
- Record observations for academic reporting only.
- Stop testing immediately if unintended devices or networks are affected.

---

## 📚 Suggested Report Topics

This repository can support a university report with the following structure:

1. Introduction to wireless security
2. Overview of Wi-Fi access points and wireless clients
3. Overview of IEEE 802.11 management frames
4. ESP32 as an embedded security learning platform
5. Firmware architecture and project structure
6. Controlled lab setup and testing boundaries
7. Defensive lessons and mitigation methods
8. Ethical and legal considerations
9. Conclusion and future improvements

---

## ⚖️ Legal and Ethical Notice

This repository is provided strictly for **educational and authorized security research**.

By using this project, you agree that:

- You will only test on networks and devices that you own or are explicitly authorized to assess.
- You will not disrupt third-party users, networks, devices, or services.
- You will not use this project for harassment, unauthorized access, credential theft, or real-world attacks.
- You are responsible for complying with local laws, university rules, and lab policies.

Misuse of wireless security tools may violate laws and institutional policies.

---

## 👤 Author

**Truong Xuan Nhat**  
Student Project — Wireless Security Lab

---

## 📄 License

This project follows the license included in the repository. See [`LICENSE`](./LICENSE) for details.
