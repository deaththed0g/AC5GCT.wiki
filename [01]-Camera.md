## Hangar

### Activation

While inside a hangar activate the camera by clicking on the **Hangar** script under the **[CAMERA]** section. Both the game and Cheat Engine (CE) will freeze for a few seconds. If the script activation was successful, the HUD covering the screen will disappear and the camera will stop moving. If you activated the script while using the **DISPLAY** mode enabled the HUD will also disappear then be able to move the camera.

If you are in the ISAF's hangar and started a new playthrough (no save game loaded, meaning you'll begin from the beginning without being able to select an aircraft) you can enable the script while you are being briefed on the operation.

On activation, the script will create the following entries on CE's GUI under the **[CAMERA] HANGAR FREECAM** header:

```
+ [CAMERA] HANGAR FREECAM
┃
┣ - + Current camera coordinates
┃   ┃
┃   ┣ X coordinate
┃   ┣ Z coordinate
┃   ┣ Y coordinate
┃   ┣ Pitch
┃   ┣ Yaw
┃   ┗ Roll
┃
┗ - + Current hangar parameters
	┃
	┣ Player aircraft position
	┣ Wingmen aircraft position
	┣ Aircraft reflection flag
	┃
	┗ - + Aircraft orientation
		┃
		┣ Player
		┣ Edge
		┣ Chopper/Swordsman
		┗ Archer/Heartbreak One
```

### How to use

**Controls**

|**KEY**|**ACTION [*]**
|-|---------------
|W| Move camera forwards
|S| Move camera backwards
|A| Move camera to the left
|D| Move camera to the right
|Q| Move camera down
|E| Move camera up

|**KEY**|**ACTION**
|-|---------------
|NUMPAD 5| Camera pitch up
|NUMPAD 2| Camera pitch down
|NUMPAD 1| Camera yaw left
|NUMPAD 3| Camera yaw right
|NUMPAD 4| Camera roll left
|NUMPAD 6| Camera roll right

|**KEY**|**ACTION**
|-|---------------
|NUMPAD 7| Reset camera position
|NUMPAD 9| Reset camera axis
|NUMPAD +| Increase camera movement speed
|NUMPAD -| Decrease camera movement speed
|SPACEBAR| Reset camera position, axis and object placement

[*] The directional movement keys will not follow the orientation of the camera.

### Current camera coordinates

Displays the current X/Z/Y coordinates and pitch/yaw/roll values of the camera. These values will be updated when moving the camera around but you can also double-click on them to modify them.

### Current hangar parameters

#### Player aircraft position

The position of your aircraft in the hangar. Unfortunately, movement is limited to a single axis (left/right movement). Your position also acts as an anchor point for the position of your wingman. Assuming the yaw axis rotation value of the camera is equal to 0, positive values will move the aircraft to the right while negative ones will move it to the left instead.

#### Wingmen aircraft position

The position of your aircraft in the hangar. Movement is also limited to a single axis and **their position is relative to yours.** Assuming the yaw axis rotation value of the camera is equal to 0, positive values will move the aircraft to the right while negative ones will move it to the left instead.

#### Aircraft reflection flag

If enabled the game will display a duplicate of the aircraft below its position and under the hangar's ground simulating said effect.

|**VALUE**|**EFFECT**
|-|---------------
|0| Reflection disabled
|1| Reflection enabled

**Notes:**

- Can cause severe FPS drops if there are multiple aircraft in the hangar. The drops will worsen if the **[AC5GCT] Force maximum LoD for hangar planes** cheat is also active.

#### Aircraft orientation

Editing this value will rotate the aircraft on its yaw axis. Positive values will rotate the aircraft to the left while negative ones will rotate it to the right instead.

****

## Gameplay

### Activation

While in a mission click on the **Gameplay** script under the **[CAMERA]** section to activate the free camera mode. The game and CE will pause for a few moments. If the activation was successful the HUD elements will be made invisible and you will be able to move the camera around.

On activation, the script will create the following entries on CE's GUI under the **[CAMERA] GAMEPLAY FREECAM** header. The script controls and memory records created will depend of the camera view selected at the moment of activation.

```
+ [CAMERA] GAMEPLAY FREECAM
┃
┃
┗ - + Current camera coordinates
    ┃
    ┣ X Coordinate
    ┣ Y Coordinate
    ┣ Z Coordinate
    ┣ X Coordinate (anchor) //(if using third-person view)
    ┣ Y Coordinate (anchor) //(if using third-person view)
    ┣ Z Coordinate (anchor) //(if using third-person view)
    ┣ Pitch
    ┣ Yaw
    ┗ Roll
```

### How to use

**Controls**

|**KEY**|**ACTION**
|-|---------------
|W| Move camera forwards
|S| Move camera backwards
|A| Move camera to the left
|D| Move camera to the right
|Q| Move camera down
|E| Move camera up

|**KEY**|**ACTION**
|-|---------------
|I| Move camera (anchor) forwards
|K| Move camera (anchor) backwards
|J| Move camera (anchor) to the left
|L| Move camera (anchor) to the right
|U| Move camera (anchor) down
|O| Move camera (anchor) up

|**KEY**|**ACTION**
|-|---------------
|NUMPAD 5| Camera pitch up
|NUMPAD 2| Camera pitch down
|NUMPAD 1| Camera yaw left
|NUMPAD 3| Camera yaw right
|NUMPAD 4| Camera roll left
|NUMPAD 6| Camera roll right

