# Introduction

Properties in Tiled can be specified on different levels. The top-most is the map (reachable through Map/Map Properties). All others can be reached by selecting objects in the hierarchy view.

Property types are stated behind each property. Enums are string properties.

# Zone (Tilemap)

* `AmbientColor` (string): HTML color code of the always visible lighting, even if the main light is turned off
* `AudioEffect` (string): audio file to play upon entering zone from `Effects` folder
* `AutoElevate` (bool): indicator if zone should be moved vertically in case previous zone is elevated to ensure a smooth connection without the need for artificial floors in the target zone
* `AvailableTime` (int): time in seconds to complete a zone (no effect at 0 right now, but timer can be used in data binding)
* `BackgroundColor` (string): HTML color code of the scene background in case no skybox is set
* `Chapter` (string): chapter to which the zone belongs
* `CreateCheckpoint` (bool): create a manual checkpoint for that zone
* `FloorVisibility` (float): optimization to hide floors which are far away (default 0 = off), specified in meters from current player position to floor center (e.g. 7.5)
* `FogDensity` (float): value between 0 and 1 for global fog, typically uses rather low values (e.g. 0.015)
* `InvisibleGround` (bool): indicator if player should be safe from falling
* `IsExit` (bool): indicator if this is an outro zone
* `IsIntro` (bool): indicator if this is an intro zone, will not cause timer to start yet
* `ItemMain` (string): object key reference to an item that should be in the players main hand when entering the zone, empty for no item, item has to be in the inventory already (defined in `World.json`)
* `ItemSecondary` (string): object key reference to an item that should be in the players alternative hand entering the zone, empty for no item, item has to be in the inventory already (defined in `World.json`)
* `LightIntensity` (float): value between 0 and 1
* `LightColor` (string): HTML color code
* `Music` (string): music file to play when entering the zone, `[off]` to stop the current music
* `MusicVolume` (float): adjustment to background music volume (relative to user settings), base value being 1
* `NavigationToScenery` (bool): flag if the navmesh should connect the zone and the scenery (default false)
* `NoAgents` (bool): flag if agents are prohibited from entering the zone
* `NoNavigation` (bool): flag if navmesh generation should be skipped in that zone to increase performance (e.g. if no moving agents or spawn rules affect that zone)
* `NoSpawning` (bool): prohibit executing any spawn rules in this zone
* `NoSpawning-[key]` (bool): prohibit executing spawn rule [key] in this zone
* `Offset` (string): shift of the whole zone into the specified direction (e.g. "10;3;0" to move it 10 tiles right and 3 up) for redirected walking scenarios. Accepts optional units (`zx`, `zy`, `zz`) to shift the zone in multiples of the zone dimensions (e.g. "2zx;3;-1zz" to move it to the right with 1 zone space inbetween, 3 tiles up and exactly 1 zone to the front).
* `OffsetRaw` (string): like `Offset` but in meters instead of tiles
* `Passthrough` (bool): mark zone to not show skybox but instead real environment in case passthrough is activated
* `RandomAmbience` (string): a comma-separated list of ambience tracks where one will be picked to play when entering the zone
* `RandomMusic` (string): a comma-separated list of music files where one will be picked to play when entering the zone
* `ReactivateTransitions` (bool): set all previously deactivated one-way transitions that are flagged as `reactivatable` to active again
* `Speak` (string): text to be spoken by TTS
* `RandomSkybox` (string): random HTML color code or material to be used from a comma-separated list
* `Skybox` (string): HTML color code or material to be used, there are many reusable skyboxes available, see the [list here](https://wetzoldstudios.github.io/traVRsal-worlds/Skybox/)
* `SkyboxPosition` (string): Position (x;y;z) of the skybox (measured in number of tiles)
* `SkyboxRotation` (string): Rotation (x;y;z) of the skybox in degrees 
* `Tag` (string): Optional tag to be used later, e.g. in spawn rules as a filter
* `TimeResetMode` (enum): behaviour when the remaining time for zones with `AvailableTime` should be reset: OnZoneEntryAndDeath (default), OnZoneEntry
* `Variable` (string): name of variable(s) to trigger when entering the zone
* `Virtual` (bool): indicator if this is just a template zone facilitating world construction that will not appear as a playable zone (e.g. labyrinth blueprints)
* `VisibleZones` (string): list of zones that will also be visible in addition (and should typically contain offset properties) without the need to be reachable. Zones connected via moving platforms or climbing are automatically visible.
* `VisibilityRange` (int): child depth stating which offset zones should be visible in case of multiple zones are drawn at once. Default is -1 meaning all. Showing only the current zone would be 0. Showing only the previous and the next would be 1. Other values are not supported at this point in time.

# Floor (Group Layer)

* `ConsiderPlayerHeight` (bool): indicator if height of player should be considered to adjust height of floor
* `Height` (float): height of zone in meters
* `Underground` (bool): indicator if this zone is under ground, multiple underground zones are possible

# Groups (Object Layer)

* `LayerMin` (int): minimum number of elements to randomly keep in this layer
* `LayerMax` (int): maximum number of elements to randomly keep in this layer
* `DamageablesMin` (int): minimum number of elements containing a `Damageable` component to randomly keep in this layer
* `DamageablesMax` (int): maximum number of elements containing a `Damageable` component to randomly keep in this layer
* `CompletionVariable` (string): variable to set to true once all items in the layer have been destroyed/collected

# Layers and Objects

Objects will inherit layer properties if they don't override them. This allows to define a property on a layer which will then affect all children.

* `Anchor` (string): position inside tile grid, e.g. "0,1" for first column, second row from the bottom, `border` is a special indicator for tiles at the edge of the play area to remain there (e.g. "1, border" for a tile on the upper side that should remain there also after scaling, automatically set if no anchor is defined)
* `AtCeiling` (bool): indicator that object should be moved to the ceiling
* `AutoFill` (bool): indicator if when auto-scaling, objects of the same type should be placed in eventual gaps in X and Z direction
* `AutoFillIgnoreDirection` (bool): ignores the direction of tiles when auto-filling which is useful if tiles were rotated randomly
* `AutoWidth` (bool): adjust scale of object depending on zone scale compared to original design scale
* `CheckOccupiedNeighbor` (bool): indicator if not only same but also neighboring tile should be checked for `SkipOccupied` match, since e.g. front and back walls or doors can be on neighboring tiles
* `Climbable` (bool): indicator if object can be grabbed by player to start climbing, will automatically add a collider on the first mesh if non is present
* `ConnectToCeiling` (bool): indicator if tiles should be repeated vertically until ceiling
* `ConsiderPlayerHeight` (bool): indicator if height of player should be considered to adjust vertical position of object
* `Damage` (int): override to damage an object with assigned `DamageInflictor` should cause
* `Deadly` (bool): indicator if player touching the object should cause instant death
* `Damage` (int): override to damage an object with assigned `DamageInflictor` should cause
* `DataBinding` (enum): reference to a [data binding](Data-Binding) to be set for the object (containing already a data binding component)
* `DontCountAsTarget` (bool): override to not count towards targets hit for an object with assigned `Damageable`
* `DontPropagate-Virtual` (bool): indicator that `Virtual` attribute should not be set again on filler objects during auto-scaling (e.g. when placing a virtual ground tile to act as a hole)
* `FillHoles` (bool): indicator if also diagonal gaps during auto-scaling should be filled, e.g. for ground and ceiling
* `Health` (float): override to health an object with assigned `Damageable` should have
* `Image` (string): name (inside World/Images folder) or URL of image to assign
* `ImageOrder-?` (int): order in which images should be assigned, requires named object identifier (for ?), sockets will inherit this property to spawned objects (e.g. ImageOrder-Front=1, all images with order=0 will be loaded first)
* `ImagePool` (string): either name of image to assign or `[variable]` indicating to use the assigned variable (most used for combos)
* `MatchPosition` (string): causes placement at the exact same coordinates as another named object in a specific zone has been placed, e.g. MyZone1-Door
* `Materials` (string): Materials to be assigned to objects
* `MaxScale` (float): Limit scaling of an object with the tile size (e.g. 100cm tile size compared to the internal default size of 50cm would be an applied scale of 2)
* `MaxY` (int): restricts height of walls
* `Move` (string): Move object (x;y;z) in multiples of grid size relative to the world orientation
* `MoveRandomly` (string): Move object randomly in the range (x;y;z) in multiples of grid size (e.g. (0.2;0.4;0) to add random movement of -0.1 to 0.1 to x, -0.2 to 0.2 to y and 0 to z)
* `NoWidthReplacement` (bool): indicator that `replacement rules` must only select objects of the same size
* `Offset` (string): Move object (x;y;z) in meters relative to the object orientation
* `Orientation` (string enum): rotation override to mostly introduce randomness on horizontal objects or place buttons and similar upside-down: Random_Side, East, West, North, South, Top, Bottom, Same, Opposite
* `Regenerate` (float): override to how much regeneration per second an object with assigned `Damageable` should have
* `RandomType` (string): explicit type override for a tile to use instead of original defined one. In case the list contains multiple entries, a random one is picked.
* `RemoveDamageable` (bool): indicator if `Damageable` component of object should be removed
* `Rotate` (string): Rotation (x;y;z) in degrees (be sure to test visibility through transitions as this might not perfectly align to the internal grid anymore and could cause pop-ins)
* `RotateRandomly` (string): Rotate object randomly in the range (x;y;z) in degrees (e.g. (0;5;0) to add a random rotation of -2.5 to 2.5 around y)
* `Scale` (string): Adjustment to scale (x;y;z) of the object, base value being 1 (be sure to test visibility through transitions as this might not perfectly align to the internal grid anymore and could cause pop-ins)
* `ScaleRandomly` (string): Scale object randomly in the range (x;y;z) (e.g. (20;0;20) to add a random scale of -10 to 10 to x and z)
* `SkipOccupied` (string): object key of the object that should block tile placement of this one
* `Snap` (bool): indicator if object should be snapped to the nearest wall it faces (will only work on walls very close to current tile)
* `Socket` (bool): indicator if object should be placed into a socket (e.g. restricted with `ValidSockets` attribute)
* `StretchToCeiling` (bool): indicator if object should be scaled all the way up
* `Text` (string): override for the text of a TextMeshPro component inside the object
* `TriggerVariable` (string): name of variable to trigger on a damageable
* `Type` (string): explicit type override for a tile to use instead of original defined one
* `ValidationCondition` (string): name of variable that needs to be true in order for validation to pass (e.g. in TriggerReactor)
* `ValidSockets` (string): optional placement restriction, list of possible socket types the object can be put in, will ignore Tiled placement and move item directly to socket position
* `Variable` (string): name of variable to associate with the object (short-hand notation for channel 0)
* `Variable-[channel]` (string): name of variable of the appropriate channel (starting at 0) to associate with the object
* `Video` (string): name (inside World/Images folder) or URL of video to assign
* `Virtual` (bool): indicator if this is just a tile facilitating world construction without any art assets behind
* `Y` (float): vertical position in meters where object should be placed 
* `Y` (int): vertical tile index (lowest is 0) where object should be placed 
* `Y` (string): list of vertical tile indices to explicitly place objects multiple times vertically but intentionally leave some spots out, or `*` to spread over all tiles

# Buttons

* `AudioEffect` (string): audio file to play from `Effects` folder
* `GotoZone` (string): indicator if upon interaction the player should be transported to a different zone
* `LoadWorld` (string): load the specified world and switch to it
* `ResetWorldTimer` (bool): indicator if upon interaction the world timer should be reset
* `ResetZoneTimer` (bool): indicator if upon interaction the current zone timer should be reset
* `TriggerTheater` (bool): indicator if upon interaction a switch to 360° movie theater mode should be done

# Enemies/Agents

* `Speed` (float): speed of the agent
* `Waypoints` (string): comma-separated list of waypoints to move along

# Moving Platforms

* `AutoMovement` (enum): None, PingPong, AutoReturn, ReturnToPlayer (default)
* `Duration` (float): seconds it takes for the moving platform to get to the destination
* `TargetFloor` (int): floor this platform should move to, range starting from 0 for ground floor and negative values for underground floors
* `TargetLocation` (string): name of the zone this platform should move to
* `Waypoints` (string): comma-separated list of waypoints to move along

# Scenery

* `SceneryName` (string): property on `/Base/Scenery` objects to indicate which scenery prefab to load

# Triggers

* `AudioEffect` (string): audio file to play from `Effects` folder
* `Speak` (string): text to be spoken by TTS
* `Variable` (string): variable(s) to affect

# Transitions

* `Animation` (string): name of animation to be played (default none), right now there is only one animation so any string can be entered to trigger it
* `AudioEffect` (string): audio file to play upon entering transition from `Effects` folder
* `Music` (string): music file to play when entering the transition, `[off]` to stop the current music
* `OneWay` (bool): boolean indicating if a transition can only be crossed once and then closes automatically
* `RandomMusic` (string): a comma-separated list of music files where one will be picked to play when entering the transition
* `Reactivatable` (bool): indicator of transition can be reactivated by entering a specific zone that has `ReactivateTransitions` set
* `SkipChecks` (bool): allows using *scale* and *move* properties on maze transitions
* `Speak` (string): text to be spoken by TTS
* `TargetZone` (string): name of a zone to enter when crossing a transition, `[exit]` is a special zone name marking the exit of the world
* `Variable` (string): name of variable that determines if portal should be accessible or not

# Maze (defined on transitions)

* `GenerateMaze` (bool): indicator that a maze should be generated, needs to be accompanied by other maze properties
* `HoleProbability` (float): value between 0-100 how likely inner maze walls for worlds of tile count 5 and greater should be removed again to create bigger sub-zones
* `InnerMaxY` (int): restricts height of inner maze walls for worlds of tile count 5 and greater
* `MazeZones` (string): name(s) of zone(s) to use as maze template(s), typically a zone marked `Virtual`, multiple exist already in `/Base`
* `MazeTargetPosition` (string): manual override for coordinates where transition out of maze should occur (e.g. "0,3")
* `MazeTransitions` (int): number of labyrinth zones to create
* `MazeType` (string): Maze - generates a labyrinth with walls, Path - generates a single path out of tiles specified as object keys
* `ObjectKeys` (string): keys of object to be used for path mazes as ground tile. In case the list contains multiple objects, a random one is picked for each path segment.
* `ObjectKeysFirst` (string): like `ObjectKeys` but applied to the very first tile along the path. Useful to have a stable first tile for respawn.
* `Skybox` (string): HTML color code or material to be used, there are many reusable skyboxes available, see the [list here](https://wetzoldstudios.github.io/traVRsal-worlds/Skybox/)
* `Tag` (string): Optional tag applied to all maze zones if any, to be used later, e.g. in spawn rules as a filter
