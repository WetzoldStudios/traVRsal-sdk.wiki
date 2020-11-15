# Introduction

The vast majority of VR games today uses one or multiple of the below locomotion techniques:

* teleportation: instantly jumping to a different place, like "beaming" in Star Trek
* dash: a sub-form of teleportation where the traversal between the start and end is visible in high-speed
* smooth locomotion: using the joysticks on the controllers to turn and move
* arm swinging: rhythmically moving arms to initiate stepping forward

All these have one thing in common: there is no counter part in real life. They are all made up to cater to the fact that the play area is limited but the game world is not.

Natural walking describes a new locomotion technique where the player actually walks around in the virtual world and if done right, does not realize he is confined to the small play area anymore by using intelligent level design and seamless portals. This method fits great to environments that are in close quarters or hallways as these provide many natural turns. Open worlds should rather use [Redirected Walking](Redirected-Walking).

# Mechanics

traVRsal has extensive support for natural walking by utilizing invisible portals. This allows multiple zones to be overlayed onto each other and then switched when the player crosses predefined transition points.