# Arduino Calculator with Snake

An easy-to-make, fun project, and somewhat helpful! It's a device that can do math, but it can also play the good ol' classic Snake.

<p>
  <img src="images/IMG_20230516_000009.jpg" width="24%" alt="Snake splash screen">
  <img src="images/IMG_20230516_000025.jpg" width="24%" alt="Calculator">
  <img src="images/IMG_20230516_000105.jpg" width="24%" alt="Playing Snake">
  <img src="images/IMG_20230515_235953.jpg" width="24%" alt="The back, with the battery and modules">
</p>

## What it can do

- **Calculator:** add, subtract, multiply, divide, remainder, powers and square roots
- **Snake:** difficulty levels, last score and a saved high score
- **Settings:** screen brightness, sound, key beeps and which app opens first

## Parts

| Part | What I used |
| --- | --- |
| Microcontroller | ATmega328P, one of the most popular low-cost microcontrollers and easy to use |
| Screen | Nokia 5110 (84 × 48), for the cool retro pixel experience many old phones had |
| Keypad | 20 tactile push-buttons in a 5 × 4 matrix |
| Sound | Small buzzer |
| Battery | Li-Po, around 400 mAh |
| Charging | TP4056 module with USB-C |
| 5 V supply | HW-105 boost module, turns the battery voltage into 5 V |

## Connections

These are Arduino pin numbers, as used in the code.

| What | Pins |
| --- | --- |
| Screen | DC 8, CE 7, RST 6, DIN 11, CLK 13 |
| Screen backlight | 5 |
| Buzzer | 9 |
| Keypad rows | A5, 0, 2, 3, 4 |
| Keypad columns | A4, A3, A2, A1 |

## Code

The sketch is [`code/calculator_os_V1.00.ino`](code/calculator_os_V1.00.ino). It uses these libraries:

- Adafruit GFX
- Adafruit PCD8544
- Keypad

## Scalc, the PCB version

A newer board I designed in EAGLE in 2024. It gets rid of the many wires and has places for the same two power modules on the back. **It's only a design: I never had it made, so it's untested.**

<p>
  <img src="schematics/scalc-pcb-front.png" width="30%" alt="Front of the PCB">
  <img src="schematics/scalc-pcb-back.png" width="30%" alt="Back of the PCB">
</p>

![Schematic](schematics/scalc-schematic.png)
