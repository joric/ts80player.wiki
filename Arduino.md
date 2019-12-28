Use Bluepill with [TS80-Bootloader.hex](https://github.com/Ralim/ts100/blob/master/Development%20Resources/TS80-Bootloader.hex) for debug (user firmware should start from 0x02004000).

Display worked as 128x64 i2c with standard Adafruit_SSD1306 samples without any changes (you can also try it on Bluepill).
You need to install Adafruit_GFX and Adafruit_SSD1306 libraries.

It works on Bluepill and it worked on TS80 (with adafruit display even, 128x32 cropped to 96x16) but now it hangs after upload, even with a led blinking code. I'm still figuring out why. TS80 stock firmware and STM32Cube-based builds work fine.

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

Download Arduino IDE here:

* https://www.arduino.cc/en/main/software

There are two possible STM32 solutions for Arduino IDE:

* [Semi-official stm32duino/Arduino_Core_STM32](https://github.com/stm32duino/Arduino_Core_STM32)
* [Arduino_STM32](https://github.com/rogerclarkmelbourne/Arduino_STM32) by [Roger Clark](https://github.com/rogerclarkmelbourne)

I'm using the latter. Both of them needs a specific setup for TS80. Neither work yet.

## STM32duino

See STM32duino installation instructions here:

* https://github.com/stm32duino/Arduino_Core_STM32

I am not using this one at the moment but you could try it.

IDE Settings:

* Board: "Generic STM32F1 Series" 
* Board part number: "BluePill F103C8"
* Upload method: "Maple DFU Bootloader 2.0"

Mind that original TS80 MCU is STM32F103T8U6.

## Arduino_STM32

See installation instructions here:

* https://github.com/rogerclarkmelbourne/Arduino_STM32

I'm using this version because it works with bare-metal examples:

* http://grauonline.de/wordpress/?page_id=1004
* https://github.com/ChrisMicro/BluePillSound

## Building

I edited Maple bootloader 2.0 configuration for start vectors. You can also try adding your own.

Files are in %LOCALAPPDATA%\Arduino15 or in %USERPROFILE%\Documents\Arduino.

### STM32duino settings

**boards.txt**
```ini
GenF1.menu.upload_method.dfu2Method.build.flash_offset=0x4000
```

### Arduino_STM32 settings
**bootloader_20.ld**
```ini
  rom (rx)  : ORIGIN = 0x08004000, LENGTH = 47K
```

**boards.txt**

```ini
mapleMini.menu.bootloader_version.bootloader20.build.vect=VECT_TAB_ADDR=0x8004000
```

## Uploading

Semi-automatic uploading with TS80 bootloader is also possible, just edit uploading script in the library folder. You'd still need to hold Button A (PB1) on reset to open USB drive.

**maple_upload.bat**
```bat
@echo off
rem file path is %3 in STM32Duino, %4 in Arduino_STM32
set tmpBinFilePath=%3
set tmpBinFilePath=%tmpBinFilePath:/=\%
echo COPY %tmpBinFilePath% E:\
copy %tmpBinFilePath% E:\
```

You also need to change file type to .hex (ts80 bootloader doesn't accept .bin):

**platform txt**
```ini
compiler.elf2hex.flags=-O ihex
...
## Create hex
recipe.objcopy.hex.pattern="{compiler.path}{compiler.elf2hex.cmd}" {compiler.elf2hex.flags} {compiler.elf2hex.extra_flags} "{build.path}/{build.project_name}.elf" "{build.path}/{build.project_name}.hex"
...
## Save Compiled Binary
recipe.output.tmp_file={build.project_name}.hex
recipe.output.save_file={build.project_name}.{build.variant}.hex
...
tools.maple_upload.upload.pattern="{path}/{cmd}" {serial.port.file} {upload.altID} {upload.usbID} "{build.path}/{build.project_name}.hex"
```


## Firmware

You can get audio playing examples here:

* https://github.com/ChrisMicro/BluePillSound

It's possible to remap sound pin from B0 to A6 (TS80 tip pin):

**stm32f103.h**
```cpp
#define GPIOA_BASE                           (APB2PERIPH_BASE + 0x0800)
#define GPIOA                                ((GPIO_TypeDef *) GPIOA_BASE )
```

**main.ino**
```cpp
void startDMA()
{
  RCC->AHBENR |= RCC_AHBENR_DMA1EN; // enable DMA

  // channel 1: mem:8bit -> peri:8bit
  DMA1_Channel1->CNDTR = DMABUFFERLENGTH;
  DMA1_Channel1->CMAR = (uint32_t)DmaBuffer;
  DMA1_Channel1->CPAR = (uint32_t) & (GPIOA->ODR);
  DMA1_Channel1->CCR = 0;
  DMA1_Channel1->CCR = DMA_CCR1_MEM2MEM | DMA_CCR1_PL | DMA_CCR1_MINC | DMA_CCR1_CIRC | DMA_CCR1_DIR | DMA_CCR1_EN;
}

#define PIN_PA0 6 // speaker pin, you can choose 0..7, don't forget
// to adjust the pin initializaion in setup when you change this value
#define PORTA_PINMASK (1<<PIN_PA0) 

#define MAXVALUE 255
// Sigma Delta DAC
void writeDac( uint32_t sollwert )
{
  int32_t  integrator = 0;
  static uint32_t  oldValue = 0;

  uint32_t n;
  
  // sigma delta DAC, hold the DAC value for n-steps constant
  for (n = 0; n < DMABUFFERLENGTH; n++)
  {
    integrator += sollwert - oldValue;
    if (integrator > 0)
    {
      oldValue = MAXVALUE;
      DmaBuffer[n]=PORTA_PINMASK;
    }
    else
    {
      oldValue = 0;
      DmaBuffer[n]=0;
    }
  }
}
```

You can get a working pt3 music player here:
* https://github.com/ESPboy-edu/ESPboy_PT3Play

The only good result I could get is with `_080_dmaSigmaDelta` sample, the "fast" and "buffered" dma versions had terrible garbled sound.
It heavily depends on hardware, try `DMABUFFERLENGTH 32` for the 44100 sample rate when writing directly to dma as `writeDac(amp)`. Samples should be converted to 8-bit mono.


