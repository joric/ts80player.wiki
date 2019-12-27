It's also possible to build TS80 firmware in Arduino IDE using STM32Duino and Adafruit_SSD1306 library.

Download Arduino IDE here:

* https://www.arduino.cc/en/main/software

Bootloader need to be set to the stock TS80 bootloader with start vector 0x02004000.

Display worked as 128x64 i2c with standard Adafruit_SSD1306 samples without any changes (you can also try it on Bluepill).

Semi-automatic uploading is also possible you can just set the bootloader to Maple, edit its start vectors and edit uploader file:

documents\hardware\Arduino_STM32\tools\win\maple_upload.bat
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

documents\hardware\Arduino_STM32\STM32F1\variants\generic_stm32f103c\ld\bootloader_20.ld:
```
  rom (rx)  : ORIGIN = 0x08004000, LENGTH = 47K
```

documents\hardware\Arduino_STM32\STM32F1\boards.txt:

```
mapleMini.menu.bootloader_version.bootloader20.build.vect=VECT_TAB_ADDR=0x8004000
```

You can also try adding your own bootloader configuration instead of maple.




