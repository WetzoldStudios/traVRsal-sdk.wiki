# Introduction

Contrary to manual modelling where all objects are placed by the creator at predefined spots, in procedural modelling this is done via rules. Spawn rules contain the information which objects to create in which locations. Restrictions apply to the number of objects, the possible locations and more.

Basic Setup:
```
"spawnRules": [
	{
		"key": "SpiderBots",
		"objectKeys": [
			"SpiderBot"
		],
		"amount": 7,
		"orientation": "Random_Side",
	}
]
```

# Object Selection

Each rule contains an `objectKeys` array. In case the list contains multiple objects, a random one is picked each time the rule is executed.

# Quantity

The amount of objects to be spawned is decided through the `amountType` and `amount` properties. Two types are available:

* `Total` (default): the system will try to spawn exactly the given amount of objects throughout the zone
* `Probability`: for each possible spawning location the dice will be cast if the object should be spawned there

The `amount` field contains either the total number or the probability between 0-100.

# Distribution

Two distribution types exist when using `Total` as the `amountType`:

* `Even` (default): objects will be evenly spread across all valid zones and inside each zone across each valid floor
* `Random`: objects will be spread randomly throughout the zones
* `Object`: objects will be placed at the same location as other specified objects (e.g. to easily create a frame around a transition)

# Placement Types

Two different options exist:

* Semantic placement (default): objects are placed onto the play area grid and grid information is taken into consideration, like walls, ceilings and floors
* Socket placement: sockets are predefined locations inside a zone which can contain objects. If selected the position and rotation of the socket is used for the spawned object.

## Semantic Placement

This is most useful if objects should be placed in a meaningful but random way throughout the zones. Some typical examples:

* place mushrooms along the way
* add objects into dead-ends in labyrinths
* place something into corners
* put lamps or pictures onto the walls
* add random directional arrows to help with navigation
* place enemies throughout the world
* place collectibles along the way

### Additional Properties

* `considerPlayerHeight`: adjust vertical socket position using height of player
* `orientation`
* `snap`: glue object to a wall
* `y`: vertical placement of objects

### Companion Objects

Once a spawn rule is triggered and the main object is created, follow up object creations can be performed automatically. These are called companion objects.

## Socket Placement

Sockets are special components assigned to an objects which indicate the exact location and rotation an object should acquire. Some typical examples:

* place enemies at predefined locations
* spawn objects into the scenery
* put picture frames onto predefined spots in walls
* show directional arrows along the shortest way out

Sockets contain a `key` and via the `ValidSockets` property objects can target these named sockets.

There are a number of automatically created sockets as well:

* `ShortestPath`: sockets alongside the navigation path at nav-mesh elevation level, snapped to the middle of a grid tile
* `ShortestPathRaw`: like `ShortestPath` but not snapped, instead exposing the raw navigation data

# Restrictions

Via restrictions the placement of objects can be refined and constrained.

## General

* ValidZones: names or numeric indices of zones to consider for spawning, all if not defined

## Semantic Layer

* Maze
* Corridor
* Corner
* DeadEnd
* NextToTransition
* BehindTransition
* OuterBorder
* FacingOuterBorder

# Additional Properties

* DontCountAsObstacle: will allow other objects to spawn at the same location