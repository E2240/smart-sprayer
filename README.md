Robotic Sprayer Dashboard (BLE)

A lightweight browser dashboard to control a robotic sprayer over Bluetooth Low Energy (BLE). Uses the Web Bluetooth API and the Nordic UART Service for simple text commands.

Requirements
- Chrome or Edge on Windows 10+ (Web Bluetooth enabled)
- An ESP32 (recommended) flashed with the included BLE sketch
- Motor driver + sprayer relay wired to ESP32 pins (adjust pins in code)

Note: Classic Bluetooth modules like HC-05/HC-06 are NOT supported by Web Bluetooth. Use ESP32 or a BLE module (e.g., HM-10 in BLE mode) implementing NUS.

Quick Start (Dashboard)
1. Open `index.html` in Chrome/Edge. You can serve locally with:
   - VS Code Live Server, or
   - `python -m http.server 5173` (then go to `http://localhost:5173`)
2. Click "Connect", select your device named `ESP32 Sprayer`.
3. Use arrow buttons to move, Stop to halt, Spray ON/OFF, and the Speed slider.

Commands (sent over BLE UART)
- `F` Forward
- `B` Backward
- `L` Left
- `R` Right
- `TL` Turn Left
- `TR` Turn Right
- `SL` Side Left
- `SR` Side Right
- `SPIN` Spin in place
- `S` Stop
- `P1` Spray on
- `P0` Spray off
- `GUP` / `GMID` / `GDOWN` Gripper positions
- `AUP` / `ADOWN` Arm positions
- `BLEFT` / `BMID` / `BRIGHT` Base positions
- `V<number>` Set speed percent 0–100 (e.g., `V50`)

Firmware (ESP32)
- Sketch: `arduino/esp32_ble_sprayer/esp32_ble_sprayer.ino`
- Service UUID: `6E400001-B5A3-F393-E0A9-E50E24DCCA9E` (NUS)
- TX (write): `6E400002-B5A3-F393-E0A9-E50E24DCCA9E`
- RX (notify): `6E400003-B5A3-F393-E0A9-E50E24DCCA9E`

Adjust pin assignments at the top of the sketch to match your motor driver and sprayer hardware. Ensure appropriate power and motor driver selection for your load.

Safety
- Test with wheels lifted or motors disconnected first.
- Add fuses and emergency stop where appropriate.
- Validate motor driver current ratings and isolation for the sprayer.

Troubleshooting
- If you cannot see the device, ensure BLE is enabled and advertising; reflash or reset ESP32.
- If connection fails, close other apps that might be connected via BLE.
- Web Bluetooth only works over HTTPS or localhost; if opening the file directly fails to prompt, serve via local HTTP as above.


