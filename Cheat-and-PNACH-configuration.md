This page will cover how to enable PCSX2's cheat function and how to add the PNACH codes bundled with the cheat table.

**Ace Combat 5: The Unsung War - General cheat table** requires a cheat to disable part of the camera's code when activating the **Gameplay** freecam script.

Besides this needed cheat, the PNACH file includes other cheats that will modify some gameplay and graphic-related aspects and are entirely optional.

## Enabling the cheat function in PCSX2

By default PCSX2 has the cheats option disabled. To enable it back, go to the emulator menu's bar, click on **SETTINGS** then **EMULATION**. Look for the **SYSTEM SETTINGS** field then click on the **ENABLE CHEATS** checkbox.

## Adding cheats to Ace Combat 5: The Unsung War

PCSX2 will read PNACH files from its **cheats** folder. Unless you have configured PCSX2 to read PNACH files from a custom path this folder can be usually found in the following paths:

>C:\Users\\[your username]\Documents\PCSX2\cheats

or

>[PCSX2 executable path aka "root folder"]\cheats

Copy and paste/move the **39B574F0.txt** file that was bundled with the cheat table to your **cheats** folder and change its extension to **PNACH**.

If there's a file with the same name in the folder already then:

- Open that file in a text editor.

- Create a new line below the present codes by hitting **SPACE**.

- Copy and paste the codes in the provided text file and save the PNACH file.

Run the emulator then right-click on **Ace Combat 5: The Unsung War**'s icon/entry. A context menu will pop-up, select **PROPERTIES** then on the vertical tabs select **CHEATS**.

If you followed the steps correctly you should be seeing my codes there.

pics of code

### Enabling and disabling cheats

Click on the **ENABLE CHEATS** checkbox if the cheats on the list appear "greyed out"/disabled. Under the **NAME** column you'll see a checkbox next to the cheat. Clicking on it will make a tick appear meaning the cheat is enabled.

To disable a cheat, click on the same checkbox to remove the tick then fully stop the game's emulation by going to the emulator's menu bar then selecting **SYSTEM** -> **SHUT DOWN** then start the game again.

## Cheat list

### **GAMEPLAY** script camera codes

Needed for the **GAMEPLAY** script camera in order to enable the freecam during missions. Three unintended side-effects of this cheat when enabled are:

- **You will not be able to skip landing/take-off/refueling sequences.** Trying to skip them will pause the game instead.

- You will able to pause the game after getting shoot down letting you restart or quit the mission. You can also be able to pause the game as soon the mission starts.

- When paused, the right analog stick will still react to your inputs.

### Force maximum LoD for hangar planes

Will force the game to display the high-poly 3D models for all planes while in the hangar when the camera is not focused on them.

**This will cause significant FPS drops as more planes become visible after choosing them for your wingmen!**

### Force maximum LoD for NPC objects during a mission

Will force the game to display the highest level of detail for all entities in the current mission. This will prevent their 3D models from switching to their low-poly versions when the camera is far away from them (avoiding things like "dorito" planes). The cheat will also increase the visibility range of of these entities allowing you see them from far away, especially when the **EXTENDED MODIFICATIONS** script is enabled.

### Force maximum terrain geometry/texture LoD

Will force the highest level of detail available for terrain geometry as well force the highest level of quality of the textures used for it. This will also apply to objects that are separate objects from the terrain and serve as decoration (such as buildings, bridges, etc).

### Misc VFX modifications

Will apply some modifications to the game's particle emitter system. These are:

- How godrays/sunbeams are rendered.
- The position of fire trail that spawns behind an aircraft after getting shoot down.
- The removal of the distortion effect that appears when the Scin/Hrimfaxi's burst missile detonates.
- The movement of the clouds in a stage will be completely stopped.

### Disable screen blur effect

Disables the screen blur effect used in some stages and pre-rendered cutscenes. **Heavily recommended to enable if taking screenshots at very high resolutions!.**

------------------------pics

### Increase display range of the IFF/target box

I recommend to use it along the **EXTENDED MODIFICATIONS** script.

### Always display IFF and distance to target

Not recommended activating it since it cause a lot of visual clutter when there are many targets close to each other.

------------------------pics

### Wingman engagement modifier

The engagement range of your wingmen will be increased letting them engage targets that are even further from your position. Best used with the **WINGMAN ATTACK MODIFIER** script enabled.

### Target highlighting in COCKPIT/HUD view fix

Will fix an issue(?) where holding the **THROTTLE** button and highlight a target at the same time will cause the camera's yaw axis to lock at 45° instead of 180° when using the **COCKPIT** camera view.

### Skip startup splash screens

Will jump to the game's title screen after reading the memory card.