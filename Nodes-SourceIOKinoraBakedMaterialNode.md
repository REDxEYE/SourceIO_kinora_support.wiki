# Kinora Baked Material

Copies the Principled BSDF of a Blender material to Kinora. Plain numbers and colors are copied as they are. Inputs that nodes drive are baked into textures during the export.

![Kinora Baked Material node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO_kinora_support/images/nodes/SourceIOKinoraBakedMaterialNode.png)

*Category: Kinora. Node ID: `SourceIOKinoraBakedMaterialNode`.*

## Outputs

| Socket | Type | Meaning |
|---|---|---|
| Material | Kinora material | Link it to **Materials** on the [Kinora model output](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraModelOutputNode) or on a [Kinora Skin Family](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraSkinFamilyNode). |

## Properties

| Property | Default | Meaning |
|---|---|---|
| Blender material | | The material to copy. Its surface has to be one Principled BSDF. |
| Resolution | 2048 | Size of the baked textures. |
| A tick for each map | on | The list shows only the inputs that nodes drive. Without the tick, the number or color on the input itself is used. |
| Resolution of a map | Default | Another size for this map only. |
| Occlusion | off | Bakes ambient occlusion from the shape of the meshes that use the material. |
| Alpha cutoff | 0.5 | Shown when nodes drive the alpha and the material is not Blended. |
| Translucency | 0 | Light that shines through thin parts such as ears. Shown with subsurface. Blender has no such input. |
| Thickness, Absorption | 0 | Shown with transmission. Blender has no such inputs. |

## What is copied

| Principled BSDF | Maps | Numbers only |
|---|---|---|
| Base | Base Color, Metallic, Roughness, Normal, Alpha, Diffuse Roughness | IOR |
| Subsurface | Weight | Radius, Scale, IOR, Anisotropy |
| Specular | IOR Level, Tint, Anisotropic, Anisotropic Rotation | |
| Transmission | Weight | |
| Coat | Weight, Roughness, Tint, Normal | IOR |
| Sheen | Weight, Roughness, Tint | |
| Emission | Color, Strength (baked into the color) | |
| Thin Film | Thickness | IOR |

The alpha mode follows the material: opaque when Alpha is 1, **Blend** for a Blended material, and **Mask** otherwise. **Backface Culling** turns the double sided setting off.

## Example workflow

1. Set the material up in Blender as usual.
2. Add a Kinora Baked Material, choose the material, and link it to **Materials** on the output.
3. Untick what you do not need, and choose the resolution.
4. Export. Afterwards, **Export Materials Only** is enough for changes of the look.

## Good to know

- Blender does not respond while it bakes. A map takes a few seconds at 4096, and occlusion much longer.
- A material is baked again only if its nodes, images or meshes changed, or if Blender or the add-on was updated. This also works after a restart.
- The textures are baked for the active UV map, which is the one that is exported. The nodes may use other UV maps, node groups, vertex colors and procedural textures.
- UVs outside of 0 to 1 are wrapped onto the texture.
- A texture that the material tiles needs a larger bake to stay sharp: a 2048 detail map that repeats 4 times has all of its detail only at 8192.
- Your material, meshes and render settings are not changed.

## Caveats

- Needs the Cycles add-on, which is on by default.
- Mix Shader and other shaders in place of the Principled BSDF are not supported, and neither is a Principled BSDF inside a node group.
- Where faces share the same place on the UV map, they share the texture. If the material looks different on them, one of them wins.
- What depends on the view or on lights, such as Fresnel and Layer Weight, cannot be baked faithfully.
- The node bakes the current frame.

Back to [Nodes](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes).
