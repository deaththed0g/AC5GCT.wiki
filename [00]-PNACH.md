## Cheat list

### **GAMEPLAY** script camera codes

Needed for the **GAMEPLAY** script camera in order to enable the freecam during missions. Three unintended side-effects of this cheat when enabled are:

- **You will not be able to skip landing/take-off/refueling sequences.** Trying to skip them will pause the game instead.

- You will able to pause the game after getting shoot down letting you restart or quit the mission. You will also be able to pause the game as soon the mission starts.

- When the game is paused, the right analog stick will still react to your inputs and move the camera around accordingly.

### Force maximum LoD for hangar planes

Will force the game to display the high-poly 3D models for all planes while in the hangar when the camera is not focused on them.

**This will cause significant FPS drops as more planes become visible after choosing them for your wingmen!**

### Force maximum LoD for NPC objects during a mission

Will force the game to display the highest level of detail for all entities in the current mission. This will prevent their 3D models from switching to their low-poly versions when the camera is far away from them (avoiding things like "dorito" planes). The cheat will also increase the visibility range of of these entities allowing you see them from far away, especially when the **EXTENDED MODIFICATIONS** script is enabled.

**This cheat can potentially cause FPS drops.**

### Force maximum terrain geometry/texture LoD

Will force the highest level of detail available for terrain geometry as well force the highest level of quality of the textures used for it. This will also apply to objects that are separate objects from the terrain and serve as decoration (such as buildings, bridges, etc).

**This cheat can potentially cause FPS drops.**

### Misc VFX modifications

Will apply some modifications to the game's particle emitter system. These cheats are meant to be used with the **Extended modifications** and **Particle emitter modifier** scripts as well when taking screenshot while using internal resolutions higher than the game's default one.

The following changes will be made:

- How godrays/sunbeams are rendered.
- The position of fire trail that spawns behind an aircraft after getting shoot down.
- The removal of the distortion effect that appears when the Scin/Hrimfaxi's burst missile detonates.
- The movement of the clouds in a stage will be completely stopped.
----

![ac5_02_pnach_04](https://github.com/user-attachments/assets/a30988d1-f6ad-4ce7-838a-27bdfbbba73e)

_If the cheat is enabled the godrays will be still visible instead of fading out when facing the Sun. Their brightness will also slightly increase._

![ac5_02_pnach_05](https://github.com/user-attachments/assets/dcb9eba9-899e-41d6-8380-01b3f61f3898)

_The origin point of the fire trail particle emitter will be changed giving the aircraft the effect of being engulfed in flames after getting shoot down._

![ac5_02_pnach_06](https://github.com/user-attachments/assets/dec41e75-2cf6-41ad-9043-b9ddf6c555f0)

_The flashbang-like effect created when the burst missile detonates will also create a halo that causes anything around it to get distorted. This doesn't look very good when the internal resolution is increased so the cheat will remove it._

----

### Disable screen blur effect

Disables the screen blur effect used in some stages and pre-rendered cutscenes. **Heavily recommended to enable if taking screenshots at very high resolutions!.**

If you are using older versions of PCSX2 (before the 2.0 update), it is recommended that is cheat is enabled as they have inaccuracies emulating the blur effect.

### Increase display range of the IFF/target box

I recommend to use it along the **EXTENDED MODIFICATIONS** script.

### Always display IFF and distance to target

Can cause a lot of visual clutter if there are many targets close to each other.

----

![ac5_02_pnach_08](https://github.com/user-attachments/assets/653e999d-f75b-4b41-9db7-b7b4266eb0c4)

_The screenshot above was taken using the "Extended modifications" script and the "Increase display range of the IFF/target box" cheat enabled._

----

### Wingman engagement modifier

The engagement range of your wingmen will be increased letting them target enemies that are even further from your position when using the **ATTACK** and **DISPERSE** commands, while their "threat detection" range will be also increased when using the **COVER** command. Best used with the **WINGMAN ATTACK BEHAVIOR MODIFIER** script enabled.

### Target highlighting in COCKPIT/HUD view fix

Will fix an issue(?) where holding the **THROTTLE** button and highlighting a target at the same time will cause the camera's yaw axis rotation to lock at 45° instead of 180° when using the **COCKPIT** camera view. Has no effect on other camera view types.

### Skip startup splash screens

The game will skip to the game's title screen after accessing the memory card.

----