# Welcome to the UGVR wiki!

## Instructions for Use

This tool is in active development and not intended for use right now. However, if you are a dev or tester, use the following instructions.

1. Clone this repo or download a zip file of the project by using this link: https://github.com/teddybear082/UGVR/archive/refs/heads/main.zip

2. Copy **just the following files** from the clone or zip and put them next to the game's .exe in the game's directory like this (using TPS.exe - GDQuest's Third Person Controller demo as an example). Note that you will find the override.cfg file in its own folder.  You need to copy that **individual file** and move it to the exe directory as shown below, **not the folder**:

![image](https://github.com/teddybear082/UGVR/assets/87204721/5f7df4ff-6280-4391-bb33-66335438db5f)



3. Connect your VR headset and ensure it is active and ready to display VR content.

4. Start the game's .exe. The game should trigger VR to begin using your designated OpenXR runtime provider.

5. The motion controls are mapped to a virtual xbox gamepad.  To use the virtual start, select and dpad buttons, press your finger on the right thumbstick (not clicking it) to activate your ability to use those buttons and then use your left thumbstick click for start, left controller b/y for select, and left thumbstick up/down/left/right for dpad. You can flick your right thumbstick left and right for snap turning.

6. You will have pointers by default for interacting with menus. If that does not work try the gamepad dpad as described above. To toggle the pointers,raise one of your hands over your head (like you are scratching the top of your head) and press trigger on the same hand. **You will generally want to turn off the pointers as soon as you are in game otherwise the pointers may start interacting with the virtual game screen like a mouse and everything will go crazy.**

7. Keyboard and mouse input emulation is not supported yet so generally games that only support keyboard and mouse input will have no or very little functionality. You can try using your actual keyboard commands for keyboard but still likely to be very problematic in VR.

## Other information

The UGVR project itself will not do anything in the Godot Game Engine editor. The project files are just used for developing the tool.  Right now Godot 4.2 is being used to develop the tool.

This tool works by using the override.cfg to set an autoload script, gd_injector.gd, found in the same directory as the exe file and from there injector.gd loads the required VR elements.  No decompiling of the game is needed and the underlying game's code is only modified at runtime not permanently. To play the game in flat screen mode just move the override.cfg back to its own folder or rename it and no VR should trigger.