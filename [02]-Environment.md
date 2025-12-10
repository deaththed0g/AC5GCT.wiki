## Minimal modifications

If you want to play the game or take screenshots with minimal graphic alterations you can enable these cheats only:

- [AC5GCT] Force maximum LoD for NPC objects during a mission

- [AC5GCT] Force maximum terrain geometry/texture LoD

- [AC5GCT] Disable blur effects

****

## Extended modifications

### Activation

Click on the **Extended modifications** script to enable it. The script can be activated at any moment in the game but it's preferable it is activate _before_ starting a mission, due to some graphic effects that need to be modified before the mission starts. The game and Cheat Engine will freeze and/or stutter for a few seconds while the modifications are being applied.

When activated, the script will apply the following modifications to the current stage to change its look. The following modifications will be made:

- Draw distance

- Stage lightning

- Amount of clouds and sunbeams 

- Foliage rendering distance

### Issues

- Avoid using PCSX2's **Fast Forward/Turbo** function while this script is enabled and the game transitions to the loading screen when entering a mission. Some graphics effects can be only enabled while the game is loading the needed assets.

- Expect FPS drops while the script is active. The game's engine was not designed to have these graphics parameters cranked up.

---

_Some comparison pictures, top image is the game using the default stage environment parameters and bottom one is the game with the extended modifications applied and cheats enabled._

![ac5_04_environment_01](https://github.com/user-attachments/assets/3e2fcfc2-b5e2-4316-9b0b-c926431ff8ad)
![ac5_04_environment_02](https://github.com/user-attachments/assets/9c7d2888-87b2-4b57-ab80-59dcc78e475e)
![ac5_04_environment_03](https://github.com/user-attachments/assets/b9158728-bd26-43c7-91d6-78f4e24582e4)
![ac5_04_environment_04](https://github.com/user-attachments/assets/34949af2-43a1-4e35-91b0-0023c5a560f6)

****

## Particle emitter modifier

### Activation

The script can be activated at any point in the game by clicking on the **Particle emitter modifier** script. The changes will be applied once you are in a mission.

When activated, the following emitters will be modified to increase the amount of particles spawned and/or change their behavior:

  - Missile smoke trails
  
  - Explosions
  
  - Aircraft firetrails after getting shoot down
  
  - Wingtip vortices:
  
    - Affects Player/wingman's aircraft.
	
	- Affects NPC aircraft during cutscenes only.

### Issues

- If there are many missiles launched at the same time, the smoke trail particles can glitch out and generate zig-zag patterns. This can be noticeable if the **NPC attack behavior modifier** and **Wingman attack modifier** scripts are also active.

- Be careful when activating this script. The game was not designed to have too many particles generated at the same time so having many smoke trails and explosions effects rendered can noticeably drop the game's framerate and **even cause emulation crashes**. The chances of slowdowns and game crashes will greatly increase if the **Extended modifications** script is also active. Because the chances of a game crash are tied to the number of particles generated in a scene I recommend to not to use weapons that can destroy multiple targets at once (such as XMAAs or FAEBs) or having this script enabled in some missions such as M24: "White bird (Part II)" where the Arkbird meets its demise engulfed in explosions or M27: "The Unsung War" where the SOLG breaks down into pieces as it falls or when destroying every piece of it, creating multiple explosions.

****