# Overview
The audio editor allows to change to modify a range of sound banks, which are essentially a container for information on different audio files. The purpose of this editor is to edit the range of parameters within each audio file, which then can be used when loading the sound bank within specific point of time in-game (ideally within specific level/game state).

![MH-Engine_ATKnPWWDDs](https://user-images.githubusercontent.com/57526276/214039693-471a6803-b7ef-4c9f-a596-6e633d2a0574.png)

The current expected workflow is as follows:
* You choose the sound bank you want to modify, when you do press on it, you load the list of files attached to it alongside with audio data which audio engine handles
* You can either choose SFX/Music file to edit
  * **Volume slider** - changes the volume, it takes it's volume parameter into consideration while pressing Play, it does not update it dynamically
  * If that's SFX:
    * **Play** - plays the sound once
    * **Delete** - deletes and unloads the sound
  * Additionally, music has addditional buttons, which do the following:
    * **Unpause** - if music is paused, you press it to unpause it
    * **Pause** - pauses the music, remembers the state it was stopped on
    * **Stop** - stop the music completely, playing it will start from the very beginning
  * **Add SFX/Music** - opens a window, in which you can choose the file to load
  * **Save Sound Bank** - saves the changes on the chosen sound bank

---

_Page Author: Juliusz Kaczmarek_