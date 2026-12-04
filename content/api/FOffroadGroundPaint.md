# FOffroadGroundPaint

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadTerrainAsset.h`

Describes authored paint data for the ground.

**Referenced by** [UOffroadTerrainAsset](UOffroadTerrainAsset.md)

## Properties

### SurfaceType

Replaces the physical surface stratum at this sample. Source uses the authored layer.

**Type** · [EOffroadPaintedSoil](EOffroadPaintedSoil.md)

**Header initializer** · `EOffroadPaintedSoil::Source`

Ground · EditAnywhere · BlueprintReadWrite

### DepthM

Depth scales the entire authored column; zero exposes the rigid substrate.

**Type** · float

**Header initializer** · `.6f`

Ground · EditAnywhere · BlueprintReadWrite

### Strength

Multiplier applied to the source soil bearing strength.

**Type** · float

**Header initializer** · `1`

Ground · EditAnywhere · BlueprintReadWrite

### Wetness

Static moisture fraction at this sample.

**Type** · float

**Header initializer** · `.2f`

Ground · EditAnywhere · BlueprintReadWrite

### LayerWeights

Relative contributions of the configured soil layers at this sample.

**Type** · TArray &lt;float&gt;

Ground · EditAnywhere · BlueprintReadWrite
