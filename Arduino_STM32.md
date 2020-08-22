The unofficial platform by Roger Clark.

* https://github.com/joric/ts80player/tree/master/firmware/Arduino_STM32

## Setup

* https://github.com/rogerclarkmelbourne/Arduino_STM32

See installation instructions here:

* http://grauonline.de/wordpress/?page_id=1004

IDE Settings:

* Board: "Generic STM32F1 Series" 
* Variant: "STM32F103C8 (20K RAM, 64K FLASH)"
* Upload method: "STM32duino bootloader"

## Issues

Miniware irons don't have any external XTAL, so firmware just hangs on initialization. With stm32duino I can just skip clock initialization like so it runs fine:
```cpp
extern "C" void SystemClock_Config(void) {
}
```
Maybe it could work with a modified Nucleo_F103rb configuration.

* https://github.com/rogerclarkmelbourne/Arduino_STM32/issues/426#issuecomment-678579581
* https://github.com/Ralim/ts100/issues/630#issuecomment-675606359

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
The only good result I could get is with `_080_dmaSigmaDelta` sample, the "fast" and "buffered" dma versions had terrible garbled sound. It heavily depends on hardware, try `DMABUFFERLENGTH 32` for the 44100 sample rate when writing directly to dma as `writeDac(amp)`. Samples should be converted to 8-bit mono.

## TS80 configuration

TS80 doesn't have any external crystal, so I had to use nucleo configuration.

Arduino IDE configuration:

* Board: "STM Nucleo F103RB (STLink)"
* Variant: "Nucleo F103 at 64 MHz"

This patch works for TS80:

