Welcome to the ts80player wiki!

TL;DR: there's [no DAC on STM32F103T8U6](https://i.imgur.com/UG8OYIR.png), it's PWM only (maybe with software Sigma-Delta) so the sound quality would be abysmal and also the sound would be monaural, because TS80 tip (unlike [Weller RT](https://i.imgur.com/hDjbl0P.jpg)) uses only two wires with type-K thermocouple connected in series (the middle contact is unused).

![](https://i.imgur.com/B8zMQe9.jpg)

I am playing on the heater pin (PWM_OUT, PA6), it's probably worth to investigate low power output on the sensor pin (TIP_TEMP, PA3) as well, but according to the schematic it's input only (same terminal, but there's a 750K resistor and a reversed amplifier on the way), as it's supposed to measure temperature between power surges when the heater is off.

Display works as I2C SSD1306 128x32 OLED (with 96x16 visible area) and doesn't need a reset pin.

TS80 still sounds pretty bad, either performance or schematic issues (there's ~5Khz RC filter with C=10 nF and R=2.7K). Current limiting resistor (volume knob) doesn't help. Also there's no external XTAL on TS80 so frequencies might be off.

## Hardware

* STM32F103T8U6 (ARM Cortex M3, clock frequency 72 MHz, 20K RAM, 64K FLASH)
* MMA8652FC (3-Axis, 12-bit Digital Accelerometer)
* SSD1306 (White 96x16 OLED Display)

Pin Name|TS100 | TS80
:-------|:----:|:----:
KEY_A   |  A9  |  B1
KEY_B   |  A6  |  B0
PWM_OUT |  B4  |  A6
TIP_TEMP|  B0  |  A3
TMP36   |  A7  |  A4
OLED_RST|  A8  | A15
SCL     |  B6  |  B6
SDA     |  B7  |  B7

## Debugging

You could use a cheap Bluepill board for debugging.
Upload [TS80-Bootloader.hex](https://github.com/Ralim/ts100/blob/master/Development%20Resources/TS80-Bootloader.hex)
to the Bluepill the usual way, e.g. [via UART](https://github.com/joric/bluetosis/wiki/Uploading).
Connect B1 to GND as button A for resetting into the bootloader, use pins B6/B7 for I2C display.
You can upload your own firmware in hex format (use 0x08004000 offset and 0x4000 start vector)
and file extension will change to .RDY.
You can press reset instead of unplugging USB each time.
Stock TS80 firmware works as well.

![](https://i.imgur.com/1jMHb4J.jpg)


## Releases

See releases section: https://github.com/joric/ts80player/releases

To upload to TS80, hold button A (closest to the soldering tip), plug in USB, let the button go, copy .hex file to the USB drive, wait it renames to RDY, replug the cable.

For the Bluepill, you will need to upload [TS80-Bootloader.hex](https://github.com/Ralim/ts100/blob/master/Development%20Resources/TS80-Bootloader.hex) first, via SWD or UART (user firmware will start from 0x02004000). Use pin B1 for the DFU button (button A), pin A6 for the sound output.

## Players

There are multiple platforms in the repository, see corresponding articles in this wiki:

* [[STM32duino]] - Simple Arduino IDE sketch, works both on TS80 and on Bluepill (in progress)
* [[STM32Cube]] - Works on Bluepill and TS80, but doesn't sound too well (in progress)
* [[Arduino_STM32]] - Sigma-Delta example, unofficial SDK, works on TS80 with a modified Nucleo configuration

Currently supported music format is PT3 (AY-8912 music), see [[PT3 player]]. See [[MIDI Player]] for MIDI files.

## Schematic

TS80 Schematic (hosted on http://www.minidso.com/forum.php?mod=viewthread&tid=3208):

* [TS80 V1.7 Schematic.pdf](http://www.minidso.com/forum.php?mod=attachment&aid=ODIwNnw0YjVkZDI3NXwxNTk3NjQyMjQ2fDB8MzIwOA%3D%3D)

![TS80 Schematic](https://i.imgur.com/3YEh7W8.png)

## TS80 vs Bluepill

TS80 and Bluepill are a little bit different, default Arduino IDE setup works on Bluepill but hangs on TS80 (no external crystal).

Name| MCU | Flash | SRAM | SPI | I2C | USART | GPIO | Package
|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:--|
TS80    | STM32F103T8U6 | 64K | 20K | 1 | 1 | 2 | 26 | VFQFPN36
Bluepill| STM32F103C8T6 | 64K | 20K | 2 | 2 | 3 | 37 | LQFP48

![TS80 vs Bluepill](https://i.imgur.com/LKBbxJy.jpg)

STM32F103 specs: https://www.st.com/resource/en/datasheet/stm32f103c8.pdf

Name encoding:

![Name encoding](https://i.imgur.com/TexSJl7.png)

T8 vs C8:

![T8 vs C8](https://i.imgur.com/78mx4e9.jpg)

Note there's no DAC on those MCUs:

![](https://i.imgur.com/UG8OYIR.png)

## RC filter

According to TS80 schematic there's a 10 uF + 4.7K RC filter on the PWM_OUT pin (PA6).

![RC](https://i.imgur.com/No6PpLo.png)

Frequency response:

![RF](https://i.imgur.com/VVzdNxv.png)

See http://sim.okawa-denshi.jp/en/CRtool.php

There's also apparently a high pass filter after the power mosfet.

## Videos

### TS80 Soldering Iron + Audio Player (Merry Xmas!)

[![](http://img.youtube.com/vi/aose7zWV1fM/hqdefault.jpg)](https://youtu.be/aose7zWV1fM)


### TS80 Soldering Iron + Audio Player (Merry Xmas!)

[![](http://img.youtube.com/vi/aose7zWV1fM/hqdefault.jpg)](https://youtu.be/aose7zWV1fM)

### TS80 playing one-liner synthetized music

[![](http://img.youtube.com/vi/s3PXaiClfmE/hqdefault.jpg)](https://youtu.be/s3PXaiClfmE)

### Bluepill with ts80player 0.02

[![](http://img.youtube.com/vi/KgbBdJpSk00/hqdefault.jpg)](https://youtu.be/KgbBdJpSk00)

### TS80 Soldering Iron playing AY-8912 music (ts80player 0.03)

[![](http://img.youtube.com/vi/0EphCEhBtQM/hqdefault.jpg)](https://youtu.be/0EphCEhBtQM)

### TS80 Soldering Iron playing Bach Cello Suite No.1 (ts80player 0.05)

[![](http://img.youtube.com/vi/273MozvD4_w/hqdefault.jpg)](https://youtu.be/273MozvD4_w)


## Pictures

* TS80player picture gallery: https://imgur.com/a/xO4b91r

## Press
* [Your TS80 – Music Player](https://hackaday.com/2019/12/31/your-ts80-music-player/) (Hackaday)
* [A music player for the TS80 soldering iron](https://news.ycombinator.com/item?id=21923148) (Hacker News)
* [Is Your TS80 Soldering Iron Too Quiet? Turn It Into a Music Player!](https://www.hackster.io/news/is-your-ts80-soldering-iron-too-quiet-turn-it-into-a-music-player-31e2b05f08a2) (Hackster.io)
