The following disassemblies are officially supported:
* [Sonic 1 GitHub disassembly (AS branch only)](https://github.com/sonicretro/s1disasm/tree/AS)
* [Sonic 2 GitHub disassembly](https://github.com/sonicretro/s2disasm)

To be more precise, the driver is designed for use only with the [_AS Macro Assembler_](http://john.ccac.rwth-aachen.de:8000/as/), (in particular, [the fork maintained by Flamewing](https://github.com/flamewing/asl-releases)) - it will not work with _asm68k_ or _snasm68k_.

The driver is also designed for all music/SFX to be in SMPS2ASM (.asm) format. As changes are made to the driver, so are changes made to the binary format of SMPS files, so binary formats will constantly be made incompatible.

In order to utilise PWM playback, your game will need to be ported to the 32X.