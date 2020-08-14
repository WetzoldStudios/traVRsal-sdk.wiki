# Introduction

Providing a constantly growing number of worlds, created by many people all around the world, is challenging technology-wise. traVRsal tries to hide the underlying necessary complexity as much as possible. It might still be interesting though to understand what is actually going on to understand flows or potential issues.

# World Data

Each world is packaged as an Addressable which is an asset bundles where content can be accessed with a specific key. This allows for easy reuse between  worlds. Worlds are stored on a central server.

# Involved Systems & Components

![](Images/SystemArchitecture.png)

# World Instantiation Flow

When a world is loaded for the player, a big number of steps are performed. The most important ones are outlined below:

![](Images/LoadFlow.png)