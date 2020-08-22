This unofficial platform by Roger Clark only works on Bluepill, doesn't work with TS80 yet. See [[STM32duino]] for working stuff.

* https://github.com/joric/ts80player/tree/master/firmware/Arduino_STM32

## Issues

* https://github.com/rogerclarkmelbourne/Arduino_STM32/issues/426#issuecomment-678579581
* https://github.com/joric/ts80player/wiki/Arduino_STM32
* https://github.com/Ralim/ts100/issues/630#issuecomment-675606359

Miniware irons don't have any external XTAL, so firmware just hangs on initialization. With stm32duino I can just skip clock initialization like so it runs fine:

extern "C" void SystemClock_Config(void) {
}

Maybe it could work with Nucleo_F103rb configuration.

## Setup

* https://github.com/rogerclarkmelbourne/Arduino_STM32

See installation instructions here:

* http://grauonline.de/wordpress/?page_id=1004

IDE Settings:

* Board: "Generic STM32F1 Series" 
* Variant: "STM32F103C8 (20K RAM, 64K FLASH)"
* Upload method: "STM32duino bootloader"


## Building

I edited Maple bootloader 2.0 configuration for start vectors. You can also try adding your own.

I copied files into %USERPROFILE%\Documents\Arduino:

**bootloader_20.ld**
```ini
  rom (rx)  : ORIGIN = 0x08004000, LENGTH = 47K
```

**boards.txt**

```ini
mapleMini.menu.bootloader_version.bootloader20.build.vect=VECT_TAB_ADDR=0x8004000
genericSTM32F103C.menu.upload_method.DFUUploadMethod.build.vect=VECT_TAB_ADDR=0x8004000
```

You also need to change file type to .hex (ts80 bootloader doesn't accept .bin):

**platform txt**
```ini
compiler.elf2hex.flags=-O ihex
```

```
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
The only good result I could get is with `_080_dmaSigmaDelta` sample, the "fast" and "buffered" dma versions had terrible garbled sound. It heavily depends on hardware, try `DMABUFFERLENGTH 32` for the 44100 sample rate when writing directly to dma as `writeDac(amp)`. Samples should be converted to 8-bit mono.
