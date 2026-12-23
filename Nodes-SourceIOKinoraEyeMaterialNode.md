# Kinora Eye Material

The material of an eye that turns to look at a target. The iris is laid over the front of the eyeball, so the UVs of the eye mesh do not matter for it.

![Kinora Eye Material node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO_kinora_support/images/nodes/SourceIOKinoraEyeMaterialNode.png)

*Category: Kinora. Node ID: `SourceIOKinoraEyeMaterialNode`.*

## Inputs

| Socket | Type | Multi | Meaning |
|---|---|---|---|
| Iris | Texture | no | Required. The whole visible eye: white, iris and pupil, with the pupil in the middle. Its alpha is the noise of the cornea; an image with the same alpha everywhere has none. |
| Cornea | Texture | no | Optional, for textures made for Source's `EyeRefract`: normal in red and green, depth in blue, mask of the iris in alpha. |
| Occlusion | Texture | no | Optional. Darkens the edges of the eye. This one uses the UVs of the mesh. |

## Outputs

| Socket | Type | Meaning |
|---|---|---|
| Material | Kinora material | Link it to **Materials** on the [Kinora model output](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes-SourceIOKinoraModelOutputNode). |

## Properties

| Property | Default | Meaning |
|---|---|---|
| Blender material | | The material on the faces of the eye. The **Eyeball** node needs the same one. |
| Pupil size | 0.5 | 0.5 leaves the pupil as it is painted. 1 is the widest, 0 the narrowest. |
| Iris depth | 0.25 | How deep the iris lies under the cornea. Shown with a Cornea texture. |
| Cornea strength | 1 | Strength of the cornea's normals. Shown with a Cornea texture. |

## Example workflow

![Example graph of one eye](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO_kinora_support/images/nodes/Eye-graph.png)

*One eye. The other one has its own Eyeball and Kinora Eye Material nodes, linked to the same sockets.*

1. Give each eye its own Blender material.
2. Add SourceIO's **Eyeball** node for each eye. Choose the head bone, the material, the center and the diameter, and link it to **Eyeballs** on the Model entry.
3. Set **Iris angle** to about 4 on the character's right eye and -4 on the left.
4. Add a Kinora Eye Material for each eye, choose the same Blender material, and link the iris texture. Both eyes can use one Image Source.
5. Link them to **Materials** on the output, and export.

If the iris comes out too large or too small, change **Iris size** on the Eyeball node. The iris texture covers twice that width.

## How the eyes look around

The export adds two sliders to the model, `eyes_updown` and `eyes_rightleft`, and an attachment named `eyes` between the two eyes. If the model already has them, yours are kept.

In Kinora the eyes follow the view target of the model. Until you set one, it is 64 inches above the ground and 32 inches in front of the model, so the eyes of a much taller or shorter character look down or up.

## Caveats

- Eyeballs work on a Model entry, not on a choice of a bodygroup.
- The mesh needs an armature, and the character has to face -Y in Blender.
- The eyelids do not follow the look.
- The eyes show highlights of the lights, but no reflection of the surroundings.
- The export stops if an Eyeball uses a Kinora PBR Material, or if an eye material has no Eyeball.

Back to [Nodes](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes).
