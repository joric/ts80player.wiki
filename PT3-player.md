There are a few approaches of how to play AY (ZX Spectrum) music on small boards like Arduino and Bluepill. You could stream (compressed) PSG (AY registers, usually 14 bytes at a time) or you could play PT3 modules.

## PT3 players

* https://github.com/ESPboy-edu/ESPboy_PT3Play - Shiru implementation in plain C (good!)
* https://sourceforge.net/projects/zxssk C++ implementation (ported from AY_Emul code)
* [pt3_player.c](https://github.com/joric/ts80player/blob/8cc473ffd760ed2dd8a7c7844969693563ea50db/firmware/STM32Cube/Src/pt3_player.c) my implementation in plain C (ported from zxssk)

Modules are usually converted to C includes with `xxd -i file.pt3` (standard UNIX tool).

PT3 players usually include PSG players as well (aside from converting PT3 module to PSG stream) so you can rip PSG player (that renders AY registers to 16-bit stereo audio data) from their code.

## PSG compressors

### TBK PSG Packer

You could also play compressed PSG. I couldn't find a good streaming compressor except this one:

* http://psndcj.blogspot.com/2014/03/tbk-psg-packer.html TBK PSG Packer

It uses some kind of LZ-based codec with backreferences to the COMPRESSED SEQUENCE (not the decompressed one) so you don't need extra memory to stream it (no ring buffers, nothing). Compression is pretty good, about 20-30% of the file on average (better on big files). Unfortunately there is no decompressors available just yet (the existing one is Z80 asm, so you could [port it to C](https://gist.github.com/joric/4ad7a3f9f04dc73097fc02f565f214a4) as an exercise). Compressor is closed source and win32 only.