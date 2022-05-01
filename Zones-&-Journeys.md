# Introduction

Zones are the foundation for world building. The order of zones is either defined manually or can be randomized using the powerful journey concept.

# Zones

A zone is the place containing all content for a single place in a world that can be as big as your available play space. Zones are connected through either portals or through means of redirected walking like moving platforms or climbing.

Zones are subdivided into tiles of equal size that fill the whole play space, resulting in a big rectangle, that does not to be square though. It will be the biggest area possible with the given guardian boundary.

Zones are designed with a specific tile count in mind. This determines the minimal required play space. The smallest supported tile count is 3 by 3. With a minimum supported tile size of 48cm this means that a play space of 1.44 by 1.44m is enough to play the world. Designing for larger tile counts, e.g. 5, would mean that the minimal play space needs to be 2.4 by 2.4m. It is therefor advisable to design with the lowest possible tile count, preferably 3.

Typically a zone is manually crafted by the world author. Zones can also be used as templates though (virtual property set to true) and be the building blocks for mazes for example. The `Base` world contains multiple such virtual zones for reuse.

For an introduction to building zones with Tiled check out the [introduction video](https://www.youtube.com/watch?v=mhyu_UKPA48).

## Creating a Zone

A zone corresponds to a TMX file in the `Data` folder. The easiest way to create a new TMX file is to use the Constructor UI from the traVRsal menu in Unity and enter the zone name there.

This will do two things, which can be helpful to know:

* create a new bare-bones TMX file without any portals, just ground, walls and ceiling
* add this TMX file to the list of TMX files in the `Data/Config.world` file to register it, otherwise it would not show up

## Basic Zone Layout

There is no restriction how a zone should look like. Typically there will at least be some ground to stand on and most often also some walls or structures to walk around so that transitions can be placed. A zone could also have no walls but instead consist only of moving platforms connecting it with other zones. Some zones use a surrounding scenery (that is typically located outside the players play space) to make it appear bigger or a skybox to simulate far away surroundings or skies.

Layouting is done in Tiled, a very convenient free tile map editor. Only a very small subset of features from Tiled is needed. Here the basics:

* Each zone is a new TMX tile map file
* Top level layers are individual floors
* Layers below a floor are used to group similar objects together
* Properties can be set on layer or object level, whereby objects from deeper levels inherit all properties of higher levels
* Tile and object layers can be used, whereby Tile layers are easier to paint (typically ground/ceiling, outer walls...) but don't support custom properties like object layers (transitions, objects, custom walls...)
* Two tile sets come with the SDK
  * A Master file set contains all basic structures and logic components
  * A Deco tile set contains additional often used objects (like textures, scenery...)
  * Custom additional tile sets can be used as well, it is recommendable to just not change the original tile sets as they will be updated with new SDK releases

Example process for creating a simple zone (for educational purposes using a completely new tile map):

* File/New Map...
  * Fixed 3 tiles by 3 tiles
  * Save as...
* Initial Hierarchy
  * Delete the initial tile layer
  * Right-click to create a new "Group Layer" -> "Floor 0"
  * Right-click to create a new "Tile Layer" -> "Ground"
  * Drag Ground onto Floor 0 to move it under it
* Select "Ground" from the master tile set and paint all tiles with it
* Right-click "Ground", duplicate it and rename the copy to "Ceiling"
* With Ceiling selected, select "Ceiling" from the master tile set and paint all tiles with it
* Click the eye icon of the Ceiling layer to hide it
* Walls
  * Right-click the Ground or Ceiling layer, and create a new Tile Layer "Walls" (due to a bit of Tiled strangeness this will place it as a sibling and not under it)
  * Select /Base/Wall from the Master tile set, then place the first onto the lower middle tile
  * Click Rotate Right on the toolbar and place the next onto the middle left tile, repeat for the upper top tile and again for the middle right one so that the walls are all located at the outside
  * Now place the /Base/Corner tiles using the same place/rotate mechanism
* At this step we have the exact same setup that you would get when creating a new zone from within the traVRsal Constructor UI in Unity
* Placing an object
  * Now let's assume there is a prefab called "Plant" in the `Pieces` folder
  * Create a new Object Layer "Objects"
  * Select the `Object` tile (blue rectangle) form the Deco tile set
  * Select the `Insert Tile` (yellow image frame) from the Tiled toolbar, hold down the CTRL key to activate snapping and place the object anywhere
  * Enter "Plant" as the `Type`

# Journeys

Journeys define the order of zones through which a player will walk in the world. Two basic approaches are available, which can also be combined:

* manual path: the author of the world specifies the order and the zones are used exactly as they are defined
* procedural: the engine will use all available zones as input, plus any additional constraints, and automatically try to match entries and exits of zones, create automatic variations like rotations of all zones and more to provide variety and unique play-throughs for replayability

If no journey is defined, one will be created automatically with all zones to appear once in the order they were defined.

## How-to

There can be multiple journeys for a world providing different experiences. This feature is not yet exposed though and always the first journey is used. 

A journey is provided into **segments** which are always traversed in the order they are specified. The order inside a segment can either be fixed or random.

A segment consists of components of specific `types`. These are either a reference to a zone or to another segment. Using constraints defines how the components are used by the engine:

* `min`: minimum times the component needs to appear, in case this is a segment reference the components inside the referenced segment will be included this number of times
* `max`: maximum times the component is allowed to appear

The length of a segment is either the number of its components if no length is defined or the specified value. In the latter case the engine will fill the segment with variations of the components as long as they fit and fulfill the constraints.