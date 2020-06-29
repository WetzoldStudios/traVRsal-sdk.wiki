# Panels

## Layers

Layers correspond to the layers in your tilemap and can be toggled on or off. Behind each layer name is the number of objects contained in it. Only the layers for the current floor are shown.

## Variables

Variables can be toggled on or off. Combos will show their target order.

# Controls

## Mouse

* `Left Button`: Rotate View
* `Middle Button`: Move View
* `Wheel`: Zoom

## Keyboard Shortcuts

* `A` or `Left`: Previous Room
* `D` or `Right`: Next Room
* `W` or `Up`: Next Floor
* `S` or `Down`: Previous Floor
* `F-Keys`: As shown in toolbar
* `Alt-Left` : Hide UI
* `Escape` : Close any open pop-ups

# Gizmos

When activating gizmos in the editor, the following overlays are provided:

* `Play Area`: red outline on ground level
* `Navigation`: a solidly colored area showing the detected nav-mesh inside each room
* `Position Information`: an indicator per grid tile about the detected properties there
  * red sides: closed wall
  * small red circle on top: closed ceiling
  * all sides white: no spawning on this tile
  * green side: transition to next room
  * yellow side: transition to previous room
  * crossed out tile: dead-end
  * bigger red square at bottom: closed ground
  * green arrow: direction to next room
  * yellow arrow: direction to previous room