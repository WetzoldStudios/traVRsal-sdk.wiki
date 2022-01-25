# Introduction

This section assumes you have a basic understanding of the major [concepts](Concepts), have successfully [installed](Installation) all required components and the `Load World` button in the traVRsal studio is visible. The goal of this exercise is to make you familiar with the basic workflow, files and folders, conventions and to create a first world, utilizing many of the available concepts. It is intended to be read from top to bottom.

There is also a [video play-through](https://www.youtube.com/watch?v=Nxhwb2gT_xk) available to make following along easy (some terms have been renamed in the meantime).

# Hello World

## Basic World

We start of by creating an empty world in Unity. This should always be done through the `traVRsal/Setup` window as it will create the required folders and descriptors for you. Open it and enter "Test" (or anything you like) for the world key. Then press `Create New World`.

Under the `Assets folder` there is now a new folder called `Worlds`. It contains the `_Tiled` directory which you should not touch and a folder with the name of your world showing the basic structure of any world.

How you structure your project outside the `Worlds` folder is completely up to you. Use scenes to visualize your prefabs or put all in the default scene or no scene at all. traVRsal only considers what is in `Worlds`.

In the root, there is a `World.json` file which is the most important descriptor file. It contains references to all used map files, meta data about your world and much more. For a detailed explanation check the Reference section later.

Underneath are multiple folders, each with a special purpose. The folder names are a convention and cannot be changed. You can create sub-folders in these as needed.

* `Audio/Effects`: sound effect files to be played ad-hoc
* `Audio/Music`: music files to be played in the background
* `Audio/Voice`: voice-over files
* `Data`: map files for the zones, an optional `Config.world` file listing all the map files in use
* `Images`: images and textures used when direct image references are possible in a world
* `Logic`: logic graphs of `XNode` and `Flow Canvas`
* `Materials`: shaders and materials
* `Pieces`: object prefabs and meshes
* `Sceneries`: scenery prefabs

You can store files referenced by the items in folders somewhere outside the `Worlds` folder if wanted. Due to the reference they will still be pulled into the final package correctly. An example would be image files for materials, where the material file must be in the `Materials` folder but the images can be anywhere.

## First Test

The default world that the SDK created can already be viewed. Open the `traVRsal studio`, load the world now and play around with it. 

You will see the world from a top-down perspective and the studio UI. Using the `A` & `D` keys you can switch between the zones. Using `W` & `S` you can switch between floors, should there be multiple.

With the mouse the scene can be inspected. Hold the `left mouse button` to rotate, the `middle mouse button` to pan and the `wheel` to zoom.

The top bar contains all main functions to add additional overlays, switch the play area size to check if the world scales correctly, pause/continue the game, reload with specific settings and more.

The bar on the left-hand side shows data about the world, the current zone and floor, as well as the layers (which correspond to the layers in the Tiled map files and spawn rules) and variables. Layers can be toggled on and off. Try it out! Variables support the same, providing a convenient way to test logic without having to interact with objects (e.g. buttons) all the time.

The bottom of the screen will show if there are any errors or warnings that you need to take care of (traVRsal will detect more than 170 different issues). Errors must always be resolved. Warnings can also happen if for example spawn rules do not find a fitting target. Depending on your world, this might not be an issue. 

One warning will initially be shown stating that the world has not been packaged yet. Let's get to this now.

## Time For Change

traVRsal studio will automatically detect changes you make to your world and reload. Let's test this. Select zone 3 (one with a labyrinth) and switch back to Unity. One really nice way to work is to have the studio open on one side of the screen and Unity on the other (in case you have one of those wide screens or two screens).

There are two types of changes you should be aware of as they influence the workflow: 
* changes to descriptors and map files: reload automatically
* changes to all other files like objects and materials: reload automatically after doing a packaging step

Let's start with the first one. Open the `World.json` file in the root of your world folder. In the first `Replacements` entry change the materials from `/Base/Bricks` to `/Base/Concrete`. traVRsal studio should now show the walls with concrete instead of bricks. Magic! Now a bit more fancy to show what else is possible. Change the same entry to `/Base/Concrete,*,/Base/Bricks`. This instructs the studio to use concrete all the way up until the last tile, which should use bricks instead.

Now on to second type of change. Say we don't want to reuse an existing material but create one ourselves. Inside the `Materials folder`, create a new material called "Walls". Give it some easy to recognize color like green. Now use this one in the replacements section, like so: `Walls,*,/Base/Bricks`. If you reference something from within your world, there is no need to fully qualify the path. traVRsal will do that automatically.

In traVRsal studio the view will reload and will show... errors. And some walls have gone missing. Click on the `Errors` button to see what's going on. The material `/HelloWorld/Walls` is not found. Since Unity uses packaged assets, also traVRsal will need to do so in this case. Let's package.

Open the `traVRsal` menu and select `Publisher`. In case you work on multiple worlds in parallel, it has multiple packaging modes. You will typically leave it on `Intelligent` which will do all the magic for you. The label in this mode will change whenever you change something, indicating a packaging step is needed. Click `Package` now.

The first time you do so it will take a while for Unity to process all assets and shaders. Subsequent calls are much faster. And now, voila. Once finished, traVRsal studio will reload and there are no more errors and warnings but green walls instead. Change the color to red and press package. Much faster now.

## Zone Construction

Inside the Data folder is an `Intro.tmx` file. It should automatically open Tiled when you double-click it and display a top-down view of the zone. The black lines represent walls. The purple one is a transition. The `Start` block is where the player will walk into the zone initially.

In the lower right corner two tile sets are shown: `Master` and `Deco`. Master contains all the basic building blocks like walls, ground, floor, ceiling, transitions, items, buttons or lamps. Deco contains items for decoration like images, scenery or arbitrary objects. Both are shipped with traVRsal and installed automatically into your Worlds folder.

The top left shows the different active layers. Each group layer (yellow folder icon) is a floor inside the zone. Underneath can be object or tile layers. Tile layers make it easy to paint a big area with the same tile. Object layers allow to place individual tiles and add additional properties per tile. This will be important later.

To see an effect quickly, select the `Transitions` layer. Then press `S` to switch to object selection mode. Now it's possible to move the purple transition around with the mouse. Hold the `CTRL key` while moving the mouse to snap the object to the grid, which is very important. Move the transition one grid tile up. The press `CTRL+S` to save. The transition has now moved to the new location in traVRsal studio.

## Walls, Properties

Next up let's change the actual world. First, we'll make the wall run all across to the other side (later we'll also put a door in it). To do so, select the `Walls2` layer, then the single wall (third tile in Master), rotate it to the right once and place it into the grid space above start. Voila, the wall is now complete.

While we are at it, click on any layer and then again on `Walls2`. On the left side in the inspector you will now see a couple of `Custom Properties`. These can be specified for many entities and traVRsal will use this as additional information when creating the world. One interesting property is `ConnectToCeiling`. Deactivate it and save. Since tiled is a top-town editor, you can only draw the tiles for the first tile layer. All the ones above can be created procedurally by traVRsal through rules. One of these rules is the `ConnectToCeiling` which will repeat the tile vertically.

To target a specific vertical layer for an object, the `Y` property can be used. Click the `+` icon in the bottom left corner to add a new property to the layer. Enter `Y` as the name and `int` as the type. Put in `2` for the value and save. The wall is now offset to the middle of the zone. Activating `ConnectToCeiling `again will now only fill the area above height 2.

Looking at the other properties, you can also see one for `Materials`. This should make it clear to you how `Replacements` work. In here there is the string `[walls]` defined and in the replacement we target this exact string to give it an actual material. You can of course also enter the materials right here and remove the replacement section. This is up to you. If specific materials should be easily tweak-able throughout the world and appear in multiple zones it is typically faster though to use a replacement.

## Auto-Scaling and Anchors

One thing you might have already noticed is that Tiled only shows a 3 by 3 grid, while the world is 4 by 4 wide. This is because of auto-scaling. As a rule of thumb you should try to design your zones with the lowest possible grid size. Once traVRsal supports 3 by 3 zones in the future, then all these worlds will be playable. Otherwise the players will need a bigger play area to accommodate the needed tile count.

While the scaling is very sophisticated, it cannot do everything automatically due to ambiguity. Custom properties help traVRsal to do the right thing. If you select the `Walls2` layer again, you will see an Anchor property. The first part is for horizontal, the second part for vertical anchoring inside the grid. `-1,0` means that the whole layer should be anchored to the left exterior wall. Let's see this in action. 

In traVRsal studio, press `F2` to bring up the `Play Area Settings` and in the second one enter `7` as `horizontal tile count` and select it. You can see that the wall is still only 1 tile away from the exterior wall. Now delete the anchor property of the `Walls2` layer. The wall suddenly jumps one grid tile to the right. This is due to even spacing of the objects when adapting from a tile count of 3 to a tile count of 7. To force the wall or any other object back to its position, use anchors. 

Now switch back to play area 1 and let's put a door into the wall.

## Doors & Variables

Create a new `Object Layer` first and call it `Objects` (or whatever you like). Drag it onto the `Floor 0` to make sure it is on the current floor. Select the new layer and press `T` to go into tile placement mode. I often makes sense to also press the `Hide Other Layers` Button to make editing easier as it hides all other objects.

Select the `Door` from the `Master` tile set and (while holding down CTRL like always) put it above the start grid tile. Once placed, click the `Rotate Right` button once to make it face the wall. This will, for reasons only Tiled knows, move the door one grid down, so move it up again (holding CTRL, just as a reminder). Save and voila, we have a door.

The next task is to open it somehow. The default door already comes with an example behavior that simply hides the door. To do so, variables are used. In the traVRsal studio, select `Variables` on the left side. Initially, the only registered variable is `lights`. You can change the variable directly by activating and removing the check mark.

In the Tiled editor, select the door. An empty custom property `Variable` already exists. Enter `door` and save. traVRsal will now display a second variable which will hide the door if activated. Players don't have a variable menu though to change variables (and neither should they). They need other means of affecting it. This is where your creativity comes into play. It could be changed by moving something, pulling a lever or pressing a button or anything you can imagine. Let's use the default button in this example.

From the `Master` tile set select the `Button` and put it next to the door (rotate 90 degrees). Enter `door` as the variable in its properties. While there also add the `int` property `Y` with value `2` and `string` property `Anchor` with value `0,1` which will ensure the button is at a reasonable height and always next to the door. Voila. The players can now press the button to open the door.

## Custom Objects

Since this is just a sample door, let's create our own. For the sake of this example we'll only use a big box but of course you can create the door of your dreams as well.

A great tool to model inside Unity is ProBuilder which can be installed as a package. For now, create a new 3D cube with the scale (0.5, 2, 0.05). The pivot point will be in the center, which is not what traVRsal is expecting by default. It's very easy to adjust though. Create a new `Empty Game Object` in the scene, name it `MyDoor` and move the cube under it as a child. Set the position of the cube to `(0.25, 1, 0.025)` which basically moves it exactly half of its width/height/depth. Selecting `MyDoor` will show that the pivot position is now `front bottom left`, which is exactly the default for traVRsal objects. Hint: a great help for aligning objects correctly is to activate the Unity grid and set the grid size to 0.5.

Drag the `MyDoor` object from the scene into the `Pieces` folder to create a prefab with the same name. Exchange the `Type` stated in Tiled for the door from `/Base/Door` to `MyDoor`. After saving, the door will suddenly disappear in traVRsal studio and two warnings appear, that the prefab could not be found. This is due to the packaging which we did not do yet. From the Unity menu, open `traVRsal/Publisher`. Click the `Package` button. traVRsal studio will automatically reload again and the door is there.

One thing is still broken compared to the old door and can be seen when deactivating the `Objects` layer in the studio. The wall seems to occupy the same space as the door, except for the bottom-most tile. You might have even wondered earlier why there suddenly was no wall anymore after placing the door. The explanation is a custom attribute. Click on the single wall (third icon) in the `Master` tile set. In the inspector one property will stand out: `SkipOccupied: /Base/Door`. This will cause wall tiles to skip spaces where also the other named object is located, in this case the door, effectively punching a hole. Since we changed the Type of the door, the first suspicion could be we broke the SkipOccupied detection. traVRsal will actually check for both, the new AND the old type though, and effectively one tile is punched through already. 

The reason is different: the engine does not know the height yet of the object and thinks it is only one tile. To change this, open the door prefab and add an `Extended Attributes` component to it. In there open the `Specs` and set a `height` of `4`. Package and voila, all wall tiles are now correctly omitted.

## Custom Logic

The door does not open anymore though when toggling the variable in the traVRsal studio since our own door does not come with any behaviors yet. Let's start with a pre-made component we can customize and afterwards add some custom nodes as well.

Open the `MyDoor` prefab and click on `Add Component` on the root object. Under `Scripts/traVRsal.SDK` all packaged components are shown. Select `Mover` and enter `(0,2,0)` for the direction. Add a second component `VariableListener` to make sure our door listens to all variable changes and select `CALL_REACTORS` as action. Package and voila. The door moves up and down depending on the state of the variable.

Now the node-based approach. Delete both components again and add an `X Node Graph` instead. In the `Logic` folder of the world, right click and select `Create > traVRsal > Logic Graph`. This will create an asset that can actually be reused across multiple objects now. Name it `Door`. In the node canvas right-click and select `Events > On Bool Variable Change`. Enter` door` as the `Var Name`. Drag a connector line from `On Change` to somewhere on the canvas and select `Flow > Switch Condition`. Connect the `Bool Value` to `Condition`. From `If True` drag again and select `Objects > Tween Position`. For `Pos` enter `(0, 2, 0)`, for `Duration` set `3` and activate `Relative`. Create another `Tween Position` node by dragging from `If False` and use the same settings except for `Pos` use `(0, -2, 0)` and optionally set a shorter `Duration` of `0.5` to add some drama. Assign the graph to the `X Node Graph` of the `MyDoor` and package. Voila, the door moves as before, but now with custom nodes that can be tweaked in many details.

## Procedural Labyrinths

If you navigate to zone 3 there is a labyrinth. There is no corresponding TMX file in the data folder though, so either this is a zone which is reused from another world or a generated one. To check let's go back to Tiled and select the `Transitions` layer and then the purple transition in the lower left corner.

In the properties inspector there are a couple of interesting properties:

* `MazeZones`: the name of a zone(s) to act as labyrinth templates
* `MazeTransitions`: the number of zones to be generated out of the templates
* `TargetZone`: the name of the zone to follow after the labyrinth. A special name is `[exit]` marking the end of the world.

The `/Base` world already contains a couple of labyrinth blueprints that can be used. It's of course also easily possible to create these on your own. Feel free to play around with the `MazeTransitions` and see the effects on the world in the traVRsal studio.

## Spawning

We now have the basic outline of the world but other than that it is rather empty. `Spawn Rules` allow to do procedural placement of objects filling the world with details quickly.

In the world descriptor add a new `spawnRules` section and for convenience let's reuse a fungus from the `Pyramid` world.

```json
"spawnRules": [
    {
        "key": "Fungus",
        "objectKeys": [
            "/Pyramid/Fungus"
        ]
    }
]
```

Reloading the world will now show a couple of fungus on the floor. There are tons of options now. The most noteworthy are the `AmountType` and `Restrictions`. The `AmountType` can either be the `TOTAL` number of items to spawn (default 10), e.g. 4 secret keys, which are then spread out over the world, or a `PERCENTAGE` depending on the zone size (100% being on all tiles) or a `PROBABILITY` (between 0-100) how likely a spawn should be.

Restrictions allow to limit where objects can be put. Two prominent ones are `corner` and `deadend`. Multiple restrictions are also possible. The following extension to our spawn rule will now only put fungus into all dead-ends and also spawn two different kinds of fungus due to adding another `objectKey`.

```json
"spawnRules": [
    {
        "key": "Fungus",
        "objectKeys": [
            "/Pyramid/Fungus",
            "/Pyramid/Fungus2",
        ],
        "amountType": "PROBABILITY",
        "amount": 100,
        "restrictions": [
            "deadend"
        ]
    }
]
```

## Audio

Sound comes in three flavors, background music, sound effects and voice. Let's add all three. First, be aware that audio can be muted in the studio in the top bar so if nothing plays, that will be the main reason. Also, in pause-mode no audio will be played.

Background music can be started when entering a zone. When another zone sets a different music file, a cross-fade will be done. Music will only change forward though, so going back to a former zone will not play its music again. In Tiled, go to the zone properties through the menu `Map > Map Properties...`. There add a `String` property `Music` and set `/Base/Nordic Title.wav`. Voila.

Now let's add a custom audio effect when the door opens. In Unity open the `MyDoor` prefab and add the `Audio Player` logic component. Since it is a reactor, also add the `Variable Listener` again and set the `Action` to `Call Reactors`. Now add an `Audio Source` and deactivate `Play On Awake`. If you have an audio file already, import it now, otherwise let's go to the Asset Store and download the free `44.1 General Library` audio pack. From there, use any file, e.g. the `Door_Church_Closing_Locking_01`. Save, package and activate the `door` variable. The door now makes sounds when opening and closing.

There is also the option to have the computer generated voice say arbitrary things, e.g. when opening the door. To do so, add a `speech` section into the world descriptor:

```json
"speech": [
    {
        "event": "VARIABLE_ON",
        "key": "door",
        "text": "It's dangerous to go alone! Take this."
    }
]
```

# Next Steps

* [Learn from existing worlds](https://github.com/WetzoldStudios/traVRsal-worlds)
