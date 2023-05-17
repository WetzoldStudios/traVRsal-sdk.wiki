# Introduction

Worlds have a lifecycle attached to them. This ranges from:

* initial development alone
* involving co-developers
* having early testers in a closed environment
* making the workd available to all
* updating a live world
* adding new chapters
* monetizing the world or chapters
* deprecate and delete it

# Testing

Testing a world during development can be done in multiple ways. Using the traVRsal studio will allow to see the world under construction with instant updates upon any change in either Unity or Tiled. This should be the default way of working.

## Third Person

Using `F3` in the studio will toggle between emulation and non-emulation mode. When in emulation mode, a player dummy and his hands will be shown. All agents will react to it and red lines will indicate player detection.

Movement of the agent is done through the same keys as for First Person Desktop below while the right mouse button is pressed. 

## First Person

Pressing `F12` can be used to toggle between studio view and first person game view. While in game view, there are two modes:

### Desktop

If you do not put on a headset, keyboard & mouse controls are active. You cannot steer the individual hands yet but move and rotate the player.

* `W`: Move forward
* `S`: Move backward
* `A`: Move left
* `D`: Move right
* `E`: Left trigger
* `X`: Left grip
* `R`: Right trigger
* `C`: Right grip
* `H`: Toggle hands
* `Left Alt`: Move hands up
* `Left Ctrl`: Move hands down
* `Hold right mouse button`: Rotate with mouse
* `Left Shift + F11`: Toggle fullscreen
* `Left Shift + N`: Toggle player names in multiplayer
* `Left Shift + G`: Toggle gravity

### Emulated VR

Putting on the headset will active VR mode. Supported headsets are right now:

* Oculus Rift
* Oculus Quest connected via Link cable

You can now move around or use the controller sticks for movement (forward/backward/turn). This allows to test the experience remaining seated. Moving through transitions is simplified and might be glitchy and will not represent the final state.

### Actual VR

Once uploaded, a world is only visible to the world owners and remains publicly hidden until released. There are three states:

* `Initial`: World is only visible when logged in as one of the world creators
* `Preview`: World is visible but marked "Lab Preview"
* `Released`: World is done or in a good playable state (and can of course still be extended)

There are three channels available to publish to: 

* `Live`: default channel for publishing, should be used for new unpublished worlds as they are invisible by default
* `Beta`: to be used for released worlds, to test new features or adapt to new capabilities only available in the beta app (currently NOT used)
* `Alpha`: to be used in cases where beta does not contain required features or where short-term restrictions don't allow to use beta (e.g. beta channel in use by a publisher to evaluate traVRsal)

To get access to Alpha or Beta, contact `Impossible Robert` on Discord and send the e-mail adress which is used to log into the Oculus platform to receive an invite.

Each app and editor will be built for a specific channel and the appropriate app needs to be used to access the channel. To switch to a different channel in the headset, go to the [store page](https://www.oculus.com/experiences/quest/3381040775329400/) and select the channel there from the version dropdown.

While on Alpha or Beta, the following additional options are available:

* `Chapters`: To test chapters more easily if they are locked, they can be unlocked right in the app. To do so, hold down `Shift` or `Right Grab` while selecting the locked chapter.
* `Purchases`: To simulate purchase of an item, hold down `Shift` or `Right Grab` while selecting the item to be purchased. This will result in a temporary license without incurring costs.
* `Switch Zones`: Press the `A` button to go to the next zone, the `B` button to get to the previous one.

## Play-Space

The studio allows to test the world with different tile counts and tile sizes to simulate potential player setups. Ensure that different tile counts scale correctly or set a fixed tile count.

# Release

## Target Metrics

Although the Oculus Quest and especially the Quest 2 are very powerful devices, reaching a constant frame rate of 72 frames per second can be challenging. Here are some rules of thumb to be on the safe side when designing. Basically follow standard Unity performance best practices, but especially:

* Mark all objects that don't move `static`
* Use as few different materials as possible
* Use atlas textures
* Reduce texture resolution
* Reduce resolution of secondary textures (normal, metal...) even more
* Reduce vertex count as much as possible and use LODs for hero objects or scenery
* Set mesh compression to highest feasible level
* Reduce number of lights and particle systems
* Combine meshes, especially in sceneries

For mesh combining and atlas creation there are many tools available on the asset store, e.g. [Easy Mesh Combiner MT](https://assetstore.unity.com/packages/tools/game-toolkits/easy-mesh-combiner-mt-scene-mesh-merge-atlasing-support-more-138805)

### Performance Budget (rule of thumb)

* Quest 1: 100K vertices
* Quest 2: 200K vertices

To check this, an easy approximation is to create an empty scene and drag in the scenery and prefabs you intend to use and check the Stats view of the Unity game window.

### Tooling

To see the current FPS and other statistics the [Oculus Metrics Tool](https://developer.oculus.com/downloads/package/ovr-metrics-tool/) is a great help.

## Setting Worlds Live

Please contact Robert via Discord to discuss the procedure to release a new world. We will go through the new world together, check any potential issues and then decide how to proceed. In general keep the following aspects in mind (and imagine you would be a player yourself, what would you expect): 

* Meta data (name, description...)
* Cover image (600 x 920px)
* World version (does not start with a 0 anymore)
* World & Asset keys (should be named nicely for easier reuse)
* Supported play-spaces and tile counts
* Download size (should be below 100 Mb, must be below 200 Mb)
* Game breaking bugs (players should not get stuck)
* Overall quality (no clipping, no overdraw, performance acceptable, nice visuals, good audio)
* Scalability to different play sizes (test with various play-areas or set a fixed tile count)
* Settings & Achievements (define hand huds & measures)
* Diversity (range of NPCs, appealing to all audiences...)

# Monetization

It is possible to sell worlds or individual chapters. This is in early preview and can be tested upon request. The following models are available:

* Sell full world
* Sell individual chapters
* Provide one or more free sample chapters and sell remainder, either full or individually

Sales will happen as in-app-purchases credited to the traVRsal platform. Payouts are then done regularly to world creators. The concrete legal documents will be published once finalized.

When doing a multiplayer session it is sufficient if the host owns the world.