Welcome to the ts80player wiki!

This is an attempt to make a sound player out of T80. Mind that we're dealing with STM32F103T8U6 (20K RAM, 64K FLASH) with no DAC on board.

TL;DR: there's no DAC on STM32F103T8U6 so the quality would be shitty anyway (maybe a little better than bitbanging because we still have PWM). We only could do PWM and mono because TS80 tip only uses two wires with type K thermocouple in series (the third one is unused).

There are two versions:

* [[Arduino]] (doesn't work on TS80 yet, the sound is probably the best we could get)
* [[STM32Cube]] (works but sound isn't that great, still figuring out writing to DMA)

## Videos

### TS80 Soldering Iron + Audio Player (Merry Xmas!)

[![](http://img.youtube.com/vi/aose7zWV1fM/maxresdefault.jpg)](https://youtu.be/aose7zWV1fM)

### TS80 playing one-liner synthetized music

[![](http://img.youtube.com/vi/s3PXaiClfmE/maxresdefault.jpg)](https://youtu.be/s3PXaiClfmE)

