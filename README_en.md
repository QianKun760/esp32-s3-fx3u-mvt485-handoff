**语言 / Language / Язык**: [中文](./README.md) | **English** | [Русский](./README_ru.md)

# MCU RS485 Communication Development Handoff

## 1. MCU Hardware & Official Documentation
* **Development Board**: Waveshare **ESP32-S3-CAM-OV3660**
* **UART & RS485 Wiring**:
  * Uses the onboard **J11 (SH1.0 4-pin UART header)**: `3V3`, `GND`, `TXD = GPIO43 (U0TXD)`, `RXD = GPIO44 (U0RXD)`.
  * Connected to an external **3.3V-compatible, hardware auto-direction (automatic TX/RX switching) TTL-to-RS485 transceiver** (the board does not expose extra free GPIOs for a `DE/RE` direction pin).
  * **Console / Log Note**: The Type-C port uses ESP32-S3 native USB (`GPIO19/20`). Please route debug logs/console output to USB Serial/JTAG and **do not use UART0 for logging**, to avoid corrupting RS485 bus traffic. Flush/ignore any initial ROM bootloader output on UART0 at startup.
* **Official Resources**:
  * Documentation Hub: https://docs.waveshare.net/ESP32-S3-CAM-OVxxxx/Resources-And-Documents/
  * Schematic (Rev1.1): https://www.waveshare.net/w/upload/0/0a/ESP32-S3-CAM-OVxxxx_Rev1.1.pdf
  * Demo Code: https://github.com/waveshareteam/ESP32-S3-CAM-OVxxxx (Gitee mirror: https://gitee.com/waveshare/esp32-s3-cam-ovxxxx.git )

---

## 2. RS485 Bus Architecture
* **Topology**: **1 Master, 2 Slaves** (all 3 devices share the same RS485 bus in parallel: `A` to `A`, `B` to `B`).
  * **Master**: ESP32-S3 MCU
  * **Slave 1 (Address `1`)**: MVT-485 Load Cell / Weight Sensor
  * **Slave 2 (Address `2`)**: Mitsubishi FX3U PLC (Serial Port 1 / CH1)
* **Unified Serial Parameters**: **Modbus-RTU, `38400 bps`, `8-N-1`** (8 data bits, No parity, 1 stop bit — the MVT-485 sensor only supports `8-N-1`).
* **Polling Requirements**: RS485 is half-duplex. Access to the sensor and PLC must be strictly **sequential** (wait ≥ 10–20 ms after receiving a response or timing out before sending the next frame). Recommended per-frame timeout: `100–200 ms`, with retry handling.

---

## 3. Slave 1: Weight Sensor (MVT-485) Communication
> Full protocol manual and PC configuration tool are included in [MVT-485.zip](./MVT-485.zip) (`MVT-485协议手册v0.002.pdf` and `MVT-485说明书.pdf`). Calibration and basic parameters are pre-configured via the PC tool; the MCU only needs to read weight/status (and optionally send zeroing commands).
>
> **On-Site Zeroing / Tare Note**: The conveyor belt mounted on the scale weighs approximately **10 kg**. Because local gravitational acceleration varies by geographic region, before connecting to the RS485 bus on site, please open the PC software (`MVT-485Pro.exe`) inside [MVT-485.zip](./MVT-485.zip) and manually **tare / zero out the empty conveyor belt** once it is stationary and the "Stable" indicator is lit (using **Zero Calibration / 零点标定** is recommended so the zero point is saved permanently).

* **Configured Parameters**: Slave Address = `1`, Baud Rate = `38400`, Frame Format = `8-N-1`, **Decimal Places = `0`**
* **1. Read Real-Time Weight & Status (Recommended: Read 3 Holding Registers in one request)**:
  * Function Code: `0x03`, Start Address: `0x0000`, Quantity: `3`
  * Request Frame: `01 03 00 00 00 03 05 CB`
  * Response Data Parsing (6 bytes total):
    * **Registers `0–1` (first 4 bytes)**: Real-time weight as a **32-bit signed integer (two's complement), Big-Endian (high word first, high byte first)**. Since Decimal Places = `0`, **the raw integer directly represents the actual weight** (e.g., `1000` represents `1000 g`).
    * **Register `2` (last 2 bytes)**: Status Flags
      * `bit0 = 1`: Stable (recommended condition for valid weight reading)
      * `bit1 = 1`: Overload (raise alarm; do not treat as valid weight)
      * `bit2 = 1`: Zero
      * `bit3 = 1`: Negative
* **2. Zero / Tare Command (Optional)**:
  * Function Code: `0x06`, Write Register `0x0006` = `0x0001`
  * Request Frame: `01 06 00 06 00 01 A8 0B`

---

## 4. Slave 2: Mitsubishi FX3U PLC Communication
* **PLC Side Configuration** (Serial Port 1 / CH1, native Modbus-RTU Slave):
  * `D8400 = H30A1` (`38400, N, 8, 1`)
  * `D8401 = H10` (Modbus-RTU Slave mode)
  * `D8414 = K2` (Slave Address = `2`)
  * `D8409 = K50` (Timeout = 500 ms)
* **Register Base Offset**: `D0` maps to Modbus Holding Register **`0x0000`** (therefore `D10` maps to **`0x000A`**).
* **Control Logic & Register Mapping**:
  * The MCU uses Function Code **`0x06`** to write to PLC register **`D10`** (Modbus address `0x000A`) to control motor rotation:
    * Write **`1`** → **Forward rotation** (PLC automatically resets `D10` to `0` upon receipt, runs forward for 2 seconds, then stops automatically)
    * Write **`2`** → **Reverse rotation** (PLC automatically resets `D10` to `0` upon receipt, runs reverse for 2 seconds, then stops automatically)
  * Forward/reverse interlocking is implemented in the PLC ladder logic; an opposite command while running will be ignored.
* **Verified Test Frames (including CRC16)**:
  * **Trigger Forward (`D10 = 1`)**: `02 06 00 0A 00 01 68 3B`
  * **Trigger Reverse (`D10 = 2`)**: `02 06 00 0A 00 02 28 3A`
