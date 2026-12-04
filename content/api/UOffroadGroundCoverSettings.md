# UOffroadGroundCoverSettings

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadGroundCover.h`

Inherits from · UDeveloperSettings

Defines which instanced meshes flatten, bury or remain fixed under wheels.

Worked example · [Configure grass and small rocks](../authoring/foliage.md)

## Properties

### Rules

Unlisted meshes stay fixed. First matching tagged rule wins, then first matching mesh rule.

**Type** · TArray &lt; [FOffroadCoverRule](FOffroadCoverRule.md) &gt;

Wheel interaction · EditAnywhere
