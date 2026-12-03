<div align="center">

# Saikumar Mandaji

**Embedded Firmware Engineer · BLE & IoT Systems · Medical Devices**

[![Portfolio](https://img.shields.io/badge/Portfolio-saikumar--mandaji-1D4ED8?style=flat&logo=google-chrome&logoColor=white)](https://saikumar-mandaji.github.io/Portfolio_Saikumar/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-mandaji--saikumar-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://linkedin.com/in/mandaji-saikumar)
[![Email](https://img.shields.io/badge/Email-mandajisaikumar%40gmail.com-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:mandajisaikumar@gmail.com)

</div>

---

## About Me

Firmware engineer with **5+ years** building embedded systems for medical devices, industrial IoT and BLE wearables — from MCU bring-up and RTOS firmware to wireless protocols, analog front-ends and production deployment.

- 🏥 Currently building safety-critical firmware for medical critical-care devices
- ⚡ Achieved **sub-500nA sleep current** on BGM220-based BLE wearables in production
- 🌍 Shipped firmware on **2500+ RFID smart-card payphones** deployed in the field
- 📡 Built **BeetleGuard**, a LoRa environmental-monitoring system — **5 hubs** active in production

Most of my production work is under NDA; the [portfolio](https://saikumar-mandaji.github.io/Portfolio_Saikumar/) describes it. What's public is below.

---

## Featured Projects

| Project | What it is | How it's verified |
|---|---|---|
| [**arduino-nrf54**](https://github.com/saikumar-mandaji/arduino-nrf54) | Arduino core for the Nordic nRF54L15, built on `nrfx` + CMSIS — Serial/SPI/Wire/ADC/PWM, WDT, TRNG, low-power idle, Nordic SoftDevice Controller + MPSL bring-up, Boards Manager install | Peripherals confirmed on a real nRF54L15-DK over SWD |
| [**tinykernel**](https://github.com/saikumar-mandaji/tinykernel) | From-scratch preemptive RTOS for Cortex-M3 — O(1) priority-bitmap scheduler, PendSV context switch, semaphores, mutexes, wraparound-safe sleep | Host-tested scheduler + independent Python model; ARM build in CI |
| [**lorawan-node**](https://github.com/saikumar-mandaji/lorawan-node) | LoRaWAN 1.0.3 Class A crypto + frame codec (AES-128, CMAC MIC, payload encryption) for ABP uplinks on nRF52840 + RFM95W | FIPS-197 and RFC 4493 test vectors |
| [**modbus-rtu**](https://github.com/saikumar-mandaji/modbus-rtu) | Modbus RTU master + slave stack for STM32F103 + MAX485, with an IDLE-line-framed USART driver | Host-tested + independent Python reference; ARM build in CI |
| [**esp-ota-https**](https://github.com/saikumar-mandaji/esp-ota-https) | ESP32 OTA with certificate-pinned TLS, a validated JSON manifest and post-flash SHA-256 check | Host-tested manifest/version logic |

Each repo has a `VERIFICATION.md` that states plainly what has and hasn't been tested on hardware.

---

## Tech Stack

**MCUs** — STM32 · nRF54L15 · nRF52840 · ESP32 (C3/C6/S3) · Si Labs BGM220 · Raspberry Pi
**RTOS / SDKs** — FreeRTOS · Zephyr · nRF Connect SDK · ESP-IDF · MCUboot
**Wireless & buses** — BLE 5.x · BLE Mesh · Thread · LoRa/LoRaWAN · Wi-Fi · ESP-NOW · CAN · Modbus RTU/TCP · MQTT · SPI · I²C · UART
**Languages** — C · C++ · Python
**Tools** — STM32CubeIDE · Simplicity Studio · VS Code · Git · EasyEDA Pro · logic analyzer · oscilloscope

---

<div align="center">

**Hyderabad, India · [Portfolio](https://saikumar-mandaji.github.io/Portfolio_Saikumar/) · [LinkedIn](https://linkedin.com/in/mandaji-saikumar)**

</div>
