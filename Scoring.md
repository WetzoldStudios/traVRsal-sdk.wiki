# Introduction

There are multiple measures that can be activated for a world:

* Time (always active)
* Targets (always active, if there are items marked as targets)
* Accuracy (when shooting is involved)
* Points (if enemies or collectibles reward points)

Depending on which measures are active, one or multiple leader-boards are generated (Best Overall, Best Shooter, Fastest). All leader-boards factor in a combination of time and targets to reward players who complete the objectives.

While playing, data can be shown on the HUD (hand-up display). The `World.json` specifies which HUDs are available.

# Configuring HUDs

Any data available through [data binding](Data-Binding) can be shown on the HUD. Default is `TimeElapsed`. Additional views can be added through the `World.json` file. Switching between HUDs happens with the thumbsticks of each controller.

The most interesting HUDs are:

* AllTargets
* RemainingTargets
* FirstRemainingTarget
* Points
* AmmunitionRemaining

Example for adding a custom HUD: