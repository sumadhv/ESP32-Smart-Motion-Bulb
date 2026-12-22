# ESP32-Smart-Motion-Bulb


A motion-activated smart bulb built on an ESP32. A PIR sensor detects movement and turns a **virtual bulb** on, and an LDR (light sensor) sets how bright it is: **dim room = bright bulb, bright room = dim bulb**. The bulb is shown on a live web page, and the key readings are shown on the board's OLED display.

![Wiring diagram](docs/wiring_ldr.png)

## Features

- Motion-triggered bulb with a 10 second hold time (motion during the hold restarts the timer)
- PIR filtering: 15 s warm-up and a 400 ms confirmation, so it does not trigger on its own
- Automatic brightness from ambient light (10 % to 100 %, inverse of room light)
- Virtual bulb web page with glow, rays and smooth fades that follow the real brightness
- Side panel with live values: bulb state, brightness, PIR, LDR raw, ambient light, time remaining, IP, uptime
- 0.96" OLED showing IP address, PIR, LDR, bulb state and countdown
- Optional physical LED on GPIO2 that mirrors the bulb brightness (PWM)
- Falls back to its own Wi-Fi access point if the router cannot be reached

## Hardware

| Part | Notes |
|---|---|
| STEPS IoT & Embedded Dev Kit (Python Enabled), PCB V4.2 | ESP32 Dev Module on the board |
| Onboard PIR motion sensor | Already wired on the kit |
| Onboard 0.96" OLED (SSD1306, 128x64) | I2C address 0x3C, already wired |
| External LDR | Wired by hand (see below) |
| 10 kΩ resistor | Forms the voltage divider with the LDR |
| Jumper wires | For the LDR circuit |

## Pin map

| Function | ESP32 pin | Notes |
|---|---|---|
| PIR output | GPIO36 | Input only, onboard |
| External LDR (divider junction) | GPIO32 | ADC1, works while Wi-Fi is on |
| OLED SDA | GPIO21 | I2C |
| OLED SCL | GPIO22 | I2C |
| Status LED (optional) | GPIO2 | PWM, mirrors bulb brightness |

### LDR wiring

```
3.3V ──── LDR ────┬──── 10kΩ ──── GND
                  │
                  └──── GPIO32
```

1. One LDR leg to **3.3V** (never 5 V).
2. The other LDR leg to the **junction**, which also goes to **GPIO32**.
3. The 10 kΩ resistor from the junction to **GND**.

More light gives a higher reading, and dim light gives a lower one. Check the label printed next to each header pin before plugging in.

## Software setup

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Add the ESP32 board package: **Boards Manager → "esp32" by Espressif Systems**.
3. Install these libraries from **Tools → Manage Libraries**:
   - Adafruit SSD1306
   - Adafruit GFX Library
   - Adafruit BusIO (if asked)
4. Select **Tools → Board → ESP32 Dev Module** and the correct **Port**.

## Configure Wi-Fi

Set your network name and password near the top of the sketch:

```cpp
const char* WIFI_SSID = "YOUR_WIFI_NAME";
const char* WIFI_PASS = "YOUR_WIFI_PASSWORD";
```

