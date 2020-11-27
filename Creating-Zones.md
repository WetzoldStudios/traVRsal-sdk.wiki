# Introduction

A zone is the place containing all content for a single place in a world that can be as big as your available play space. Zones are connected through either portals or through means of redirected walking like moving platforms.

Zones are subdivided into tiles of equal size that fill the whole play space, resulting in a big rectangle, that does not to be square though. It will be the biggest area possible with the given guardian boundary.

Typically a zone is manually crafted by the world author. Zones can also be used as templates though (virtual property set to true) and be the building blocks for mazes for example. The `Base` world contains multiple such virtual zones for reuse.

# Creating a Zone

A zone corresponds to a TMX file in the `Data` folder. The easiest way to create a new TMX file is to use the Constructor UI from the traVRsal menu in Unity and enter the zone name there.

This will do two things, which can be helpful to know:

* create a new bare-bones TMX file without any portals, just ground, walls and ceiling
* add this TMX file to the list of TMX files in the `Data/Config.world` file to register it, otherwise it would not show up

# Basic Zone Layout

You are completely free on how a zone should look like. Typically there will at least be some ground to stand on and most often also some walls or structures to walk around so that transitions can be placed. A zone could also have no walls but instead consist only of moving platforms connecting it with other zones. Some zones use a surrounding scenery (that is typically located outside the players play space) to make it appear bigger or a skybox to simulate far away surroundings.