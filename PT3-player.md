There are a few approaches of how to play AY (ZX Spectrum) music on small MCU's. You could play precalculated AY registers stream (usually 14 bytes at a time) or you could parse PT3 modules.

## PT3 players

* [ESPboy_PT3Play](https://github.com/ESPboy-edu/ESPboy_PT3Play) - Shiru C++ implementation (cool, fast, but envelopes are off)
* https://sourceforge.net/projects/zxssk C++ implementation (ported from AY_Emul code)
* [pt3_play_zxssk.h](https://github.com/joric/ts80player/blob/master/firmware/STM32Cube/Src/pt3_play_zxssk.h) plain C, ported from zxssk and libayemu
* [pt3_play_shiru.h](https://github.com/joric/ts80player/blob/master/firmware/STM32Cube/Src/pt3_play_shiru.h) plain C, ported from shiru (smaller, faster than zxssk, but less accurate)

Modules are usually converted to .h files with `xxd -i file.pt3` (standard UNIX tool, part of vim). Add const modifier for STM32 and const with PROGMEM for AVR to avoid RAM overflow.

PT3 players often implement PSG players (they need to render PSG stream to 16-bit stereo, aside from converting PT3 module to PSG stream) so you also get PSG player (AY emulator) as well.

### Turbo Sound
Turbo Sound (TS, Turbo-AY) utilizes two AY processors in parallel so you have more channels but you essentially multiply processing time by two. Players above support Turbo Sound and there are a lot of 6-channel PT3 files in the wild so there's no sense in feature cutting this option (it doesn't cost anything when it's off).

## PSG compressors

### TBK PSG Packer

You could also play compressed PSG. I couldn't find a good streaming compressor except this one:

* http://psndcj.blogspot.com/2014/03/tbk-psg-packer.html TBK PSG Packer

It uses some kind of LZ-based codec with backreferences to the compressed data (not the decompressed one) so you don't need extra memory to stream it (no ring buffers, nothing). Compression is pretty good, about 20-30% of the file on average (better on big files). Unfortunately there is no decompressors available just yet (the existing one is Z80 asm, so you could [port it to C](https://gist.github.com/joric/4ad7a3f9f04dc73097fc02f565f214a4) as an exercise). Compressor is closed source and win32 only.