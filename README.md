# 🌿 Smart Herb Curing & Burping Monitor


> **TL;DR** — An ESP32-powered device that monitors temperature & humidity inside curing jars in real-time, tells you exactly when to burp them, and shows the vibe on a colour TFT dashboard + an animated OLED companion character named **Mochi**.

---

## 🧠 What Is This?

Curing herb properly is all about **keeping humidity between 58–62% RH** and **temperature between 18–24°C**. Too wet = mold. Too dry = dead terpenes. You basically have to check your jars constantly and "burp" them (open the lid for 10–15 min) to release stale humid air.

**This device does the watching for you.** It reads the environment every 5 seconds, runs a local AI scoring engine, and screams at you (via a flashing LED and a scrolling display) when something needs attention.

---

## ✨ Feature Highlights

| Feature | What it does |
|---|---|
| 📊 **TFT Dashboard** | Full-colour 128×160 display: status, temp, humidity, cure score arc, graph, scrolling tips |
| 🐱 **Mochi Companion** | Animated face on OLED — happy, worried, hot, cold, sleeping, alert based on jar conditions |
| 🧠 **CureAI Engine** | Heuristic scoring (0–100), trend detection, anomaly alerts, dew point risk, predictive burp warnings |
| 💡 **Status LEDs** | Blue LED breathes with cure quality; Red LED fires on critical alerts |
| 💾 **Data Logging** | Rotating JSONL log to onboard flash (LittleFS) — one entry every 5 min, ~288/day |
| 🧪 **Boveda Support** | Configure your 58% or 62% Boveda pack — ideal zone adjusts automatically |
| 🔄 **Fault Tolerance** | If the sensor goes offline, device switches to simulated data and flags it clearly |
| 🌡️ **Dew Point Watch** | Flags condensation risk when dew point gets within 2°C of air temperature |

---

## 📸 Display Layout

### TFT (128×160) — Main Dashboard

```
┌──────────────────────┐  ← 20px  Status header (e.g. "PERFECT", "BURP NOW!")
├──────────────────────┤
│   21.4°C  │  60.2%   │  ← 44px  Sensor widgets — temp & humidity, trend arrows
├──────────────────────┤
│       ◯ 87           │  ← 60px  Cure score arc gauge (0–100)
│      (arc)           │
├──────────────────────┤
│   ▁▂▃▄▅▃▂ [58–62%]  │  ← 17px  Humidity history graph (last ~64 min)
├──────────────────────┤
│ >> BURP TIP: Open... │  ← 15px  Scrolling alert ticker (60 tip strings)
└──────────────────────┘
```

### OLED (128×64) — Mochi Companion

Mochi is a little round face that reacts to your jar's conditions:

| Mood | When |
|---|---|
| 😊 **HAPPY** | 58–62% RH, temp perfect — floating music notes ♪ |
| 😌 **CONTENT** | Slightly off but stable — slow bass heartbeat pulse |
| 😟 **WORRIED** | Mild humidity or temp deviation |
| 🥵 **HOT** | Temperature too high |
| 🥶 **COLD** | Temperature too low |
| 😱 **ALERT** | Humidity critical / mold risk — urgent |
| 😢 **SAD** | Humidity too low — herb is drying out |
| 😴 **SLEEPING** | System idle, no fresh readings |
| 💀 **ERROR** | Sensor failure |

---

## 🔩 Hardware

### Parts List

| Component | Spec | Notes |
|---|---|---|
| **Microcontroller** | ESP32 DevKit V1 (WROOM-32) | Any 38-pin ESP32 works |
| **Temp/Humidity Sensor** | Sensirion SHT41 | I2C address `0x44` |
| **TFT Display** | ST7735S 128×160 (GREENTAB) | SPI, 1.8" typical |
| **OLED Display** | SSD1306 128×64 | I2C address `0x3C` |
| **Blue LED** | Any 3mm/5mm | Shares GPIO 2 with TFT backlight |
| **Red LED** | Any 3mm/5mm | GPIO 16 |
| **Resistors** | 330Ω × 2 | One per LED |

### Wiring

#### I2C Bus (SHT41 + SSD1306)
```
ESP32 GPIO 21  →  SDA
ESP32 GPIO 22  →  SCL
```

#### TFT SPI (ST7735S)
```
GPIO 23  →  MOSI
GPIO 18  →  SCLK
GPIO  5  →  CS
GPIO  4  →  DC
GPIO 15  →  RST
GPIO  2  →  BLK (backlight — also blue LED)
```

#### LEDs
```
GPIO  2  →  330Ω  →  Blue LED  →  GND   (TFT backlight + status)
GPIO 16  →  330Ω  →  Red LED   →  GND   (critical alerts)
```

