# Introduction

UGVR is designed to be both a mod for end users to play their favorite Godot 4 3D games in VR if the developer does not offer official support **AND** a tool that Godot 4 3D developers can use to investigate potential VR support for their games when they may have limited or no experience using Godot's XR framework.

Although this is untested to date (hope to start testing soon) in theory a developer who uses the UGVR framework should be able to publish both PCVR and android (e.g., Quest, Pico, HTC Vive Elite) versions of their regular games just by exporting the game in the appropriate format.

This page describes the steps involved to use UGVR as a developer tool rather than as a standalone mod for a completed .exe.

# Installing into your project

1. Download the most recent release of UGVR if there is one or the project repository.

2. Copy these files into the root of your Godot4 project as well as any others at that point that have xr_ in them.  Someday I will try to refactor the project into a addon or "XRInjector" folder setup to see if that still works on the modding side which would make it more organized for devs to use.

![image](https://github.com/teddybear082/UGVR/assets/87204721/00ac084b-87b1-4264-8fff-ae5981410fe8)

3. Open up your project for editing in the editor.  Turn on XR and the XR shaders in Project Settings -> XR:

![image](https://github.com/teddybear082/UGVR/assets/87204721/d04503cc-01b7-42da-9170-8f46126c82d6)


![image](https://github.com/teddybear082/UGVR/assets/87204721/946b76bf-8286-42a1-aeed-e1e5b931b1df)

This will require an editor restart, so do that.

4. When you reopen your project set xr_injector.gd as an autoload.

![image](https://github.com/teddybear082/UGVR/assets/87204721/c2326863-ea41-4e31-9cb7-a921044d9019)


5. Connect your VR headset to your computer (whether by cable or if your headset is wireless and you have a PCVR capable PC, by Airlink or Virtual Desktop) and have it ready to display VR content.  Godot uses "OpenXR."  So make sure you know what your OpenXR runtime is set as (Steam, Oculus, etc.). 
 Some runtimes may have problems with Godot, like Windows OpenXR or PicoXR.  I would make sure you either have Steam set to OpenXR in the SteamVR settings or use Oculus XR.  

Now if all has gone well, when you press the play preview button, your game will launch to your headset in PCVR mode and you should see your game menu or game world in OpenXR. If you try this and it does not work, please report an issue here: https://github.com/teddybear082/UGVR/issues so we can look into what might be causing issues in your game in particular.  Usually it's something with shaders or how viewports are set up in your game that UGVR may not be ready to handle.

If you don't have a VR capable PC, assuming your game is very performance friendly in regular mode, you **may** be able to run / preview your game on your standalone VR headset.  I recommend following youtube tutorials by **Bastiaan Olij** or **MalcolmNixon** to get yourself set up to do that or jumping on the **Godot discord XR channel** for assistance.  Seems most of the issues with this come from android itself, but you may need to install some additional items in your project / on your computer and if you haven't developed your game for android it is possible you may need to delete your .godot folder and re-import assets in an android-friendly format.


# Creating a game that is both flatscreen and VR

To be updated.

# Likely next steps for "full VR"

To be updated.