# XR Config Files Overview

When you run a game with the xr injector files the first time, a folder called XRConfigs will be created.  If running a game .exe, this folder will be in the .exe directory.  If running a project in the godot editor, it will be in your user data folder for that project.

Three default config files will be generated:

* game_name_xr_game_action_map.cfg
* game_name_xr_game_control_map.cfg
* game_name_xr_game_options.cfg

The **xr_game_action_map** file is for mapping game actions the developer created to virtual xbox controller buttons emulated by the VR motion controls and to enable use of a virtual radial menu that hovers over the player's wrist.  

The **xr_game_control_map** file is for the default control scheme in VR, such as which motion controller buttons are mapped to which virtual gamepad buttons, VR turning style, and mouse emulation methods.  The idea behind this file is that if in general you like a default way of playing VR games, you could set up this file and use it for most games (other than switching the game name).

The **xr_game_options** file is for other VR options that are typically highly-game-dependent, such as whether to use roomscale mode for FPS games, where your UI/HUD will be located, and the world scale of the game.

# Common xr_game_action_map config file changes

There are two basic types of games you will encounter: those with built-in gamepad support, and those that were originally made for mouse and keyboard only.  See the wiki page for full details for remapping: https://github.com/teddybear082/UGVR/wiki/Remapping-Controls-with-Action-Map-Config

## Games with built in gamepad support

For games that support gamepads, you'll find most of the actions are already mapped in this file and minimal or no changes will be required.  If you see an action that requires pushing R3 or L3 though, you will want to consider how that interacts with the motion controller emulation of start/select/dpad, which by default uses touching the right thumbstick as a hotkey to enable those buttons. So if the game requires pressing R3 for an action, consider that you'll also be activating the virtual start/select/dpad when you perform that action.  You may need to either: (1) remap that game action or (2) change the hotkey type in the xr_game_control_map file or (3) map that action to the radial menu and change the default binding to "needs joypad mapping." 

## Games made for mouse/keyboard

For games that were made for mouse / keyboard, you'll find all the actions blank and will need to remap them for virtual gamepad buttons.  Also, there are typically more actions than a gamepad will support so you'll find yourself using the radial menu for leftover actions that you do not have enough buttons for. For that, you'll use the "action" mode of the radial menu (option 2) and have something like this (using Road to Vostok as an example):

`use_xr_radial_menu=true`

`xr_radial_menu_mode=2`

`xr_radial_menu_entries=["nvg", "firemode", "tertiary", "reload", "flashlight", "prone", "weapon_ui"]`

You can also choose what button brings up the radial menu; you'll need to think about how that button interacts with other buttons used for the game to find the one that interferes the least.

# Common xr_game_control_map config file changes

1. If you're left handed you might want to change **primary_controller_selection="left"** instead of ="right" in **[OTHER_CONTROL_OPTIONS]**.  If you don't want all the face buttons to switch hands, you can then swap the entries for primary and secondary button remaps in **[PRIMARY_CONTROLLER]** and **[SECONDARY_CONTROLLER]**.

1. In games originally made for keyboard and mouse, its common to use the mouse to rotate the camera or view, so you'll want to change **stick_emulate_mouse_movement=true** in **[MOUSE_EMULATION_OPTIONS]**.

1. Where you do use stick emulates mouse movement, you also typically want to turn off virtual turning as it can interfere with that functionality, so change **turning_type=2** in **[OTHER_CONTROL_OPTIONS]**.  (turning_type=0 is snap turn, turning_type=1 is smooth, turning_type=2 is off)

1. If the button to activate the virtual start/select/dpad (hotkey) conflicts with your game controls, then you can change that in **dpad_activation_button="primary_touch"** in **[OTHER_CONTROL_OPTIONS]**.  A common option is **"primary_click"** instead as that requires actually pressing the thumbstick down rather than just resting your thumb on the thumbstick. This is the button you press and hold to enable the virtual start (default left thumbstick click), select (default left y button), and dpad (default left thumbstick up/down/left/right) buttons.

# Common xr_game_options config file changes

* You might find having the HUD/GUI on your camera annoying. Move it to your secondary hand by changing **xr_main_viewport_location=2** and 
**xr_secondary_viewport_location=2** in **[VIEWPORTS_OPTIONS]**. (xr_xxxxxx_viewport_location=0 is camera, 1 is primary controller, 2 is secondary controller)

* For FPS games, you likely want roomscale enabled and the 3d cursor to help you see where the camera is aiming for things like picking up objects. For that you can have the following (again using Road to Vostok as an example):

`[ROOMSCALE_OPTIONS]`

`use_roomscale=true`

`roomscale_height_adjustment=0.15`

`attempt_to_use_camera_to_set_roomscale_height=true`

`reverse_roomscale_direction=false`

`use_roomscale_3d_cursor=true`

`use_long_range_3d_cursor=true`

`roomscale_3d_cursor_distance_from_camera=2.0`

`roomscale_long_range_3d_cursor_distance_from_camera=20.0`


* If you find you're facing the wrong direction in roomscale (Drift this happens, for example), use the **reverse_roomscale_direction=true** option in **[ROOMSCALE_OPTIONS]**.

* If you want a more physical FPS experience, you can turn arm swing move and jump on in [ROOMSCALE_OPTIONS]:

`use_arm_swing_jump=true`
`use_jog_movement=true`