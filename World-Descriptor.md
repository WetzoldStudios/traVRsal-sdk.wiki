# Introduction

The `World.json` file in the root contains information about the world and also about all entities that are potentially global and not related to an individual single zone. It is recommendable to use a JSON-supported editor like Visual Studio Code, that can do validation and also formatting easily.

# Sections

There are many sections that can be used. Non are mandatory though.

## Meta Data

* `name` (string): if missing, world key will be used
* `category` (string): default "Experience"
* `shortDescription` (string)
* `longDescription` (string): if missing, `shortDescription` will be used
* `coverImage` (string): if missing, default cover image will be used
* `credits` (array): one or more blocks of credits for people who contributed to a world
* `availableTime` (int): seconds a player has to complete the world (default 300), -future-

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
  * `type` (enum): TILEMAP, TILEMAP_WORLD (default), WORLD
  * `fileName` (string)
* `enablePost` (bool): activates post-processing filters at the cost of performance, needed when player can loose health
* `settings` (array): one or more blocks of settings a user can set before starting a level, can be reacted on in `spawnRules`, will be persisted for the user
  * `key` (string): technical key for referencing this setting later
  * `name` (string)
  * `description` (string)
  * `defaultValue` (string), default "true"

```json
"enablePost": true,
"settings": [
    {
        "key": "spiderbots",
        "name": "Spider Bots",
        "description": "Walk around and can be a bit scary",
        "defaultValue": "true"
    }
]
```

## World Targets

* `kpis` (string): performance indicators to be shown on Game Over overview screen
* `detailKPIs` (string): performance indicators to be shown on Game Over detail screen
* `deathSound` (string): sound to play at death

```json
"kpis": "0,1,2,4",
"detailKPIs": "0,1,2,3,4"
```

## Variables

* `initialVariables` (array): one or more blocks of variables to pre-define with a value
  * `key` (string)
  * `value` (string)
  * `targetCount` (int)
  * `imageFolder` (string)

```json
"initialVariables": [
    {
        "key": "lights",
        "value": "0"
    },
    {
        "key": "flashlight",
        "value": "1"
    },
    {
        "key": "combo-door",
        "targetCount": 4,
        "imageFolder": "Glyphs"
    }
]
```

## Items

* `initialItemRight`: object key reference to an item that should be in the players main hand at world start
* `initialItemLeft`: object key reference to an item that should be in the players alternative hand at world start

```json
"initialItemLeft": "/Base/Flashlight",
"initialItemRight": "/TrainingGround/Pistol"
```

## Spawning

* `spawnRules` (array): one or more blocks of spawn rules
  * `key` (string)
  * `objectKeys` (string array)
  * `enableFormula` (string): settings reference to activate or deactivate the spawn-rule
  * `amountType` (enum): TOTAL (default), PERCENTAGE, PROBABILITY
  * `amount` (int): default 10
  * `distributionType` (enum): EVEN (default), RANDOM
  * `orientation` (enum): WEST, EAST, SOUTH, NORTH, TOP, BOTTOM, RANDOM_SIDE, FREE_SIDE, NONE, PATH_AHEAD, PATH_BACK, SAME, OPPOSITE
  * `validZones` (string array)
  * `validSockets` (string array)
  * `flipOrientation` (bool)
  * `atCeiling` (bool): move object to the ceiling
  * `connectToCeiling` (bool)
  * `stretchToCeiling` (bool)
  * `dontCountAsTarget` (bool)
  * `dontCountAsObstacle` (bool)
  * `restrictions` (string array): Corner, DeadEnd, NextToTransition; prefixing restrictions with `!` will negate the meaning
  * `damage` (int): override for damage the spawned object can deal
  * `health` (int): override of health of spawned object
  * `scale` (float): scale adjustment, default 100
  * `y` (int): vertical tile position
  * `yRange` (int array): multiple possible vertical tile positions to be picked from randomly
  * `minDistance` (int): minimal distance in each direction where a spawned object can appear again
  * `snap` (bool): cause objects to snap to surface in front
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
        "amountType": "PROBABILITY",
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
        "amountType": "PROBABILITY",
        "amount": 6,
        "minDistance": 1
    }
]
```

## Speech

* `speech` (array): one or more blocks of speech rules
  * `event` (enum): LOADING_DONE, VARIABLE_ON, VARIABLE_OFF, ENTER_ZONE, ENTER_TRANSITION, SEE_OBJECT, HEAR_OBJECT
  * `repetition` (enum): ONCE (default), ALWAYS
  * `key` (string): object/room/variable key
  * `text` (string): text to speak
  * `proximity` (float): -future-

```json
"speech": [
    {
        "event": "ENTER_ZONE",
        "key": "Intro",
        "text": "Time is ticking. Collect as many elements as you can and find your way out again."
    },
    {
        "event": "SEE_OBJECT",
        "key": "SafetyZone",
        "text": "The sign says it's a safety zone. I wonder what happens when you step closer.",
        "proximity": 1
    },
    {
        "event": "HEAR_OBJECT",
        "key": "Inky",
        "text": "Do you hear that sound? Seems like we are not alone in this labyrinth."
    }
]
```

## Object Configuration & Reuse

* `replacements` (array): one or more blocks of replacement rules
  * `type` (enum): OBJECT (default), MATERIAL
  * `key` (string): object reference or placeholder variable
  * `objectKey` (string)
  * `materials` (string)

```json
"replacements": [
    {
        "key": "[walls]",
        "type": "MATERIAL",
        "materials": "Wall-Bottom,Wall-Middle,*,Wall-Top"
    },
    {
        "key": "/Base/Ceiling",
        "type": "OBJECT",
        "objectKey": "/Base/Sandstone",
        "materials": ""
    },
    {
        "key": "[ceiling]",
        "type": "MATERIAL",
        "materials": "Wall-Middle"
    }
]
```

* `objectSpecs` (array): one or more blocks of object specifications
  * `objectKey` (string)
  * `pivotType` (enum): BOTTOM_FRONT_LEFT, BOTTOM_FRONT_CENTER, CENTER, BOTTOM_CENTER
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
        "pivotType": "CENTER"
    }
]
```