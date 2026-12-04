# AOffroadDeformableRegion

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadDeformableTerrain.h`

Inherits from · AActor

Registers a local soil region that wheel and chassis contacts can sample, deform, save and restore.

## Properties

### RegionIdentifier

Stable name identifying this soil region during simulation and persistence.

**Type** · FName

**Header initializer** · `TEXT("TerrainRegion")`

Terrain · EditAnywhere · BlueprintReadOnly

### SoilProfile

Default soil parameters used within the region.

**Type** · TObjectPtr &lt; [UOffroadSoilProfile](UOffroadSoilProfile.md) &gt;

Terrain · EditAnywhere · BlueprintReadOnly

### SizeM

Horizontal dimensions of the deformable area in metres.

**Type** · FVector2D

**Header initializer** · `FVector2D(40,12)`

Terrain · EditAnywhere · BlueprintReadOnly

### LayerDepthM

Thickness of soil available to deform above the rigid bed in metres.

**Type** · float

**Header initializer** · `.6f`

Terrain · EditAnywhere · BlueprintReadOnly

### CellSizeM

Distance between adjacent soil simulation cells in metres.

**Type** · float

**Header initializer** · `.125f`

Quality · EditAnywhere · BlueprintReadOnly

### TileCells

Number of simulation cells along each tile edge.

**Type** · int32

**Header initializer** · `16`

Quality · EditAnywhere · BlueprintReadOnly

### MaxAllocatedTiles

Maximum number of soil tiles retained by the region.

**Type** · int32

**Header initializer** · `512`

Quality · EditAnywhere · BlueprintReadOnly

### ActiveDistanceM

Distance in metres within which soil tiles stay active.

**Type** · float

**Header initializer** · `100`

Quality · EditAnywhere · BlueprintReadOnly

### VisualUpdateHz

Maximum number of visual refreshes per second.

**Type** · float

**Header initializer** · `10`

Quality · EditAnywhere · BlueprintReadOnly

### SoilUpdateHz

Target number of soil evolution updates per second.

**Type** · float

**Header initializer** · `120`

Quality · EditAnywhere · BlueprintReadOnly

### VisualTileBudget

Maximum visual tiles processed in one update.

**Type** · int32

**Header initializer** · `8`

Quality · EditAnywhere · BlueprintReadOnly

### bDeformationEnabled

Allow tire and chassis loads to change the soil surface.

**Type** · bool

**Header initializer** · `true`

Terrain · EditAnywhere · BlueprintReadOnly

### EdgeFadeM

Zero for joined whole-map chunks. Standalone patches retain their edge feather.

**Type** · float

**Header initializer** · `1`

Terrain · EditAnywhere · BlueprintReadOnly

### SurfacePalette

Available surface definitions for sampled ground.

**Type** · TArray &lt; [FOffroadSoilSurface](FOffroadSoilSurface.md) &gt;

Source · EditAnywhere · BlueprintReadOnly

### bBakeSourceTerrain

Bake Landscape/static-mesh source on GT once when registering. Not runtime Landscape collision editing.

**Type** · bool

**Header initializer** · `false`

Source · EditAnywhere · BlueprintReadOnly

### SourceSampleSpacingM

Distance in metres between source terrain samples.

**Type** · float

**Header initializer** · `1`

Source · EditAnywhere · BlueprintReadOnly

### SourceChannel

Trace channel used to sample source terrain.

**Type** · TEnumAsByte &lt; ECollisionChannel &gt;

**Header initializer** · `ECC_Visibility`

Source · EditAnywhere · BlueprintReadOnly

### TerrainMaterial

Material applied to the visible deforming surface.

**Type** · TObjectPtr &lt; UMaterialInterface &gt;

Visual · EditAnywhere · BlueprintReadOnly

### SurfaceTint

Colour tint applied to the simulated surface.

**Type** · FLinearColor

**Header initializer** · `FLinearColor(.35f,.22f,.1f)`

Visual · EditAnywhere · BlueprintReadOnly

### bDebugTiles

Draw soil tile boundaries for debugging.

**Type** · bool

**Header initializer** · `false`

Debug · EditAnywhere · BlueprintReadWrite

### bDebugCompaction

Visualize soil compaction state.

**Type** · bool

**Header initializer** · `false`

Debug · EditAnywhere · BlueprintReadWrite

### bDebugHeightGrid

Draw the source and deformed height grid.

**Type** · bool

**Header initializer** · `false`

Debug · EditAnywhere · BlueprintReadWrite

### Visual

Component displaying the current ground surface.

**Type** · TObjectPtr &lt; UProceduralMeshComponent &gt;

Visual · VisibleAnywhere · BlueprintReadOnly

### LastVisualUpdateMs

Measured duration of the last visual update in milliseconds.

**Type** · float

**Header initializer** · `0`

Telemetry · VisibleAnywhere · BlueprintReadOnly

### AllocatedTiles

Number of allocated sparse soil tiles.

**Type** · int32

**Header initializer** · `0`

Telemetry · VisibleAnywhere · BlueprintReadOnly

### AllocatedBytes

Memory occupied by allocated soil data in bytes.

**Type** · int64

**Header initializer** · `0`

Telemetry · VisibleAnywhere · BlueprintReadOnly

### LastBaseBlocksUpdated

Number of underlying ground blocks refreshed in the last update.

**Type** · int32

**Header initializer** · `0`

Telemetry · VisibleAnywhere · BlueprintReadOnly

### BaseVisuals

Generated geometry is never persisted or copied into PIE. Source samples are authoritative.

**Type** · TMap &lt; FIntPoint , TObjectPtr &lt; UProceduralMeshComponent &gt;&gt;

Transient

### TileVisuals

Mesh components showing individual deformed tiles.

**Type** · TMap &lt; FIntPoint , TObjectPtr &lt; UProceduralMeshComponent &gt;&gt;

Transient

### BakedHeightsCm

Sampled source elevations in centimetres.

**Type** · TArray &lt;float&gt;

### BakedNX

Number of baked height samples across X.

**Type** · int32

**Header initializer** · `0`

### BakedNY

Number of baked height samples across Y.

**Type** · int32

**Header initializer** · `0`

### BakedSurfaceIndices

Palette index assigned to each baked surface sample.

**Type** · TArray &lt;uint8&gt;

### BakedOrigin

Origin of the baked source geometry.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

### BakedSize

Dimensions of the baked source region.

**Type** · FVector2D

**Header initializer** · `FVector2D::ZeroVector`

## Functions

### RegisterRegion

Publishes this ground region to the terrain system for physics queries.

```cpp
bool RegisterRegion()
```

Terrain · BlueprintCallable · CallInEditor

### BakeSourceHeights

Samples the source geometry into the region's baseline heights before deformation.

```cpp
bool BakeSourceHeights()
```

Source · BlueprintCallable · CallInEditor

### ResetTerrain

Discards accumulated deformation for this terrain region.

```cpp
void ResetTerrain()
```

Terrain · BlueprintCallable · CallInEditor

### SetDeformationEnabled

Controls whether this region accepts deformation during simulation.

```cpp
void SetDeformationEnabled(bool Enabled)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Enabled` | bool | Requested enabled state. |

Terrain · BlueprintCallable

### QuerySoil

Samples the soil at a world position. Use the returned boolean before reading the output State.

```cpp
bool QuerySoil(FVector WorldPosition,FOffroadSoilTelemetry& State) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `WorldPosition` | FVector | World-space location to sample in Unreal units. |
| `State` | [FOffroadSoilTelemetry](FOffroadSoilTelemetry.md) & | Output soil sample at the requested world position. |

Terrain · BlueprintCallable

### SaveDeformation

Writes the current deformation using this terrain actor's persistence settings or supplied save slot.

```cpp
bool SaveDeformation(const FString& Slot)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Slot` | const  FString & | Equipment slot or save-game slot identifier as indicated by the function. |

Terrain · BlueprintCallable

### LoadDeformation

Restores saved deformation to this terrain actor. Check the result before relying on restored ruts.

```cpp
bool LoadDeformation(const FString& Slot)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Slot` | const  FString & | Equipment slot or save-game slot identifier as indicated by the function. |

Terrain · BlueprintCallable

### ChangeSoilProfile

Changes the soil material profile. Use bResetExisting when the existing deformation should be cleared.

```cpp
bool ChangeSoilProfile(UOffroadSoilProfile* Profile,bool bResetExisting)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Profile` | [UOffroadSoilProfile](UOffroadSoilProfile.md) * | Profile asset of the indicated type. |
| `bResetExisting` | bool | Whether the profile change should clear existing deformation. |

Terrain · BlueprintCallable
