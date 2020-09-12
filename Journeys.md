# Introduction

Journeys define the order of zones through which a player will walk in the world. Two basic approaches are available, which can also be combined:

* manual path: the author of the world specifies the order and the zones are used exactly as they are defined
* procedural: the engine will use all available zones as input, plus any additional constraints, and automatically try to match entries and exits of zones, create automatic variations like rotations of all zones and more to provide variety and unique play-throughs for replayability

If no journey is defined, one will be created automatically with all zones to appear once in the order they were defined.

# How-to

There can be multiple journeys for a world providing different experiences. This feature is not yet exposed though and always the first journey is used. 

A journey is provided into **segments** which are always traversed in the order they are specified. The order inside a segment can either be fixed or random.

A segment consists of components of specific `types`. These are either a reference to a zone or to another segment. Using constraints defines how the components are used by the engine:

* `min`: minimum times the component needs to appear, in case this is a segment reference the components inside the referenced segment will be included this number of times
* `max`: maximum times the component is allowed to appear

The length of a segment is either the number of its components if no length is defined or the specified value. In the latter case the engine will fill the segment with variations of the components as long as they fit and fulfill the constraints.