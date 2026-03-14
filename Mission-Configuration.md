This documentation will guide you through the essential steps needed to create missions with CSL efficiently and correctly.

To setup a mission with CSL you need the following prerequisites:
- Faction with prefabs for each planed slot type (for example squad leader or rifleman)
- Base Variant of map without gamemode entities already present (for example `ArmaReforger/worlds/Arland/Arland.ent`)

# Configuration Files

### Gear/Slotlist Config
In the folder `Config/Gear` you find 5 configuration files that need to be adjusted. 
Firstly there are two GearConfigs (`PLAYERFACTIONGearConfig.conf` and `CIVGearConfig.conf`) here you can change the name and icon of your player and gamemaster faction. The values below are read from the other configuration files and should not be changed here.

The slot list configs contain the definition for the available slot types which can be used in the slotting groups (see below).
Each slot has the following properties:
- **Position:** Definition of the slot type
- **Rank:** Rank that people of that slot should have (mostly cosmetic for now)
- **Icon:** Icon that should be shown in the lobby for the slot
- **Prefab:** Character prefab for the slot (can be fully equipped already)
- **Additional gear:** weapons, clothing & misc inventory items. Will replace or be added on top of gear already persistent on the prefab. (Not really heavly tested - expect bugs)
- **Has game master:** Players on those slots automatically get game master rights awarded to them.

In the default config files shipped with CSL are minimal (`CSL_Global_Slot_Config.conf`, `PLAYERFACTIONSlotlistConfig.conf` and `CIVSlotlistConfig.conf`). To make it useable it's necessary to define the character prefabs for the slot types you plan to use.
Note there is a global slot config which needs to be identically modified to the Playerfaction and the civ files *(this may change in the future so it’s only one slot list config)*.

### SlottingGroups Config
In slotting groups, you can define you group template with the positions that should be available. All current implemented positions can be found [here](https://github.com/Dalfi/Coop-Slot-Lobby-Documentation/wiki/Technical-Documentation#csl_eposition).
If additional positions are needed create an issue on this GitHub repository and we will add those.

### Freq Config - CVON
With CVON it is possible to define default radio frequency for groups this is done in the configuration file `CSL_Frequency_Config.conf` this is setup as an example configuration.
If you do not want this feature then you have to remove the link to the config file on the component `CVON_VONGameModeComponent` which can be found on the gamemode entity.

# Mission Configuration File
The Lobby mod includes a template for mission configuration files (`Missions/CSL_BaseMissionConfig.conf`). You can create your own or inherit from the base one.
From the mission configuration CSL reads the mission name and the author fields.

# Mission - World
### Gamemode
Base mission settings are defined on the `CSL_Lobby` gamemode entity. For ease of use a prefab with all necessary child entities can be found in the `Prefabs/Systems` folder.

![CSL_Lobby overview](https://github.com/Dalfi/Coop-Slot-Lobby-Documentation/blob/main/Images/CSL_Lobby.jpg)

On the Gamemode there are the following unique settings available:
- **CSL - General**
  - **Allow Start Without Admin:** Allow Lobby Stages to progress without an admin present
  - **Disable chat:** Disable chat messages except tickets & messages from admins
  - **Use Debriefing:** Should this mission go to Debriefing at the end?
  - **Faction Key:** Faction key for the player faction
  - **Game Master Faction Key:** Faction key for the gamemasters
  - **Mission Descriptors:** Mission descriptors that are visible on the briefing and debriefing menus (will be visible in game phase too in the future).
- **CSL - Gear & Slot Config**
  -  **Player Faction Slots:** List of multiple slotting groups for all player slots
  -  **CIV Slots:** List of multiple slotting groups for all gamemaster slots
  -  **Playerfaction Gear Script:** Should not be changed and point towards the configuration file `PLAYERFACTIONGearConfig.conf`.
  -  **CIVILIAN Gear Script:** Should not be changed and point towards the configuration file `CIVGearConfig.conf`.
- **CSL - Respawn**
  - **Respawn Enabled:** Should players be able to respawn at the group spawn point?
  - **Wave Respawn:** Use a wave respawn system
  - **Time To Respawn:** Time To Respawn in Seconds
- **CSL - Localization**
  - **Localize Positions:** Should slot positions be localized?
  - **Localization Prefix:** Only needs to be defined if the setting "Localize Positions" is enabled. In that case you can provide your own localization data. Go [here](https://github.com/Dalfi/Coop-Slot-Lobby-Documentation/wiki/Technical-Documentation#csl_eposition) for an explanation on how to accomplish this. 
> Note I will never implement localization for the positions directly in CSL.

### Spawn Points
It is necessary to define a spawn point for each group that is configured in the "Player Faction Slots" and "Civ Slots" lists. 
For this you should use the prefabs for spawn points found in the `Prefabs/Systems/SpawnPoints` folder.
In the Component `CSL_SpawnPointComponent` you define the faction and the callsign of the group which spawns here.

![CSL_SpawnPointComponent overview](https://github.com/Dalfi/Coop-Slot-Lobby-Documentation/blob/main/Images/CSL_SpawnpointComponent.jpg)

It’s possible to let multiple groups spawn at the same point, but some code changes are needed to accomplish this.
In this case you need to override the function `CSL_RespawnManager.NormalizeSquadCallSign`. An example of this implementation can be found in the basic test mission.

> If you test your mission and you spawn in the lower left corner of the map then no valid spawn point was found.

### Result
At the end your mission layers should look something like this:
 
![Overview of the world layers of the test mission](https://github.com/Dalfi/Coop-Slot-Lobby-Documentation/blob/main/Images/WorldLayers.jpg)

## Map Markers
TO-DO - system is pending a rework documentation follows afterwards.