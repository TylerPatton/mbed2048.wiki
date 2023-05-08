
# Introduction

This embedded systems project implements 2048, a game where you slide numbered tiles on a grid to combine them together. The project uses the mbed LPC1768, a pushbutton, the uLCD-144-G2 128, the MPR121 I2C Capacitive Touch Sensor, and a small through-hole speaker. Game logic and other code written for this project were made from scratch. A wiring diagram for each component is provided below for those that want to recreate the project. A demo video is also provided.

All code needed to run this project is located in the main branch. Compile the project in ARM Keil studio and drop the generated .bin file onto the mbed. Pressing the mbed's restart button will begin a new game of 2048. If no more valid moves are available during the game, a game over screen will appear and the user will have to restart the game by pressing the mbed's button again.

![Capture](https://github.gatech.edu/storage/user/41483/files/036980f5-6b0a-4af8-8ba2-5c7a736f1cf2)

# Touch Pad
The capacitive touch keypad has 12 sensing pads. The 2048 game uses the center column to swipe up and down, and the 2nd row from the top to swipe left and right. After pressing the pushbutton, an alternative keypad mode is activated. In this mode, the user only needs press the pads labeled 4, 7, 10, and 2 to move the tiles up, down, left and right respectively. Pressing the pushbutton again will toggle between these two modes.

![image](https://github.gatech.edu/storage/user/41483/files/f330a44c-e06d-4381-8c3c-d718042f4ccf)

The keypad can interface with the mbed according to the following wiring chart.

Mbed | Touch Keypad | Pullup Resistors
-- | -- | --
Gnd | Gnd |
p9 | SDA | 4.7 kΩ from SDA to Vout (3.3 V)
p10 | SCL | 4.7 kΩ from SCL to Vout (3.3 V)
p26 | IRQ |
Vout (3.3 V) | Vcc |

# uLCD

The uLCD has a 128 by 128 pixel display. A provided ribbon cable can be attached, but the TX/RX wiring switches.

![image](https://github.gatech.edu/storage/user/41483/files/de2ced87-f7a9-4500-8f44-112082b3ab49)

The uLCD can interface with the mbed according to the following wiring chart.

Mbed | uLCD Header | uLCD Cable
-- | -- | --
Vu (5 V) | 5V | 5V
Gnd | Gnd | Gnd 
p27 | RX | TX
p28 | TX| RX
p30 | Reset | Reset

# Push Button

Any push button can be used in this setup. This project uses internal pullups. The pushbutton toggles between the two different user inputs modes on the touchpad.

![image](https://github.gatech.edu/storage/user/41483/files/2c4533f2-94fc-452a-a1c7-ba3e5511d37b)

The push button can interface with the mbed according to the following wiring chart.

Mbed | Push Button
-- | --
p8 | Leg 1
Gnd | Leg 2

# Speaker

Any speaker with a +/- input can be used in this setup. A simple, unique tone will play depending on what direction the user swipes or presses.

![image](https://github.gatech.edu/storage/user/41483/files/ff61fdbb-a5e0-41f0-8c58-3e37a64cc7c5)

The speaker can interface with the mbed according to the following wiring chart.

Mbed | Speaker
-- | --
p21 | +
Gnd | -

# Demo

[![Alt text](https://github.gatech.edu/storage/user/41483/files/4d2e2732-04bc-48b0-80ba-5bd4710b41e1)](https://www.youtube.com/watch?v=PzFxvh7SSWs)