|**KEY**|**ACTION**
|-|---------------
|NUMPAD 7| Reset camera position
|NUMPAD 8| Reset camera axis
|NUMPAD 9| Reset object placement
|NUMPAD +| Increase camera movement speed
|NUMPAD -| Decrease camera movement speed
|SPACEBAR| Reset camera position and axis.

### Current camera coordinates

Displays the current position of the camera. The entries labeled with **(anchor)** will only appear if the script was activated while using the third-person camera view only. These values will be updated when moving the camera around but you can also double-click on them to modify them.

### "Entity viewer" mode

Activating the script while using the HUD camera view will enable a "entity viewer". In this mode the camera will be placed at 3/4 top view of an entity by default and you will be able to move the camera around the object.

### How to use

**Controls**

|**KEY**|**ACTION [1]**
|-|---------------
|W| Move camera forwards
|S| Move camera backwards
|A| Move camera to the left
|D| Move camera to the right
|Q| Move camera down
|E| Move camera up

[1] The directional movement keys will not follow the orientation of the camera.

|**KEY**|**ACTION [2][3]**
|-|---------------
|I| Move camera (anchor) forwards
|K| Move camera (anchor) backwards
|J| Move camera (anchor) to the left
|L| Move camera (anchor) to the right
|U| Move camera (anchor) down
|O| Move camera (anchor) up

[2] The entries labeled with the **(anchor)** tag will move the point of origin of the camera.

[3] Only available when activating the script while using the third-person camera view.

|**KEY**|**ACTION**
|-|---------------
|NUMPAD 5| Camera pitch up
|NUMPAD 2| Camera pitch down
|NUMPAD 1| Camera yaw left
|NUMPAD 3| Camera yaw right
|NUMPAD 4| Camera roll left
|NUMPAD 6| Camera roll right

|**KEY**|**ACTION**
|-|---------------
|NUMPAD 7| Reset camera position
|NUMPAD 8| Reset camera axis
|NUMPAD 9| Reset object placement
|NUMPAD +| Increase camera movement speed
|NUMPAD -| Decrease camera movement speed
|SPACEBAR| Reset camera position and axis
|NUMBER KEY 1| Switch focus on previous entity [4]
|NUMBER KEY 2| Switch focus on next entity [4]

[4] Only available when activating the script while using HUD camera view.

### Notes

- This script can be also activated while the game is paused.

- You'll need to press the **START** button twice to pause the game again after disabling the script. This needs to be done only once and after every time the script is disabled.

- When using the third-person camera view, moving the camera way too close to your aircraft will cause it to deform. To fix this glitch just reset the camera's position or move it away from your aircraft.

- Moving the camera while holding the **Decrease camera movement speed** key down until the speed value is at its minimum will invert the movement direction. Just release that key to restore the original movement direction again.

- When using the "entity viewer" mode, cycling between entities will sometimes make the camera focus into "empty space" or be placed under the ground. If this is the case, keep holding the number keys 1/2 to skip them.

  The reason for this is that you are looking at entities that are not yet activated and waiting to spawn if some conditions are met or are entities used as either object spawners or as "sensors" and do not have a 3D model assigned. These also can be leftovers from entities from previous missions whose coordinates linger in PS2's RAM memory until they are flushed to make space for new data allocation.

- Due to the size of some entities the camera might clip inside them. Zoom the camera out to get a better view.

****

## Adjust third-person camera distance

Lets you adjust the distance between the camera and your aircraft.

### Activation

While in a mission, click on the **Adjust third-person camera distance** script to activate it.

### How to use

|**KEY**|**ACTION**
|-|---------------
|NUMPAD +| Increase camera distance
|NUMPAD -| Reduce camera distance
|NUMPAD 0| Reset camera position

### Notes

- The default camera position value will be also the minimum distance adjustable possible.

- The script will keep working even if you switch to COCKPIT/HUD camera view. This doesn't mean that the position of the camera in these views will be changed but once you switch to the third-person view one the camera's position will be adjusted with the updated value.

****

## Adjust camera distortion

Lets you adjust the geometric perspective of the camera creating a pincushion/barrel distortion effect.

### Activation

This script requires the **Gameplay** script to be active before using. Once it's active just click on this one to enable it.

### How to use

|**KEY**|**ACTION**
|-|---------------
|UP ARROW KEY| Increase "pincushion" distortion
|DOWN ARROWN KEY| Increase "barrel" distortion
|LEFT ARROW KEY| Reset camera distortion

### Notes

- **This function is very unstable and can potentially lead to game and emulator crashes!.** When distorting the camera towards a "pincushion" effect the performance will drop as more objects are rendered in the scene to the point of making the game/emulator crash. The chances of game crashes is further increased by scripts like the **Extended modifications** and **Particle emitter modifier** ones are active, as well if LoD-increasing cheats in the PNACH file provided are also active.

  While the script will limit the distortion amount that can be applied to prevent this issue, it's also recommended to use the environment and particle emitter modifier scripts with precaution and make sure the scene is not filled with too many objects.

- The dynamic shadow cast on the plane will be removed when using the "entity viewer" mode. The reason for this is that the shadow will graphically glitch when adjusting the camera's geometric perspective. It will be restored as soon this script or the **Gameplay** one are disabled.

- This script will be automatically disabled if the **GAMEPLAY** one is also disabled.

----