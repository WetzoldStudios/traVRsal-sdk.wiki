# Introduction 

Logic is what makes the experience tick, unique and interesting. Everything that is default in Unity and a [couple of extra components](Unity-Components) can be used freely. Additional logic components are provided by the SDK.

# Ready-Made Logic Scripts

A variety of high-level logic components are already included. Many of these expose events so that they can easily be chained together to create complex logic. Components marked with VL require a `Variable Listener` component on same or higher level):

* `AnimatorTrigger` (VL): Will set parameters of an animator upon variable changes.
* `AudioPlayer` (VL): Will play audio files or change the background music upon variable changes.
* `BlendShapeTrigger` (VL): Will animate a blendshape upon variable changes.
* `BulletHellManager`: Models potentially complex patterns for rotation and spawning (e.g. shooting).
* `Climbable`: Will transform the game object it is assigned to something a player can grab and pull himself up on.
* `Damageable`: Marks an object as capable of receiving damage and potentially destructible.
* `DamageInflictor`: Specifies that the object can damage something else and how much damage it will deal.
* `DataBinding`: Assigns data dyamically to UI elements.
* `Delay`: Waits for a given period and then calls the specified events.
* `Destroy`: Destructs a game object after a given period of time.
* `EnemyBehavior`: Defines complex state based (scan, investigate, engage) behavior for enemies. Will use different attached `BulletHellManager` components per state and supports dealing proximity damage. Can track a player (e.g. a turret). Also used to define the movement behavior of mobile enemies.
* `EnvironmentRetriction`: Checks for the current runtime, memory and performance capabilities and allows to react to the result, e.g. to remove expensive objects.
* `GlobalFeatures`: Contains many methods that can be called from events to perfrom more high level actions, see list below
* `HideOnProximity`: Sets the visibility of a managed game object depending on the proximity with another one.
* `ImageAssignment`: Loads an image at runtime from the world or a URL.
* `ItemTooltip`: Shows a tooltip explaining an item upon first grab.
* `Mover`: Moves an object, either automatically or upon variable changes.
* `MovingPlatform`: Provides a platform the player can step and navigate on, e.g. vertically like an elevator or in any direction to a different zone.
* `OnlyFacingPlayer`: Will activate the attached Renderer only if the player is facing it and make it invisible when viewed from behind.
* `OpenBrowser`: Opens a URL in the system's browser.
* `PeriodicAction`: Activates and deactivates objects, components and colliders periodically.
* `PeriodicAnimator`: Calls an animator in a given interval.
* `PlayerDetector`: Provides information on player visibility.
* `ProjectileShooter`: Responsible for shooting projectiles at runtime, e.g. with a gun.
* `Randomizer`: Adjusts the gameobjects below at runtime. Randomize the position or amount of objects or used components.
* `ReturnToPosition`: Deprecated
* `Rotator`: Rotates an object, either automatically or upon variable changes.
* `Scaler`: Scales an object, either automatically or upon variable changes.
* `SetVariable`: Binds events to variables (ReachedMin, ReachedMax, Toggle) and/or set other variables depending on the input variable. Can also be colled in events to manipulate named variables directly. Optionally plays sound.
* `Shield`: Adds additional protection to a damageable. Will generate shield types which can only be destroyed with the correct weapon. Optional regeneration.
* `SpeechPlayer`: Plays audio files with events for chaining upon completion.
* `StateChanger`: Sets the object into an alternative state for a given duration, altering components and materials.
* `StoryPlayer`: Starts a story playback.
* `TextureCompressor`: Compresses all textures on the game object and its children at runtime.
* `TimeManipulator`: Slows down game time for a specified period of time. Usually triggered through a Variable Action component.
* `TransformAligner`: Keeps another object aligned to this one with a given offset.
* `TriggerReactor`: Triggers an attached variable and can play audio or TTS when an object with a specific tag (e.g. the player) enters a physics trigger. Will optionally validate if another variable is set and only pass if true and also supports delayed activation.
* `VariableListener`: Allows reacting to variable changes in multiple ways. Assignments_Only: Enable/Disable Game Objects, Components and/or colliders. Call_Reactors: Trigger all variable reactor components in child hierarchy. Activate_Object: Activate/Deactivate target/self. Activate_Component: Enable/Disable target component. 
* `Wave`: Allows to spawn objects regularly and in patterns to create enemy waves or any other pattern based behavior like rythm games. Allows to use the full power of spawn rules at runtime.
* `WorldStateReactor`: Enable specified components after the world has been loaded (useful for navigation agents or other components sensitive to incomplete world state)
* `ZoneRestriction`: Enable specified game objects and/or components only if the player is in the same (or specified) zone. Useful for triggering stories or because of Text Mesh Pro due to transparency issues or other objects with custom shaders.

