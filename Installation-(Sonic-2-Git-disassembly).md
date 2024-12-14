# Setting up the files
To start, we'll be removing the old sound driver's files:

Begin by deleting the following:
- The `sound` folder
- The `s2.sounddriver.asm` file

Download the source code zip file from [here](https://github.com/Clownacy/Sonic-2-Clone-Driver-v2/archive/refs/heads/master.zip), extract the `Sonic-2-Clone-Driver-v2-XXXX` folder in it, rename it to `Sonic-2-Clone-Driver-v2`, and move it to your disassembly's `sound` folder.

Go inside this new folder, and then into the `extra` folder inside that. There you'll find the folder `Sonic 2 files`, which contains a set of files specifically for Sonic 2. This includes music, sound effects, and various settings. Simply extract the contents of the `Sonic 2 files` folder to your `sound` folder.

# Inserting the new driver
Open `s2.asm` - here, we'll begin integrating the driver into your hack.

Before the `StartOfRom` label, replace this...

	; >>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
	; Expressing SMPS bytecode in a portable and human-readable form
	SonicDriverVer = 2 ; Tell SMPS2ASM that we are targetting Sonic 2's sound driver
		include "sound/_smps2asm_inc.asm"

...with this:

	; >>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>>
	; Sonic 2 Clone Driver v2
		include "sound/Sonic-2-Clone-Driver-v2/Definitions.asm"

This will define the macros, music/sound IDs, and other stuff.

Next we'll be replacing the user functions. Find `JmpTo_SoundDriverLoad`, and delete it, and every subroutine up to (and including), `PlaySoundLocal`. In its place, insert this:

		include "sound/Sonic-2-Clone-Driver-v2/engine/Functions.asm"

Finally, we'll replace the sound driver itself, along with all of its music and sound effects. Go to `SoundDriverLoad`, and delete everything from there up until `Mus_Continue` and its `finishBank` macro. Next, find the line `cnop -Size_of_SEGA_sound, $8000`, and delete everything from there to `Sound70`, again, including its `finishBank` macro.

Where all that code used to be, insert this:

		include "sound/Sonic-2-Clone-Driver-v2/engine/Sonic 2 Clone Driver v2.asm"


# Making the game use the new driver

Now we'll be updating the driver interaction to work properly with the new setup.

We'll start with actually getting the game to update the sound driver every frame. Go to `VintRet`, and, below the label, insert this macro:

		SMPS_UpdateSoundDriver

Now we'll fix the music pausing. Find `PauseGame` and replace this:

		move.b	#MusID_Pause,(Sound_Queue.Music0).w	; pause music

...with this:

		SMPS_Pause

Then replace both instances of this instruction:

		move.b	#MusID_Unpause,(Sound_Queue.Music0).w

...with this:

		SMPS_Unpause

There's a third instance of that instruction at `SpecialStage_Unpause`, so be sure to replace that one, too.

There's one small line at the end of `s2.asm` that needs addressing:

		shared movewZ80CompSize

Remove this line, as that label no longer exists.

Finally, we'll be removing the old sound driver relay system. Find `sndDriverInput` and delete it. Then find all calls to it, and remove them. They're all in the V-Int code.


# Cleanup and RAM allocation

Now, we'll remove some sound ID constants leftover from the old sound driver, and give our new driver some RAM.

Open `s2.constants.asm`, and find the line `; Music IDs`. From there, delete everything up to (and including) `MusID_Unpause`.

Now all that's left is to give the driver some RAM. As of now, it requires $395 bytes of RAM. Sonic 2 has $500 bytes of RAM leftover from Sonic 1's sound driver, which should do nicely. Find it, and place the label `Clone_Driver_RAM` before it.


# Configuring the build script

Lastly, we'll adjust the build script to properly build the sound driver along with the rest of the hack. Open `build.lua`.

We'll start with removing the logic for compressing Sonic 2's music, which is done by deleting everything from the comment `Begin the insane task of assembling and compressing Sonic 2's music...` to `Huzzah: we are done with assembling and compressing the music.`.

Next, we'll update the Z80 compression logic to match the new driver: in this line...

	success_continue_wrapper(common.build_rom("s2", "s2built", "", "-p=0 -z=0," .. (improved_sound_driver_compression and "saxman-optimised" or "saxman-bugged") .. ",Size_of_Snd_driver_guess,after", true, repository))

...change `saxman-optimised` to `kosinski-optimised`, `saxman-bugged` to `kosinski`, and `Size_of_Snd_driver_guess` to `Size_of_DAC_driver_guess`.

With that, the build script adjustments are complete.


# Removing H-Int trickery

**[NOTE: This stuff actually comes in handy for preventing H-Int blocking. Ignore this whole section - I'll need to revisit this at some point.]**

The game has some odd behaviour, where it stalls some operations from V-Int until H-Int. This is supposedly related to a bug in S1's driver, which would cause a crash if H-Int occurred during a certain point of V-Int (the sound driver update).

Anyway, this driver doesn't have that issue, so this old leftover hack isn't needed.

Open `s2.asm`, and go to `loc_748`. There, find these lines:

		cmpi.b	#$5C,(Hint_counter_reserve+1).w
		bhs.s	Do_Updates
		move.b	#1,(Do_Updates_in_H_int).w
		rts
	
	; ---------------------------------------------------------------------------
	; Subroutine to run a demo for an amount of time
	; ---------------------------------------------------------------------------

	; ||||||||||||||| S U B R O U T I N E |||||||||||||||||||||||||||||||||||||||

	; sub_7E6: Demo_Time:
	Do_Updates:

Delete them. Now the code that would've otherwise been stalled will always run.

Next up, go to `PalToCRAM`, and find these lines:

		tst.b	(Do_Updates_in_H_int).w
		bne.s	loc_1072
		rte
	; ===========================================================================

	loc_1072:
		clr.b	(Do_Updates_in_H_int).w
		movem.l	d0-a6,-(sp)
		bsr.w	Do_Updates
		movem.l	(sp)+,d0-a6

Delete these as well. Now the code for running the stalled code is gone.


# Fixing the Sound Tests

Unlike typical SMPS, this driver has Sound IDs ranging from $00 to $FF. This breaks the Sound Tests, which only use $80 to $FF. We'll be fixing them here.

## Options Menu

Go to `OptionScreen_Controls`, and find this code:

```
    if fixBugs
	; Based on code from the Level Select.
	cmpi.b	#2,(Options_menu_box).w
	bne.s	+
	btst	#button_A,d0
	beq.s	+
	addi.b	#$10,d2
	andi.b	#$7F,d2
    else
	; This code appears to have been carelessly created from a copy of the
	; above block of code. It makes no sense to advance by $10 on options
	; that have only 2 or 3 values. Likewise, the logic for setting the
	; value to 0 when exceeding the maximum bound only makes sense for
	; incrementing by 1, not $10.
	btst	#button_A,d0
	beq.s	+
	addi.b	#$10,d2
	cmp.b	d3,d2
	bls.s	+
	moveq	#0,d2
    endif
```

Replace it with this:

```
    if fixBugs
	; Based on code from the Level Select.
	cmpi.b	#2,(Options_menu_box).w
	bne.s	+
	btst	#button_A,d0
	beq.s	+
	addi.b	#$10,d2
    else
	; This code appears to have been carelessly created from a copy of the
	; above block of code. It makes no sense to advance by $10 on options
	; that have only 2 or 3 values. Likewise, the logic for setting the
	; value to 0 when exceeding the maximum bound only makes sense for
	; incrementing by 1, not $10.
	cmpi.b	#2,(Options_menu_box).w
	bne.s	+
	btst	#button_A,d0
	beq.s	+
	addi.b	#$10,d2
	bcc.s	+
	moveq	#0,d2
    endif
```

In the same place, delete this line:

		addi.w	#$80,d0

The last line is in `OptionScreen_Choices`:

		dc.l ($80-1)<<24

Replace it with this:

		dc.l ($100-1)<<24

## Level Select

All the code we're editing here will be in `LevSelControls_CheckLR`.

Working from the top of the subroutine, find and delete these lines:

		bcc.s	+
		moveq	#$7F,d0

Then find and delete these lines:

		cmpi.w	#$80,d0
		blo.s	+
		moveq	#0,d0

Next, find these lines:

		btst	#button_A,d1
		beq.s	+
		addi.b	#$10,d0
		andi.b	#$7F,d0

	+

Replace them with this:

		btst	#button_A,d1
		beq.s	+
		addi.b	#$10,d0
		bcc.s	+
		moveq	#0,d0

	+

Lastly, find and remove this line:

		addi.w	#$80,d0

# And... done

The driver is now installed in your hack.