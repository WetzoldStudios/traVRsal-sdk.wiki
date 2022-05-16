# Introduction

There are multiple measures that can be activated for a world. Depending on which measures are active, one or multiple leader-boards are generated (Best Overall, Best Shooter, Fastest). All leader-boards factor in a combination of time and targets to reward players who complete the objectives.

While playing, data can be shown on the HUD (hand-up display). The `World.json` specifies which HUDs are available.

# Measures

Specifying supported measures influences what leader-boards are shown and what data the game-over screen will present. Available measures are:

* Time (how long the player took to complete the critical path of the world)
* Distance (how far a player walked)
* Targets (if there are items marked as targets)
* Accuracy (when shooting is involved)
* Points (if enemies or collectibles reward points)
* Deaths (how often the player died)

```json
"measures": [
    "Time",
    "Distance",
    "Targets",
    "Deaths"
]
```

## Challenges

When posting a challenge, others can try to beat the achieved measures for that run and have to equal and better in at least one of them. Challenges can be disabled for a world by setting `enableChallenges` to `false` in the `World.json`.

# Configuring HUDs

Any data available through [data binding](Data-Binding) can be shown on the HUD. Huds are available on either hand and on-screen in each corner. Default is `TimeElapsed`. Additional views can be added through the `World.json` file. Switching between hand HUDs happens with the thumbsticks of each controller.

The most interesting HUDs are:

* `AllTargets`: shows a list of all available targets in the world
* `RemainingTargets`: like AllTargets except that targets that are fully collected are removed
* `FirstRemainingTarget`: only shows the first remaining target
* `Points`: collected points
* `AmmunitionRemaining`: amunition as reported by a gun

Example for adding a custom HUD:

```json
"customHuds": [
    {
        "text": "RemainingTargets",
        "subText": "Detected Scrap"
    }
]
```

# Achievements

When reaching certain milestones players can be awarded achievements. The following types are currently supported:

* unlocking a locked world
* unlocking a locked chapter
* reaching a chapter
* finishing a world (finding the exit)

These are specified in the `World.json` file but need to be setup first in the Oculus Store. For that reach out to Impossible Robert on the Discord. The following information needs to be supplied:

* title
* description
* description after unlocking (optional)
* should it be initially visible or secret
* icon (256x256) while locked (optional)
* icon (256x256) when unlocked (optional)