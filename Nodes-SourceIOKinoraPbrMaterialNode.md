# Kinora PBR Material

Describes how one Blender material looks in Kinora. The node does not read the Blender shader: only its own values and the linked textures are exported.

| Without links | With maps linked |
|---|---|
| ![Kinora PBR Material node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO_kinora_support/images/nodes/SourceIOKinoraPbrMaterialNode.png) | ![Kinora PBR Material node with linked maps](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO_kinora_support/images/nodes/SourceIOKinoraPbrMaterialNode-linked.png) |

*Category: Kinora. Node ID: `SourceIOKinoraPbrMaterialNode`. Some settings appear only when they have an effect.*

## Inputs

Pink sockets take a **Texture**, grey ones a single **Channel**. A grey input without a link is a number that you type.

| Input | Type | Default | Description |
|---|---|---|---|
| Base color | Texture | — | The color of the surface. |
| Metallic | Channel | 0 | 0 is not metal, 1 is metal. |
| Roughness | Channel | 0.5 | 0 is a mirror, 1 is matte. |
| Normal | Texture | — | A tangent-space normal map. The mesh needs a UV map. |
| Occlusion | Channel | 1 | Ambient occlusion. 1 is unshaded. |
| Emission | Texture | — | The color of the light that the surface gives off. |
| Alpha | Channel | 1 | Opacity, used by the alpha modes *Mask* and *Blend*. |
| Transmission | Channel | 0 | How much light goes through, as in glass. |
| Thickness (m) | Channel | 0 | Thickness of the glass in metres. 0 is a thin wall. |

A texture linked straight into a grey input gets a [Split Channels](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOTextureSplitChannelsNode) node in between, set to **R**. Move the link to another output of that node if your map is in another channel.

## Outputs

| Output | Type | Description |
|---|---|---|
| Material | Kinora material | Link it to **Materials** on the [Kinora model output](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraModelOutputNode) or on a [Kinora Skin Family](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraSkinFamilyNode). |

## Properties

| Property | Shown | Meaning |
|---|---|---|
| Blender material | always | Required. The material slot that this node stands for. Use one PBR node for each Blender material. |
| Base Color | always | The color. With a map linked, it tints the map. |
| IOR | always | Index of refraction: how strongly the surface reflects, and how glass bends light. |
| Emission color | always | The color of the light. With a map linked, it tints the map. |
| Emission strength | always | Brightness of the emission. **0 by default, so an emission map shows only after you raise it.** |
| Alpha mode | always | *Opaque* ignores alpha, *Mask* cuts holes, *Blend* is see-through. |
| Alpha cutoff | *Mask* | Below this alpha the surface is cut away. |
| Double sided | always | Draws both sides of the faces. On by default. |
| Normal convention | Normal linked | *OpenGL* (Y up) as Blender bakes, or *DirectX* (Y down) as most Source normal maps. |
| Normal strength | Normal linked | How strong the relief is. |
| Occlusion strength | Occlusion linked | How much of the map is used. |
| Metallic, Roughness, Alpha, Transmission, Thickness range | that input linked | What black and white of the map stand for. For a gloss map, set the Roughness range to 1 and 0. |
| Absorption, Absorption distance (m) | Transmission and Thickness in use | The color that light takes in the glass, and after what way. A distance of 0 absorbs nothing. |

## Example workflow

A material with a color, a normal map and a packed mask (occlusion in red, roughness in green, metallic in blue):

1. Pick the Blender material on the node.
2. Link an [Image Source](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOImageSourceNode) with the color to **Base color**, and one with the normal map to **Normal**.
3. Link the mask to [Split Channels](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOTextureSplitChannelsNode), then **R** to **Occlusion**, **G** to **Roughness** and **B** to **Metallic**.
4. Link **Material** to the output.

For glass, set **Transmission** to 1 and **Roughness** near 0. Add **Thickness (m)** for a solid piece.

## Caveats

- **Color space of images.** Set color images to *sRGB* and normal maps to *Non-Color* in Blender. Color maps also accept *Linear Rec.709*.
- **Texture nodes** such as Mix or Resize work on the stored values of an image. A color that comes out of them is taken as sRGB, and is stored with 8 bits.
- [External Texture Source](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOExternalTextureNode) has to be a PNG file for Kinora.
- Typed values of Metallic, Roughness, Occlusion, Alpha and Transmission must be from 0 to 1.
- **Duplicating or re-creating the node** makes a new material file. The old one stays in the folder.
- To clamp a texture, see [Texture clamping](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes#texture-clamping).

Back to [Nodes](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes).
