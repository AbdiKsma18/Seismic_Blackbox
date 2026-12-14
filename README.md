# Seismic Early Warning & Blackbox Logger

An Arduino-based seismic detection, automated gas shut-off, and blackbox flight-recorder system built with **PlatformIO** and simulated in **Wokwi**.

When ground vibrations exceed a user-calibrated gravitational threshold ($g$), the system immediately closes a servo-actuated gas valve, triggers synchronized audio-visual alarms, and records timestamped tri-axial acceleration telemetry (`blackbox.csv`) onto a MicroSD card.

---

## Key Features

- **Non-Blocking State Machine (`STATE_SAFE` / `STATE_ALARM`):** Driven by `millis()` timers for deterministic `100 ms` sensor sampling, `250 ms` alarm pulsing, and `50 ms` button debouncing without `delay()` bottlenecks.
- **3-Axis Seismic Processing with Deadzone:** Reads raw accelerometer registers (`0x3B`–`0x40`) from the MPU6050 with explicit byte-order handling for `avr-g++`, applying a `0.35g` deadzone to reject minor ambient noise.
- **Dynamic Threshold Calibration:** Adjusts seismic trigger sensitivity on the fly (`0.60g` to `1.80g`) via an analog potentiometer.
- **Automated Gas Shut-Off & Latching Safety Lock:** Rotates the gas valve servo from `0°` (Open) to `90°` (Closed) upon detection. The alarm remains latched until manually cleared—and rejects reset attempts if residual tremors still exceed the threshold.
- **SPI Blackbox Recorder (`blackbox.csv`):** Logs `QUAKE_TRIGGER`, `QUAKE_ACTIVE` (every `2000 ms`), and `SYSTEM_RESET` events with full accelerometer vectors, operating in fail-safe mode if the SD card is absent.
- **Event-Driven Serial Telemetry (`115200 baud`):** Eliminates console spam by reporting updates only when thresholds change, tremors occur, or state transitions happen.

---

## Hardware Components & Pinout

### Bill of Materials (BOM)
- 1x **Arduino Uno** (`ATmega328P`)
- 1x **MPU6050** 6-Axis Accelerometer & Gyroscope Module (I2C)
- 1x **MicroSD Card Module** (SPI)
- 1x **Micro Servo Motor** (Gas Valve Actuator)
- 1x **10kΩ Potentiometer** (Threshold Calibration)
- 1x **Tactile Push Button** (Manual System Reset)
- 1x **Piezo Buzzer** & 1x **Red LED** with current-limiting resistor (`220Ω`–`1kΩ`)
- Half-size Breadboard & Jumper Wires

### Pin Mapping

| Component | Module Pin | Arduino Uno Pin | Protocol / Mode | Function |
| :--- | :--- | :--- | :--- | :--- |
| **MPU6050** | `SDA` | `A4` | I2C (`0x68`) | Accelerometer serial data |
| **MPU6050** | `SCL` | `A5` | I2C (`0x68`) | Accelerometer serial clock |
| **MicroSD Module** | `CS` | `D10` | SPI | Chip Select |
| **MicroSD Module** | `DI` (MOSI) | `D11` | SPI | Master Out Slave In |
| **MicroSD Module** | `DO` (MISO) | `D12` | SPI | Master In Slave Out |
| **MicroSD Module** | `SCK` | `D13` | SPI | Serial Clock |
| **Servo Actuator** | `PWM` | `D9` | PWM | Valve control (`0°` Open / `90°` Closed) |
| **Buzzer & LED** | `+` / Anode | `D6` | Digital / `tone()` | Parallel audio-visual alarm (`1200 Hz`) |
| **Reset Button** | Terminal | `D2` | `INPUT_PULLUP` | Active-LOW manual alarm reset |
| **Potentiometer** | `SIG` | `A0` | Analog ADC | Sensitivity threshold (`0.60g` – `1.80g`) |

---

## Project Structure

