## Free movement mode

### Activation

While on a mission click on the **Free movement mode** script. Your aircraft will stop in its current position and you will be able to move it around.

|**BUTTON**|**ACTION**
|-|---------------
TRIANGLE | Move up 
CROSS | Move down 
CIRCLE | Move right 
SQUARE | Move left 
R1 | Move forwards 
L1 | Move backwards 
L2 | Yaw left 
R2 | Yaw right 
L-STICK UP | Pitch up 
L-STICK DOWN | Pitch down 
L-STICK LEFT | Roll left 
L-STICK RIGHT | Roll right 
D-PAD LEFT | Rotate 45° left 
D-PAD RIGHT | Rotate 45° right 
D-PAD UP | Set rotation to 0° 
D-PAD DOWN | Set rotation to -45° 

### Notes

- While on this mode, the HUD will stop updating and will display the last values before the script was activated and until deactivation. The radar however will keep movement track of the objects around the spot where you activated the script.

- _You are not fully invincible._ Some special attacks (such as the Scin/Hrimfaxi's burst missile) can still damage you. If you have special cheats that give your aircraft full immunity, use them!

- You can still run out of time or fail the mission due to exiting the engagement area.

- The free movement mode seems to be a remnant of a debug/developer toolset. The fact that the movement actions already mapped to the DualShock 2's buttons gives this speculation more credence.

****

## Edit player/wingman weapon parameters

### Activation

While on a mission or flying in **FREE FLIGHT** mode click on the **Edit player/wingman weapon parameters** script. On successful activation the **[MISC] WEAPON AND ATTACK SETTINGS** entry will created under the separator entry and you'll be asked to restart the mission after changes are made. If the wingmen are present then separate entries for them will be also created.

```
+ [MISC] WEAPON AND ATTACK SETTINGS
┃
┗ - + Player //(same entries will created for your wingmen if also present)
    ┃
    ┣ - + Ammo and SpW parameters
    ┃   ┃
    ┃   ┣ GUN ammo starting amount
    ┃   ┣ Standard missile ammo starting amount
    ┃   ┣ SpW ammo starting amount
	┃	┗ SpW slot ID
    ┃
    ┣ - + GUN parameters
    ┃   ┃
    ┃   ┣ Pipper range visibility
    ┃   ┣ Bullet travel distance
    ┃   ┣ Attack interval (affects wingman only)
    ┃   ┣ Fire rate
    ┃   ┣ Attack duration (affects wingman only)
    ┃   ┣ Fire dispersion
    ┃   ┗ Damage
    ┃
    ┗ - + Missile parameters
        ┃
        ┣ Lock-on range
        ┣ Missile travel distance
        ┣ Launch delay (affects wingman only)
        ┣ Launch rate 1 (affects wingman only)
        ┣ Launch rate 2
        ┣ Accuracy
        ┗ Damage
```

### Ammo and SpW parameters

#### GUN ammo starting amount
The amount of gun rounds you (and your wingmen) start the mission with.

#### Standard missile ammo starting amount
The amount of missiles you (and your wingmen) start the mission with.

#### SpW ammo starting amount
The amount of SpW ammo you (and your wingmen) start the mission with.

### SpW slot ID
Displays the numeric ID of the SpW assigned to your current (and the wingmen's) aircraft.

### GUN parameters

#### Pipper range visibility
At which distance should the gun's pipper become visible when targeting an enemy.

#### Bullet travel distance
How far will bullets fly.

#### Attack interval (affects wingman only)
If the wingman is after an enemy, he should fire at it every N seconds.

#### Fire rate
Amount of bullets released per fire.

#### Attack duration (affects wingman only)
For how long will the wingman fire towards an enemy.

#### Fire dispersion
Controls the GUN's dispersion when firing.

#### Damage per bullet

How much damage will every single round fired do.

### Missile parameters

#### Lock-on range
Displays the distance range required to get a lock-on on a target.

#### Missile travel distance
How far the missile will fly when launched.

#### Launch delay (affects wingman only)
This parameter will set the wait in seconds between locking on the enemy and launching the missile.

#### Launch rate 1 (affects wingman only)
Unknown. Seems to be related to the wignman's launch rate.

#### Launch rate 2
How many seconds will the cooldown last after launching a missile.

#### Accuracy
Affects the tracking capabilities of a standard missile.

#### Damage
How much damage will a single missile do.

### How to use

- **Setting attack parameters**

  - For GUN settings:

    - Increase the **Pipper HUD visibility** and the **Bullet travel distance** and make sure both settings share the same value. The higher the value the farther the bullets will travel. See the **NOTES** section abut a potential firing lock that might happen.
  
    - Set the GUN fire rate to (or slightly close to) 0 to fire multiple rounds in a single button press. See the **NOTES** section abut a potential firing lock that might happen.
  
    - Set **Fire dispersion** to 0 to make the GUN fire in a "straight line".
  
    - Set **Damage per bullet** to 255 to insta-kill any target.

  - For MISSILE settings:

    - Increase both **Lock-on range** and **Missile travel distance** and make sure both settings share the same value. See the **NOTES** section abut a potential firing lock that might happen.
  
    - Set **Launch rate 2** value to 0 for insta-launch. See the **NOTES** section abut a potential firing lock that might happen.
  
    - Set **Accuracy** to 255 or higher so the missiles launched will always hit on the target. Ironically, very high values can make the missile miss the target.

    - Set **Damage** to 255 to insta-kill any target.

- **Ammo parameters**

You can change the amount of ammo you start with for each mission restart. These ammo parameters have limits:

  - GUN ammo : up to 65535

  - Standard missile ammo: up to 255

  - SpW ammo: up to 255

Your wingman will have infinite GUN and standard missile ammo, however they can still run out of SpWs.

- **Use any Special Weapon regardless of aircraft**

By changing the values in the **SpW slot ID** entry you can change your (or the wingmen's) aircraft's SpW.

- **SpW ID list:**

|**ID**|**Special Weapon**
|--|---------------
| 1|UGB
| 2|UGBL
| 3|GPB
| 4|SFFS
| 5|FAEB
| 6|BDSP
| 7|NPB
| 8|RCL
| 9|SOD
|10|LASM
|11|LAGM
|12|XAGM
|13|XLAA
|14|XMAA
|15|SAAM
|16|QAAM
|17|ECMP
|18|NTRL
|19|RCAM [*]
|20|TLS [*]

[*] See [Notes] section.

Once you have done your changes, restart the mission so they can take effect.

### Notes

- Changing the **SpW slot ID** value to one that is out of range will cause the game to create graphics glitches when attempting to launch/drop the SpW. **Some of these glitches can cause game crashes!.**

- If there are way too many rounds fired or missiles launched the game will prevent the Player (or NPCs) from firing until the released rounds/missiles are unloaded from the game's memory. This might be a measure to prevent a memory overflow which might lead to a game crash.

- If you are trying to do some funny stuff like making the A-10 fire four TLS at the same time because it has four hardpoints for its SpWs then unfortunately you won't be able to so due to the way the SpWs and the action of firing them are programmed.

- [*] **The wingman won't use those SpWs if set to.** They'll just launch standard missiles instead. The reason for this is still unknown.

- Changing the SpW of your aircraft will cause its 3D model to become a "red square" to appear in its place when firing/launching.

****

## Wingman attack behavior modifier

Your wingmen will have their attack stats increased so they can fire more often. Coupled with the **[AC5GCT] Wingman engagement modifier** cheat they will be even able to target enemies that are far from your position.

This script will also and increase their minimum flight altitude limit to avoid the "low-pass" flying behavior, where some wingmen will break off formation and fly near the ground level while doing nothing, even if there are enemies near them. The reason for this is still unknown.
An example of such behavior is Edge flying at very low altitude around the center of the map in the first phase of M20: "Ancient Walls" mission.

### Activation

At any point in the game click on the **Wingman attack behavior modifier** script. While active it will check if you are in a mission and if true, then it will apply the modifications.

The game and Cheat Engine will freeze and/or stutter for a few seconds while the modifications are being applied.

### Notes

- Their behavior is still bound to the original programming so they will launch one missile towards their target then move to the next one until all targets are destroyed and suddenly stop attacking if there are few enemies remaining or some event gets triggered, in which they'll pause their engagement but will be resumed it as soon said event is over.

- Increased fire rate means that they will become overpowered to the point that will be able can destroy "boss" units (such as the Scin/Hrim-faxi submarines) in seconds.

****

## NPC attack behavior modifier

Both allied and enemy NPCs will have their attack stats increased so they can engage enemy units more often (if they are programmed to attack in the first place, as some of them are not).

### Activation

At any point in the game click on the **NPC attack behavior modifier** script. While active it will check if you are in a mission and if true, then it will apply the modifications.

The game and Cheat Engine will freeze and/or stutter for a few seconds while the modifications are being applied.

## Select mission

Lets you/play enter any stage/mission.

### Activation

Click on the **Select mission** script. It can be activated at any point in the game but it will only take effect once you enter a mission. When activated, a memory record will be created and attached to the script named **Type the mission's ID**. Click on the numeric value to change it to the value of your choice then enter the mission in the mode of your choice (**CAMPAIGN/FREE FLIGHT**)

Here's the stage/mission list and their IDs:

|ID|MISSION
|-|-
|1|M01: Shorebirds
|2|M02: Open War
|3|M03: Narrow Margin
|4|M04: First Flight
|5|M05: Rendezvous
|6|M06: White Bird (Part I)
|7|M07: Front Line
|8|M08: Handful of Hope
|9|M09: Lit Fuse
|10|M09: take-off sequence
|11|M10: Blind Spot
|12|M11A: Chain Reaction
|13|M11B: Reprisal
|14|M12A: Powder Keg
|15|M12B: Four Horsemen
|16|M13: Demons of Razgriz
|17|M13: aerial refueling sequence
|18|M14: Ice Cage
|19|M15: White Noise
|20|M16A: Desert Arrow
|21|M16A: Desert Arrow (carrier landing version) [1]
|22|M16B: Desert Lightning
|23|M16B: Desert Lightning (carrier landing version) [2]
|24|M16: landing stage
|25|M16: landing stage for carrier-based aircraft [3]
|26|M17: Journey Home
|27|M18: Fortress
|28|M18+: 8492
|29|M18: aerial refueling sequence
|30|M19: Final Option
|31|M20: Ancient Walls
|32|M20: take-off sequence
|33|M20: landing sequence
|34|M21: Solitaire
|35|M21: take-off and landing sequence
|36|M22: Closure
|37|M23: Ghosts of Razgriz
|38|M24: White bird (Part II)
|39|M25: Heartbreak One
|40|M26: Sea of Chaos
|41|M26: take-off sequence
|42|M27: ACES
|43|M27+: The Unsung War
|44|M27: take-off sequence
|45|M27+: take-off sequence
|46|Cutscene: #26/"ACES #2" (take-off sequence)
|47|Cutscene: #04/"Narrow Margin"
|48|Cutscene: #07/"White Bird (Part I) #1"
|49|Cutscene: #18/"8492" (take-off)
|50|Cutscene: #12/"Demons of Razgriz #1"
|51|Cutscene: #18/"8492"
|52|Cutscene: #17/"Fortress #2"
|53|Cutscene: #26/"ACES #2"
|54|Cutscene: #28/"The Unsung War"
|55|Operation Katina M01-A ("Escort")
|56|Operation Katina M02-A ("Stonehenge Offensive")
|57|Operation Katina M03-A ("Blockade")
|58|Operation Katina M03-B ("Lifeline")
|59|Operation Katina M04-A
|60|Operation Katina M04-B
|61|Operation Katina M05-A ("ISAF AFB")
|62|Operation Katina M05-B
|63|Operation Katina M06-A ("The Northern Eye")
|64|Operation Katina M06-B
|65|Operation Katina M06-C ("Imminent Threat")
|66|Operation Katina M06-D ("Sitting Duck")
|67|Operation Katina M07-A
|68|Operation Katina M07-B
|69|Operation Katina M07-C
|70|Operation Katina M07-D
|71 to 85|Tutorial levels [4]
|86|M10: Blind Spot (Holiday 2004 Demo Disc) [5]
|87 to 90|Unaccessible stages [6]
|91|M19: Final Option (unused) [7]

### Notes

- **You will not be able to enter 'Operation Katina' missions with your wingmen!.** These missions were designed to be played solo.

- The **Type the mission's ID** value will default to 1 if you select an inaccessible stage or put an out-of-range value.

- Operation Katina missions, pre-rendered cutscenes and take-off/landing sequences will send you to the result screen after being completed.

- [1]/[2]/[3] This mission is unused and was only created for [marketing/promotional purposes](https://x.com/BelkanLoyalist/status/2002985051651535265).

- [4] Tutorial stages can't be entered in FREE FLIGHT mode. Looking for a solution at the moment.

- [5] This demo version of "BLIND SPOT" can't be completed due missing clear/failure condition triggers.

- [6] These missions can't be entered due to incorrect and/or missing mission logic data so they will be skipped if selected. Whatever they are they seem to take place on Kirwin Island AFB.

- [7] Seems to be a test stage for some unused AWACS Thunderhead's voice lines, more specifically announcing the name of the aircraft you shot down.

## Aircraft/COLOR randomizer

### Activation

Click on the **Aircraft/COLOR randomizer** script to activate it, at any point in the game. The randomization process will take place before a mission starts.

As long the script is active it will assign you a different aircraft and livery every time you enter the game's main campaign, Operation Katina, Tutorial or FREE FLIGHT modes. The script will also prevent assigning the same aircraft twice in a row, so you'll get one unique aircraft until you have flown with all available in the game (this will also include aircraft that you haven't unlocked yet).

The script will also affect missions where you are forced to fly with a specific plane (i.e. "Final Option", "8492"), as well your wingmen's plane selection.

----