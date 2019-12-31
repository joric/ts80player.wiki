There are a few approaches of how to play AY (ZX Spectrum) music on small MCU's. You could stream (compressed) PSG (AY registers, usually 14 bytes at a time) or you could play PT3 modules.

## PT3 players

* https://github.com/ESPboy-edu/ESPboy_PT3Play - Shiru C++ implementation (good!)
* https://sourceforge.net/projects/zxssk C++ implementation (ported from AY_Emul code)
* [pt3_play_zxssk.h](https://github.com/joric/ts80player/blob/b44668c44a93c8e06efe4a3b926bda1b8962f2df/firmware/STM32Cube/Src/pt3_play_zxssk.h) my version in plain C, ported from zxssk and libayemu
* [pt3_play_shiru.h](https://github.com/joric/ts80player/blob/b44668c44a93c8e06efe4a3b926bda1b8962f2df/firmware/STM32Cube/Src/pt3_play_shiru.h) my version in plain C, ported from shiru (smaller!)

Modules are usually converted to .h files with `xxd -i file.pt3` (standard UNIX tool, part of vim).

You need to use const modifier on STM32 and const with PROGMEM on AVR to use FLASH memory instead of RAM or you get RAM overflow.

PT3 players often implement PSG players (they need to render PSG stream to 16-bit stereo, aside from converting PT3 module to PSG stream) so you also get PSG player (AY emulator) as well.

## PSG compressors

### TBK PSG Packer

You could also play compressed PSG. I couldn't find a good streaming compressor except this one:

* http://psndcj.blogspot.com/2014/03/tbk-psg-packer.html TBK PSG Packer

It uses some kind of LZ-based codec with backreferences to the COMPRESSED SEQUENCE (not the decompressed one) so you don't need extra memory to stream it (no ring buffers, nothing). Compression is pretty good, about 20-30% of the file on average (better on big files). Unfortunately there is no decompressors available just yet (the existing one is Z80 asm, so you could [port it to C](https://gist.github.com/joric/4ad7a3f9f04dc73097fc02f565f214a4) as an exercise). Compressor is closed source and win32 only.