# Nodes

The Kinora nodes live in SourceIO's **SourceIO Model Definition** node tree. In Blender, open a node editor, choose **SourceIO Model Definition**, create a node tree, and press **Shift+A**. The Kinora nodes are in the **Kinora** submenu; everything else comes from SourceIO.

![Example Kinora export graph](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO_kinora_support/images/nodes/Example-graph.png)

*A complete graph: one mesh, one material with a color, a packed mask and a normal map, and the output.*

## Kinora nodes

- [Kinora model output](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraModelOutputNode) — collects the model and exports it.
- [Kinora Baked Material](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraBakedMaterialNode) — copies a Blender material, and bakes its nodes into textures.
- [Kinora PBR Material](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraPbrMaterialNode) — describes one material and its textures by hand.
- [Kinora Eye Material](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraEyeMaterialNode) — the material of an eye that turns to look.
- [Kinora Skin Family](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraSkinFamilyNode) — one skin of the model.
- [Kinora Vertex Groups](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraVertexGroupsNode) — the vertex groups of the meshes that are written into the model.
- [Kinora Paw](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraPawNode) — makes a leg of the rig a digitigrade one, which stands on its toes.

## SourceIO nodes that you can use

| For | Nodes | Notes for Kinora |
|---|---|---|
| Meshes | [Geometry](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropGeometryNode), [Model entry](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOModelEntryNode) | Collection merge and vertex animation are not supported. |
| Switchable parts | [Bodygroup](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropBodygroupNode), [Blank bodygroup choice](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropBlankNode) | A geometry can be used in one bodygroup only. |
| Eyes | Eyeball | Each needs a [Kinora Eye Material](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraEyeMaterialNode). |
| Attachments | [Attachment](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropAttachmentNode) | Needs an armature. |
| Shape keys | [Flex rules and controllers](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes#flex-rules) | Optional. A mesh without rules gets a slider for each shape key. Once it has rules, they must drive every shape key that is not muted. |
| Procedural bones | [Helper bone](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOHelperBoneNode), and the axis and aim bones | Jiggle bones are not supported. |
| Rig | [SFM IK rig](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOSfmIkRigNode) and its chains | Written as an editable Kinora rig. |
| Textures | [Texture nodes](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes#textures) | All of them work. See below for clamping. |

VMT materials, VTF Output, LODs, collision, hitboxes, idle sequences and Raw QC belong to the Source 1 output. They do not connect to the Kinora output. Both outputs can share the same geometry in one tree.

## Texture clamping

Textures repeat outside the 0 to 1 UV range. To clamp one, put SourceIO's **Texture Clamp** node (in the **Textures** menu) directly before the material input, and tick **Clamp U**, **Clamp V** or both.

- It has to be the last texture node. If another texture node comes after it, the export stops and names both nodes.
- For a grey input such as Roughness, put it after **Split Channels**.
- Kinora builds from before this feature repeat the texture.

## Files

A model named `props/lamp` is written to your Kinora library like this:

```
My models/models/props/lamp/
    lamp.kmodel2          mesh, skeleton, bodygroups, skins, flexes
    lamp.krig2            only with an SFM rig
    materials/mat_*.kmat2 one for each Kinora material
    textures/tex_*.ktx2   the textures of the materials
```

Files keep their names, and only those that changed are written again. Files of materials or textures that you removed from the graph stay in the folder.
