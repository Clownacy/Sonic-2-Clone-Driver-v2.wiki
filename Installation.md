Be sure to [grab a copy of the driver](https://github.com/Clownacy/Sonic-2-Clone-Driver-v2/releases) before you begin.
## Setting up the files
To start, we'll be removing the old sound driver's files:

Begin by deleting the `sound` folder and `s2.sounddriver.asm` file.

In the root folder of your disassembly, extract the contents of the zip file you downloaded from the Releases page, and rename the extracted folder to `sound`.

Go inside the new folder, and then into the `extra` folder inside that. There you'll find two folders that are of relevance right now - `Build tools` and `Sonic 2 files`.

`Build tools` contains the source for a new set of - what else - build tools. These are different from the standard disassembly's build tools because they compress part of the sound driver in the Kosinski format. Inside the folder you'll find pre-compiled Windows binaries, and source code for other systems.

For Windows users, just copy `win32` over the `win32` folder in your disassembly's root folder.

For non-Windows users, compile s2p2bin, and replace the copy in the `bin` folder that's in your disassembly's root folder.

`Sonic 2 files` contains a set of files specifically for _Sonic 2_. This includes music, sound effects, and various compatibility settings. Simply extract the contents of the `Sonic 2 files` folder to your `sound` folder.
## Inserting the new driver
Open `s2.asm` - here, we'll begin integrating the _Sonic 2 Clone Driver v2_ into your hack.

Before the `StartOfRom` label, insert the following:

		include "sound/engine/Sonic 2 Clone Driver v2 - Definitions.asm"
This will define the macros, music/sound IDs, and other info.

Next we'll be replacing the user functions. Find `JmpTo_SoundDriverLoad`, and delete it, and every subroutine up to (and including), `PlaySoundLocal`. In its place, insert this:

		include "sound/engine/Sonic 2 Clone Driver v2 - Functions.asm"

Finally, we'll replace the sound driver itself, along with all of its music and sound effects. Go to `SoundDriverLoad`, and delete everything from there up until `Mus_Continue`, and its `finishBank` macro. Next, find the line `cnop -Size_of_SEGA_sound, $8000`, and delete everything from there to `Sound70`, again, including its `finishBank` macro.

Where all that code used to be, insert this:

		include "sound/engine/Sonic 2 Clone Driver v2.asm"
## Making the game use the new driver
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
## Cleanup and RAM allocation
Lastly, we'll remove some sound ID constants leftover from the old sound driver, and give our new driver some RAM.

Open `s2.constants.asm`, and find the line `; Music IDs`. From there, delete everything up to `MusID_Unpause =		$7F+$80			; FF`.

Now all that's left is to give the _Sonic 2 Clone Driver v2_ some RAM. As of _v2.7+_, it requires $397 bytes of RAM. _Sonic 2_ has $500 bytes of RAM leftover from _Sonic 1's_ sound driver, which should do nicely. Find it, and place the label `Clone_Driver_RAM` before it.
## And... done!
And with that, the _Sonic 2 Clone Driver v2_ is installed into your hack!
## What next?
Once you've gotten comfortable with the new driver, I recommend you fix the Sound Tests and optimise the Z80 stops.