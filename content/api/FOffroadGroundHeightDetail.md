# FOffroadGroundHeightDetail

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadSoilModel.h`

Optional authored relief sampled over the coarse terrain, in local centimetres.

**Referenced by** [UOffroadLandscapeGroundData](UOffroadLandscapeGroundData.md)

## Properties

### OriginCm

Local origin of the height-detail grid in centimetres.

**Type** · FVector2D

**Header initializer** · `FVector2D::ZeroVector`

Terrain · EditAnywhere

### Samples

Sample counts along the two grid axes.

**Type** · FIntPoint

**Header initializer** · `FIntPoint::ZeroValue`

Terrain · EditAnywhere

### SpacingCm

Distance between adjacent height samples in centimetres.

**Type** · float

**Header initializer** · `25.f`

Terrain · EditAnywhere

### OffsetsCm

Height displacement at each grid sample in centimetres.

**Type** · TArray &lt;int16&gt;