The ESP32 only works on **2.4 GHz** networks. Do not commit your real password to Git (see [Keeping Wi-Fi details private](#keeping-wi-fi-details-private)).

## Upload and run

1. Open `SmartMotionBulb/SmartMotionBulb.ino` and click **Upload** (hold **BOOT** on the board if it says "Connecting...").
2. Open the **Serial Monitor** at **115200** baud and press **EN** on the board.
3. Wait for the IP address to print. It is also shown on the OLED.
4. Open `http://<that-ip>` in a browser on the same Wi-Fi.
5. Stay still for the 15 second PIR warm-up, then wave your hand over the PIR dome.
6. Cover the LDR with your hand and watch the bulb get brighter. Uncover it and it dims.

If the Wi-Fi connection fails, the board starts an access point named **ESP32-SmartBulb**. Connect to it and open `http://192.168.4.1`.

## How it works

1. **PIR:** ignored for the first 15 s. After that, the output must stay HIGH for 400 ms to count as motion.
2. **Bulb:** confirmed motion turns it on and starts a 10 s hold timer. More motion restarts the timer, and it turns off when the timer ends.
3. **Brightness:** the LDR is read 16 times, averaged and smoothed. The reading is mapped to light % between `LDR_DARK` and `LDR_BRIGHT`, and brightness is the inverse (100 % in the dark, 10 % in bright light).
4. **Outputs:** the virtual bulb on the web page, the OLED, and the optional PWM LED all use the same values.

## Calibration

Tune these constants at the top of the sketch for your room:

| Constant | Default | Meaning |
|---|---|---|
| `LDR_DARK` | 300 | Raw reading with the LDR fully covered |
| `LDR_BRIGHT` | 900 | Raw reading in normal or bright light |
| `BULB_HOLD_MS` | 10000 | How long the bulb stays on after motion |
| `PIR_WARMUP_MS` | 15000 | PIR settling time after power-on |
| `PIR_CONFIRM_MS` | 400 | Time the PIR must stay HIGH to count |

To find good values, watch the "LDR" line on the OLED while covering the LDR and shining a torch on it, then set `LDR_DARK` and `LDR_BRIGHT` to those readings.

If you change `BULB_HOLD_MS`, also change `HOLD_TOTAL_SEC` in the web page script so the countdown bar matches.

## Web interface

| Route | Description |
|---|---|
| `/` | The virtual bulb page |
| `/status` | Live data as JSON |

Example `/status` response:

```json
{"motion":false,"bulbOn":true,"ldrRaw":412,"lightPct":18,"brightnessPct":84,"remainingSec":7,"ip":"192.168.1.50","uptimeSec":321}
```

The page polls `/status` every 500 ms and updates without reloading.

## OLED display

```
Smart Bulb
IP: 192.168.1.50
PIR: None
LDR: 412 (18%)
Bulb: ON  84%
Off in: 7s
```

The IP is highlighted for the first 5 seconds after Wi-Fi connects.

## Troubleshooting

| Problem | What to check |
|---|---|
| Bulb never turns on | Wait for the PIR warm-up. Watch the Serial Monitor for "MOTION DETECTED". Move across the PIR's view from 20 to 30 cm away |
| Bulb turns on by itself | Move the board away from fans, heaters, windows and people. Raise `PIR_CONFIRM_MS` |
| Brightness does not change | Check the LDR wiring and that the junction goes to GPIO32. Tune `LDR_DARK` and `LDR_BRIGHT` |
| Always the same brightness | Your room reading may be outside the `LDR_DARK` to `LDR_BRIGHT` range |
| Page does not load | Phone and computer must be on the same network. Try the IP shown on the OLED |
| OLED stays blank | Check that the I2C address is 0x3C (run an I2C scanner) |
| Upload fails | Hold **BOOT** while uploading, and check the port and cable |
| Physical LED does not light | GPIO2 may not drive an LED on your board. Change `LED_PIN` or set it to `-1` |

## Repository structure

```
smart-motion-bulb/
├── SmartMotionBulb/
│   └── SmartMotionBulb.ino
├── docs/
│   ├── wiring_ldr.png
│   ├── wiring_ldr.svg
│   └── web_ui.png            (add a screenshot of the web page)
├── README.md
└── .gitignore
```

## Keeping Wi-Fi details private

The sketch stores the Wi-Fi name and password as plain text. Before pushing to GitHub, move them into a separate file that Git ignores:

1. Create `secrets.h` next to the sketch:
   ```cpp
   #define WIFI_SSID_VALUE "your-network"
   #define WIFI_PASS_VALUE "your-password"
   ```
2. In the sketch, add `#include "secrets.h"` and use:
   ```cpp
   const char* WIFI_SSID = WIFI_SSID_VALUE;
   const char* WIFI_PASS = WIFI_PASS_VALUE;
   ```
3. Add `secrets.h` to `.gitignore`, and commit a `secrets.example.h` with placeholder values.

If a real password was ever committed, change it on your router, because deleting the file does not remove it from Git history.

## License

MIT (or your choice). Add a `LICENSE` file if you want others to reuse the project.

## Credits

Built on the STEPS IoT & Embedded Dev Kit. Add your name, college and course here.
