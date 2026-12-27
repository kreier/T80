# T80 Robot car with Bluetooth control

[![MIT license](https://img.shields.io/github/license/kreier/T80?color=brightgreen)](https://opensource.org/licenses/MIT)
[![Release](https://img.shields.io/github/v/release/kreier/T80)](https://github.com/kreier/T80/releases)
[![Arduino Build](https://github.com/kreier/T80/actions/workflows/build.yml/badge.svg)](https://github.com/kreier/T80/actions/workflows/build.yml)
[![Deploy GitHub Pages](https://github.com/kreier/T80/actions/workflows/pages.yml/badge.svg)](https://github.com/kreier/T80/actions/workflows/pages.yml)

This robot was built and programmed on March 6th, 2019. This is the finished sample:

![Robot](robotcar.jpg)

## Materials

All materials were ordered at [CỬA HÀNG IC ĐÂY RỒI](https://icdayroi.com/). This is the list:

1. [Arduino UNO R3 DIP](https://icdayroi.com/arduino-uno-r3-dip) 110.000₫
2. [Khung Xe Robot](https://icdayroi.com/khung-xe-robot) 68.000₫
3. [Driver motor L298N](https://icdayroi.com/driver-motor-l298n) 29.000₫
4. [Module thu phát bluetooth HC-05](https://icdayroi.com/module-thu-phat-bluetooth-hc-05) 80.000₫

## Wiring / Pinout

| Arduino UNO | Component | Pin / Notes |
| --- | --- | --- |
| Pin 9 | L298N Motor Driver | Motor A input (`IN1`) |
| Pin 10 | L298N Motor Driver | Motor A input (`IN2`) |
| Pin 11 | L298N Motor Driver | Motor B input (`IN3`) |
| Pin 12 | L298N Motor Driver | Motor B input (`IN4`) |
| Pin 2 | HC-05 Bluetooth | `SoftwareSerial` RX (connect to HC-05 TX) |
| Pin 3 | HC-05 Bluetooth | `SoftwareSerial` TX (connect to HC-05 RX; 3.3V divider recommended) |
| VIN / 5V | Power supply | Upgraded from 4×AA (~5.8V) to 2×18650 Li-ion (~8V) |
| GND | Common ground | Shared across Arduino, L298N, HC-05, and battery pack |

## Software

Software was written from scratch on March 6th–8th, 2019:

- [`T-80.ino`](https://github.com/kreier/T80/blob/master/T-80.ino) — Initial L298N motor driver test sketch (cycles pins 9–12).
- [`T-80bluetooth.ino`](https://github.com/kreier/T80/blob/master/T-80bluetooth.ino) — Full HC-05 Bluetooth remote control sketch.

The HC-05 communicates at `9600` baud in data mode (`38400` baud is the default in AT command mode).

### Bluetooth Commands

| Command | Action | Pin 9 | Pin 10 | Pin 11 | Pin 12 |
| :---: | --- | :---: | :---: | :---: | :---: |
| `U` | Forward (Up) | HIGH | — | HIGH | — |
| `D` | Backward (Down) | — | HIGH | — | HIGH |
| `L` | Turn Left | HIGH | — | — | HIGH |
| `R` | Turn Right | — | HIGH | HIGH | — |
| `0` | Stop | LOW | LOW | LOW | LOW |

> **Note:** The original sketch sets the active pins `HIGH` without clearing previously active pins first. Always send `0` between direction changes (the remote app did this automatically on button release).

For remote control you needed the Android app "asdf" on a smartphone, configured with `U`, `D`, `L`, `R` and automatic `0` on release.

**update 2019/12/20** The remote control software was unfortunately removed from the Google Play Store. It can't be linked here anymore.

## Known issues

Initially the Arduino, motor driver L298N, and Bluetooth module HC-05 were driven by 4 AA batteries. The provided voltage of 5.8 Volt dropped to 4.3 Volt when the motors were started. This undervoltage for the linear regulator on the Bluetooth board could not provide the needed 3.3V for the Bluetooth module and reset the connection. Therefore the remote no longer worked.

### Solution

We upgraded the power supply to two Lithium batteries (8 Volt from two 18650) and had no more lost Bluetooth connections.

## Sciencefair 2019
<img src="sciencefair2019.png" align="right" width="40%">

This project was the winning project for grade 9 in the AIS Sciencefair 2019! Even the solar panel was provided and soldered by me. And on the morning of March 7th the power source was updated to two Lithium batteries (8 Volt from two 18650) instead of 4 AA batteries. The measurement showed that the 5 Volt from new batteries dropped to 4.3 Volt once the motors were started. This led to a reset of the Bluetooth module, lost connection — and the remote no longer worked.

> https://sites.google.com/ais.edu.vn/sciencefair2019/grade-9

Result of this project: I won! At least it got the most points from the judges against the other 18 projects. More about it [on this website](https://sites.google.com/ais.edu.vn/sciencefair2019/grade-9). It's project 14.

The code is quite short. Have a look:

```cpp
// remote robot control with bluetooth
#include <SoftwareSerial.h>

SoftwareSerial BTSerial(2, 3);   // RX | TX

char BTinput = '0';

void setup() {
  Serial.begin(9600);
  BTSerial.begin(9600);  // HC-05 default speed in AT 38400
  
  pinMode(9, OUTPUT);
  pinMode(10, OUTPUT);
  pinMode(11, OUTPUT);
  pinMode(12, OUTPUT);
}

void loop() {
  if (BTSerial.available()) 
  {
    BTinput = BTSerial.read();
    Serial.write(BTinput);
    if (BTinput == 'U') {
      digitalWrite(9, HIGH);
      digitalWrite(11, HIGH);
    }
    if (BTinput == 'D') {
      digitalWrite(10, HIGH);
      digitalWrite(12, HIGH);
    }
    if (BTinput == 'L') {
      digitalWrite(9, HIGH);
      digitalWrite(12, HIGH);
    }
    if (BTinput == 'R') {
      digitalWrite(10, HIGH);
      digitalWrite(11, HIGH);
    }
    if (BTinput == '0') {
      digitalWrite(9, LOW);
      digitalWrite(10, LOW);
      digitalWrite(11, LOW);
      digitalWrite(12, LOW);
    }
  }
}
```

Details for the code can be found in the [Wiki](https://github.com/kreier/T80/wiki).
