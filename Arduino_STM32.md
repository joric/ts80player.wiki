Uses unofficial STM32 arduino platform by Roger Clark. Relatively easy to set up and the best sound quality so far.

* https://github.com/rogerclarkmelbourne/Arduino_STM32

## Setup

Copy repository to %USERPROFILE%\Documents\Arduino\hardware\Arduino_STM32-master, restart Arduino IDE.

IDE Settings for Bluepill:

* Board: "Generic STM32F1 Series" 
* Variant: "STM32F103C8 (20K RAM, 64K FLASH)"
* Upload method: "STM32duino bootloader"


## Building

I edited Maple bootloader 2.0 configuration for start vectors. You can also try adding your own.

I copied files into %USERPROFILE%\Documents\Arduino\hardware\Arduino_STM32-master:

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
...
recipe.objcopy.hex.pattern="{compiler.path}{compiler.elf2hex.cmd}" {compiler.elf2hex.flags} {compiler.elf2hex.extra_flags} "{build.path}/{build.project_name}.elf" "{build.path}/{build.project_name}.hex"
...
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
The only good result I could get is with [_080_dmaSigmaDelta](https://github.com/ChrisMicro/BluePillSound/tree/master/_080_dmaSigmaDelta) sample, the "fast" and "buffered" dma versions had terrible garbled sound. It heavily depends on hardware, try `DMABUFFERLENGTH 32` for the 44100 sample rate when writing directly to dma as `writeDac(amp)`. Samples should be converted to 8-bit mono.

## TS80 configuration

Miniware irons don't have any external XTAL, so firmware just hangs on initialization. With [[STM32duino]] I can just skip clock initialization like so it runs fine:
```cpp
extern "C" void SystemClock_Config(void) {
}
```

But it doesn't affect Arduino_STM32 at all. With Arduino_STM32 I had to use a modified Nucleo_F103rb configuration:

* Board: "STM Nucleo F103RB (STLink)"
* Variant: "Nucleo F103 at 64 MHz"

The "Nucleo F103 at 64 MHz" configuration doesn't initialize external crystal so it doesn't hang on start.

This patch works for TS80 (essentially just modifies offset to 0x4000 and uses hex instead of bin):

```patch
diff -ru Arduino_STM32-master-orig/STM32F1/boards.txt Arduino_STM32-master/STM32F1/boards.txt
--- Arduino_STM32-master-orig/STM32F1/boards.txt	2020-08-08 19:15:58.000000000 +0500
+++ Arduino_STM32-master/STM32F1/boards.txt	2020-08-22 08:55:12.376298500 +0500
@@ -266,12 +266,12 @@
 ##############################################################
 nucleo_f103rb.name=STM Nucleo F103RB (STLink)
 
-nucleo_f103rb.upload.tool=stlink_upload
+nucleo_f103rb.upload.tool=maple_upload
 nucleo_f103rb.upload.protocol=maple_dfu
 nucleo_f103rb.upload.maximum_size=108000
 nucleo_f103rb.upload.maximum_data_size=17000
 nucleo_f103rb.upload.use_1200bps_touch=false
-nucleo_f103rb.upload.file_type=bin
+nucleo_f103rb.upload.file_type=hex
 nucleo_f103rb.upload.params.quiet=no
 
 nucleo_f103rb.upload.usbID=1EAF:0003
@@ -288,7 +288,7 @@
 nucleo_f103rb.build.error_led_port=GPIOB
 nucleo_f103rb.build.error_led_pin=1
 nucleo_f103rb.build.gcc_ver=gcc-arm-none-eabi-4.8.3-2014q1
-nucleo_f103rb.build.vect=VECT_TAB_ADDR=0x8000000
+nucleo_f103rb.build.vect=VECT_TAB_ADDR=0x8004000
 
 ## internal oscillator (HSI), running at 64 MHz
 nucleo_f103rb.menu.device_variant.NucleoF103_HSI=Nucleo F103 @ 64 MHz
diff -ru Arduino_STM32-master-orig/STM32F1/platform.txt Arduino_STM32-master/STM32F1/platform.txt
--- Arduino_STM32-master-orig/STM32F1/platform.txt	2020-08-08 19:15:58.000000000 +0500
+++ Arduino_STM32-master/STM32F1/platform.txt	2020-08-22 09:02:54.289560000 +0500
@@ -27,7 +27,7 @@
 compiler.ar.flags=rcs
 compiler.objcopy.cmd=arm-none-eabi-objcopy
 compiler.objcopy.eep.flags=-O ihex -j .eeprom --set-section-flags=.eeprom=alloc,load --no-change-warnings --change-section-lma .eeprom=0
-compiler.elf2hex.flags=-O binary
+compiler.elf2hex.flags=-O ihex
 compiler.elf2hex.cmd=arm-none-eabi-objcopy
 compiler.ldflags={build.flags.ldspecs}
 compiler.size.cmd=arm-none-eabi-size
@@ -95,7 +95,7 @@
 recipe.objcopy.eep.pattern=
 
 ## Create hex
-recipe.objcopy.hex.pattern="{compiler.path}{compiler.elf2hex.cmd}" {compiler.elf2hex.flags} {compiler.elf2hex.extra_flags} "{build.path}/{build.project_name}.elf" "{build.path}/{build.project_name}.bin"
+recipe.objcopy.hex.pattern="{compiler.path}{compiler.elf2hex.cmd}" {compiler.elf2hex.flags} {compiler.elf2hex.extra_flags} "{build.path}/{build.project_name}.elf" "{build.path}/{build.project_name}.hex"
 
 ## Compute size
 recipe.size.pattern="{compiler.path}{compiler.size.cmd}" -A "{build.path}/{build.project_name}.elf"
@@ -103,8 +103,8 @@
 recipe.size.regex.data=^(?:\.data|\.bss|\.noinit)\s+([0-9]+).*
 
 ## Save Compiled Binary
-recipe.output.tmp_file={build.project_name}.bin
-recipe.output.save_file={build.project_name}.{build.variant}.bin
+recipe.output.tmp_file={build.project_name}.hex
+recipe.output.save_file={build.project_name}.{build.variant}.hex
 
 # Uploader tools
 # -------------------
@@ -118,7 +118,7 @@
 tools.maple_upload.path.linux64={runtime.hardware.path}/tools/linux64    
 tools.maple_upload.upload.params.verbose=-d
 tools.maple_upload.upload.params.quiet=
-tools.maple_upload.upload.pattern="{path}/{cmd}" {serial.port.file} {upload.altID} {upload.usbID} "{build.path}/{build.project_name}.bin"
+tools.maple_upload.upload.pattern="{path}/{cmd}" {serial.port.file} {upload.altID} {upload.usbID} "{build.path}/{build.project_name}.hex"
 
 #Added tool for generic STM32 upload via serial to Serial Port 1 (pins PA9 and PA10) - note. Boot0 line needs to high on board reset to enable upload via serial
 # at the end up the upload the program is automatically run, without the board being reset
diff -ru Arduino_STM32-master-orig/STM32F1/variants/nucleo_f103rb/ld/mem-jtag.inc Arduino_STM32-master/STM32F1/variants/nucleo_f103rb/ld/mem-jtag.inc
--- Arduino_STM32-master-orig/STM32F1/variants/nucleo_f103rb/ld/mem-jtag.inc	2020-08-08 19:15:58.000000000 +0500
+++ Arduino_STM32-master/STM32F1/variants/nucleo_f103rb/ld/mem-jtag.inc	2020-08-22 09:05:45.966135800 +0500
@@ -1,5 +1,5 @@
 MEMORY
 {
   ram (rwx) : ORIGIN = 0x20000000, LENGTH = 20K
-  rom (rx)  : ORIGIN = 0x08000000, LENGTH = 128K
+  rom (rx)  : ORIGIN = 0x08004000, LENGTH = 128K
 }
diff -ru Arduino_STM32-master-orig/tools/win/maple_upload.bat Arduino_STM32-master/tools/win/maple_upload.bat
--- Arduino_STM32-master-orig/tools/win/maple_upload.bat	2020-08-08 19:15:58.000000000 +0500
+++ Arduino_STM32-master/tools/win/maple_upload.bat	2020-08-22 08:56:21.342438000 +0500
@@ -1,18 +1,4 @@
-@echo off
-rem: Note %~dp0 get path of this batch file
-rem: Need to change drive if My Documents is on a drive other than C:
-set driverLetter=%~dp0
-set driverLetter=%driverLetter:~0,2%
-%driverLetter%
-cd %~dp0
-java -jar maple_loader.jar %1 %2 %3 %4 %5 %6 %7 %8 %9
-
-for /l %%x in (1, 1, 40) do (
-  ping -w 50 -n 1 192.0.2.1 > nul
-  mode %1 > nul
-  if ERRORLEVEL 0 goto comPortFound
-)
-
-echo timeout waiting for %1 serial
-
-:comPortFound
+set tmpBinFilePath=%4
+set tmpBinFilePath=%tmpBinFilePath:/=\%
+echo COPY %tmpBinFilePath% E:\
+copy %tmpBinFilePath% E:\

```

## Issues

writeDac() [examples](https://github.com/ChrisMicro/BluePillSound) turn off OLED, because they apparently write 0 (GND) to A15 (OLED_RST), need some kind of a mask:
```diff
-DmaBuffer[n] = 0;
+DmaBuffer[n] = 0xff;
-DmaBuffer[n] = PORTA_PINMASK;
+DmaBuffer[n] = 0xff ^ PORTA_PINMASK; // this doesn't reset OLED
```

Sigma-delta DMA examples apparently write all 16 pins in a bank, so it needs to be dealt with as well.

## References

* https://github.com/rogerclarkmelbourne/Arduino_STM32/issues/426#issuecomment-678579581
* https://github.com/Ralim/ts100/issues/630#issuecomment-675606359
