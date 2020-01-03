Welcome to the ts80player wiki!

TL;DR: there's [no DAC on STM32F103T8U6](https://i.imgur.com/UG8OYIR.png), we only got PWM (maybe with software Sigma-Delta) so the sound quality wouldn't be perfect. Also it's mono sound only, because TS80 tip (unlike [Weller RT](https://i.imgur.com/hDjbl0P.jpg)) uses just two wires with type-K thermocouple connected in series (the middle contact is unused).

![](https://i.imgur.com/lBSthH9.jpg)

There are two player versions in the repository, see corresponding articles in this wiki:

* [[Arduino]] - Sigma-Delta example, Bluepill only, doesn't work on TS80 (configuration mismatch)
* [[STM32Cube]] - works on Bluepill and TS80, but doesn't sound too great (in progress)

The only currently supported music format is PT3, see [[PT3 player]].

I am playing on the heater pin (PWM_OUT, PA6), it's probably worth to investigate low power output on the sensor pin (TIP_TEMP, PA3) as well, but according to the [TS100 schematic](https://i.imgur.com/V8zQcMp.png) (see pin PB0) it's input only (it ends in the same place but there's a 750K resistor and a reverse amplifier on the way).

Display works as I2C SSD1306 128x32 OLED (with 96x16 visible area) and doesn't need reset.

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
