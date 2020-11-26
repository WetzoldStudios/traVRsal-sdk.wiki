# Introduction

Since the game uses a world adhering to physics rules basically anything can be a weapon. The main component to consider is `Damage Inflictor`. It can be added to enemies, to the environment (e.g. electric fence) or to the player (melee attacks).

# Creating a Gun (Player)

In the most simple form, a gun consists of a handheld piece and something that is shot out of it, typically a bullet. In that case, the bullet would be the `Damage Inflictor` which would trigger when it collides with a valid `Damageable` object.

The gun is something one can grab. As of now VRIF needs to be imported in order to create valid `Grabbables`. VRIF also is used to model hand-poses, remote grabbing settings, grab points and more.

If a gun is to be shot by the player, it should have a `VRIF Raycast Weapon` component with `Reload Method` set to `Infinite Ammo`.

The remaining important component is the `Projectile Shooter`. It takes care of actually shooting bullets with the correct settings and the reloading. The `Raycast Weapon` `On Shoot Event` should then be hooked up to the `Projectile Shooter` `Fire` method. The `Bullet` prefab can be anything but should contain a `Damage Inflictor` component.

# Creating a Turret (Enemy)

Continuing from what [Targets, Enemies & AI](Targets,-Enemies-&-AI) explained, the basic component setup for a turret is:

* `Enemy Behaviour` linking to the respective Bullet Hell Managers
* `Damage Inflictor` stating the Damage dealt
* `Player Detector` to react to the player
* `Projectile Shooter` which is triggered for every `x` command in a Bullet Hell Manager frequency pattern