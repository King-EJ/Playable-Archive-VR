PLAYABLE ARCHIVE VR - v0.1.8
============================

<img width="1658" height="949" alt="Playable Archive" src="https://github.com/user-attachments/assets/c5d0376e-c8db-430f-8b50-0d01fd31ff70" />



WHAT YOU GET
  - Stereo VR in the game's own look (URP; motion blur / depth of field / lens distortion off - they smear in VR).
  - Head look: the player looks and walks where your head looks. Right stick left / right = snap\smooth turn.
  - The RIGHT HAND (with the flashlight) follows your right controller, and the flashlight beam shines where the
    controller points. Interacting uses what your right controller points at.
  - Reading, inspecting, the computer, cameras and cut-scenes: the game's view, you face where it faces.
  - HUD and menus on a floating screen.

CONTROLS VR controllers
-
  Left stick = walk

  Right stick L / R = turn

  A = A (interact)
 
  X + Y = Start (pause)

  RIGHT TRIGGER = A as well
          (option "Right trigger = A", on by default)

  LEFT STICK CLICK = the game's RT (sprint)
   (option "Left stick click = the game's RT", on by default - what the
                                      right trigger did in the game)

  Left grip + Y = Back

  Both stick clicks = re-centre (hold 1.2 s = VR settings menu)

  Hold Y = short laser on / off (in VR setting you can turn laser line on also default just the dot) 

VR SETTINGS MENU (hold both stick clicks 1.2 s): stick up / down = choose, left / right = change, A = toggle,
B = close. Everything is saved straight away (hand place / turn, flashlight, trigger options, screens...).
Settings file: BepInEx\config\playablearchive.vr.cfg (changes apply live).


Issues
-
* walking is a little janky
* aim in close view is offset but will work 
* picking up box may seems to not work but crouch at foot of bed will make hand\grab icon appears

Disable: to disable Mod rename winhttp.dll to winhttp.dll.bak

[VR Mod Manager](https://github.com/King-EJ/VR-Mod-Manager/releases/tag/VRModManager)

LICENSES
-
Uses Astien's OpenXR bridge. Free, non-commercial.
