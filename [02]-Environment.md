## Minimal modifications

If you don't want to modify the environment settings of a stage beyond some basic settings you can enable the following cheats from the PNACH file provided:

- [AC5GCT] Force maximum LoD for NPC objects during a mission

- [AC5GCT] Force maximum terrain geometry/texture LoD

- [AC5GCT] Disable blur effects

This is ideal if you want to take screenshots at very high resolutions without many graphic changes.

****

## Extended modifications

### Activation

Click on the **Extended modifications** script to enable it. The script can be activated at any moment in the game but it's preferable it is activate _before_ starting a mission, due to some environment parameters that need to be modified before the game loads and renders a stage.

When activated, the script will apply the following modifications to the current stage to change its look. The following modifications will be made:

- Draw distance

- Stage lightning

- Amount of clouds

- Foliage rendering distance

### Issues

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

- Be careful when activating this script. The game was not designed to have too many particles spawning at the same time so having many smoke trails and explosions effects rendered can noticeably drop the game's framerate and **even cause emulation crashes**. The chances of slowdowns and game crashes will greatly increase if the **Extended modifications** script is also active. Some case where game crashes are highly likely to happen:

  - Shooting multiple air targets down/destroying multiple ground targets with multi-lock/large area-of-damage SpWs: 
   
    A potential game crash situation is during the second phase of M27: "The Unsung War". The SOLG will fall towards Oured generating particles that make up the explosion (including the debris) effect as it breaks down into pieces. If you decide to shoot multiple pieces of the SOLG at the same time the number of explosions (and by extension, particles) that will be generated will be so high that it will slow down the game to a crawl then lead to a game crash.

****