# Frequently Asked Questions

## Can I use C# to code my logic?

While there are ways to load C# code at runtime this is not something I currently consider production quality across many possible different deploy targets (PC, Quest, VR...). It is also very low-level as it leaves all the tasks to the developer. Designers are locked out using such a way.

The more reasonable way is either custom pre-made logic or a visual editing tool which creates logic that is interpreted at runtime instead of compiled. traVRsal actually contains both, multiple powerful logic components and support for two node-based solutions to really create custom logic, react to events and influence objects in the scene.