# Introduction

The traVRsal Unity plugin is responsible for creating and packaging worlds inside Unity. The tools can be found under the `traVRsal` menu.

# Setup

The setup tool is used to perform initial setup and create new worlds. It also hints any additional initial steps you need to do like entering your Creator Key (which you get from www.travrsal.com) into the Project Preferences.

## New World

The world key requires special attention: It must be unique and cannot be changed later after the world is released. In order to ensure there are no two worlds with identical keys these have to be registered on www.travrsal.com and will appear in the list afterwards.

## Maintenance Functions

After an SDK update it is good practice to click the `Update Tiled Data` button once to make sure the latest Master and Deco tmx files are used.

# Constructor

The constructor tool provides often needed actions to manipulate the world files like creating a new zone or adding variables & settings.

# Publisher

The publisher tool is responsible both for providing the test environment to traVRsal studio but also to upload the final world to the server.

## Packaging 

Unity converts assets (objects, materials...) into a special format for each runtime (Windows, Android...) before it can be used. Because of this, a packaging step is necessary so that the studio can load the data in the correct format. Whenever you change an asset, the packaging needs to be repeated. 

In case you are working on multiple worlds there are two modes available:

* Everything: will package all worlds ready for traVRsal studio
* Intelligent: will constantly monitor the directories and detect which worlds need to be repackaged (recommended)

## Verification

After a successful packaging, the size of the created archives will be displayed. This is extremely important to keep an eye on as larger bundles will ask each player of the world to wait longer for the download initially and for each update. As a rule of thumb a world should be at maximum 100Mb in size, better much smaller.

## Documentation

The world documentation will automatically be generated in the Prepare step. It contains an overview of the available zones, objects, materials, sounds etc. and is a great foundation for other to reuse components but also to get a convenient overview of all assets and keys to perform some cleanup before publishing.

# Utilities

A selection of small one-off functions can be found in the `traVRsal/Utilities` menu.

* `Convert to Piece`: will save the currently selected object as a prefab inside the `Pieces` folder
* `Replace Shaders`: will go through all project materials and replace non-transparent shaders with the traVRsal shaders for optimal compatibility
* `Create or Update Folder Image List`: will create or update a `modding.json` (See also [Modding](https://github.com/WetzoldStudios/traVRsal/wiki/Modding) chapter) file with a list of images for the selected folder which can be used for customizing the virtual gallery