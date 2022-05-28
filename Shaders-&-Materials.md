# Introduction

All materials must be URP compatible. If they appear pink in the editor, run the `Edit/Render Pipeline/Universal Render Pipeline/Upgrade Project Materials` command, which typically fixes 90-100% of the issues.

All shaders of non-moving objects will at runtime be switched to `URP/Simple Lit`. Moving objects will use the `MRTK/Standard Shader`. It is recommendable to use these already during object creation in your world if you see discrepancies while testing.

Whenever colors are specified in properties, [HEX/HTML format](https://www.w3schools.com/colors/colors_picker.asp) (e.g. #FFFFFF) is used.

# Skyboxes

There is a big collection of ready-to-use skyboxes available in the [Skyboxes world](https://wetzoldstudios.github.io/traVRsal-worlds/Skybox/). It is also possible to use a custom skybox. This is a normal material in the `Materials` folder of the world with a skybox shader. Supported skybox shaders are: `Skybox/6 Sided` and `Mobile/Skybox`. Alternatively a single color skybox can be used by specifying an HTML color value.

# Lighting

Due to performance there is only one main directional light and ambient lighting. The main light uses pixel lighting. There are no shadows. Additional point lights can be used, but they will use vertex lighting. If light is distributed too broadly, geometry can be subdivided to get better lighting behavior.

* To set the main light, the properties `LightColor` and `LightIntensity` on zone level can be used.
* The ambient light is governed through `AmbientColor` and defines the "base" light that is always on even if the main light is turned off. It mixes with the main light.
* The `BackgroundColor` defines the back plate for the scene if no skybox is used

# Transparency

Materials with shaders using transparency are not supported out of the box and will render incorrectly (with transparency disabled, typically resulting in a white background). The main reason for missing support is that transparent shaders are not visible through portals.

There is a workaround for use-cases that allow such level design: 

* Disable `Adjust Materials` in the `Extended Attributes`: this will make the objects ALWAYS visible even if not in the zone, but they will be rendered with transparency
* Add a `Zone Restriction` component to make the objects only appear when inside their zone: this can lead to pop-in effects

# Render Queue

The engine will determine the render queue automatically. There are very few boundary conditions when this needs to be influenced. Setting the game 
# Custom Shaders

It is possible to use custom shaders. There are two cases:

## All-Purpose (Stencilized)

Due to the nature of the impossible spaces with overlapping zones, all shaders that should be visible through a portal must be **non-transparent** and have stencil support with the predefined properties below:

```
[IntRange] _StencilReference("Stencil Reference", Range(0, 255)) = 0
[Enum(UnityEngine.Rendering.CompareFunction)] _StencilComparison("Stencil Comparison", Float) = 3
[Enum(UnityEngine.Rendering.StencilOp)] _StencilOperation("Stencil Operation", Float) = 0
_StencilWriteMask("Stencil Write Mask", Float) = 255
_StencilReadMask("Stencil Read Mask", Float) = 255
```

```
Stencil {
    Ref[_StencilReference]
    Comp[_StencilComparison]    // equal
    Pass[_StencilOperation] // keep
    ReadMask[_StencilReadMask]
    WriteMask[_StencilWriteMask]
}
```

There is an experimental helper function to "stencilize" any URP shader automatically. Simply select the shader and run `traVRsal/Utilities/Add Stencil Support` (make a backup first). This will add the above snippets automatically.

## Special-Purpose

For short-term effects, shaders only visible from specific angles, e.g. standing in a dead-end looking out, or in menus, everything is possible and there are no restrictions. The shader only needs to be flagged as such, so that traVRsal does not replace it with its default shader. This is done by listing the full shader path in the `customShaders` array in `World.json` (e.g. "Shader Graphs/ArnoldStandardSurface").

The `Zone Restriction` behaviour can be used ensure an object is only visible if the zone it is contained in is active (like for transparent objects). This will cause potential pop-in effects but ensure the shader does not interfere otherwise with the rest of the world where it should not be seen yet.

# Limitations

* Moving agents will always use the MRTK standard shader, so all properties of this one can be used
* TextMeshPro is handling stencil values itself and is therefore not compatible
* Terrain is not yet occluded by portals