# Frequently Asked Questions

## Can I use C# to code my logic?

While there are ways to load C# code at runtime this is not something I currently consider production quality across many possible different deploy targets (PC, Quest, VR...). It is also very low-level as it leaves all the tasks to the developer. Designers are locked out using such a way.

The more reasonable way is either custom pre-made logic or a visual editing tool which creates logic that is interpreted at runtime instead of compiled. traVRsal actually contains both, multiple powerful logic components and support for two node-based solutions to really create custom logic, react to events and influence objects in the scene.

## How can I contribute or give feedback?

As of now the Discord channel is the best way to get into the conversation.

## Can there be multiple people working on a single world?

Yes there is full support for multiple owners. There is no UI at this point of time available though so the process to add additional world authors is to contact Robert through Discord.

## Why is the required Unity version so high?

While traVRsal tries to make things look as simple as possible, the technology under the hood is actually very sophisticated and demanding. Universal Render Pipeline, fast mobile post effects, super efficient batching, addressables, GPU light-baking, Vulkan, modern C#, fast iteration cycles and many more simply require to be in the cutting edge of technology.

Since you only need to use this specific version to create levels this should not be an issue hopefully. And maybe even a nice way to discover new Unity features.

## How can I create bigger rooms consisting of more tiles?

In Tiled open the `Map` menu and select `Resize Map...`. Be aware though that this will limit your player audience to those with bigger available space as their play area might not allow a reasonable experience with more tiles.

## Why is it not possible to install the editor under C:\Program Files...?

The editor will dynamically load data files (asset bundles) from the Internet. To store these, write-access is needed. Apps will not be granted write-access in these special Windows folders and the download will fail therefore.