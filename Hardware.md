## TS80 hardware

* STM32F103T8U6 (ARM Cortex M3, clock frequency 72 MHz, 20K RAM, 64K FLASH)
* MMA8652FC (3-Axis, 12-bit Digital Accelerometer)
* SSD1306 (White 96x16 OLED Display)

## Pinout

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
and file extension will change to .RDY. Stock TS80 firmware works as well.

![](https://i.imgur.com/1jMHb4J.jpg)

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
