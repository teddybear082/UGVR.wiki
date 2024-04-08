# Welcome to the UGVR wiki!

## Instructions for Use As a Player

This tool is in active development and not intended for use right now. However, if you are a tester, use the following instructions.  If you are a dev interesting in testing the tool inside your Godot Project and not with your completed .exe, see the in-development documentation page here: https://github.com/teddybear082/UGVR/wiki/Using-UGVR-As-a-Dev-Tool

1. Clone this repo or download a zip file of the project by using this link: https://github.com/teddybear082/UGVR/archive/refs/heads/main.zip

2. Copy **just the following files** from the clone or zip and put them next to the game's .exe in the game's directory like this (using "Fisk" a game from itch.io as an example). Note that you will find the override.cfg file in its own folder in your download of UGVR.  You need to copy that **individual file** and move it to the exe directory as shown below, **not the folder**:

![image](https://github.com/teddybear082/UGVR/assets/87204721/4d76c90d-98a4-4edd-914b-f782a0ca36eb)


3. Connect your VR headset and ensure it is active and ready to display VR content.

4. Start the game's .exe. The game should trigger VR to begin using your designated OpenXR runtime provider.

5. The motion controls are mapped to a virtual xbox gamepad.  To use the virtual start, select and dpad buttons, press your finger on the right thumbstick (not clicking it) to activate your ability to use those buttons and then use your left thumbstick click for start, left controller b/y for select, and left thumbstick up/down/left/right for dpad. You can flick your right thumbstick left and right for snap turning.

6. You will have pointers by default for interacting with menus. If that does not work try the gamepad dpad as described above. To toggle the pointers, raise one of your hands over your head (like you are scratching the top of your head) and press trigger on the same hand. **You will generally want to turn off the pointers as soon as you are in game otherwise the pointers may start interacting with the virtual game screen like a mouse and everything will go crazy.**

7. The UGVR injector supports remapping game actions through a config file. When running a game for the first time it will generate a folder in the exe directory called "XRConfigs"and inside will be three .cfg files. The action map cfg contains the actions the game developer programmed into the game.  you can reassign or assign joypad buttons to those actions, which the motion controllers can then trigger through their emulation of a gamepad. Documentation regarding the naming of buttons in that config file is forthcoming and this remapping is under active development. The next time you load the game, it will load your custom action map, but **if for some reason it seems your action map is not applying, hold your left hand over your head and press B/Y. That will reload your custom action map**.

8. UGVR supports setting your height on demand (for example if you find you are way above where you would expect to be in the game). **Hold your right hand over your head and press the B/Y button and the camera will adjust to your present height.**

## Other information

The UGVR project itself will not do anything in the Godot Game Engine editor. The project files are just used for developing the tool.  Right now Godot 4.2 is being used to develop the tool.

This tool works by using the override.cfg to set an autoload script, gd_injector.gd, found in the same directory as the exe file and from there injector.gd loads the required VR elements.  No decompiling of the game is needed and the underlying game's code is only modified at runtime not permanently. **To play the game in flat screen mode just move the override.cfg back to its own folder or rename it and no VR should trigger.**

**Information on games under testing / monitored for testing is at this wiki page**: https://github.com/teddybear082/UGVR/wiki/Tested-Games-and-Games-Marked-For-Testing