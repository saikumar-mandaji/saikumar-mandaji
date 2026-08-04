<div align="center">

# Saikumar Mandaji

**Embedded Firmware Engineer · BLE & IoT Systems · Medical Devices**

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Roboto+Mono&size=16&pause=1200&color=1D4ED8&center=true&width=500&lines=Embedded+Firmware+Engineer;BLE+5.3+%7C+FreeRTOS+%7C+Zephyr+RTOS;STM32+%7C+nRF54L15+%7C+ESP32+%7C+BGM220;Medical+Devices+%7C+Industrial+IoT+%7C+Wearables)](https://git.io/typing-svg)

[![Portfolio](https://img.shields.io/badge/Portfolio-saikumar--mandaji-1D4ED8?style=flat&logo=google-chrome&logoColor=white)](https://saikumar-mandaji.github.io/Portfolio_Saikumar/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mandaji--saikumar-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/mandaji-saikumar)
[![Email](https://img.shields.io/badge/Email-mandajisaikumar%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:mandajisaikumar@gmail.com)

</div>

---

## About Me

Firmware engineer with **5+ years** building production-grade embedded systems for medical devices, industrial IoT platforms, and smart wearables. I work across the full stack — from bare-metal MCU bring-up and RTOS/bootloader design to wireless protocol implementation (BLE Mesh, Thread, LoRaWAN, ESP-NOW, CAN, Modbus), analog front-end circuits, and secure OTA delivery.

- 🏥 Currently building safety-critical firmware (medical devices)
- ⚡ Achieved **sub-500nA sleep current** on BGM220-based BLE wearables in production
- 🌐 Deployed firmware across **2500+ devices** in the field
- 📡 Running **5 active LoRa hubs** for BeetleGuard environmental monitoring
- 🔐 Built a **signed, rollback-safe MCUboot OTA pipeline** (Ed25519, image confirm/revert) from scratch
- 🧩 Shipped a small **preemptive RTOS kernel** (priority scheduling, mutexes, semaphores) for Cortex-M, with a host-testable portable core

---

## Open Source Contributions

| Project | PR | Status | Fix |
|---|---|---|---|
| [**ARM-software/CMSIS_6**](https://github.com/ARM-software/CMSIS_6) | [#305](https://github.com/ARM-software/CMSIS_6/pull/305) | ✅ Merged | Fixed undefined-behavior signed left-shift overflow in `ARM_MPU_SetMemAttrEx` by promoting the operand to `uint32_t` before shifting |
| [**arduino/ArduinoCore-API**](https://github.com/arduino/ArduinoCore-API) | [#276](https://github.com/arduino/ArduinoCore-API/pull/276) | 🟡 Open | `String`: compare embedded NUL bytes correctly (`memcmp` instead of `strcmp`/`strncmp` in `compareTo`, `startsWith`, `endsWith`) |
| [**FreeRTOS/FreeRTOS-Kernel**](https://github.com/FreeRTOS/FreeRTOS-Kernel) | [#1453](https://github.com/FreeRTOS/FreeRTOS-Kernel/pull/1453) | 🟡 Open | POSIX port: check `pthread_key_create`/`pthread_setspecific` return values to fix a thread-marker leak and silent thread misclassification |
| [**arduino/ArduinoCore-avr**](https://github.com/arduino/ArduinoCore-avr) | [#629](https://github.com/arduino/ArduinoCore-avr/pull/629) | 🟡 Open | `Stream`: compare terminator/target bytes as `unsigned char` so bytes ≥ 0x80 no longer sign-extend and silently fail to match in `readBytesUntil`/`readStringUntil`/`find` |

---

## Tech Stack

**MCUs & SoCs**

![STM32](https://img.shields.io/badge/STM32-03234B?style=flat&logo=stmicroelectronics&logoColor=white)
![nRF54L15](https://img.shields.io/badge/nRF54L15-00A9CE?style=flat&logo=nordicsemiconductor&logoColor=white)
![nRF52840](https://img.shields.io/badge/nRF52840-00A9CE?style=flat&logo=nordicsemiconductor&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32%20%2F%20C3%20%2F%20C6-E7352C?style=flat&logo=espressif&logoColor=white)
![Si Labs BGM220](https://img.shields.io/badge/BGM220-003087?style=flat&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-A22846?style=flat&logo=raspberrypi&logoColor=white)

**Languages**

![Embedded C](https://img.shields.io/badge/Embedded_C-00599C?style=flat&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)

**RTOS & Firmware**

![FreeRTOS](https://img.shields.io/badge/FreeRTOS-8CC84B?style=flat&logoColor=white)
![Zephyr](https://img.shields.io/badge/Zephyr_RTOS-6E3B8E?style=flat&logo=zephyrproject&logoColor=white)
![ESP-IDF](https://img.shields.io/badge/ESP--IDF-E7352C?style=flat&logo=espressif&logoColor=white)
![MCUboot](https://img.shields.io/badge/MCUboot-1D4ED8?style=flat&logoColor=white)

**Wireless & Protocols**

![BLE](https://img.shields.io/badge/Bluetooth_LE_5.3-0082FC?style=flat&logo=bluetooth&logoColor=white)
![BLE Mesh](https://img.shields.io/badge/BLE_Mesh-0082FC?style=flat&logo=bluetooth&logoColor=white)
![Thread](https://img.shields.io/badge/Thread%20%2F%20802.15.4-00979D?style=flat&logoColor=white)
![LoRa](https://img.shields.io/badge/LoRa%2FLoRaWAN-34495E?style=flat&logoColor=white)
![WiFi](https://img.shields.io/badge/Wi--Fi-1D4ED8?style=flat&logo=wifi&logoColor=white)
![ESP-NOW](https://img.shields.io/badge/ESP--NOW-E7352C?style=flat&logo=espressif&logoColor=white)
![CAN](https://img.shields.io/badge/CAN_bus-4B4B4B?style=flat&logoColor=white)
![Modbus](https://img.shields.io/badge/Modbus_RTU%2FTCP-4B4B4B?style=flat&logoColor=white)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat&logo=eclipsemosquitto&logoColor=white)

**Tools**

![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=flat&logo=visualstudiocode&logoColor=white)
![STM32CubeIDE](https://img.shields.io/badge/STM32CubeIDE-03234B?style=flat&logo=stmicroelectronics&logoColor=white)
![Simplicity Studio](https://img.shields.io/badge/Simplicity_Studio-003087?style=flat&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![EasyEDA](https://img.shields.io/badge/EasyEDA_Pro-1A73E8?style=flat&logoColor=white)

---

## GitHub Stats

<div align="center">

![Stats](https://github-profile-summary-cards.vercel.app/api/cards/stats?username=saikumar-mandaji&theme=default)
&nbsp;
![Languages](https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=saikumar-mandaji&theme=default)

![Profile Details](https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=saikumar-mandaji&theme=default)

</div>

---

## Featured Projects

**RTOS, Bootloaders & Protocol Stacks**

| Project | Domain | Description |
|---|---|---|
| [**secure-ota**](https://github.com/saikumar-mandaji/secure-ota) | Bootloader/Security | MCUboot-based signed OTA (Ed25519), rollback-safe image confirm/revert, SMP over BLE |
| [**tinykernel**](https://github.com/saikumar-mandaji/tinykernel) | RTOS | Preemptive priority-scheduled kernel for Cortex-M — mutexes, semaphores, host-testable core |
| [**modbus-rtu**](https://github.com/saikumar-mandaji/modbus-rtu) | Industrial Protocol | Modbus RTU master/slave stack over RS-485, CRC-16, host-testable frame parsing |
| [**lorawan-node**](https://github.com/saikumar-mandaji/lorawan-node) | LPWAN | LoRaWAN end-node (Class A), OTAA join, AES-CMAC/CTR crypto, duty-cycle compliant |

**ESP32 / ESP-IDF IoT Batch**

| Project | Domain | Description |
|---|---|---|
| [**espnow-mesh**](https://github.com/saikumar-mandaji/espnow-mesh) | Mesh Networking | Multi-hop ESP-NOW flood-routing mesh with dedup/TTL, no Wi-Fi AP required |
| [**esp-ble-mesh-light**](https://github.com/saikumar-mandaji/esp-ble-mesh-light) | BLE Mesh | Standards-compliant Generic OnOff/Level server node, PWM dimming curve, transitions |
| [**esp-ota-https**](https://github.com/saikumar-mandaji/esp-ota-https) | Secure OTA | HTTPS OTA over dual-slot (two-OTA) partition table, TLS cert pinning |
| [**esp-thread-node**](https://github.com/saikumar-mandaji/esp-thread-node) | Thread/802.15.4 | ESP32-C6 OpenThread end-device, CoAP-lite on/off actuator over UDP/IPv6 |
| [**esp-can-gateway**](https://github.com/saikumar-mandaji/esp-can-gateway) | CAN Bus | CAN-to-JSON telemetry gateway, TWAI driver, signal decode over MQTT |
| [**esp-modbus-gateway**](https://github.com/saikumar-mandaji/esp-modbus-gateway) | Industrial Protocol | Modbus RTU-to-TCP/MQTT gateway bridging RS-485 field devices to the cloud |

**Medical & Sensing**

| Project | Domain | Description |
|---|---|---|
| [**nRF52840 PPG — MAX30102**](https://github.com/saikumar-mandaji/nrf52840-ppg-max30102) | Medical | SpO₂ + heart rate via MAX30102, I²C driver, ratio-of-ratios SpO₂, BLE GATT notify |
| [**ESP32 IoT Data Logger**](https://github.com/saikumar-mandaji/esp32-mqtt-logger) | Industrial | RS485/Modbus, 4–20mA (ADS1115), MQTT QoS-1 alarms, ESP-IDF |
| [**BLE Beacon Scanner**](https://github.com/saikumar-mandaji/ble-beacon-scanner) | IoT | Custom advertising payload decoder, live fleet table, missed-packet detection |

**Tools & Personal**

| Project | Domain | Description |
|---|---|---|
| [**UART Debug Tools**](https://github.com/saikumar-mandaji/uart-debug-tools) | Tools | Serial reader, binary packet parser, real-time plotter, calibration tool |
| [**Modern Flame Diya**](https://github.com/saikumar-mandaji/modern-flame-diya) | Personal | ATtiny85 WS2812 flame animation, capacitive touch, custom PCB |
| [**Portfolio**](https://github.com/saikumar-mandaji/Portfolio_Saikumar) | Web | Professional firmware engineer portfolio — live at saikumar-mandaji.github.io |

---

## What I'm Working On

- 🔬 Medical device firmware on **Si Labs BGM220** and **STM32** 
- 📶 Working with **nRF54L15** on nRF Connect SDK — BLE 6.0 firmware on Cortex-M33
- 📡 Expanding the ESP-IDF IoT batch (BLE Mesh, Thread, CAN, Modbus, LoRaWAN, secure OTA) with real-hardware BOMs for every project
- 🐍 Python tooling for UART-based embedded device analysis and automated calibration

---

<div align="center">

**Hyderabad, India · [Portfolio](https://saikumar-mandaji.github.io/Portfolio_Saikumar/) · [LinkedIn](https://linkedin.com/in/mandaji-saikumar)**

</div>
