# FOffroadBakedGroundRegion

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadLandscapeGround.h`

Cooked source data describing one spatial region of Landscape ground.

**Referenced by** [UOffroadLandscapeGroundData](UOffroadLandscapeGroundData.md)

## Properties

### Start

First grid sample covered by the encoded block.

**Type** · FIntPoint

**Header initializer** · `FIntPoint::ZeroValue`

### Samples

Sample dimensions of the encoded block.

**Type** · FIntPoint

**Header initializer** · `FIntPoint::ZeroValue`

### RawSize

Size in bytes before compression.

**Type** · int32

**Header initializer** · `0`

### Checksum

Integrity checksum used to validate the decoded region.

**Type** · uint32

**Header initializer** · `0`

### Payload

Compressed source samples used when the region loads.

**Type** · TArray &lt;uint8&gt;