# Generic API

Using the `GlobalFeatures` component it is possible to call a growing number of methods to trigger generic functionality. Available calls are:

* `Destruct`: game object to destroy (which will perform correct unregistering inside the traVRsal engine, contrary to blind Destroy of Unity)
* `GotoZone`: key of zone to jump to
* `LoadWorld`: key of world to load
* `PlayMusic`: key of music to play or "[off]" to deactivate
* `ResetZoneTimer`
* `SetAmbientLightColor`: color value
* `SetLightColor`: color value
* `SetLightIntensity`: value between 0-1
* `SetPassthrough`: temporarily activate or deactivate passthrough
* `ShowTheater`: key of 360° video file

# Variables

Variables represent state. They put a level of abstraction into the world to make it easier to manage. Take a door. Instead of checking if a specific game object has rotated 80 degrees to validate it is open, define a variable `doorOpen` which is either true or false. The door would now only listen to the variable and if it is true, rotate or move or do whatever. The logic designer does not even need to know and the design and logic is nicely separated.

More complex objects can expose multiple reactions. Example elevator: one variable manages the state of the doors (open/closed), the other triggers the movement. Attaching multiple variables to a single piece is possible through variable channels.

## Global Variables

Some variables are already pre-defined. These are:

* `lights` (bool): state of main light
* `ChapterPurchased_KEY` (bool): indication of purchase state of each chapter in case chapters are sold
* `ChapterUnlocked_KEY` (bool): indication of unlock state of each chapter in case chapters are used
* `ZoneTimer_[zone]` (float): continuously counting from 0 to 1 in case a zone defines `AvailableTime`

## Naming

* Including `[zone]` in the variable name will substitute `[zone]` with the index of the zone the variable is used in. This allows to create systems that are confined to a single zone and can easily be repeated in other zones.
* Adding `-[channel]` will designate a variable to a specific input channel, e.g. `Variable-1`
* Putting `[local]` anywhere into the name will mark this variable as a local variable. The `[local]` tag will automatically be stripped so it can also be used without the tag later.
* All variables consisting of exactly 2 components (separated by a -) will be set to local automatically
* `?` can be used inside a three part variable (separated by -, e.g. combo-door-?) which will lead to `?` being replaced by automatically incrementing numbers and a new two-part variable being created (e.g. combo-door)
* Naming a variable `+` will result in a temporary boolean variable which is true, useful e.g. in validation conditions to always pass
* Naming a variable `-` will result in a temporary boolean variable which is false, useful e.g. in validation conditions to always fail

## Combination Variables

### Same-Same

When stating multiple variables in Tiled for the `Variable` property (e.g. "mydoor,newlight"), all of them will be changed at once. Also, they will only evaluate to true if all are true, allowing simple combination scenarios like pressing two levers to make another object visible (e.g. with `VariableListener`).

### Combo

Imagine an Escape Room setting where the player has to activate something in a specific order. This can be done with a special type of variable. Whenever you prefix a variable name with `combo-`, combo behavior will be activated and the variable will only be true if all parts of the combo are also true. In addition, a target sequence can be supplied or randomly generated (which has the advantage that the sequence is different with every play through) so that also the order matters.

Example: Three items must be placed correctly (red, green, blue) on a chess board to activate a door.

Setup: 
* Assign `combo-mydoor-red` to one item
* Assign `combo-mydoor-green` to one item
* Assign `combo-mydoor-blue` to one item
* A new variable `combo-mydoor` is automatically created and can be used on the door
* When all of the three variables are true, the `combo-mydoor` will turn true

Extensions:
* Set `order` to `Random` to have a specific random order in which the variables need to be activated
* Set `order` to `Static` and define a `targetOrder` to have a specific order in which the variables need to be activated
* Restricting the sequence is possible with `TargetCount`, e.g. 2, so that only 2 out of the 3 variables must be activated

### Inverter