> ⚠️ **GPIO 2 is shared** between the TFT backlight and the blue LED. The firmware manages both via LEDC PWM — you don't need to do anything special, just wire them both to GPIO 2.

---

## 🚀 Getting Started

### Prerequisites

- [PlatformIO](https://platformio.org/) (VS Code extension recommended)
- USB cable for the ESP32

### 1. Clone the Repo

```bash
git clone https://github.com/yourusername/smart-herb-curing-monitor.git
cd smart-herb-curing-monitor
```

### 2. Configure Your Setup

Open `config.h` and tweak as needed:

```cpp
// ── Boveda Pack ────────────────────────────────────────────────
#define BOVEDA_MODE  true   // set false if not using one
#define BOVEDA_RH    62     // match the % on your pack (58 or 62)
```

The Boveda setting shifts the "PERFECT" zone automatically:
- `BOVEDA_RH 62` → perfect zone = **60–64% RH**
- `BOVEDA_RH 58` → perfect zone = **56–60% RH**
- No Boveda → perfect zone = **58–62% RH**

### 3. Build & Flash

```bash
# Build only
pio run

# Build + upload
pio run --target upload

# Monitor serial output
pio device monitor
```

Serial runs at **115200 baud**. You'll see logs like:
```
[I] SHT41 ok: 21.4°C  60.2%RH
[I] CureAI → score=87  state=PERFECT  burp=false
[W] Humidity rising: 64.1% (+0.8%/min) → WARN in ~3 min
```

### 4. LittleFS (Data Logging)

The filesystem is built and uploaded automatically by PlatformIO. Logs are written to `/cure_log.jsonl` on the ESP32's internal flash. When the file exceeds **150 KB**, it rotates to `/cure_log.bak.jsonl` and starts fresh.

To retrieve logs, use the PlatformIO filesystem tools or mount via serial file transfer.

---

## 🧠 CureAI — How the Scoring Works

The CureAI engine runs every 5 seconds and produces a **cure score from 0 to 100**.

### Score Model (weighted)

| Component | Weight | What it checks |
|---|---|---|
| Humidity accuracy | **40pts** | How close RH is to the ideal band |
| Temperature accuracy | **30pts** | How close temp is to 18–24°C |
| Trend stability | **20pts** | Is humidity drifting or stable? |
| Burp efficiency | **10pts** | Penalty for missed/delayed burps |

### Status Levels

| Status | Condition | Action |
|---|---|---|
| ✅ `PERFECT` | 18–24°C, 58–62% RH | Relax |
| 🌡️ `TEMP_LOW` | Below 18°C | Find a warmer spot |
| 🌡️ `TEMP_HIGH` | 24–28°C | Move to cooler area |
| 💧 `HUMID_LOW` | Below 55% RH | Too dry — skip next burp |
| 💧 `HUMID_HIGH` | 65–70% RH | **Burp the jar now** |
| ☠️ `HUMID_CRITICAL_HIGH` | Above 70% RH | **Mold risk — open immediately** |
| 🔥 `TEMP_CRITICAL` | Above 28°C | Terpenes degrading fast |
| ❌ `SENSOR_ERROR` | SHT41 offline | Check wiring |

### Advanced Features

**Anomaly Detection** — The engine learns a baseline RH for your specific jar over time using a slow EMA. If humidity deviates significantly from that baseline, it flags an anomaly.

**Predictive Warning** — Based on the current humidity trend rate, the engine calculates *how many minutes* until you hit `HUMID_HIGH` and shows a countdown.

**Dew Point Risk** — If the dew point comes within 2°C of the air temperature, condensation is possible inside the jar and you'll see a warning.

**Boveda Expiry Detection** — If the learned baseline drifts more than 5% below the configured Boveda RH, the device flags that your pack may need replacing.

---

## 🏗️ Architecture

The firmware runs **5 concurrent FreeRTOS tasks** across both ESP32 cores:

```
Core 0 (protocol stack)       Core 1 (application)
─────────────────────         ─────────────────────
SensorTask    pri 4           TFT_UITask    pri 3
AITask        pri 3           OLED_AnimTask pri 2
LoggingTask   pri 2
```

### Shared State & Mutexes

All tasks communicate through a single `SystemState` struct in RAM. Access is protected by two FreeRTOS mutexes:

```
g_stateMutex  — guards SystemState (all tasks)
g_i2cMutex    — guards I2C bus (SHT41 + SSD1306)
```

> ⚠️ **Mutex acquisition order is strict** — always acquire `i2cMutex` BEFORE `stateMutex`. Reversing this order risks deadlock.

### Task Intervals

| Task | Interval | What it does |
|---|---|---|
| SensorTask | 5000ms | Reads SHT41 temp + humidity |
| AITask | 5000ms | Runs CureAI, updates SystemState |
| TFT_UITask | 500ms | Refreshes dashboard (dirty-flag diff) |
| OLED_AnimTask | 120ms | Advances Mochi animation frame |
| LoggingTask | 300000ms (5 min) | Appends JSONL entry to LittleFS |

---

## 📁 File Structure

```
├── config.h          — Single source of truth: pins, enums, SystemState, colours
├── main.cpp          — FreeRTOS task setup, mutexes, boot sequence
├── CureAI.cpp/h      — Heuristic scoring engine (ring buffer, trend, anomaly, dew point)
├── SHT41Sensor.cpp/h — SHT41 I2C driver wrapper
├── tft_ui.cpp/h      — ST7735S dashboard renderer (5 zones, dirty-flag partial redraws)
├── oled_mochi.cpp/h  — Mochi OLED animation engine (9 moods, smooth pupil lerp)
├── led_status.cpp/h  — LEDC PWM breathing + red alert LED
├── ui_strings.h      — 60 PROGMEM tip strings (burp tips, Jah wisdom, status alerts)
└── platformio.ini    — Build config, library deps, TFT_eSPI flags
```

---

## 🎨 Colour Palette

The dashboard uses a **Rastafarian green / gold / red** theme with ADHD-safe pastel variants for ambient elements (so your eyes aren't screaming at everything at once):

| Colour | Usage |
|---|---|
| 🟢 Green | PERFECT status, healthy cure |
| 🟡 Gold | Gentle warnings, UI accents |
| 🔴 Red | Danger, mold risk |
| ⬛ Black | Background |
| 🔵 Cyan | Cold temperature |

Idle/ambient elements (scrolling ticker, graph line when not critical) use muted pastel versions of these colours — full brightness is reserved for things that actually need your attention.

---

## 📦 Dependencies

Managed by PlatformIO:

```ini
bodmer/TFT_eSPI @ ^2.5.43
adafruit/Adafruit SSD1306 @ ^2.5.9
adafruit/Adafruit GFX Library @ ^1.11.9
sensirion/Sensirion I2C SHT4x @ 1.0.0
sensirion/Sensirion Core @ ^0.6.0
bblanchon/ArduinoJson @ ^7.0.4
```

Platform: `espressif32 @ 6.9.0`

---

## 🔧 Troubleshooting

**Display shows wrong colours?**
The ST7735S panel has BGR channel order. Colours in `config.h` are pre-swapped. Do **not** add `-D TFT_BGR` to build flags — it will double-swap and break everything.

**SPI corruption / colour glitches?**
Try reducing `SPI_FREQUENCY` in `platformio.ini`:
```
40000000 → 27000000 → 20000000
```

**Sensor shows `NO SENSOR` / simulation mode?**
Check I2C wiring (GPIO 21/22). The SHT41 I2C address is `0x44`. When offline, the device simulates T≈21°C / RH≈60.5% with gentle sine noise so the display stays functional.

**I2C address conflict between SHT41 and SSD1306?**
They use different addresses: SHT41 = `0x44`, SSD1306 = `0x3C`. If your OLED uses `0x3D`, update `OLED_I2C_ADDR` in `config.h`.

**Serial output missing / garbled?**
Baud rate is 115200. Make sure your monitor matches. PlatformIO's monitor does this automatically.

---

## 📋 Log Format

Each LittleFS entry is a single line of JSON:

```json
{"ts":1712345678,"t":21.4,"rh":60.2,"score":87,"state":0,"burp":false,"trend":-0.1,"anomaly":false}
```

| Field | Type | Description |
|---|---|---|
| `ts` | uint32 | Millis timestamp |
| `t` | float | Temperature °C |
| `rh` | float | Humidity %RH |
| `score` | int | Cure score 0–100 |
| `state` | uint8 | `CuringStatus` enum value |
| `burp` | bool | Burp recommended |
| `trend` | float | RH %/min trend |
| `anomaly` | bool | Anomaly active |

---

## 🤝 Contributing

PRs welcome. If you're adding a new Mochi mood, new tip strings, or improving the CureAI scoring model — go for it. Keep the ADHD-friendly design philosophy: **full colour = needs attention, muted = ambient, no visual noise for no reason.**

---

## 📜 License

MIT — do whatever you want, just don't let your herb mold.

---

*Jah bless the I-tal cure. 🌿*
