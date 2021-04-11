# Introduction

To make a world discoverable, metadata needs to be added in the `World.json` file. This includes the following properties:

## Mandatory

* `name`: short concise name for the world, should not be longer than 20 characters
* `shortDescription`: description shown on top of the cover image under the name, should not be longer than 45 characters.
* `coverImage`: name of an image file inside the `Images` folder (e.g. Cover.png), 600 by 920 pixels or compatible aspect ratio, no text as that would cause unreadable overlays
 
## Optional

* `longDescription`: longer description that is shown in the world details view (defaults to short description if not supplied)
* `credits`: information about assets that were created by other people or which require attribution

## World Creators

The creators of a world are listed in the world details. The initial world creator will always be listed. Additional owners can be specified (request through Discord as there is no UI yet).