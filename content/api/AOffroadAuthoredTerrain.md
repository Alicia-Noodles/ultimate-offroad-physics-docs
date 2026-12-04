# AOffroadAuthoredTerrain

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadAuthoredTerrain.h`

Inherits from · AActor

One authoritative grid, multiple render chunks. Physics never changes resolution with visual LOD.

**Referenced by** [AOffroadTerrainAuthoring](AOffroadTerrainAuthoring.md)

## Properties

### Terrain

Baked geometry, material and painted soil used by this ground actor.

**Type** · TObjectPtr &lt; [UOffroadTerrainAsset](UOffroadTerrainAsset.md) &gt;

Terrain · EditAnywhere · BlueprintReadOnly

### bEnableSimulation

Register this grid for physical terrain contact.

**Type** · bool

**Header initializer** · `true`

Terrain · EditAnywhere · BlueprintReadOnly

### Substrate

Collision mesh supporting loads beneath the deformable layer.

**Type** · TObjectPtr &lt; UProceduralMeshComponent &gt;

Terrain · VisibleAnywhere

### Identifier

Stable region name used to match terrain state on load and across peers.

**Type** · FName

**Header initializer** · `TEXT("AuthoredGround")`

Terrain · EditAnywhere · BlueprintReadOnly

### VisualHz

Maximum frequency of deformation mesh refreshes in hertz.

**Type** · float

**Header initializer** · `10`

Quality · EditAnywhere · BlueprintReadOnly

ClampMin `1` · ClampMax `30`

### LODDistanceM

Distance in metres at which visual detail starts to decrease.

**Type** · float

**Header initializer** · `25`

Quality · EditAnywhere · BlueprintReadOnly

ClampMin `5`

### MaxRenderChunkCells

Batches whole soil tiles into render sections; apply with Rebuild. Does not change physics spacing.

**Type** · int32

**Header initializer** · `64`

Quality · EditAnywhere · BlueprintReadOnly

ClampMin `16` · ClampMax `64`

### Mesh

Mesh displaying the current soil surface.

**Type** · TObjectPtr &lt; UProceduralMeshComponent &gt;

Terrain · VisibleAnywhere · BlueprintReadOnly

### RenderTriangles

Triangle count in the rendered terrain.

**Type** · int32

**Header initializer** · `0`

Telemetry · VisibleAnywhere · BlueprintReadOnly

### UpdateMilliseconds

Time spent on the most recent visual update in milliseconds.

**Type** · float

**Header initializer** · `0`

Telemetry · VisibleAnywhere · BlueprintReadOnly

## Functions

### Rebuild

Regenerates the authored ground from its current settings. Use after changing the render layout.

```cpp
bool Rebuild()
```

Terrain · CallInEditor · BlueprintCallable
