# UOffroadTerrainAsset

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadTerrainAsset.h`

Inherits from · UDataAsset

A single source grid owns shared chunk borders. Immutable copies go to physics.

**Referenced by** [AOffroadAuthoredTerrain](AOffroadAuthoredTerrain.md)

## Properties

### VerticesX

Number of source vertices along the X axis.

**Type** · int32

**Header initializer** · `65`

Grid · EditAnywhere · BlueprintReadOnly

### VerticesY

Number of source vertices along the Y axis.

**Type** · int32

**Header initializer** · `65`

Grid · EditAnywhere · BlueprintReadOnly

### SpacingM

World distance between neighbouring source vertices in metres.

**Type** · float

**Header initializer** · `.25f`

Grid · EditAnywhere · BlueprintReadOnly

### ChunkCells

Number of grid cells along each mesh chunk edge.

**Type** · int32

**Header initializer** · `16`

Grid · EditAnywhere · BlueprintReadOnly

### Layers

Ordered soil layers available to the terrain painter.

**Type** · TArray &lt; [FOffroadGroundLayer](FOffroadGroundLayer.md) &gt;

Ground · EditAnywhere · BlueprintReadOnly

### MeshMaterial

Compatible material uses UV0 in world metres. Conversion never substitutes a flat material.

**Type** · TObjectPtr &lt; UMaterialInterface &gt;

Appearance · EditAnywhere · BlueprintReadOnly

### BakedUVOriginCm

Whole-Landscape material bakes use normalized proxy bounds. Hand-authored materials use world metres.

**Type** · FVector2D

**Header initializer** · `FVector2D::ZeroVector`

### BakedUVExtentCm

World-space extent of baked material coordinates in centimetres.

**Type** · FVector2D

**Header initializer** · `FVector2D::ZeroVector`

### SourceLandscape

Landscape from which the editable grid was generated.

**Type** · FString

Source · VisibleAnywhere

### HeightsCm

Source heights at grid vertices in centimetres.

**Type** · TArray &lt;float&gt;

### Paint

Per-sample overrides and layer composition.

**Type** · TArray &lt; [FOffroadGroundPaint](FOffroadGroundPaint.md) &gt;

### MaterialLayers

Optional imported Landscape paint: first four weights in vertex RGBA, next four in UV1/UV2.

**Type** · TArray &lt; FName &gt;

Appearance · VisibleAnywhere

### Weights0

First group of baked Landscape material layer weights.

**Type** · TArray &lt; FLinearColor &gt;

### Weights1

Second group of baked Landscape material layer weights.

**Type** · TArray &lt; FVector4f &gt;

### bLandscapeSoilInitialized

Whether soil inputs have been initialized from the source Landscape.

**Type** · bool

**Header initializer** · `false`

## Functions

### Validate

Checks the asset's configuration and collects validation issues in Errors.

```cpp
bool Validate(TArray<FString>& Errors) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Errors` | TArray &lt; FString &gt;& | Output list of validation findings. |

Offroad|Terrain · BlueprintCallable
