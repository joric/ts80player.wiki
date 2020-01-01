Welcome to the ts80player wiki!

TL;DR: there's no DAC on STM32F103T8U6 so the quality would be bad anyway. We only could do PWM (maybe with software Sigma-Delta encoding) and mono because TS80 tip (PWM_OUT, pin PA6) only uses two wires with type K thermocouple in series (the third contact is unused).

There are two versions in the repository:

* [[Arduino]] - Sigma-Delta example, works on Bluepill, doesn't work on TS80 (wrong startup code)
* [[STM32Cube]] - works on Bluepill and TS80, but sound isn't that great (figuring out DMA issues)

It's probably worth to investigate sound output on the thermocouple (TIP_TEMP, PA3) as well (low-power mode for the headphones) but according to the [TS100 schematic](https://i.imgur.com/V8zQcMp.png) (see pin PB0) it might be directional, there's a 750K resistor and an operational amplifier (connected backwards) on the way.

Display works as 128x32 SSD1306 OLED (with 96x16 visible area) and doesn't need a reset pin.

## Videos

### TS80 Soldering Iron + Audio Player (Merry Xmas!)

[![](http://img.youtube.com/vi/aose7zWV1fM/maxresdefault.jpg)](https://youtu.be/aose7zWV1fM)

### TS80 playing one-liner synthetized music

[![](http://img.youtube.com/vi/s3PXaiClfmE/maxresdefault.jpg)](https://youtu.be/s3PXaiClfmE)

### Bluepill with ts80player 0.02

[![](http://img.youtube.com/vi/KgbBdJpSk00/maxresdefault.jpg)](https://youtu.be/KgbBdJpSk00)

## Pictures

![](https://i.imgur.com/70C7PEZ.jpg)

* TS80player picture gallery: https://imgur.com/a/xO4b91r
