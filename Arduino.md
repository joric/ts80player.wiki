Use Bluepill with [TS80-Bootloader.hex](https://github.com/Ralim/ts100/blob/master/Development%20Resources/TS80-Bootloader.hex) for debug (user firmware should start from 0x02004000).

Display works as 128x64 i2c with standard Adafruit_SSD1306 samples without any changes. You need to install Adafruit_GFX and Adafruit_SSD1306 libraries. Arduino build works on Bluepill but hangs on TS80 after upload, even with a led blinking code. I'm still figuring out why. TS80 stock firmware and [[STM32Cube]] based builds work fine.

There are two possible STM32 solutions for Arduino IDE:

* Official STM32duino/Arduino_Core_STM32, see [[STM32duino]] (works on TS80)
* Arduino_STM32 by Roger Clark, see [[Arduino_STM32]] (doesn't work on TS80 just yet)