## Installation

It's also possible to build TS80 firmware in Arduino IDE using STM32Duino and Adafruit_SSD1306 library.

Use Bluepill with [TS80-Bootloader.hex](https://github.com/Ralim/ts100/blob/master/Development%20Resources/TS80-Bootloader.hex) for debug (user firmware should start from 0x02004000).

Download Arduino IDE here:

* https://www.arduino.cc/en/main/software

See stm32duino installation instructions here:

* https://github.com/stm32duino/Arduino_Core_STM32

Display worked as 128x64 i2c with standard Adafruit_SSD1306 samples without any changes (you can also try it on Bluepill).

## Uploading

Semi-automatic uploading is also possible you can just set the bootloader to Maple, edit its start vectors and edit uploader file.

<STM32> path is either in documents\Arduino or in Users\User\AppData\Local\Arduino15\packages, depending on your setup.

<STM32>\hardware\Arduino_STM32\tools\win\maple_upload.bat
```
@echo off
set driverLetter=%~dp0
set driverLetter=%driverLetter:~0,2%
%driverLetter%
cd %~dp0
set tmpBinFilePath=%4
set tmpBinFilePath=%tmpBinFilePath:/=\%
echo COPY %tmpBinFilePath% E:\
copy %tmpBinFilePath% E:\

```

<STM32>\hardware\Arduino_STM32\STM32F1\variants\generic_stm32f103c\ld\bootloader_20.ld:
```
  rom (rx)  : ORIGIN = 0x08004000, LENGTH = 47K
```

<STM32>\hardware\Arduino_STM32\STM32F1\boards.txt:

```
mapleMini.menu.bootloader_version.bootloader20.build.vect=VECT_TAB_ADDR=0x8004000
```

You can also try adding your own bootloader configuration instead of maple.

## Audio

You can get sound samples here:

* https://github.com/ChrisMicro/BluePillSound

You can easily remap sound pin from B0 to A6 (TS80 tip pin):

stm32f103.h:
```
#define GPIOA_BASE                           (APB2PERIPH_BASE + 0x0800)
#define GPIOA                                ((GPIO_TypeDef *) GPIOA_BASE )
```

main.ino:
```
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

You can get pt3 music player here:
* https://github.com/ESPboy-edu/ESPboy_PT3Play

The only good result I could get is with `_080_dmaSigmaDelta` sample, the "fast" and "buffered" dma versions had terrible garbled sound.
It heavily depends on hardware, try `DMABUFFERLENGTH 32` for the 44100 sample rate when writing directly to dma as `writeDac(amp)'. Samples are 8-bit unsigned.




