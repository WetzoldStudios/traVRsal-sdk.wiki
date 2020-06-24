# Introduction

This section assumes you have successfully installed all required components and the `Load Level` button in the traVRsal editor is visible. The goal of this excercise is to make you familiar with the basic workflow, files and folders, conventions and to create a first level utilizing many of the available concepts.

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

The default level that the SDK created can already be viewed in the editor. Open the app and load the level now.

# Next Steps

[Recreating PacMan](Recreating PacMan)