```text
SeismicBlackbox/
├── src/
│   └── main.cpp          # Non-blocking C++ firmware & state machine
├── diagram.json          # Wokwi breadboard & component wiring schematic
├── platformio.ini        # PlatformIO configuration & library dependencies
├── wokwi.toml            # Wokwi simulator firmware binary mapping
└── README.md             # Project documentation
```

---

## Getting Started (VSCode + PlatformIO + Wokwi)

### 1. Prerequisites
Install **Visual Studio Code** along with the following extensions:
- **PlatformIO IDE**
- **Wokwi Simulator**

### 2. Required `platformio.ini` Configuration
Ensure your `platformio.ini` includes the `Servo` and `SD` libraries:

```ini
[env:uno]
platform = atmelavr
board = uno
framework = arduino
monitor_speed = 115200
lib_deps =
    arduino-libraries/Servo
    arduino-libraries/SD
```

### 3. Build & Run Simulation
1. Open the project folder in VSCode.
2. Click the **PlatformIO: Build (`✓`)** icon on the bottom status bar and wait for `[SUCCESS]`.
3. Open the Command Palette (`F1` or `Ctrl + Shift + P`) and run **`Wokwi: Start Simulator`**.

---

## Simulation & Testing Workflow

1. **Standby Mode (`STATE_SAFE`):**
   - Serial Monitor confirms `[OK] MPU6050 (I2C) siap.` and `[OK] MicroSD Blackbox (SPI) siap.`
   - The servo holds at `0°` (gas line open), while the LED and buzzer remain off.
   - Resting accelerometer baseline is `X = 0.0g`, `Y = 0.0g`, `Z = 1.0g` (Earth's gravity).
2. **Threshold Calibration:**
   - Rotate the **Potentiometer** to set the trigger threshold between `0.60g` (counter-clockwise, high sensitivity) and `1.80g` (clockwise, severe tremors only).
3. **Triggering an Earthquake (`STATE_ALARM`):**
   - Click the **MPU6050** module in Wokwi and drag any **ACCELERATION** slider (`X`, `Y`, or `Z`) until the deviation exceeds the potentiometer threshold.
   - The servo immediately snaps to `90°`, the buzzer/LED pulse at `250 ms`, and `blackbox.csv` records the event.
   - *(Note: The `ROTATION` and `TEMPERATURE` sliders are intentionally ignored by the seismic algorithm.)*
4. **Testing the Safety Lock & Manual Reset:**
   - Pressing the green **Push Button** while vibrations are still above the threshold prints `[WARN] Reset ditolak!` and keeps the gas valve locked.
   - Return the **ACCELERATION** sliders near resting values (`X ≈ 0`, `Y ≈ 0`, `Z ≈ 1.0g`), wait for `[INFO] Getaran sudah reda`, then press the **Push Button** to reopen the valve (`0°`) and log `SYSTEM_RESET`.

---

## Blackbox CSV Schema

Logged data is stored in `blackbox.csv` on the MicroSD card using the following structure:

```csv
Timestamp_ms,Event,AccelX_g,AccelY_g,AccelZ_g,Vibration_g,Threshold_g
4520,QUAKE_TRIGGER,1.35,0.20,1.00,1.35,0.85
6520,QUAKE_ACTIVE,1.10,0.45,1.00,1.10,0.85
12840,SYSTEM_RESET,0.00,0.00,1.00,0.00,0.85
```

---

## Troubleshooting

- **Alarm never triggers when moving MPU6050 sliders:** Make sure you are adjusting the **ACCELERATION** sliders (not *Rotation*), and check the Serial Monitor to verify your vibration exceeds the current potentiometer threshold.
- **Reset button does not respond:** Confirm the tactile push button straddles the center gap of the breadboard in `diagram.json` so `D2` is not permanently shorted to `GND`, and ensure vibrations have dropped below `Threshold_g`.
- **Changes in `main.cpp` do not appear in Wokwi:** Always run **PlatformIO: Build (`✓`)** before restarting the Wokwi simulation so `.pio/build/uno/firmware.hex` is updated.

---
