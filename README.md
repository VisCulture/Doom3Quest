# Doom3Quest Teleport Comfort Fork (unofficial)

**This is an unofficial, modified fork of [Doom3Quest](https://github.com/DrBeef/Doom3Quest) by DrBeef and team.** It is not made, supported or endorsed by DrBeef, the Doom3Quest team, id Software, ZeniMax or Bethesda. DOOM is a trademark of id Software. Please don't report bugs in this fork to the original project.

I get bad motion sickness in VR, so I made this fork to add comfort options: teleport movement, snap turning and no forced camera motion. This fork is for people like me that get motion sickness in planes, when playing FPS shooters and in any game with free movement. We will never get VR legs, so comfort options are required.

Modified in 2026 by VisCulture. Changes:

- **Teleport movement** on the off-hand stick: push forward to aim, release to teleport, pull back to cancel. Pulling back while not aiming steps you backwards. Landing works on stairs, and the beam won't go through gaps or slip under open-backed stairs.
- **Ladder teleport:** aim at a ladder to fade to black and arrive at the top (or the bottom, if you aim from above).
- **Comfort fixes:** no view tilt or sinking when you die, no camera dip on landing, no double vision when hit. The menu recentres once the headset is tracked.
- **Controls:** the teleport stick dodges left/right. On the weapon hand, tap grip to reload and hold grip for the weapon wheel (spin the turning stick to scroll). Y switches to the next weapon. The off-hand trigger toggles the flashlight, so that I don't wear out my controller stick.
- **Settings:** Teleport On/Off, a Weapon Sight choice (including Off), and a Help page listing every control. Controls are also listed in the Tips panel on the main/pause menu.

Tested on Quest 3 with the bundled Doom 3 demo.

Like the original, this fork includes **no Doom 3 game data**. You need your own copy of the original (non-BFG) Doom 3.

**License:** GPLv3, like the original project, with id Software's additional terms for the Doom 3 source code (see [COPYING.txt](COPYING.txt)). The source for every release is in this repository; each APK release is tagged with the commit it was built from.

If this fork helps you, you can star this repo so more people can see it, or if you're rich, feel free to [buy me a coffee on Ko-fi](https://ko-fi.com/sherwinc). It's completely optional and only supports my work on this fork, not the original project.

---

*Below is the original Doom3Quest README by DrBeef, unchanged. In it, "I" and "my" refer to DrBeef, not to the author of this fork.*

![Doom3Quest Banner](https://github.com/DrBeef/Doom3Quest/blob/master/app/src/main/assets/firelogo.jpg)
===

Doom 3 Quest is based on the excellent port from Emile Belanger (https://github.com/emileb), with multithreaded front end and backend renderering, with an updated renderer to OpenGL ES 3.0 to take advantage of MultiView to dramatically improve VR rendering performance, and many VR specific enhancements (see below).

Originally forked from: https://github.com/emileb/d3es-multithread

This port includes many of the fantastic features from the **Doom 3 BFG Fully Possessed Mod**: https://github.com/KozGit/DOOM-3-BFG-VR
After we had ported the original Doom 3 to the Quest, we realised that a lot of the really cool features in the PCVR port could be brought across that would add a lot of value. Things like the inverse kinematics (arms and body movements), immersive cinematics, weapons and body models, touchscreen UI in the game and the PDA.  So a lot of effort was put into bringing them across to Doom3Quest, so we didn't have to write them from scratch, but they took a lot of effort to bring over. So many thanke to the Fully Possessed team for their extremely hard work in creating a lot of the features in the first place.

This is built solely for the Oculus Quest 1 and 2 VR HMDs and will **not** run on any other device.

The easiest way to install this on your Quest is using SideQuest, a Desktop app designed to simplify sideloading apps and games on the Oculus Quest and Oculus Quest 2.
Download SideQuest here:
https://github.com/the-expanse/SideQuest/releases



IMPORTANT NOTE
--------------

This is just an engine port; the apk does not contain any of the of Doom 3 assets. If you wish to play the full game you must purchase it yourself, steam is most straightforward:  https://store.steampowered.com/app/9050/DOOM_3/

**THIS PORT WILL NOT RUN WITH THE BFG EDITION, ONLY THE ORIGINAL DOOM 3 PK4 FILES WILL WORK**


INSTALLATION AND SETUP
----------------------

Please see the official Doom 3 Quest website for full details: https://www.doom3quest.com/


CREDITS
-------

I would like to thank the following teams and individual for making this possible:

* **Emile Belanger / emileb** - For once again providing the android port upon which this is based. See his other Android ports here
* **Baggyg** - My long-time VR friend whose roles in this have been varied and all helpful. His main responsibility this port was bringing over VR weapons and features from Fully Possessed as well some BFG core code enhancements. Also the creator of excellent websites/artwork/assets for this mod.
* **VR_Bummser** - PR person extraordinaire, video creation, play tester and all round helpful and good guy. Hoping I can buy him a beer in person one day!
* **The Fully Possessed Team (Samson / KozGit)** - This mod includes features (too many to mention but main ones include Reverse IK, Physical Menu Interaction and Immersive Cinematics), assets (VR weapons and hands) and has functionality that were inspired by the PCVR Fully Possessed Mod. That project is still active and has exciting things around the corner. If you want to play Doom 3 BFG on PC (rather than Doom 3 on Quest natively) this is a highly recommended experience.
* **The SideQuest team** - For making it easy for people to install this
