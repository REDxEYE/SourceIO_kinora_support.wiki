# Kinora Paw

Makes a leg of the SFM IK rig a paw in Kinora: a digitigrade leg, which stands on its toes. SFM has no such leg, so a Source 1 output with the same rig still gets an ordinary one.

![Kinora Paw node](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO_kinora_support/images/nodes/SourceIOKinoraPawNode.png)

*Category: Kinora. Node ID: `SourceIOKinoraPawNode`.*

## Inputs

| Socket | Type | Multi | Meaning |
|---|---|---|---|
| Leg | [SFM IK chain](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOSfmIkChainNode) | no | A chain of the kind **Leg** with a **Toe bone**. |

## Outputs

| Socket | Type | Meaning |
|---|---|---|
| Paw | SFM IK chain | Link it to **IK chains** on the [SFM IK rig](https://github.com/REDxEYE/SourceIO/wiki/Export-Nodes-SourceIOSfmIkRigNode). |

## Properties

None. The bones, the name and the pole target come from the SFM IK chain.

## Example workflow

![Two legs that go through paw nodes](https://raw.githubusercontent.com/wiki/REDxEYE/SourceIO_kinora_support/images/nodes/Paw-graph.png)

1. Press **Detect bones** on the SFM IK rig, or add an SFM IK chain for each leg yourself.
2. Check that each leg has its **Toe bone** set.
3. Drop a Kinora Paw on the link between each leg and the rig.
4. Export, and confirm replacing the rig.

The four bones of a paw follow one another: the start bone is the thigh, the bone after it the shin, the end bone the part from the hock to the ball of the foot, and the toe bone the part that stands on the ground.

## In Kinora

The foot control stands at the ball of the foot. The paw has these channels:

| Channel | What it does |
|---|---|
| `roll` | Rolls the foot over the ball, and past 30 degrees over the tip of the toes. |
| `bank` | Tips the foot onto its inner or outer edge. |
| `heel` | Lifts the hock over the ball. |
| `knee` | Turns the knee about the leg. |
| `fk_ik` | Blends between the pose of the bones and the IK. |

The tip, the back and the edges that the foot rolls and tips on are taken from the mesh: from where the part that the toe bone and the bones below it hold stands on the ground.

## Caveats

- A paw has no toe control of its own: the foot control and its channels move the toe. FK chains and constraints that use the toe control use the toe bone instead.
- The mesh needs vertices on the toe bone or on bones below it.
- Mute the node to get an ordinary leg back.

Back to [Nodes](https://github.com/REDxEYE/SourceIO_kinora_support/wiki/Nodes).
