First, download the source code zip file from [here](https://github.com/Clownacy/Sonic-2-Clone-Driver-v2/archive/refs/heads/master.zip) and extract the folder into your disassembly's `sound` folder. Make sure to rename the extracted folder to just "Sonic-2-Clone-Driver-v2".

Next, delete everything in the `sound` folder except for the `music`, `sfx`, and `Sonic-2-Clone-Driver-v2` folders. After that delete the `s1.sounddriver.asm` and `s1.sounddriver.ram.asm` files in the disassembly's main folder.

Inside `sound/Sonic-2-Clone-Driver-v2/extra`, there is a folder called "Sonic 1 files". Take the files in there, and move them to the `sound` folder.

# `sonic.asm`
We can now begin modifying the game to support the new driver: open `sonic.asm` and insert this line above `include "MacroSetup.asm"`:
```asm
	include "sound/Sonic-2-Clone-Driver-v2/Definitions.asm"
```

Next, find and replace this line...
```asm
SoundDriver:	include "s1.sounddriver.asm"
```
...with this line:
```asm
		include "sound/Sonic-2-Clone-Driver-v2/engine/Sonic 2 Clone Driver v2.asm"
```

Now find and delete the `SoundDriverLoad`/`DACDriverLoad` subroutine, and then remove the line `include	"_incObj/sub PlaySound.asm"`. In the place these once were, insert this line:
```asm
		include "sound/Sonic-2-Clone-Driver-v2/engine/Functions.asm"
```

Finally, find and delete both instances of this line...
```asm
		jsr	(UpdateMusic).l
```
...insert this line under `VBla_Exit`...
```asm
		SMPS_UpdateSoundDriver
```
...and, at `VBla_08`, replace these two lines...
```asm
		addq.l	#4,sp
		bra.w	VBla_Exit
```
...with this:
```asm
		rts
```

# `Constants.asm`
Open `Constants.asm`, and delete the sections labelled "Background music", "Sound effects", and "Special sound effects" (also don't miss stuff like `flg__Last`).

Finally, delete the constants `Size_of_SegaPCM` and `Size_of_DAC_driver_guess`.

# `Variables.asm`
Open `Variables.asm` and delete this line:
```asm
	include "s1.sounddriver.ram.asm"
```

Next, change the `v_snddriver_ram` declaration from this...
```asm
v_snddriver_ram:	SMPS_RAM		; sound driver state
			ds.b	$40		; unused
```
...to this:
```asm
v_snddriver_ram:	SMPS_RAM		; sound driver state
			ds.b	$600-SMPS_RAM.len		; unused
```

# `_inc/PauseGame.asm`
Open `_inc/PauseGame.asm` and replace every instance of this line...
```asm
		move.b	#1,(v_snddriver_ram+f_pausemusic).w ; pause sound driver
```
...with this line:
```asm
		SMPS_Pause
```

Also replace every instance of this line...
```asm
		move.b	#$80,(v_snddriver_ram+f_pausemusic).w ; unpause sound driver
```
...with this line:
```asm
		SMPS_Unpause
```

# Fixing the Sound Test
At the moment, the Sound Test is broken: it can only play a limited range of sounds from ID 80 to CF, even though this driver's sounds range from 00 to FF. We will be correcting this.

To start with, open `sonic.asm` and go to `LevSel_SndTest`. There, delete this code...
```asm
		bhs.s	LevSel_Right
		moveq	#$4F,d0		; if sound test	moves below 0, set to $4F
```
...and this code:
```asm
		cmpi.w	#$50,d0
		blo.s	LevSel_Refresh2
		moveq	#0,d0		; if sound test	moves above $4F, set to	0
```

This will stop the value from wrapping between 80 and CF, however it will still start at 80 instead of 00. To correct this, go to `LevSel_DrawSnd` and `LevelSelect`, and delete both instances of this line:
```asm
		addi.w	#$80,d0
```

Now the sound IDs will properly start at 00.

One more problem that needs addressing is that, since the sound IDs now begin at 00 instead of 80, the [secret staff roll and credit sequence values](http://info.sonicretro.org/Sonic_the_Hedgehog_(16-bit)/Hidden_content#Staff_roll_and_ending_sequence_from_level_select) need changing. To do this, find this code in `LevelSelect`...
```asm
		cmpi.w	#$9F,d0		; is sound $9F being played?
		beq.s	LevSel_Ending	; if yes, branch
		cmpi.w	#$9E,d0		; is sound $9E being played?
		beq.s	LevSel_Credits	; if yes, branch
```
...and change `$9F` and `$9E` to `$1F` and `$1E`. If you'd rather that these values remain 9F and 9E, however, then you can ignore this step.

Finally, there's some unneeded code that previously prevented a crash caused by a bug in the original sound driver. This logic is useless now, and should be removed. To do this, simply find and delete this code in `LevelSelect`:
```asm
		; This is a workaround for a bug, see PlaySoundID for more.
		; Once you've fixed the bugs there, comment these four instructions out
		cmpi.w	#bgm__Last+1,d0	; is sound $80-$93 being played?
		blo.s	LevSel_PlaySnd	; if yes, branch
		cmpi.w	#sfx__First,d0	; is sound $94-$9F being played?
		blo.s	LevelSelect	; if yes, branch
``` 