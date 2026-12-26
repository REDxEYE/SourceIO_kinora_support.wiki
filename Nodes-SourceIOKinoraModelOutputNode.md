# Kinora model output

The final node of a Kinora export graph. It collects the parts of one model, holds its place in the Kinora library, and has the export buttons. A tree can contain several outputs, each for its own model.

![Kinora model output node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO_kinora_support/images/nodes/SourceIOKinoraModelOutputNode.png)

*Category: Kinora. Node ID: `SourceIOKinoraModelOutputNode`.*

## Inputs

| Socket | Accepts | Multi | Meaning |
|---|---|---|---|
| Models | [Model entry](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOModelEntryNode) | yes | The parts that are always shown. |
| Bodygroups | [Bodygroup](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropBodygroupNode) | yes | Parts with a choice of meshes. |
| Skin families | [Kinora Skin Family](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraSkinFamilyNode) or [Skin family](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropSkinFamilyNode) | yes | The skins of the model. A PBR material linked here gets a Kinora Skin Family node in between automatically. |
| Attachments | [Attachment](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropAttachmentNode) | yes | Named points on bones. |
| Procedural bones | [Helper bone](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOHelperBoneNode), axis and aim bones | yes | Bones that follow other bones. |
| SFM rig | [SFM IK rig](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOSfmIkRigNode) | no | Written as a Kinora rig next to the model. |
| Flex Rules | [Flex rules](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOFlexRulesNode) | yes | Sliders and rules that drive the shape keys. A mesh without rules gets a slider for each shape key; once it has rules, they must drive every shape key that is not muted. |
| Vertex groups | [Kinora Vertex Groups](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraVertexGroupsNode) | yes | The vertex groups of the meshes that are written into the model. Optional. |
| Materials | [Kinora PBR Material](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraPbrMaterialNode), [Kinora Baked Material](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraBakedMaterialNode) or [Kinora Eye Material](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraEyeMaterialNode) | yes | The materials of the meshes. The order does not matter: each belongs to the Blender material picked on it. |

## Outputs

None. This node is the end of the graph.

## Properties

| Property | Meaning |
|---|---|
| Model (`model_path`) | A name such as `lamp` or `props/lamp` in your Kinora library, or the full path of a `.kmodel2` file. The folder button opens a file browser there. The line below shows where the model goes. |

The library is the one set in Kinora's settings, or `Documents/Kinora` when none is set. Each model has a folder of its own, and the name in Kinora is that of the file.

### Buttons

| Button | Action |
|---|---|
| Export Kinora Model | Exports everything. If the model exists, a dialog asks first. |
| Export Materials Only | Replaces the materials and textures of a model that you exported before. The mesh and the rig stay as they are. Materials that the model does not have yet are skipped and named. |

The dialog of **Export Kinora Model** has two options:

| Option | Meaning |
|---|---|
| Replace existing model | On by default when the model exists. |
| Replace existing rig | Off by default: a rig that is already there stays as it is, with the changes that you made in Kinora. The export stops if that rig uses bones that the model no longer has. When on, the linked SFM rig replaces it and those changes are lost. Turn it on after you change the rest pose of the armature or the rig nodes. |

## Example workflow

1. Link a [Geometry](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropGeometryNode) node through a [Model entry](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOModelEntryNode) to **Models**.
2. Link a [Kinora PBR Material](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraPbrMaterialNode) for each material of the mesh to **Materials**.
3. Type a name into **Model** and press **Export Kinora Model**.
4. In Kinora, use **Rescan Library**.
5. Later, change a texture or a value and press **Export Materials Only**.

## Caveats

- **Materials edited in Kinora are overwritten.** Both buttons replace a material file whose content differs from the graph.
- **Size.** Kinora measures in inches. With a unit system set in the scene, Blender units are converted using **Unit Scale**; with the unit system *None*, one unit is one inch.
- **Missing materials.** A mesh material without a PBR node uses the Kinora material file of the same name if the model finds one. Otherwise the export finishes with a warning that names it.
- **Armature.** A model uses one armature. Every vertex needs a weight on it, and bones must not have scale or shear in the rest pose.
- **Rig.** Finger curl sliders, foot roll and constraints other than point, orient, parent and aim are not supported.
- **Duplicating the node** makes a new model: the copy gets its own ID and an empty **Model** field.
- Close model trees before you disable SourceIO. Blender can crash otherwise.

Back to [Nodes](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes).