Inverter variables affect two or more other variables at the same time. Example scenario: there is a path of 4 tiles a player must cross, but some tiles of the path are rotated up. Next to it are a couple of buttons. Each button will affect two tiles. If a tile was up, it will be rotated down and vice versa. The goal is to observe what each button does and determine a combination where all tiles end up down.

The inverter variable will setup such a puzzle fully automated and different each time.

Tbd

### Cycles

Cycle variables allow to, cycle, between a list of variables with only one of them being true at any time. This is similar to a radio button. Setting a value to the cycle variable will not actually persist that value but will switch the next variable in the sequence to true and all others to false. Once the end of the chain is reached it will start with the first variable again.

Example: A button and two doors.

Setup: 
* Assign `cycle-mydoor-left` to one door
* Assign `cycle-mydoor-right` to one door
* A new variable `cycle-mydoor` is automatically created and can be used on a button
* Whenever the button is pushed one of the doors will open and the other close

Order and TargetCount properties are supported. Setting an individual cycle variable manually will also work and unset all other variables inside the same cycle.

## Initial Values 

Variables will be initialized with the following default values:

* numbers: 0
* booleans: false
* strings: empty 

It is possible to assign values when the world starts. To do so the variable needs to be added to the `initialVariables` section in the world descriptor.

Example:

```json
"initialVariables": [
    {
        "key": "lights",
        "value": false
    },
    {
        "key": "flashlight",
        "value": true
    },
    {
        "key": "combo-door",
        "targetCount": 4,
        "imageFolder": "Glyphs"
    }
]
```
This will cause the main light to be off initially, the flashlight to be on and initialize a combination riddle with the correct images and specify 4 actions must be done in the correct order.

# Restrictions

* You cannot manage the visibility of a game object that contains a renderer. The system will override it again as a by-product of performance optimization. In order to make an object permanently invisible add an empty game object into the hierarchy above and set this one inactive.

# Custom Logic

A powerful node-based logic system can be used to create complex logic. Two systems are available: 

* Flow Canvas: needs to be purchases separately, provides access to nearly all functions of Unity
* XNode: included in SDK, provides a big number of nodes to create logic
* Unity Visual Scripting: powerful and free, experimental state, only read-access to traVRsal variables yet

## Flow Canvas Hints

### Variables

In order to get, set and react to global variables, use the type `DynamicVar` and enter the plain name. At runtime everything will be wired correctly. In order to get a global variable, use the `Get Variable` node and switch it to a linked dynamic variable.

It will be necessary to declare the variable first in the `World.json` to ensure all wiring can be done correctly if the variable is not used on any other pieces that would trigger the registration automatically otherwise.

## Available XNodes

**Events**
* `On Variable Change`
* `On Update`
* `On Enable`
* `On Disable`
* `On Trigger`

**Flow**
* `For Loop`
* `Split`
* `AndMerge`
* `OrMerge`
* `Switch Condition`
* `Chance`
* `Cooldown`
* `Do Once`
* `Wait`
* `Wait Until`
* `Wait While`
* `While True`
* `Stop Logic`

**Objects**
* `Tween Position`
* `Tween Rotation`
* `Tween Scale`

**Strings**
* `Concat String`
* `Split String`
* `Substring`

**Variables**
* `Constant Bool`
* `Constant Int`
* `Constant Float`
* `Constant String`
* `Get Bool Variable`
* `Set Bool Variable`
* `Get Int Variable`
* `Set Int Variable`
* `Get Float Variable`
* `Set Float Variable`
* `Get String Variable`
* `Set String Variable`

**Comparisons**
* `Greater Than (Float)`
* `Greater Equal (Float)`
* `Less Than (Float)`
* `Less Equal (Float)`
* `Equal (Float)`
* `Equal (Int)`
* `Equal (String)`
* `Not Equal (Float)`
* `Not Equal (Int)`
* `Not Equal (String)`
* `And`
* `Or`
* `XOR`
* `Not`

**Calculations**
* `Add Int`
* `Subtract Int`
* `Multiply Int`
* `Divide Int`
* `Modulo Int`
* `Add Float`
* `Subtract Float`
* `Multiply Float`
* `Divide Float`
* `Modulo Float`
* `Add Vector3`
* `Subtract Vector3`
* `Multiply Vector3`
* `Divide Vector3`
* `Remap Float`