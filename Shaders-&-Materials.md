# Introduction

All materials must be URP compatible. If they appear pink in the editor, run the `Edit/Render Pipeline/Universal Render Pipeline/Upgrade Project Materials` command, which typically fixes 90-100% of the issues.

All shaders of non-moving objects will at runtime be switched to `URP/Simple Lit`. Moving objects will use the `MRTK/Standard Shader`. It is recommendable to use these already during object creation in your world if you see discrepancies while testing.

# Custom Shaders

It is possible to use custom shaders. There are two cases:

## All-Purpose (Stencilized)

Due to the nature of the impossible spaces with overlapping zones, all shaders that should be visible through a portal must have stencil support with the predefined properties below:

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

## Special-Purpose

For short-term effects, shaders only visible from specific angles, e.g. standing in a dead-end looking out, or in menus, everything is possible and there are no restrictions. The shader only needs to be flagged as such, so that traVRsal does not replace it with its default shader. This is done by listing the full shader path in the `customShaders` array in `World.json` (e.g. "Shader Graphs/ArnoldStandardSurface").

The `ZoneRestriction` behaviour can be used ensure an object is only visible if the zone it is contained in is active. This will cause potential pop-in effects but ensure the shader does not interfere otherwise with the rest of the world where it should not be seen yet.

# Limitations

* Materials and shaders using transparency will only partially work and will not be visible through portals but suddenly pop up once the player crosses one.
* Moving agents will always use the MRTK standard shader, so all properties of this one can be used
* TextMeshPro is handling stencil values itself and is therefore not compatible
* Terrain is not yet occluded by portals