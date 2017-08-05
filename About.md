This is a heavily-modified version of Sonic 1's 'SMPS' sound driver. It includes bugfixes, and a collection of features ported from other games, as well as some unique ones.

This isn't intended for general use: being an SMPS 68k driver, most of its code runs on the 68k processor during V-Int. This can reduce game performance, making it only ideal for specialised cases where exclusive Z80 DAC playback is absolutely needed. If you just want a bugfixed driver with improved compatibility, use something like [flamewing's driver](http://forums.sonicretro.org/index.php?showtopic=26876) instead.

## Feature list
### From Sonic 2
* PSG envelopes and DAC samples
* SFX-only priority system
* Correct PAL region playback speed (can selectively be disabled for songs that need to be syncronised)
* Spin Dash SFX rev support
* Chemical Plant Zone 'gloop' SFX support
* Additional sound commands ('mute playing SFX')
* Four sound queues
### From Sonic 3/Sonic & Knuckles
* PSG envelopes and DAC samples
* 'Delay on overflow' tempo algorithm
* Restored missing SMPS PSG envelope flags
* Universal FM voice bank
* Sign bit of FM voice TL value affects output
### From Sonic 3D Blast
* PSG envelopes and DAC samples
### From Sonic Crackers
* DAC samples
### From Knuckles' Chaotix
* PSG envelopes and PWM samples
* Support four PWM sound channels
### Miscellaneous
* Fixes for numerous bugs in the vanilla driver
* Enhanced 'Mega PCM' DAC driver - Play (D)PCM samples of any size, from anywhere, up to 26kHz (the Mega Drive's limit)
* DAC volume control (16 levels)
* SMPS2ASM integration
* Support for 255 different sound slots