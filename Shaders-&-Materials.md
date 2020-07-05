It is possible to use custom shaders. There are two cases:

# All-Purpose (Stencilized)

Due to the nature of the impossible spaces with overlapping rooms, all shaders that should be visible through a portal must have stencil support with the predefined properties below:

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

# Special-Purpose

For short-term effects, shaders only visible from specific angles, e.g. standing in a deadend looking out, or in menus everything is possible and there are no restrictions. The shader only needs to be flagged as such, so that traVRsal does not replace it with its default shader.

# Limitations

* Materials and shaders using transparency will only partially work and will not be visible through portals but suddenly pop up once the player crosses one.
* Moving agents will always use the MRTK standard shader, so all properties of this one can be used