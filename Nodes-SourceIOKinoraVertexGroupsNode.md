# Kinora Vertex Groups

Picks the vertex groups of the model's meshes that are written into the model, with their weights. They mark regions of the mesh by name.

![Kinora Vertex Groups node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO_kinora_support/images/nodes/SourceIOKinoraVertexGroupsNode.png)

*Category: Kinora. Node ID: `SourceIOKinoraVertexGroupsNode`.*

## Inputs

None.

## Outputs

| Socket | Type | Meaning |
|---|---|---|
| Vertex groups | Kinora vertex groups | Link it to **Vertex groups** on the [Kinora model output](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraModelOutputNode). |

## Properties

| Property | Meaning |
|---|---|
| Refresh | Lists the vertex groups of the meshes of the model that the node is linked to, each with a checkbox. The ticks stay as they are, and are saved with the node. |
| A vertex group | Tick it to write the group into the model. A ticked group that no mesh has any more keeps its place with a warning icon. The export leaves out a ticked group that is missing or has no weight, and warns about it. |

## How it works

Each exported vertex takes the weight of the Blender vertex that it comes from: a vertex that the export splits at a seam or a sharp normal gives the same weight to all its copies. Vertices that are not in the group, or have weight 0, are left out. The groups of several meshes with the same name become one group. Names that differ only by case cannot be exported together.

The names are kept as they are in Blender, and a model has each name once.

Back to [Nodes](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes).
