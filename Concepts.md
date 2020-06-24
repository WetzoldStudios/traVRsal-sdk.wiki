# Building Blocks

## The Grid

Every object is placed onto a grid. The grid dimensions can change for every player and are determined through the available play area and the size of each grid tile which players can specify in the settings. This way very small as well as very large play areas are supported. Larger tile sizes provide wider corridors and are typically preferred.

## Automatic Scaling

Since the grid is not fixed, levels will be scaled automatically to fit the available play area. Sometimes automatic scaling is not possible and requires additional hints during level creation, to get the correct results. The editor offers to simulate different grids to make sure everything scales as expected.

## Rooms

Objects are placed inside rooms, which can be either created manually or prozedural. Rooms can consist of multiple floors which can be above or under ground. Rooms can be anything from a small corridor leading to the next room to a fully modeled environment with many interactions. They do not need to use the full play area.

## Transitions

Rooms are connected through transitions which lead the player into a different room. By intelligently placing transitions the player will be able to continuously walk without noticing he is only moving in the very confined area of his play space.

## Redirected Walking

While transitions help to naturally walk to other rooms, additional concepts can be used to increase the immersion. A player could use an elevator, a cable car, a crane or other means to be transported without him moving. As of now, only elevators are supported but redirected walking will play a very big role for the engine in the future.

## Scenery

Rooms are confined to the play area. In order to support looking out of the window or into the distance, scenery objects can be assigned to a room surrounding it. Scenery will not scale with the play area but remain static. It is anchored to a specific point in the room and should have enough leeway to support small as well as large rooms.

## Procedural Creation

To adapt to changing play areas, procedural creation can be very helpful. Supported generators are labyrinths and paths.

## Object Spawning

To simplify level creation but also to react to changing play area sizes, objects can be spawned dynamically in addition to manually placing them into rooms. Given a set of rules and boundary conditions, traVRsal will spread objects throughout the levels.

## Logic

Game logic allows to react to actions of the player. There are two main systems available: components and nodes. Both systems will work with variables that can be defined or are automatically created, e.g. is a certain door open (yes/no). Components provide pre-made high-level logic to react to variable changes, like moving an object, playing an audio file etc. Nodes allow to use more low-level building blocks to create custom logic, do calculations, express conditions and much more.

## Voice

## Levels

## Level Settings

Meta data to describe a level ranges from static textual descriptions and cover images to dynamic settings, that a player can tweak before starting it. These settings can enable or disable spawn rules to influence level generation, e.g. disable certain enemies.

## Targets & Scores

One meta data of levels are KPIs (key performance indicators). These specify, what will be shown to the user after he completes the level. There are accuracy KPIs (e.g. how good somebody shot targets), counters, health KPIs and also points which a player can earn.

## Games