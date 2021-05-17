# Building Blocks

## Objects

The basic building block in the world are objects. These can be walls, buttons, NPCs or any arbitrary visual asset. To facilitate easy object reuse also from existing Unity Assets, special properties can be specified through the Extended Attributes component.

Some assumptions are made regarding objects and how they are set up. The most important one is about the pivot point for correct placement and rotation. Per default it is in the lower bottom front corner. To make it easier to bring in additional assets, different pivot points can be specified and set in the `Extended Attributes` component added to any object.

## The Grid

Every object is placed onto a grid. The origin (0,0) is at the lower-left corner. The grid dimensions can change for every player and are determined through the available play area and the size of each grid tile which players can specify in the settings. This way very small as well as very large play areas are supported. Larger tile sizes provide wider corridors and are typically preferred.

## Automatic Scaling

Since the grid is not fixed, worlds will be scaled automatically to fit the available play area. Sometimes automatic scaling is not possible and requires additional hints during world creation, to get the correct results. traVRsal studio offers to simulate different grids to make sure everything scales as expected.

## Zones

Objects are placed inside zones, which can be either created manually or prozedural. Zones can consist of multiple floors which can be above or under ground. Zones can be anything from a small corridor leading to the next zone to a fully modeled environment with many interactions. They do not need to use the full play area.

## Transitions

Zones are connected through transitions which lead the player into a different zone. By intelligently placing transitions, the player will be able to continuously walk without noticing he is only moving in the very confined area of his play space. traVRsal can punch glitch-free holes into single walls, producing the perfect illusion.

<img src="Images/EngineDescription.jpg" width="400" height="300">

## Redirected Walking

While transitions help to naturally walk to other zones, additional concepts can be used to increase the immersion. A player could use an elevator, a cable car, a crane or other means to be transported without him moving. As of now, only elevators are supported but redirected walking will play a very big role for the engine in the future.

<img src="Images/Concepts_02_sm.jpg" width="400" height="300">
<img src="Images/Concepts_03_sm.jpg" width="400" height="300">

## Scenery

Zones are confined to the play area. In order to support looking out of the window or into the distance, scenery objects can be assigned to a zone surrounding it. Scenery will not scale with the play area but remain static. It is anchored to a specific point in the zone and should have enough leeway to support small as well as large zones.

## Procedural Creation

To adapt to changing play areas, procedural creation can be very helpful. There are multiple tools available and more will come over time. Room-scale generators are labyrinths and path-ways. Generators spanning across the whole world are spawn rules. Generators only affecting an individual tile are object and material repeaters that fill the vertical space of a zone.

## Journeys

The order in which zones are walked through if defined by a journey. This can be a fixed order specified by the world author, a fully procedural approach simply handing over all zones to the engine and it will create a unique play-through each time or a combination of both.

## Chapters

Longer worlds can be divided into chapters. These can be selected when starting the world to begin directly at a certain place. They can be freely accessible or require unlocking first.

## Object Spawning

To simplify world creation but also to react to changing play area sizes, objects can be spawned dynamically in addition to manually placing them into zones. Given a set of rules and boundary conditions, traVRsal will spread objects throughout the world. Companion objects can be defined to automatically be spawned in addition at the same location once the main rule is satisfied.

Rules can encompass valid positions (e.g. anywhere, dead ends, corners) but also named sockets. This are pre-placed points in zones but also scenery and will be randomly selected to contain objects.

## Items

Objects that a player can pick up are called items. They can be placed like normal objects or into specific item socket types. A player can start in a world empty-handed or with initial items already assigned. Items can be dropped if not specified otherwise.

## Inventory 

Items taken by the player are put into an inventory. There are two types of inventory available: permanent vs. ephemeral. Items in the permanent inventory are "hero" items like guns that a player must not accidentally drop as progression is otherwise at risk. These items can be swapped freely on any hand during play. Ephemeral items are things that a player can pick up while wandering through the world, like consumables or keys to doors. These need to be grabbed and held and can also be dropped again.

## AI & Enemies

There is extensive support for enemies and self-moving agents. These will move along the automatically generated nav-mesh and also cross transitions to move between zones. Restrictions can be used to disallow them to enter specific zones. Movement and shooting behaviors can be specified depending on player visibility. State changes can be used to switch to completely different behaviors after a specific player action (e.g. drones in Space-Man becoming vulnerable for five seconds after triggering an EMP).

## Logic

Game logic allows to react to actions of the player. There are two main systems available: components and nodes. Both systems will work with variables that can be defined or are automatically created, e.g. is a certain door open (yes/no). Components provide pre-made high-level logic to react to variable changes, like moving an object, playing an audio file etc. Nodes allow to use more low-level building blocks to create custom logic, do calculations, express conditions and much more.

## Navigation 

Mapping out impossible spaces requires special techniques as zones are typically overlapping each other. A nav-mesh is automatically calculated inside each zone so that navigation of agents can happen. This also allows to point into the directions towards the next or previous zone. An overview map could be done with elongated corridors but is a topic for the future.

## Audio & Voice

Background music can be defined per zone and will transition smoothly. Sound FXs can be attached to interactions in the world. To make the world more alive, computer generated voices can be used to talk to the player. These texts can be triggered by world events, like walking into a zone, on variable changes or when objects become visible for the first time. All audio is routed through a central mixer so that players can set the Music, FX and Voice volumes to match their preferences.

## Worlds

Multiple zones and all the logic and meta data together will form a world. These are the entities that a player will download and interact with in the app. Worlds can be unique individual experiences or be part of a bigger game. World can also be marked as virtual to signal that they contain only reusable elements, like [skyboxes](https://wetzoldstudios.github.io/traVRsal-worlds/Skybox/).

## World Settings

Meta data to describe a world ranges from static textual descriptions and cover images to dynamic settings, that a player can tweak before starting it. These settings can enable or disable spawn rules to influence world generation, e.g. disable certain enemies.

## World Flow

![](Images/WorldFlow.png)

## Measures & Scores

One meta data of worlds are measures. These specify, what will be shown to the user after he completes the world. There are accuracy measures (e.g. how good somebody shot targets), counters, health measures and also points which a player can earn. Depending on which measures are active, different leader-boards are automatically shown.

## Reuse

In order to simplify world creation, objects from one world can be reused in another world. To do so, cross-references are used by prefixing object keys with the world key, e.g. `/MyOtherWorld/FancyWall`. The `Base` world is providing the most basic building blocks and labyrinth blueprints to get started quickly. Replacement rules can be used to exchange certain objects or materials from a reused zone with custom ones without having to redesign the complete zone.

Through automatic documentation of worlds it is easy to browse through the assets. Dependency calculation will provide transparency about used assets and warn when making breaking changes that might affect other worlds.

## Games

Multiple worlds can be assembled into a game. One example for such a game is the initially released "Out Or Dead", which was planned to be an Escape Room experience featuring multiple worlds. The traVRsal app is also a game in that sense, only that it displays a bigger set of worlds to the user. Worlds of "Out Or Dead" could also appear there if allowed by the world creator. A game could also consist of a single world, making it a dedicated single game experience without the traVRsal hub around it. As of now, this feature is not rolled out yet. All worlds will appear inside the traVRsal app.

## Entities Summary

![](Images/Entities.png)