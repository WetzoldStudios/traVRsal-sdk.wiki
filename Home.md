# Introduction

traVRsal brings natural walking to VR. It is an engine on top of Unity for creating immersive, room-scale experiences utilizing impossible spaces and non-euclidean geometry.

Using the SDK, anybody can now easily create such experiences, filled with wonders and surprises. To do so, a suite of tools is provided:

* a quick-start and a comprehensive documentation explaining the concepts, possibilities and restrictions
* a local editor to preview and simulate levels on a screen with keyboard and mouse
* a Quest application to play the actual experience (soon)
* a Unity plugin guiding you through the whole process
* support for optional third-party tooling to simplify level creation

# Workflow

For level creation three programs are involved: 
* the placement of objects is done in a tilemap editor called Tiled
* level metadata, logic, art assets and the final upload are done in the Unity editor 
* preview, simulation and inspection are done with the PC version of the traVRsal, running as a permanently visible companion during level creation

# Getting Started

[Concepts](Concepts)
[Installation](Installation)
[Quick-Start](Quick-Start)
[Reference](Reference)

# Roadmap

This is just the very beginning, to get the initial creation and publishing flow established. A lot of features will now be built on top of this. More detailed plans and vision documents will be shared soon.

# Known Bugs & Limitations

This is an early alpha version to get feedback and steer the direction of future development. Many things are still rough around the edges. It will help tremendously if you report every error you encounter but also every feature you are missing to the Discord SDK channel.

* levels cannot yet be tested in VR, the app will release later in July
* switching to game mode does not allow to move with cursor keys for some reason (it works in the editor)