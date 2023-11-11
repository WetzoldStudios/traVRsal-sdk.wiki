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

* `A` or `Left`: Previous Zone
* `D` or `Right`: Next Zone
* `W` or `Up`: Next Floor
* `S` or `Down`: Previous Floor
* `F-Keys`: As shown in toolbar
* `Left-Alt` : Hide UI
* `Left-Shift + F9` : Toggle Main Light
* `Left-Shift + F11` : Toggle Fullscreen
* `Escape` : Close any open pop-ups

# Gizmos

When activating gizmos, the following overlays are provided:

* `Play Area`: red outline on ground level
* `Navigation`: a solidly colored area showing the detected nav-mesh inside each zone
* `Position Information`: an indicator per grid tile about the detected properties there
  * red sides: closed wall
  * small red circle on top: closed ceiling
  * all sides white: no spawning on this tile
  * green side: transition to next zone
  * yellow side: transition to previous zone
  * crossed out tile: dead-end
  * bigger red square at bottom: closed ground
  * green arrow: direction to next zone
  * yellow arrow: direction to previous zone
  * thick line: side with explicit no spawning