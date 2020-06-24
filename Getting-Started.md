# Introduction

This section assumes you have successfully installed all required components and the `Load Level` button in the traVRsal editor is visible. The goal of this exercise is to make you familiar with the basic workflow, files and folders, conventions and to create a first level utilizing many of the available concepts.

# Hello World

## Basic Level

We start of by creating an empty level in Unity. This should always be done through the `traVRsal/Setup` window as it will create the required folders and descriptors for you. Open it and enter "Test" (or anything you like) for the level name. Then press `Create New Level`.

Under the `Assets folder` there is now a new folder called `Levels`. It contains the _Tiled directory which you should not touch and a folder with the name of your level showing the basic structure of any level.

In the root, there is a `level.json` file which is the most important descriptor file. It contains references to all used map files, meta data about your level and much more. For a detailed explanation check the Reference section later.

Underneath are multiple folders, each with a special purpose. The folder names are a convention and cannot be changed. You can create sub-folders in these as needed.

* `Audio/Effects`: sound effect files to be played adhoc
* `Audio/Music`: music files to be played in the background
* `Data`: map files for the rooms
* `Images`: images and textures used when direct image references are possible in a level
* `Logic`: Logic graphs of XNode and Flow Canvas
* `Materials`: Shaders and materials
* `Pieces`: Object prefabs and meshes
* `Sceneries`: Scenery prefabs

You can store files references by the items in the folders somewhere else if wanted as due to the reference they will still be pulled into the final package correctly. An example would be image files for materials, where the material file must be in the `Materials folder` but the images files can be anywhere.

## First Test

The default level that the SDK created can already be viewed in the editor. Open the traVRsal application and load the level now. You will see the level from a top-down perspective and the editor UI. Using the `A` & `D` keys you can switch between the rooms. Using `W` & `S` you can switch between floors, should there be multiple.

With the mouse the scene can be inspected. Hold the `left mouse button` to rotate, the `middle mouse button` to pan and the `wheel` to zoom.

The top bar contains all main functions to add additional overlays, switch the play area size to check if the level scales correctly, pause/continue the game, reload with specific settings and more.

The bar on the left-hand side shows data about the level, the current room and floor, as well as the layers (which correspond to the layers in the Tiled map files and spawn rules) and variables. Layers can be toggled on and off. Variables support the same, providing a convenient way to test logic without having to interact with objects (e.g. buttons) all the time.

The bottom of the screen will show if there are any errors or warnings that you need to take care of. Errors must always be resolved. Warnings can also happen if for example spawn rules do not find a fitting target. Depending on your level, this might not be an issue. One warning will initially be shown stating that the level has not been packaged yet. Let's get to this now.

## Time For Change

The editor will automatically detect changes you make to your level and reload. Let's test this and switch back to Unity.

# Next Steps

[Recreating PacMan](Recreating PacMan)
