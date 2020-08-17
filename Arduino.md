Use Bluepill with [TS80-Bootloader.hex](https://github.com/Ralim/ts100/blob/master/Development%20Resources/TS80-Bootloader.hex) for debug (user firmware should start from 0x02004000).

Display works as 128x64 i2c with standard Adafruit_SSD1306 samples without any changes. You just need to install Adafruit_GFX and Adafruit_SSD1306 libraries.

## Setup

Download Arduino IDE here:

* https://www.arduino.cc/en/main/software

There are two possible STM32 solutions for Arduino IDE:

* [[STM32duino]], Official STM32duino/Arduino_Core_STM32 (works on TS80)
* [[Arduino_STM32]], Arduino_STM32 by Roger Clark (works on Bluepill, doesn't work on TS80 just yet)