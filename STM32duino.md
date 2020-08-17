


This basic sketch drives pin PA6 on Bluepill but I'm getting no sound on TS80, it hangs on start.

```c
#define LEDPIN     PA6 //PC13 // Blue Pill LED

void setup() {
  pinMode(LEDPIN, OUTPUT);
}

void loop() {
  static uint8_t flag;
  digitalWrite(LEDPIN, flag ? HIGH : LOW);
  flag ^= 1;
  delay(50);
}
```

## Setup

See STM32duino installation instructions here:

* https://github.com/stm32duino/Arduino_Core_STM32

IDE Settings:

* Board: "Generic STM32F1 Series" 
* Board part number: "Generic F103T8"
* Upload method: "Maple DFU Bootloader 2.0"

Mind that original TS80 MCU is STM32F103T8U6.

### STM32duino settings

**boards.txt**
```ini
GenF1.menu.upload_method.dfu2Method.build.flash_offset=0x4000
```

**platform txt**
```ini
build.preferred_out_format=hex
...


---