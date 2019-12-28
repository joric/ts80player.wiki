I am not using any IDE with this one. You could use port configurator - STM32CubeMX to generate new project.

## Player

The player code is based on the [stm32 wav player](https://github.com/OBauck/stm32_wav_player) by [Ole Bauck](https://github.com/OBauck).
TIM1 works as DMA at 32000Hz (mono) 16-bit samples a second.
TIM2 when buffer is empty.
LD2 pin is 1-bit beeper, PA8 is analog audio output (TIM1_CH1 specific).

TS80 needs TIM3_CH1 and DMA_Channel6 to play audio on PA6.
The player is capable of playing high quality audio (not just beeping), I am still figuring out the details.
It only plays mono sound now, but mind that the TS80 tip only uses two outermost pins (with the K-type thermocouple in series).


## Display

The ssd1306 display code is based on the [stm32-ssd1306](https://github.com/afiskon/stm32-ssd1306) library by [Aleksander Alekseev](https://github.com/afiskon/).
The TS80 OLED display (96x16) appears to work in 128x32 mode just fine, so you can just crop the output.

## Building

To build that you need [STM32CubeF1](https://github.com/STMicroelectronics/STM32CubeF1). Add path to the unpacked archive to the Makefile, run make. In my case:

```
FIRMWARE = /mnt/c/SDK/STM32CubeF1
```

## References
* https://github.com/OBauck/stm32_wav_player
* https://github.com/afiskon/stm32-ssd1306
* https://github.com/STMicroelectronics/STM32CubeF1

