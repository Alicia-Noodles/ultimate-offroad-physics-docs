# UOffroadLandscapeGroundData

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadLandscapeGround.h`

Inherits from · UDataAsset

Stores authored terrain data consumed by the Landscape ground actor.

**Referenced by** [AOffroadLandscapeGround](AOffroadLandscapeGround.md)

## Properties

### Samples

Dimensions of the source sample grid.

**Type** · int32

**Header initializer** · `505`

Source · EditAnywhere

### SourceSpacingM

Source sample spacing in metres.

**Type** · float

**Header initializer** · `2`

Source · EditAnywhere

### HeightsCm

Baked source elevations in centimetres.

**Type** · TArray &lt;float&gt;

Source · EditAnywhere

### HeightDetail

Additional authored relief applied to the base surface.

**Type** · [FOffroadGroundHeightDetail](FOffroadGroundHeightDetail.md)

Source · EditAnywhere

### Surfaces

Surface profiles available to this baked landscape.

**Type** · TArray &lt; [FOffroadSoilSurface](FOffroadSoilSurface.md) &gt;

Soil · EditAnywhere

### SurfaceIndices

Index identifying the surface profile at each sample.

**Type** · TArray &lt;uint8&gt;

Soil · EditAnywhere

### SoilPaint

Authored depth, strength and moisture at each soil sample.

**Type** · TMap &lt;int32, [FOffroadSoilPaintSample](FOffroadSoilPaintSample.md) &gt;

### Material

Base material applied to generated landscape geometry.

**Type** · TObjectPtr &lt; UMaterialInterface &gt;

Material · EditAnywhere

### HeightDetailMaterial

Material used to display fine height relief.

**Type** · TObjectPtr &lt; UMaterialInterface &gt;

Material · EditAnywhere

### DistantMaterial

Equivalent shading beyond the near material's relief fade. Optional.

**Type** · TObjectPtr &lt; UMaterialInterface &gt;

Material · EditAnywhere

### DistantHeightDetailMaterial

Material used for distant terrain with authored height detail.

**Type** · TObjectPtr &lt; UMaterialInterface &gt;

Material · EditAnywhere

### DistantMaterialStartM

Viewing distance in metres at which the distant material takes over.

**Type** · float

**Header initializer** · `50`

Material · EditAnywhere

ClampMin `0`

### bRutDepthInVertexAlpha

Write rut depth into vertex alpha for compatible materials.

**Type** · bool

**Header initializer** · `false`

Material · EditAnywhere

### BakedFormat

Format version used to interpret baked terrain data.

**Type** · int32

**Header initializer** · `0`

Terrain Build · VisibleAnywhere

### bBuildDirty

Whether changes require the derived terrain to be rebuilt.

**Type** · bool

**Header initializer** · `false`

Terrain Build · VisibleAnywhere

### BakedRegions

Encoded source blocks loaded as terrain becomes relevant.

**Type** · TArray &lt; [FOffroadBakedGroundRegion](FOffroadBakedGroundRegion.md) &gt;

### BakedPalette

Shared surface palette referenced by the encoded regions.

**Type** · TArray &lt; [FOffroadSoilSurface](FOffroadSoilSurface.md) &gt;

### NativeLandscapeRevision

Landscape revision used to produce the current bake.

**Type** · FString