```patch
diff --git a/Arduino_STM32-master-orig/STM32F1/boards.txt b/Arduino_STM32-master/STM32F1/boards.txt
index d9be235..d7aadc1 100644
--- a/Arduino_STM32-master-orig/STM32F1/boards.txt
+++ b/Arduino_STM32-master/STM32F1/boards.txt
@@ -266,12 +266,13 @@ microduino32_flash.menu.opt.ogstd.build.flags.ldspecs=
 ##############################################################
 nucleo_f103rb.name=STM Nucleo F103RB (STLink)
 
-nucleo_f103rb.upload.tool=stlink_upload
+# nucleo_f103rb.upload.tool=stlink_upload
+nucleo_f103rb.upload.tool=maple_upload
 nucleo_f103rb.upload.protocol=maple_dfu
 nucleo_f103rb.upload.maximum_size=108000
 nucleo_f103rb.upload.maximum_data_size=17000
 nucleo_f103rb.upload.use_1200bps_touch=false
-nucleo_f103rb.upload.file_type=bin
+nucleo_f103rb.upload.file_type=hex
 nucleo_f103rb.upload.params.quiet=no
 
 nucleo_f103rb.upload.usbID=1EAF:0003
@@ -288,7 +289,11 @@ nucleo_f103rb.build.density=STM32_MEDIUM_DENSITY
 nucleo_f103rb.build.error_led_port=GPIOB
 nucleo_f103rb.build.error_led_pin=1
 nucleo_f103rb.build.gcc_ver=gcc-arm-none-eabi-4.8.3-2014q1
-nucleo_f103rb.build.vect=VECT_TAB_ADDR=0x8000000
+nucleo_f103rb.build.vect=VECT_TAB_ADDR=0x8004000
+
+
+nucleo_f103rb.menu.bootloader_version.bootloader20.build.vect=VECT_TAB_ADDR=0x8004000
+nucleo_f103rb.menu.upload_method.DFUUploadMethod.build.vect=VECT_TAB_ADDR=0x8004000
 
 ## internal oscillator (HSI), running at 64 MHz
 nucleo_f103rb.menu.device_variant.NucleoF103_HSI=Nucleo F103 @ 64 MHz
diff --git a/Arduino_STM32-master-orig/STM32F1/platform.txt b/Arduino_STM32-master/STM32F1/platform.txt
index 0f51c6c..8acb634 100644
--- a/Arduino_STM32-master-orig/STM32F1/platform.txt
+++ b/Arduino_STM32-master/STM32F1/platform.txt
@@ -27,7 +27,7 @@ compiler.ar.cmd=arm-none-eabi-ar
 compiler.ar.flags=rcs
 compiler.objcopy.cmd=arm-none-eabi-objcopy
 compiler.objcopy.eep.flags=-O ihex -j .eeprom --set-section-flags=.eeprom=alloc,load --no-change-warnings --change-section-lma .eeprom=0
-compiler.elf2hex.flags=-O binary
+compiler.elf2hex.flags=-O ihex
 compiler.elf2hex.cmd=arm-none-eabi-objcopy
 compiler.ldflags={build.flags.ldspecs}
 compiler.size.cmd=arm-none-eabi-size
@@ -95,7 +95,7 @@ recipe.c.combine.pattern="{compiler.path}{compiler.c.elf.cmd}" {compiler.c.elf.f
 recipe.objcopy.eep.pattern=
 
 ## Create hex
-recipe.objcopy.hex.pattern="{compiler.path}{compiler.elf2hex.cmd}" {compiler.elf2hex.flags} {compiler.elf2hex.extra_flags} "{build.path}/{build.project_name}.elf" "{build.path}/{build.project_name}.bin"
+recipe.objcopy.hex.pattern="{compiler.path}{compiler.elf2hex.cmd}" {compiler.elf2hex.flags} {compiler.elf2hex.extra_flags} "{build.path}/{build.project_name}.elf" "{build.path}/{build.project_name}.hex"
 
 ## Compute size
 recipe.size.pattern="{compiler.path}{compiler.size.cmd}" -A "{build.path}/{build.project_name}.elf"
@@ -103,8 +103,8 @@ recipe.size.regex=^(?:\.text|\.data|\.rodata|\.text.align|\.ARM.exidx)\s+([0-9]+
 recipe.size.regex.data=^(?:\.data|\.bss|\.noinit)\s+([0-9]+).*
 
 ## Save Compiled Binary
-recipe.output.tmp_file={build.project_name}.bin
-recipe.output.save_file={build.project_name}.{build.variant}.bin
+recipe.output.tmp_file={build.project_name}.hex
+recipe.output.save_file={build.project_name}.{build.variant}.hex
 
 # Uploader tools
 # -------------------
@@ -118,7 +118,7 @@ tools.maple_upload.path.linux={runtime.hardware.path}/tools/linux
 tools.maple_upload.path.linux64={runtime.hardware.path}/tools/linux64    
 tools.maple_upload.upload.params.verbose=-d
 tools.maple_upload.upload.params.quiet=
-tools.maple_upload.upload.pattern="{path}/{cmd}" {serial.port.file} {upload.altID} {upload.usbID} "{build.path}/{build.project_name}.bin"
+tools.maple_upload.upload.pattern="{path}/{cmd}" {serial.port.file} {upload.altID} {upload.usbID} "{build.path}/{build.project_name}.hex"
 
 #Added tool for generic STM32 upload via serial to Serial Port 1 (pins PA9 and PA10) - note. Boot0 line needs to high on board reset to enable upload via serial
 # at the end up the upload the program is automatically run, without the board being reset
diff --git a/Arduino_STM32-master-orig/STM32F1/variants/nucleo_f103rb/ld/flash_c8.ld b/Arduino_STM32-master/STM32F1/variants/nucleo_f103rb/ld/flash_c8.ld
index d34736b..be62722 100644
--- a/Arduino_STM32-master-orig/STM32F1/variants/nucleo_f103rb/ld/flash_c8.ld
+++ b/Arduino_STM32-master/STM32F1/variants/nucleo_f103rb/ld/flash_c8.ld
@@ -18,8 +18,8 @@
 
 MEMORY
 {
-  ram (rwx) : ORIGIN = 0x20000C00, LENGTH = 17K
-  rom (rx)  : ORIGIN = 0x08005000, LENGTH = 44K
+  ram (rwx) : ORIGIN = 0x20000000, LENGTH = 17K
+  rom (rx)  : ORIGIN = 0x08004000, LENGTH = 44K
 }
 
 
diff --git a/Arduino_STM32-master-orig/STM32F1/variants/nucleo_f103rb/ld/jtag_c8.ld b/Arduino_STM32-master/STM32F1/variants/nucleo_f103rb/ld/jtag_c8.ld
index d32be36..f20ea58 100644
--- a/Arduino_STM32-master-orig/STM32F1/variants/nucleo_f103rb/ld/jtag_c8.ld
+++ b/Arduino_STM32-master/STM32F1/variants/nucleo_f103rb/ld/jtag_c8.ld
@@ -22,8 +22,8 @@
 /*INCLUDE mem-jtag.inc*/
 MEMORY
 {
-  ram (rwx) : ORIGIN = 0x20000C00, LENGTH = 20K
-  rom (rx)  : ORIGIN = 0x08005000, LENGTH = 64K
+  ram (rwx) : ORIGIN = 0x20000000, LENGTH = 20K
+  rom (rx)  : ORIGIN = 0x08004000, LENGTH = 64K
 }
 
 
diff --git a/Arduino_STM32-master-orig/STM32F1/variants/nucleo_f103rb/ld/mem-flash.inc b/Arduino_STM32-master/STM32F1/variants/nucleo_f103rb/ld/mem-flash.inc
index a9091ca..9556f5b 100644
--- a/Arduino_STM32-master-orig/STM32F1/variants/nucleo_f103rb/ld/mem-flash.inc
+++ b/Arduino_STM32-master/STM32F1/variants/nucleo_f103rb/ld/mem-flash.inc
@@ -1,5 +1,5 @@
 MEMORY
 {
-  ram (rwx) : ORIGIN = 0x20000C00, LENGTH = 17K
-  rom (rx)  : ORIGIN = 0x08005000, LENGTH = 108K
+  ram (rwx) : ORIGIN = 0x20000000, LENGTH = 17K
+  rom (rx)  : ORIGIN = 0x08004000, LENGTH = 108K
 }
diff --git a/Arduino_STM32-master-orig/STM32F1/variants/nucleo_f103rb/ld/mem-jtag.inc b/Arduino_STM32-master/STM32F1/variants/nucleo_f103rb/ld/mem-jtag.inc
index 20fbec0..8cc429d 100644
--- a/Arduino_STM32-master-orig/STM32F1/variants/nucleo_f103rb/ld/mem-jtag.inc
+++ b/Arduino_STM32-master/STM32F1/variants/nucleo_f103rb/ld/mem-jtag.inc
@@ -1,5 +1,5 @@
 MEMORY
 {
   ram (rwx) : ORIGIN = 0x20000000, LENGTH = 20K
-  rom (rx)  : ORIGIN = 0x08000000, LENGTH = 128K
+  rom (rx)  : ORIGIN = 0x08004000, LENGTH = 128K
 }
diff --git a/Arduino_STM32-master-orig/STM32F1/variants/nucleo_f103rb/ld/mem-ram.inc b/Arduino_STM32-master/STM32F1/variants/nucleo_f103rb/ld/mem-ram.inc
index f02453b..d464c74 100644
--- a/Arduino_STM32-master-orig/STM32F1/variants/nucleo_f103rb/ld/mem-ram.inc
+++ b/Arduino_STM32-master/STM32F1/variants/nucleo_f103rb/ld/mem-ram.inc
@@ -1,5 +1,5 @@
 MEMORY
 {
-  ram (rwx) : ORIGIN = 0x20000C00, LENGTH = 17K
-  rom (rx)  : ORIGIN = 0x08005000, LENGTH = 0K
+  ram (rwx) : ORIGIN = 0x20000000, LENGTH = 17K
+  rom (rx)  : ORIGIN = 0x08004000, LENGTH = 0K
 }
diff --git a/Arduino_STM32-master-orig/STM32F1/variants/nucleo_f103rb/ld/ram_c8.ld b/Arduino_STM32-master/STM32F1/variants/nucleo_f103rb/ld/ram_c8.ld
index 71e081e..f0f53f8 100644
--- a/Arduino_STM32-master-orig/STM32F1/variants/nucleo_f103rb/ld/ram_c8.ld
+++ b/Arduino_STM32-master/STM32F1/variants/nucleo_f103rb/ld/ram_c8.ld
@@ -16,8 +16,8 @@
 /*INCLUDE mem-ram.inc*/
 MEMORY
 {
-  ram (rwx) : ORIGIN = 0x20000C00, LENGTH = 17K
-  rom (rx)  : ORIGIN = 0x08005000, LENGTH = 0
+  ram (rwx) : ORIGIN = 0x20000000, LENGTH = 17K
+  rom (rx)  : ORIGIN = 0x08004000, LENGTH = 0
 }
 
 
diff --git a/Arduino_STM32-master-orig/STM32F1/variants/nucleo_f103rb/wirish/boards.cpp b/Arduino_STM32-master/STM32F1/variants/nucleo_f103rb/wirish/boards.cpp
index 61368ce..902b7a2 100644
--- a/Arduino_STM32-master-orig/STM32F1/variants/nucleo_f103rb/wirish/boards.cpp
+++ b/Arduino_STM32-master/STM32F1/variants/nucleo_f103rb/wirish/boards.cpp
@@ -147,9 +147,9 @@ static void setup_clocks(void) {
  * at the Flash base address, 0x08000000.
  */
 #if defined(BOOTLOADER_maple)
-	#define USER_ADDR_ROM 0x08005000
+	#define USER_ADDR_ROM 0x08004000
 #else
-	#define USER_ADDR_ROM 0x08000000
+	#define USER_ADDR_ROM 0x08004000
 #endif
 #define USER_ADDR_RAM 0x20000C00
 extern char __text_start__;
diff --git a/Arduino_STM32-master-orig/tools/win/maple_upload.bat b/Arduino_STM32-master/tools/win/maple_upload.bat
index 7d59bf5..4e14692 100644
--- a/Arduino_STM32-master-orig/tools/win/maple_upload.bat
+++ b/Arduino_STM32-master/tools/win/maple_upload.bat
@@ -1,18 +1,6 @@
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
+@echo off
+rem file path is %4 in STM32duino, %3 in Arduino_STM32
+set tmpBinFilePath=%4
+set tmpBinFilePath=%tmpBinFilePath:/=\%
+echo COPY %tmpBinFilePath% E:\
+copy %tmpBinFilePath% E:\
\ No newline at end of file
```
