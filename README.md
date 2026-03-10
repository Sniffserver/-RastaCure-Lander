# 🌿 RastaCure Lander

### ESP32 Smart Herb Curing & Burping System

RastaCure Lander is an ESP32-powered smart herb curing system that automates the **burping process** while providing a visually engaging monitoring interface.

The system combines **precise environmental sensing**, **animated displays**, and a **Rastafarian-inspired UI** to help maintain optimal curing conditions while making the device feel alive and interactive.

Built around the **ESP32**, the device monitors humidity and temperature inside curing jars using a **Sensirion SHT41 sensor**, displaying real-time data on a **ST7735S TFT dashboard** while an animated **Mochi-style OLED character** reacts to environmental conditions.

The entire system runs **locally without cloud dependencies**, making it reliable, private, and perfect for DIY automation.

---

# ✨ Features

## 🌡 Real-Time Environmental Monitoring

* High precision **SHT41 temperature & humidity sensor**
* Updates every **5 seconds**
* Optimal curing range monitoring

| Parameter   | Optimal Range   |
| ----------- | --------------- |
| Temperature | **18 – 24°C**   |
| Humidity    | **55 – 62% RH** |

---

## 🖥 ST7735S Smart Dashboard

128×160 TFT display showing:

* Temperature
* Humidity
* Cure status
* Burping activity
* Scrolling Rastafarian alerts

Includes a **custom Rastafarian themed boot screen**.

---

## 🎭 Animated OLED Companion

SSD1306 OLED runs a **Mochi-style animated character** whose expression reflects curing conditions.

Examples:

🙂 Happy → Perfect cure
😰 Sweating → Humidity too high
😟 Concerned → Too dry
🚨 Alert → Mold risk

Animations use **frame-by-frame rendering** optimized for ESP32 memory.

---

## 📊 History Logging

Sensor data stored locally in **SPIFFS**

* 288 samples
* 5 minute intervals
* Persistent across reboots

History views:

* 1 hour
* 6 hours
* 24 hours
* full dataset

---

## 🧠 Intelligent Burping Feedback

Instead of traditional alarms, the system displays **Rastafarian slang alerts** based on environmental conditions.

Example ticker messages:

* “Humidity Irie 🌿”
* “Too much moisture mon – open di jar!”
* “Cure running smooth.”
* “Babylon humidity rising!”

Messages scroll across the bottom of the TFT display.

---

## 🛡 Robust Operation

Built with reliability in mind:

* sensor failure detection
* automatic sensor reinitialization
* fallback simulation mode
* watchdog-safe loops
* I2C timeout handling

---

# ⚙ Hardware

## Required Components

| Component    | Description                            |
| ------------ | -------------------------------------- |
| ESP32        | Dev board (DOIT DevKit V1 or ESP32-S3) |
| SHT41        | Temperature & Humidity Sensor          |
| ST7735S      | 128x160 TFT Display                    |
| SSD1306      | OLED Display (Mochi animations)        |
| Breadboard   | prototyping                            |
| Jumper wires | connections                            |

---

# 🔌 Wiring

## SHT41

| Pin | ESP32  |
| --- | ------ |
| VCC | 3.3V   |
| GND | GND    |
| SDA | GPIO21 |
| SCL | GPIO22 |

---

## ST7735S TFT

| Pin  | ESP32      |
| ---- | ---------- |
| MOSI | GPIO23     |
| SCLK | GPIO18     |
| CS   | GPIO5      |
| DC   | GPIO4      |
| RST  | GPIO15     |
| BLK  | 3.3V / PWM |

---

# 📁 Project Structure

```
RastaCure-Lander
│
├── src
│   ├── main.cpp
│   ├── sensor.cpp
│   ├── display_tft.cpp
│   ├── display_oled.cpp
│   ├── alerts.cpp
│
├── include
│   ├── config.h
│
├── data
│   ├── history_log.json
│
└── platformio.ini
```

---

# 🧪 Sensor Specifications

SHT41 (Sensirion)

* ±0.2°C temperature accuracy
* ±1.8 %RH humidity accuracy
* I2C interface
* ultra-low power
* CRC data integrity

---

# 🚀 Development

Platform:

* **ESP32 Arduino Framework**
* **PlatformIO**

Libraries typically used:

* Adafruit GFX
* Adafruit ST7735
* Adafruit SSD1306
* Sensirion SHT4x
* SPIFFS

---

# 🔒 Privacy

The device operates **fully offline**.

No cloud services
No telemetry
No external data sharing

All processing occurs locally on the ESP32.

---

# 🌍 Inspiration

Inspired by the idea that hardware should feel **alive and expressive**, combining:

* embedded systems
* playful UI
* expressive animation
* reliable environmental monitoring

---

# 📜 License

MIT License
