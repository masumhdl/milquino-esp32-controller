# Milquino ESP32-C3 Controller

A small ESP32-C3 controller for a Milquino baby-formula machine. It talks to the machine over your home Wi-Fi (UDP), shows the settings on the board's built-in 0.42" OLED, and lets you change water volume and scoops with physical buttons.

> **Unofficial project.** It is not made by or affiliated with the manufacturer. The protocol comes from a community write-up and packet captures of the official app, not from official documentation. Use it at your own risk. For real formula, always use the manufacturer's recommended settings and stay with the machine while it runs.

## Photos

| The Milquino machine | Main screen at start | Main screen, 240 ml |
| --- | --- | --- |
| ![Milquino machine](images/milquino-machine.jpg<img width="1627" height="2137" alt="IMG_20261219_191259" src="https://github.com/user-attachments/assets/07012d42-e875-43ed-9793-1cbb3d529778" />
) | ![Main screen before a setting is chosen](images/screen-main-unset.jpg<img width="1542" height="965" alt="IMG_20261219_190903" src="https://github.com/user-attachments/assets/06a14a1c-d0c3-4ef6-ba1c-63c272f2cb96" />
) | ![Main screen showing 240 ml](images/screen-main-240ml.jpg<img width="1568" height="1011" alt="IMG_20261219_190942" src="https://github.com/user-attachments/assets/2da06beb-b97d-4e27-a568-f926c2d9d1f1" />
) |

No connection screen (milk bottle with a blinking cross):

![No WiFi screen](images/screen-no-wifi.jpg<img width="1542" height="965" alt="IMG_20261219_190903" src="https://github.com/user-attachments/assets/f7a515a7-61e2-4770-be63-e985183fe2ee" />
)

## Features

- **WATER button**: cycles 60, 90, 120, 150, 180, 210, 240 ml
- **SPOON button**: cycles 2 to 7 scoops
- **START button**: hold for 1.5 s to make milk. It is sent **once**, never retried, with a 30 s lockout. It only works if the machine recently answered and reports ON.
- **Main screen**: water ml in big digits (left), scoops small (right, e.g. `2sp`), start prompt at the bottom
- **No connection screen**: a sad milk bottle with a blinking cross, and "No WiFi" or "No Milquino"
- **Screensaver**: after 60 s idle, a happy hopping bottle with hearts and cute messages. The first press only wakes the screen.

## Hardware

- ESP32-C3 board with built-in 0.42" (72x40) OLED (I2C: SDA = GPIO5, SCL = GPIO6; change in the sketch if your board differs)
- 3 push buttons, each wired between the GPIO and GND (internal pull-ups, no resistor needed):

| Button | GPIO |
| ------ | ---- |
| WATER  | 0    |
| SPOON  | 1    |
| START  | 3    |

## Setup

1. Install the Arduino IDE and the ESP32 board support package.
2. Install the **U8g2** library (Library Manager).
3. Copy `milquino_controller/secrets.h.example` to `milquino_controller/secrets.h` and enter your 2.4 GHz Wi-Fi name and password.
4. In `milquino_controller.ino`, set `MACHINE_IP` to your Milquino's IP address.
5. In your router, reserve a fixed IP (DHCP reservation) for the Milquino so the address never changes, and make sure client/AP isolation is off.
6. Select board **ESP32C3 Dev Module**, enable **USB CDC On Boot**, and upload.
7. Open the Serial Monitor at 115200 to see `TX` (sent) and `RX` (received) messages.

## How it works

The ESP32 joins the same Wi-Fi as the machine and sends small text packets over UDP to the machine's IP on port **9990**, each ending in `\r\n`. There is no pairing or login; the router just delivers the packets on your local network.

Message format: `<type>:<digit>:<checksum>`. The checksum is the two characters XORed together, in uppercase hex (for example `C` ^ `1` = `0x72`, so `C:1:72`). The sketch computes it automatically.

| Function | Message |
| -------- | ------- |
| Power OFF / ON | `C:0:73` / `C:1:72` |
| Get status | `C:5:76` (reply `S:0A:..` = ON, `S:02:..` = OFF) |
| Make milk | `C:2:71` |
| Read water / scoops / dose | `C:3:70` / `C:4:77` / `C:7:74` |
| Water 60 to 240 ml | `W:2` to `W:8` (digit x 30 ml) |
| Scoops 2 to 7 | `P:1` to `P:6` |
| Dose per scoop 3.8 to 5.6 g | `G:0` to `G:9` |

### Known limits

- **Do not use unlisted values.** Testing `W:1` (30 ml) lit one LED on the machine but it dispensed 240 ml. Stay inside the ranges above.
- UDP has no delivery guarantee, so replies can be missed. Read-only queries repeat every few seconds; settings and START are sent once.
- The replies to the water/scoop read commands are only printed to the Serial Monitor, so if you change the machine's own knobs the display won't follow.

## Troubleshooting

- **"No WiFi"**: check the credentials in `secrets.h` and that the network is 2.4 GHz.
- **"No Milquino"**: check `MACHINE_IP`, that the machine is on the same network, and that client isolation is off.
- **Blank screen**: try other I2C pins in the sketch (`PIN_SDA`, `PIN_SCL`).
- **Compile error about `secrets.h`**: you haven't created it from `secrets.h.example` yet.

## License

Add a license of your choice (for example MIT) before publishing.
