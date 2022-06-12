# Introduction

There are three types of targets with increasing complexity:

* `Static Targets`: passive, fixed position, can be shot or destroyed or collected (e.g. coins, wooden dummies)
* `Static Enemies`: active, react to the player, can perform actions (e.g. shoot)
* `Moving Enemies`: move also around in the world

All of these types use the basic component `Damageable` and must have the tag `Enemy`. The placement of targets happens manually or through `Spawn Rules`.

# Damageable

Adding this component to a prefab will make it react to the player. Multiple properties are available. The most interesting ones are:

* `Health`: damage the target can withstand
* `Points`: points that will be added to the player's score on destruction
* `Allow Melee`: whether the player can destroy a target with his hands
* `Destroy Action`: simple action that should happen on destruction (Move, Rotate)
 
If the collider of the prefab is not on the same level, a Rigidbody should be added as it will aggregate all colliders.

Player hands will deal 1 damage per 1 second per object. Impact force is not yet measured.

# Shields

Damageables can be augemented with shields using the `Shield` component. These absorb damage before hurting the target, can have varying strength and also regeneration.

# Behavior

Adding the component `Enemy Behavior` will add artificial intelligence to the target. Enemies support three states:

* `Scan`: act passively until they detect the player
* `Investigate`: perform actions for a specific time while the player is still detected (e.g. play a sound)
* `Engage`: if the player is detected long enough, enemies will switch to their engage pattern

In order to detect the player, the component `Player Detector` needs to be added. If the `Enemy Behavior` component has `Track Player` activated, it will rotate into the direction of the player as well.

The different behaviors are specified through individual `Bullet Hell Manager` components. This is a multi-purpose component that originally would fire bullets in patterns ([open examples](https://blog.wetzold.com/2019/01/27/creating-bullet-hell/)) but can also be used to trigger other events like sounds.

There are two basic parameters:
* `Rotation Frequency`: pattern that specifies rotations of an object (e.g. "1500,-30,1500,30" would wait 1.5s, then rotate to -30, wait again and rotate back in an endless loop)
* `Spawn Frequency`: pattern that specifies what actions should be done (e.g. "500,audio" would play the linked audio every 0.5s, or "500,x" would trigger a `Projectile Shooter` component every 0.5s)

# Shooting

Adding the component `Projectile Shooter` will cause an enemy to shoot at the player. The most important attributes are:

* `Bullet`: prefab to spawn
* `Fire Point`: location where the bullet is spawned
* `Audio Source`: sound to be played
* `Damage Inflictor`: optional component containing the damage values and life time of the bullet

# Moving Enemies

These types of enemies are also called `Agents`. In order to make an agent move two steps are needed:

* `Nav Mesh Agent`: add this component with default settings
* `Enemy Behavior`: select a `Movement Type` (Random, Waypoints) 

This will cause the agent to navigate through the world on its own, also crossing zones. It is possible to restrict the zones it will navigate into by setting the `NoAgents` property on zone level.

## Waypoints

Using the `Waypoint` component (e.g. directly in the scenery or placed via Tiled) named locations can be specified. `EnemyBehavior` (and also moving platforms) will optionally accept a comma-separated list of waypoint names to move along.

# Waves

Simple and complex spawning behavior at runtime can be done with the `Wave` component. Typical examples include wave shooters (e.g. zombies attacking) or rythm games (e.g. objects flying toward you) but could also be something like interactable stones falling from the cave ceiling every now and then.

A single wave consists of a spawn pattern and associated spawn rules that define which, where and how objects should be created. Through events waves can be chained.

When spawning into `Sockets`, a never ending supply of a required object can be guaranteed since as soon as the object in the socket is removed, another one will be spawned.

# Health Bars

The data binding `Object Health` contains the health points of the object linked as the `Source Component`. It can be bound to a text field or a slider (e.g. positioned on a world canvas on top of the object). The latter would result in a health bar which depletes the less health the object has.