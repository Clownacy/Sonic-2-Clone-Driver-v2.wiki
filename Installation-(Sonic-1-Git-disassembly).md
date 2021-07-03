First, download the source code zip file from [here](https://github.com/Clownacy/Sonic-2-Clone-Driver-v2/releases) and extract it into your disassembly's folder. Make sure everything is extracted to a folder called "Sonic-2-Clone-Driver-v2".

Next, delete the `sound` folder and the `s1.sounddriver.asm` file.

Inside `Sonic-2-Clone-Driver-v2/extra`, there is a folder called "Sonic 1 files". Take the files in there, and move them to the main `Sonic-2-Clone-Driver-v2` folder.

# `sonic.asm`
We can now begin modifying the game to support the new driver: open `sonic.asm` and insert this line under `include "Macros.asm"`:
```asm
	include "Sonic-2-Clone-Driver-v2/Definitions.asm"
```

Next, find and replace this line...
```asm
SoundDriver:	include "s1.sounddriver.asm"
```
...with this line:
```asm
		include "Sonic-2-Clone-Driver-v2/engine/Sonic 2 Clone Driver v2.asm"
```

Now find and delete the `SoundDriverLoad` subroutine, and then remove the line `include	"_incObj/sub PlaySound.asm"`. In the place these once were, insert this line:
```asm
		include "Sonic-2-Clone-Driver-v2/engine/Functions.asm"
```

Finally, find and replace every instance of this line...
```asm
		jsr	(UpdateMusic).l
```
...with this line:
```asm
		SMPS_UpdateSoundDriver
```

# `Constants.asm`
Open `Constants.asm`, and delete the section labelled "Sound driver constants". It should look something like this:
```asm
TrackPlaybackControl:	equ 0		; All tracks
TrackVoiceControl:	equ 1		; All tracks
TrackTempoDivider:	equ 2		; All tracks
TrackDataPointer:	equ 4		; All tracks (4 bytes)
TrackTranspose:		equ 8		; FM/PSG only (sometimes written to as a word, to include TrackVolume)
TrackVolume:		equ 9		; FM/PSG only
TrackAMSFMSPan:		equ $A		; FM/DAC only
TrackVoiceIndex:	equ $B		; FM/PSG only
TrackVolEnvIndex:	equ $C		; PSG only
TrackStackPointer:	equ $D		; All tracks
TrackDurationTimeout:	equ $E		; All tracks
TrackSavedDuration:	equ $F		; All tracks
TrackSavedDAC:		equ $10		; DAC only
TrackFreq:		equ $10		; FM/PSG only (2 bytes)
TrackNoteTimeout:	equ $12		; FM/PSG only
TrackNoteTimeoutMaster:equ $13		; FM/PSG only
TrackModulationPtr:	equ $14		; FM/PSG only (4 bytes)
TrackModulationWait:	equ $18		; FM/PSG only
TrackModulationSpeed:	equ $19		; FM/PSG only
TrackModulationDelta:	equ $1A		; FM/PSG only
TrackModulationSteps:	equ $1B		; FM/PSG only
TrackModulationVal:	equ $1C		; FM/PSG only (2 bytes)
TrackDetune:		equ $1E		; FM/PSG only
TrackPSGNoise:		equ $1F		; PSG only
TrackFeedbackAlgo:	equ $1F		; FM only
TrackVoicePtr:		equ $20		; FM SFX only (4 bytes)
TrackLoopCounters:	equ $24		; All tracks (multiple bytes)
TrackGoSubStack:	equ TrackSz	; All tracks (multiple bytes. This constant won't get to be used because of an optimisation that just uses zTrackSz)

TrackSz:	equ $30
```

Now delete the sections labelled "Background music", "Sound effects", and "Special sound effects" (also don't miss stuff like `flg__Last`).

Finally, delete the constants `Size_of_SegaPCM`, `Size_of_DAC_driver_guess`, `z80_dac3_pitch`, `z80_dac_status`, and `z80_dac_sample`.

# `Variables.asm`
Open `Variables.asm` and delete everything between this...
```asm
; =================================================================================
; From here on, until otherwise stated, all offsets are relative to v_snddriver_ram
; =================================================================================
```
...and this:
```asm
; =================================================================================
; From here on, no longer relative to sound driver RAM
; =================================================================================
```

# `_inc/PauseGame.asm`
Open `_inc/PauseGame.asm` and replace every instance of this line...
```asm
		move.b	#1,(v_snddriver_ram+f_pause).w ; pause sound driver
```
...with this line:
```asm
		SMPS_Pause
```

Also replace every instance of this line...
```asm
		move.b	#$80,(v_snddriver_ram+f_pause).w ; unpause sound driver
```
...with this line:
```asm
		SMPS_Unpause
```

# Note
Make sure the `OptimiseSound` variable is set to 0 in your disassembly, otherwise you will get build errors.