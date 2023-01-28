## Overview

The purpose of the level editor is to allow developers to update the JSON files which all of the core systems in the engine point to for the relevant information on the current level.

It also allows developers to add, and remove levels while letting them switch to different ones on the fly. The saving functionality only updates the changes to the JSON manager files that each system points to for information.

![image](https://user-images.githubusercontent.com/39779606/214829898-6f532757-497e-4264-b7ce-d3efdd9391c1.png)

### How To Use

1. Select the level that you want to switch to in the ```Level List``` and click the ```Switch To``` button. This updates the managers, as defined in the ```Levels.json``` file, for each level.
2. Select ```Add Level``` to add a new level to the list, and ```Remove Level``` to remove the currently selected level from the list.
3. Click ```Save Levels?``` to update the changes to the ```Level List``` and the system managers.
4. To switch a manager for a particular system, click the relevant ```Switch``` button and select a valid file for reading from the file explorer.

## New Features

* The option to rename levels has been added. The updated name is then reflected in the JSON file, when clicking the ```Save Levels?``` button.

![image](https://user-images.githubusercontent.com/39779606/215239396-603d18cb-cc7b-4740-aef9-099fd4b4f905.png)

---

_Page Author: Kyle Robinson_