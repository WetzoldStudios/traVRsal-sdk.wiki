# Introduction

The traVRsal Unity plugin is responsible for creating and packaging worlds inside Unity. The tools can be found under the `traVRsal` menu.

# Setup

The setup tool is used to perform initial setup and create new worlds. 

## New World

The world key requires special attention: It must be unique and cannot be changed later after the world is published. Key registration will come shortly.

## Initial Setup & Update

It should also be used to ensure you have the latest state of the assets installed. To do so, click the setup buttons (Tags, Tiled Data...) after an update.

# Publisher

The publisher tool is responsible both for providing the test environment to the editor but also to upload the final world to the server.

## Packaging 

Unity converts assets (objects, materials...) into a special format for each runtime (Windows, Android...) before it can be used. Because of this, a packaging step is necessary so that the editor can load the data in the correct format. Whenever you change an asset, the packaging needs to be repeated. There are three modes available:

* Everything: will package all worlds ready for the editor 
* Intelligent: will constantly monitor the directories and detect which worlds need to be repackaged (recommended)

## Documentation

The world documentation will automatically be generated in the Prepare step. It contains an overview of the available zones, objects, materials, sounds etc. and is a great foundation for other to reuse components but also to get a convenient overview of all assets and keys to perform some cleanup before publishing.

## Misc

After Tiled has been updated or if tilemap files have been edited without Unity being open, TMX files might not have been converted to JSON yet, which is a prerequisite for traVRsal. Using the `Reimport all Tiled files` button will recreate all JSON files. This will automatically be done during the upload step to ensure everything is in order.