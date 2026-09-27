# ESP32 Best Friend OLED Animation

An ESP32 project that plays a looping 294-frame monochrome animation on a 128×64 SSD1306 OLED display. The animation is stored directly in flash memory, so no SD card or network connection is required.

> This sketch displays the animation only. It does not play audio.

## Demo

YouTube demonstration: **Coming soon**

The deployed-project video will be added here later.

## Hardware

- ESP32 development board compatible with **ESP32 Dev Module**
- 128×64 SSD1306 I²C OLED display
- USB data cable
- Four jumper wires

## Wiring

| OLED pin | ESP32 connection |
| --- | --- |
| GND | GND |
| VCC | 3V3, or the voltage supported by your OLED module |
| SCL | GPIO 22 |
| SDA | GPIO 21 |

![ESP32 and SSD1306 circuit diagram](docs/circuit-diagram.jpg)

## Software requirements

- Arduino IDE
- ESP32 board support package
- [Adafruit GFX Library](https://github.com/adafruit/Adafruit-GFX-Library)
- [Adafruit SSD1306](https://github.com/adafruit/Adafruit_SSD1306)
- `Wire`, included with the Arduino ESP32 core

If the ESP32 does not appear as a serial port, install the official Silicon Labs CP210x USB-to-UART VCP driver for your operating system. Driver installers are intentionally not stored in this repository.

## Upload instructions

1. Clone or download this repository.
2. Open [`BESTFRIENDS/BESTFRIENDS.ino`](BESTFRIENDS/BESTFRIENDS.ino) in Arduino IDE.
3. Open **Sketch → Include Library → Manage Libraries**.
4. Install **Adafruit GFX Library** and **Adafruit SSD1306**.
5. Select **Tools → Board → ESP32 Arduino → ESP32 Dev Module**.
6. Select the serial port used by the ESP32.
7. Click **Verify**, then click **Upload**.
8. If Arduino IDE remains at `Connecting...`, hold the ESP32 **BOOT** button for about 5–10 seconds and release it when writing begins.

After the board restarts, the animation loops continuously on the OLED.

## Sketch settings

The main display settings are defined near the top of the sketch:

```cpp
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_ADDR 0x3C
#define FRAME_DELAY 70
```

- `OLED_ADDR` is the I²C address. Most compatible modules use `0x3C`.
- `FRAME_DELAY` controls animation speed in milliseconds. Use a lower value for faster playback or a higher value for slower playback.
- The 294 bitmap frames are stored in `PROGMEM` to avoid consuming ESP32 RAM.

## Troubleshooting

### OLED stays blank

- Confirm SDA is connected to GPIO 21 and SCL to GPIO 22.
- Confirm the OLED address is `0x3C`.
- Confirm that the display is a 128×64 SSD1306 module.
- Check the power and ground connections.

### Upload fails

- Use a USB cable that supports data, not charging only.
- Confirm the correct board and port are selected.
- Install the CP210x driver if the serial port is missing.
- Hold the **BOOT** button while Arduino IDE is connecting.

### Compilation fails because of memory or board errors

The animation data is large and is intended for an ESP32. Confirm that **ESP32 Dev Module** is selected instead of an AVR board such as the Arduino Uno.

## Project structure

```text
BESTFRIENDS/
└── BESTFRIENDS.ino       Main sketch and animation frames
docs/
└── circuit-diagram.jpg   OLED wiring reference
README.md                 Setup and usage guide
```

## Credits

This project was prepared from the local `Bestfriend.ino` project files and references these upstream projects:

- [PanduMabar/BESPREN](https://github.com/PanduMabar/BESPREN)
- [nuelaja/best-friend](https://github.com/nuelaja/best-friend)

Please retain upstream attribution when reusing or modifying the animation data.
