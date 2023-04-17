# Introduction

The `World.json` file in the root contains information about the world and also about all entities that are potentially global and not related to an individual single zone. It is recommendable to use a JSON-supported editor like Visual Studio Code, that can do validation and also formatting easily.

Examples from existing worlds:
* [The Pyramid](https://github.com/WetzoldStudios/traVRsal-worlds/blob/master/Pyramid/World.json)
* [The Gallery](https://github.com/WetzoldStudios/traVRsal-worlds/blob/master/Gallery/World.json)
* [A.I. Take-Over](https://github.com/WetzoldStudios/traVRsal-worlds/blob/master/TrainingGround/World.json)
* [and more...](https://github.com/WetzoldStudios/traVRsal-worlds)

The creators of a world are listed in the world details. The initial world creator will always be listed. Additional owners can be specified (request through Discord as there is no UI yet).

# Sections

There are many sections that can be used. Non are mandatory though.

## Basic Information

* `name` (string): short concise name for the world, should not be longer than 20 characters, if missing, world key will be used
* `version` (string): automatically created field (starting with 0.0.1), third digit will be increased automatically with each packaging. Version can be set manually to create new baseline for automatic increase.
* `category` (string): default "Experience"
* `shortDescription` (string): description shown on top of the cover image under the name, should not be longer than 45 characters.
* `longDescription` (string): longer description that is shown in the world details view (defaults to `shortDescription` if not supplied)
* `prePurchaseLongDescription` (string): shown if world is not purchased yet, fallback like above
* `coverImage` (string): name of an image file inside the `Images` folder (e.g. Cover.png), 600 by 920 pixels or compatible aspect ratio, no text as that would cause unreadable overlays. If missing, default cover image will be used.
* `trailer` (string): URL of a trailer to open in the system browser
* `hasDemo` (bool): flag if world can be tested before purchasing, will stop at transition marked as `DemoEnd`
* `sku` (string): sku of purchase required to play this world

## Unlocking

* `unlockMethod` (enum): None (default), ButtonCombination
* `unlockCombination` (string): buttons to press for unlocking (e.g. "x,x,leftgrip,righttrigger")
* `lockedName` (string): world name to use if locked
* `lockedShortDescription` (string): short description to use if locked
* `lockedLongDescription` (string): text to show in the dialog that comes up when selecting the world if locked
* `unlockLink` (string): optional link to open from dialog
* `unlockLinkTitle` (string): title for optional button inside locked world info dialog

## Chapters

* `loadPreviousChapters` (boolean): indicator if all previous zones should still be loaded even if starting in a later chapter, e.g. to be able to navigate backwards (default false)
* `loadFollowingChapters` (boolean): indicator if all chapters after the current one should be loaded, e.g. to be able to navigate directly to the next chapter instead of going to the menu screen first (default false)
* `defaultChapter` (string): chapter to be set for all zones that don't explicitly define a chapter
* `chapters` (array): one or more chapters that the world is separated into
  * `key` (string): chapter identifier
  * `name` (string): chapter name
  * `description` (string): chapter description
  * `coverImage` (string): if missing, default cover image will be used
  * `unlockRule` (enum): None, EnterZone (default), Variable, Future
  * `condition` (string): depending on `unlockRule`: right now only variable key
  * `sku` (string): sku of purchase needed to play this chapter
  * `unlockAchievement` (string): name of achievement granted when unlocking
  * `channelFilter` (string): channel this chapter should be visible on (All, Alpha, Beta, Live)

## Misc

* `testimonials` (array): one or more testimonials shown when a world is not purchased yet
  * `text` (string)
  * `author` (string): optional author
  * `date` (string): optional date in any format
  * `source` (string): optional source, e.g. Discord
* `credits` (array): one or more blocks of credits for people who contributed to a world or require attribution
* `availableTime` (int): seconds a player has to complete the world (default 300), timer can be used in data binding
* `minAppVersion` (string): minimum version of the app that the world needs to run (e.g. "1.0.121", "1.1")
* `minCompatibilityVersionCode` (int): minimum version code to consider online runs and challenges as compatible to this world
* `minSize` (string): minimum number of tiles required for this world (e.g. "3,3"), if not set will be derived from the TMX files. Only considered at runtime.
* `maxSize` (string): maximum number of tiles supported for this world (e.g. "4,4"). Only considered at runtime. 
* `minTileSize` (float): minimum size per tile (default 0.5) required for this world (e.g. "0.4"). Only considered at runtime.
* `maxTileSize` (float): maximum size per tile supported for this world (e.g. "0.8"). Only considered at runtime.
* `defaultConsiderPlayerHeight` (bool): if true all floors will consider player height and adjust if necessary
* `playerHeight` (float): default assumed height of player in meters (default 1.8) which will be considered for height-dependent elements (e.g. sockets)
* `lives` (int): number of lives (default 0 for unlimited) a player has until death / repositioning screen appears, dying by falling or out of bounds will always trigger repositioning
* `maxFallHeight` (float): height in meters (default 3.5) after which the player will be counted as dead, 0 for no damage from falling

```json
"name": "The Pyramid",
"credits": [
    {
        "activity": "Music: hymn",
        "author": "Author Name",
        "originalSource": "another author name",
        "url": "https://www.youtube.com/watch?v=key"
    }
]
```

## Settings

* `worldData` (array): one or more blocks of world data references where zone definitions should be loaded from ("Base" is always included), default "Data/Config.world"
  * `type` (enum): TileMap, TileMap_World (default), World
  * `fileName` (string)
* `settings` (array): one or more blocks of settings a user can set before starting a level, can be reacted on in `spawnRules`, will be persisted for the user
  * `key` (string): technical key for referencing this setting later
  * `name` (string)
  * `type` (string): Boolean (default), ImageProvider, Link (key=URL)
  * `description` (string)
  * `defaultValue` (string), default "true"
* `showHandHud` (bool): indicator if overlay information should be shown on hands or not (e.g. time elapsed, bullets left)
* `defaultHandHud`, `defaultHandHudMain`, `defaultHandHudSecondary` (string): [data binding](Data-Binding) reference
* `customHuds` (array): what information to show on both or individual hands as well as on-screen. If targeting default huds only the title will be changed.
* `customShaders` (array): list of shader names that should not be replaced with stencil shaders
* `outroMusic` (string): name of music file inside `Audio/Music`, if set to empty string "" no music will be played
* `defaultRandomSkybox` (string array): HTML color code or material to be assigned as the `DefaultSkybox`, which can in turn be again a comma-separated list of skyboxes to define a specific theme
* `defaultSkybox` (string): HTML color code or material to applied as skybox if none is specified, can be a list of items where one will be picked at random for each zone
* `firstSkyboxInIntro` (bool): indicator if intro should use menu skybox or already first game skybox (default false)
* `lastSkyboxInOutro` (bool): indicator if outro should use menu skybox or skybox of the last zone (default false)
* `skyboxDistance` (float): distance the sky will be drawn at, also sets the maximum possible render distance (default 1000)
* `autoCheckpoints` (bool): will place checkpoints at the beginning of each zone, resulting in a zone reset upon death (default false)
* `loadingMusicVolume` (float): volume of music while world is being loaded (default 1)
* `createIntro` (bool): will cause the player to start in a menu-like zone to position him correctly before entering the world (default true)
* `waitForIntroVoice` (bool): flag if to remain on the loading screen until the intro voice finished
* `playIntroInstructions` (bool): flag if to play instructions to step onto the feet indicator (default true)
* `deathSound` (string): sound to play at death
* `qualityRules` (array): one or more blocks of rules to override specific quality settings device-specific
  * `restrictions` (string array): LowMemory, LowQuality; prefixing restrictions with `!` will negate the meaning
  * `overrideRenderScale` (bool): indicator if to override the render scale
  * `renderScale` (float)
  * `overrideHQShaders` (bool): indicator if to override the render scale
  * `hqShaders` (bool)

```json
"defaultHandHudMain": {
    "text": "Points",
    "subText": "Points"
},
"defaultHandHudSecondary": {
    "text": "TimeElapsed",
    "hideTextWhenZero": true,
    "subText": "Seconds",
    "hideSubTextWhenZero": true
},
"settings": [
    {
        "key": "spiderbots",
        "name": "Spider Bots",
        "description": "Walk around and can be a bit scary",
        "defaultValue": "true"
    }
]
```

## Journeys

* `journeys` (array): one or more blocks of journey references, default is an automatically created journey using all available zones
  * `segments` (array): one or more blocks of segment references
    * `chapter` (string): chapter key to set for all zones in this segment
    * `length` (int): number of components to be used inside the segment, -1 for automatic depending on the number of included components
    * `components` (array): one or more blocks of segment components
      * `type` (enum): Zone (default), Segment
      * `key` (string): name of the zone or the segment, depending on type
      * `min` (int): default 1
      * `max` (int): -1 (default) means no limit
* `disableJourneys` (bool): indicator if defined journeys should be ignored (e.g. while still preparing and testing journeys on a live world that doesn't use journeys yet)

## Scoring

* `measures` (array): measures (default Time & Distance) to be shown on Game Over overview screen (possible: Time, Distance, Deaths, Points, Targets, Accuracy)
* `enableChallenges` (bool): indicator if players should be able to post and play challenges by other players (default true)

```json
"measures": [
    "Time",
    "Distance"
],
```

## Variables

* `initialVariables` (array): one or more blocks of variables to pre-define with a value
  * `key` (string)
  * `value` (string)
  * `targetCount` (int)
  * `behaviour` (enum): Unrestricted (default), Change_Higher, Change_Lower
  * `cooldown` (float): minimum delay in seconds (default 0) until variable can be changed again
  * `imageFolder` (string)
  * `resetOnCheckpoint` (bool): indicator if to reset this value to the previous state valid at the checkpoint (default true)
  * `isLocal` (bool): indicator if variable should be synced in multiplayer mode (default true)

```json
"initialVariables": [
    {
        "key": "lights",
        "value": false
    },
    {
        "key": "flashlight",
        "value": true,
        "isLocal": true,
    },
    {
        "key": "combo-door",
        "targetCount": 4,
        "imageFolder": "Glyphs"
    }
]
```

## Items

* `inventoryItems` (string array): object key references to items that should be in the permanent inventory of the player at world start. Initial items (main & secondary) are automatically added to the inventory.
* `initialItemMain` (string): object key reference to an item that should be in the players main hand at world start
* `initialItemSecondary` (string): object key reference to an item that should be in the players alternative hand at world start
* `handBackItemMain` (string): object key reference to an item that should be put onto the backside of the players main hand at world start
* `handBackItemSecondary` (string): object key reference to an item that should be put onto the backside of the players alternative hand at world start
* `headItems` (string array): object key references to items that should be mounted on the head of the player at world start

```json
"initialItemSecondary": "/Base/Flashlight",
"initialItemMain": "/Base/Pistol",
"headItems": ["/Base/HeadLight"],
```

## Spawning

* `spawnRules` (array): one or more blocks of spawn rules
  * `key` (string)
  * `objectKeys` (string array)
  * `objectKeysIf` (string array): list of optional additional keys depending on world setting
  * `enableFormula` (string): settings reference to activate or deactivate the spawn-rule
  * `amountType` (enum): Total (default), Probability
  * `amount` (int): default 10
  * `distributionType` (enum): Even (default), TowardsEnd (less objects initially, more later), Random, Object (on top of other objects)
  * `orientation` (enum): West, East, South, North, Top, Bottom, Random_Side, Free_Side, None, Path_Ahead, Path_Back, Same, Opposite
  * `progressionStart` (float): optional percentage when spawning should start depending on progress of player through the different zones (e.g. 0.2 to start only after 20% of the zones are walked through)
  * `progressionEnd` (float): optional percentage when spawning should end depending on progress of player through the different zones
  * `validZones` (string array): optional list of names or indices of zones where spawn rule should apply
  * `validTags` (string array): optional list of zone tags where spawn rule should apply
  * `validSockets` (string array)
  * `validObjects` (string array): used distribution type `Object`
  * `flipOrientation` (bool)
  * `atCeiling` (bool): move object to the ceiling
  * `moveRandomly` (string)
  * `rotateRandomly` (string)
  * `connectToCeiling` (bool)
  * `stretchToCeiling` (bool)
  * `dontCountAsTarget` (bool)
  * `dontCountAsObstacle` (bool)
  * `restrictions` (string array): Corner, Corridor, DeadEnd, Maze, NextToTransition, BehindTransition, OuterBorder, FacingOuterBorder; prefixing restrictions with `!` will negate the meaning
  * `damage` (int): override for damage the spawned object can deal
  * `health` (int): override of health of spawned object
  * `scale` (float): scale adjustment, default 1
  * `y` (int): vertical tile position
  * `yRange` (int array): multiple possible vertical tile positions to be picked from randomly
  * `minDistance` (int): minimal distance in each direction where a spawned object can appear again
  * `snap` (bool): cause objects to snap to surface in front
  * `ShieldProbability` (float)
  * `ShieldRegenerationPeriod` (float)
  * `MaxShieldStrength` (int)
  * `MinShields` (int)
  * `MaxShields` (int)
  * `companions` (spawnRules array): optional objects to be spawned in addition (without rule checks) once a position for the main object has been found

```json
"spawnRules": [
    {
        "key": "CornerIvy",
        "enabledFormula": "$spiderbots",
        "objectKeys": [
            "CornerIvy",
            "CornerIvy2"
        ],
        "amountType": "Probability",
        "amount": 50,
        "atCeiling": true,
        "restrictions": [
            "corner",
            "!nexttotransition"
        ]
    },
    {
        "key": "Fungus",
        "objectKeys": [
            "Fungus",
            "Fungus2"
        ],
        "amountType": "Probability",
        "amount": 6,
        "minDistance": 1
    }
]
```

## Speech

* `speech` (array): one or more blocks of speech rules
  * `event` (enum): LoadingDone (default), VariableOn, VariableOff, EnterZone, EnterTransaction, SeeObject, HearObject
  * `repetition` (enum): Once (default), Always
  * `key` (string): object/room/variable key
  * `audioEffect` (string): audio file to play from `Effects` folder
  * `text` (string): text to speak through TTS
  * `proximity` (float): -future-

```json
"speech": [
    {
        "event": "Enter_Zone",
        "key": "Intro",
        "text": "Time is ticking. Collect as many elements as you can and find your way out again."
    },
    {
        "event": "See_Object",
        "key": "SafetyZone",
        "text": "The sign says it's a safety zone. I wonder what happens when you step closer.",
        "proximity": 1
    },
    {
        "event": "Hear_Object",
        "key": "Inky",
        "text": "Do you hear that sound? Seems like we are not alone in this labyrinth."
    }
]
```

## Object Configuration & Reuse

* `replacements` (array): one or more blocks of replacement rules
  * `type` (enum): Object (default), Material, Property
  * `key` (string): object reference or placeholder variable
  * `keys` (string array): optional array of keys if replacement should apply to multiple origin objects (same as repeating the replacement rule with different `key`s)
  * `objectKey` (string)
  * `materials` (string)
  * `validZones` (string array): optional list of names or indices of zones where replacement rule should apply
  * `invalidZones` (string array): optional list of names or indices of zones where replacement rule should not apply
  * `validTags` (string array): optional list of zone tags where replacement rule should apply

```json
"replacements": [
    {
        "type": "Material",
        "key": "[walls]",
        "materials": "Wall-Bottom,Wall-Middle,*,Wall-Top"
    },
    {
        "key": "/Base/Ceiling",
        "objectKey": "/Base/Sandstone",
        "materials": ""
    },
    {
        "type": "Material",
        "key": "[ceiling]",
        "materials": "Wall-Middle"
    }
]
```

* `objectSpecs` (array): one or more blocks of object specifications (CREATED AUTOMATICALLY BY SDK BASED ON EXTENDED ATTRIBUTES COMPONENTS)
  * `objectKey` (string)
  * `pivotType` (enum): Bottom_Front_Left, Bottom_Front_Center, Center, Bottom_Center
  * `position` (vector3)
  * `rotation` (vector3)
  * `scale` (vector3)
  * `height` (int): height in tiles
  * `atCeiling` (bool)
  * `pinToSide` (bool)
  * `snapSideways` (bool)
  * `adjustMaterials` (bool)

```json
"objectSpecs": [
    {
        "objectKey": "Apple",
        "rotation": {
            "x": -90,
            "y": 0,
            "z": 0
        },
        "pivotType": "Center"
    }
]
```