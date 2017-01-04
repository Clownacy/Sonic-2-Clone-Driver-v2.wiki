# Setting up the files
To start, we'll be removing the old sound driver's files:

Begin by deleting the following:
* The `sound` folder
* The `s2.sounddriver.asm` file
* The `build_plus.bat` file
* The `build_plus.sh` file

Download the source code zip file from [here](https://github.com/Clownacy/Sonic-2-Clone-Driver-v2/releases), and extract it to the root folder of your disassembly, renaming the extracted folder to `sound`.

Go inside the new `sound` folder, and then into the `extra` folder inside that. There you'll find two folders that are of relevance right now - `Build tools` and `Sonic 2 files`.

`Build tools` contains the source for a new set of - what else - build tools. These are different from the standard disassembly's build tools because they compress part of the sound driver in the Kosinski format. Inside the folder you'll find pre-compiled Windows binaries, and source code for other systems.

For Windows users, just copy `win32` over the `win32` folder in your disassembly's root folder.

For non-Windows users, compile s2p2bin, and replace the copy in the `bin` folder that's in your disassembly's root folder.

`Sonic 2 files` contains a set of files specifically for _Sonic 2_. This includes music, sound effects, and various compatibility settings. Simply extract the contents of the `Sonic 2 files` folder to your `sound` folder.
# Inserting the new driver
Open `s2.asm` - here, we'll begin integrating the _Sonic 2 Clone Driver v2_ into your hack.

Before the `StartOfRom` label, insert the following:

		include "sound/engine/Sonic 2 Clone Driver v2 - Definitions.asm"
This will define the macros, music/sound IDs, and other info.

Next we'll be replacing the user functions. Find `JmpTo_SoundDriverLoad`, and delete it, and every subroutine up to (and including), `PlaySoundLocal`. In its place, insert this:

		include "sound/engine/Sonic 2 Clone Driver v2 - Functions.asm"

Finally, we'll replace the sound driver itself, along with all of its music and sound effects. Go to `SoundDriverLoad`, and delete everything from there up until `Mus_Continue` and its `finishBank` macro. Next, find the line `cnop -Size_of_SEGA_sound, $8000`, and delete everything from there to `Sound70`, again, including its `finishBank` macro.

Where all that code used to be, insert this:

		include "sound/engine/Sonic 2 Clone Driver v2.asm"
# Making the game use the new driver
Now we'll be updating the driver interaction to work properly with the new setup.

We'll start with actually getting the game to update the sound driver every frame. Go to `VintRet`, and, below the label, insert this macro:

		SMPS_UpdateSoundDriver
Now we'll fix the music pausing. Find `PauseGame` and replace this:

		move.b	#MusID_Pause,(Music_to_play).w	; pause music
...with this:

		SMPS_PauseMusic
Then replace both instances of this instruction:

		move.b	#MusID_Unpause,(Music_to_play).w
...with this:

		SMPS_UnpauseMusic
There's a third instance of that instruction at `SpecialStage_Unpause`, so be sure to replace that one, too.

There's one small line at the end of `s2.asm` that needs addressing:

		shared word_728C_user,Obj5F_MapUnc_7240,off_3A294,MapRUnc_Sonic,movewZ80CompSize
Remove the reference to `movewZ80CompSize`, as that label no longer exists.

Finally, we'll be removing the old sound driver relay system. Find `sndDriverInput` and delete it. Then find all calls to it, and remove them. They're all in the V-Int code.
# Cleanup and RAM allocation
Lastly, we'll remove some sound ID constants leftover from the old sound driver, and give our new driver some RAM.

Open `s2.constants.asm`, and find the line `; Music IDs`. From there, delete everything up to `MusID_Unpause =		$7F+$80			; FF`.

Now all that's left is to give the _Sonic 2 Clone Driver v2_ some RAM. As of _v2.7+_, it requires $397 bytes of RAM. _Sonic 2_ has $500 bytes of RAM leftover from _Sonic 1's_ sound driver, which should do nicely. Find it, and place the label `Clone_Driver_RAM` before it.
# Removing H-Int trickery
The game has some odd behaviour, where it stalls some operations from V-Int until H-Int. This is supposedly related to a bug in S1's driver, which would cause a crash if H-Int occurred during a certain point of V-Int (the sound driver update).

Anyway, the _Sonic 2 Clone Driver v2_ doesn't have this issue, so this old leftover hack isn't needed.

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
Delete these as well. Now the code for running the code when it's been stalled is gone.
# Fixing the Sound Tests
Unlike typical _SMPS_, the _Sonic 2 Clone Driver v2_ has Sound IDs ranging from $00 to $FF. This breaks the Sound Tests, which only use $80 to $FF. We'll be fixing them here.
## Options Menu
Go to `OptionScreen_Controls`, and find this code:

		btst	#button_A,d0
		beq.s	+
		addi.b	#$10,d2
		cmp.b	d3,d2
		bls.s	+
		moveq	#0,d2

	+
Replace it with this:

		cmpi.b	#2,(Options_menu_box).w
		bne.s	+
		btst	#button_A,d0
		beq.s	+
		addi.b	#$10,d2
		bcc.s	+
		moveq	#0,d2

	+
In the same place, delete this line:

		addi.w	#$80,d0
The last line is in `OptionScreen_Choices`:

		dc.l ($80-1)<<24
Replace it with this:

		dc.l ($FF<<24)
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
# And... done!
And with that, the _Sonic 2 Clone Driver v2_ is installed into your hack!