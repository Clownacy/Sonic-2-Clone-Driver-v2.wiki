# NOTICE: Please do not do this - it conflicts horribly with the sound engine. For now, DAC samples should only be used by music.

_([Note: Mega PCM's official documentation contains information on this, also.](http://forums.sonicretro.org/index.php?showtopic=29057))_

---

It is possible to make _Mega PCM_ play samples on command, for use as sound effects.

Doing so is simple: the _Sonic 2 Clone Driver v2_ provides a function called `SMPS_PlayDACSample` - itself a feature of _Mega PCM_ - this function accepts a byte-sized sample ID in register `d0`. Upon calling this, the sample that corresponds to the provided ID plays immediately, overriding any previously-playing samples, used in music or otherwise.

---

_(Note: The following paragraph only applies to the modified Mega PCM found in the [master](/Clownacy/Sonic-2-Clone-Driver-v2/tree/master) branch: this does not apply to Mega PCM v1.1, found in [Vanilla-Mega-PCM](/Clownacy/Sonic-2-Clone-Driver-v2/tree/Vanilla-Mega-PCM))_

Samples played using `SMPS_PlayDACSample` play-back at full volume, regardless of what volume the music DAC samples are playing at. This is unlike the official _SMPS 32X_, which applies the volume of the music DAC samples to _all_ samples, including those used as sound effects.

---

Below is an example of using `SMPS_PlayDACSample` to play sample $81:
```
        move.b  #$81,d0
        jsr     (SMPS_PlayDACSample).l
```

---

Warning: Samples played with this function may be interrupted if another sample is played afterwards, including those being played as part of the music. The user must specify the `pri` flag as part of their sample's entry in `MegaPCM_DAC_Table`, to prevent other samples from interrupting it.