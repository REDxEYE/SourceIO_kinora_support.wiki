# Kinora Skin Family

One skin of the model: a list of materials that take the place of the default ones. Link one node for each skin to the output.

![Kinora Skin Family node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO_kinora_support/images/nodes/SourceIOKinoraSkinFamilyNode.png)

*Category: Kinora. Node ID: `SourceIOKinoraSkinFamilyNode`.*

## Inputs

| Socket | Type | Multi | Meaning |
|---|---|---|---|
| Materials | [Kinora PBR Material](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraPbrMaterialNode) | **yes** | The materials of this skin. The order of the links matters. |

## Outputs

| Socket | Type | Meaning |
|---|---|---|
| Skin family | Skin group | Link it to **Skin families** on the [Kinora model output](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraModelOutputNode). |

## Properties

None.

## How it works

The first skin family is the default one, and lists the materials that the meshes use. In each further skin, the first material replaces the first of the default skin, the second replaces the second, and so on. Materials that are not in the list stay the same in every skin.

| Skin | Material 1 | Material 2 |
|---|---|---|
| 0 (default) | `body` | `cloth` |
| 1 | `body_gold` | `cloth` |
| 2 | `body` | `cloth_red` |

## Example workflow

1. Create a Kinora PBR Material for each default material and for each variant. A variant needs a Blender material of its own, which no mesh has to use.
2. Add a Kinora Skin Family and link the default materials.
3. Add one more for each skin, with its materials in the same order.
4. Link them to **Skin families** on the output, the default one first.

A material that is linked to a skin family is exported with it, so it does not have to be linked to **Materials** as well.

## Caveats

- Every skin needs the same number of materials.
- The first skin may name only materials that the meshes use, each once.
- SourceIO's own [Skin family](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOPropSkinFamilyNode) works too. It names Kinora material files that already exist.

Back to [Nodes](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes).
