# Introduction

traVRsal brings natural walking to VR. It is an engine on top of Unity for creating immersive, room-scale experiences utilizing impossible spaces and non-euclidean geometry. Using the SDK, anybody can now easily create such experiences.

This documentation is also available in PDF format: [Download](https://www.wetzold.com/files/documentation.pdf)

# Workflow

traVRsal is a procedural modeler. This means one does not simply place objects into the world but rather utilizes rules and constraints to describe it. There is instant visual feedback though. For level creation multiple programs are involved: 
* the placement of objects is done in a tilemap editor called Tiled
* level metadata, logic, art assets and the final upload are done in the Unity editor with the traVRsal plugin
* preview, simulation and inspection on a screen with mouse and keyboard are done with the locally installed PC version of traVRsal: running as a permanently visible companion during level creation, including auto-refresh for instant feedback
* testing of the final level inside VR (soon)

# First Steps

* [Concepts](Concepts)
* [Installation](Installation)
* [Getting Started](Getting-Started)

# Roadmap

This is just the very beginning, to get the initial creation and publishing flow established. A lot of features will now be built on top of this. More detailed plans and vision documents will be shared soon.

# Contact

Join the [Discord server](https://discord.gg/67fNz4F) for all questions and feedback.

# Known Bugs & Limitations

This is an early alpha version to get feedback and steer the direction of future development. Many things are still rough around the edges. It will help tremendously if you report every error you encounter but also every feature you are missing to the Discord SDK channel.

* levels cannot yet be tested in VR, the app will release later in July
* only very few nodes are available right now and your feedback will help to fill the gaps
* shaders need to support stencils to be visible through transitions
* transparent objects are not visible through transitions
* switching to game mode does not allow to move with cursor keys for some reason (it works in the editor)
* incorrect JSON files will cause the editor to become stuck
* auto-refresh sometimes does not load the newest packaged assets, restarting the editor solves this
* gizmos are sometimes misaligned or shine through geometry
* the minimum tile count in a grid right now is 4 due to a limitation with maze generation
* deleting the Levels folder will spam the Unity console with errors if the Publish UI of the traVRsal SDK is still open
* custom interactions are not possible yet (only premade Button for now)
* sky boxes are not yet supported 
* audio is not assigned to correct mixer channels yet 
