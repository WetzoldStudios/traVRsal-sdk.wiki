# Introduction

The vast majority of VR games today uses one or multiple of the following locomotion techniques:

* `teleportation`: instantly jumping to a different place, like "beaming" in Star Trek
* `dash`: a sub-form of teleportation where the traversal between the start and end is visible in high-speed
* `smooth locomotion`: using the joysticks on the controllers to turn and move
* `arm swinging`: rhythmically moving arms to initiate stepping forward
* `thread-mills`: strap the player into a contraption to keep him physically in one place but allow him to imitate walking in all directions

All these have one thing in common: there is no counter part in real life. They are all made up to cater to the fact that the **play area is limited but the game world is not**.

The above mentioned techniques have one other thing in common: the world moves while the player remains static.

# Natural Walking

Natural walking describes a vastly different locomotion technique where the player actually walks around in the virtual world and if done right, does not realize he is confined to the small play area anymore by using intelligent level design and seamless portals. This method fits great to environments that are in close quarters or hallways as these provide many natural turns.

Using this technique, the player moves, while the world remains static, resulting in **much higher immersion** and guaranteed **no motion sickness** as locomotion is just like in real life.

traVRsal has extensive support for natural walking by utilizing invisible portals. This allows multiple zones to be overlayed onto each other and then switched when the player crosses predefined transition points.

# Redirected Walking

In order to stimulate vast environments although confined to a small play space, redirected walking is a great choice. Contrary to portal transitions where the player moves through the world, with this method the world moves around the player. The big advantage is that the world can be created much bigger and the player can cross large distances.

Typical examples are **elevators, moving platforms, cable cars** etc. The following redirected walking concepts are already supported.

## Gravity 

Letting the player fall small or even big distances can be interesting but also very disturbing. Use with caution. Gravity is automatically applied when there is no ground (either real or through `InvisibleGround` property)

## Elevators

Vertical movement is a very effective means of movement and also a good way to present a new scene to the player inside the same zone. Typically this means utilizing multiple floors.

## Moving Platforms

The more generalized version of elevators are moving platforms, which cannot only move vertically but in any direction. Every non-vertical movement will result in an offset of the world in relation to the play area. traVRsal will correctly keep track of all zone offsets. Through the `Offset` property is defined how far the zones are apart. Zones that are offset from one zone will be assumed to be concurrently visible. 

Moving platforms are defined by a start and end point. The prefab representing the platform must have the `Moving Platform` component assigned. The target is a virtual marker in Tiled of type `/Base/Location` with an optional `LocationId` property (defaulting to the zone name, so you can leave that out if you set use zone names as targets). The `Target Location` in the moving platform component refers to this `LocationId` (and can also be set as a property in Tiled to easily reuse a single moving platform prefab).

## Climbing

It is also possible to use one's hands to grab latches and move that way. Technically this means that the player is moving the world around him, as he will stand still at the same location physically, just like on a moving platform. To initiate climbing the only thing that needs to be done is to place prefabs onto walls that a player should hold on and add a `Climbable` component to each of them.

Climbing inside the same zone requires that the start and end position of the climb should be the same horizontally. Examples are a ladder or a zig-zag course upwards or a full-circle around the zone.

## Teleport

Although this is actually a very unnatural method of walking and typically used in non-free-roaming VR games, there are scenarios where teleport can make sense, e.g. in a space world or as a magic spell.

To teleport, call `GotoZone` either via the `GlobalFeatures` component or as a button property. The parameter is the name of the zone and the switch will be instantaneous.