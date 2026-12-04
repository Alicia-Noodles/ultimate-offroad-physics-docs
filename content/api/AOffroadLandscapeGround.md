# AOffroadLandscapeGround

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadLandscapeGround.h`

Inherits from · AActor

Whole-map counterpart of AuthoredTerrain: sparse native soil, shared snapshot, immutable material sampling, and watertight perimeter-preserving chunk LODs.

Worked example · [Paint a physical mud road](../examples/landscape.md)

## Properties

### Data

Offline terrain data consumed by this runtime ground actor.

**Type** · TObjectPtr &lt; [UOffroadLandscapeGroundData](UOffroadLandscapeGroundData.md) &gt;

Ground · EditAnywhere · BlueprintReadOnly

### DeformationSaveSlot

Save slot used for persistent soil deformation.

**Type** · FName

**Header initializer** · `TEXT("RecoveryWildsGround")`

Ground · EditAnywhere

### UpdateMilliseconds

Duration of the latest visual update in milliseconds.

**Type** · float

**Header initializer** · `0`

Telemetry · VisibleAnywhere · BlueprintReadOnly

### UpdatedChunks

Number of terrain chunks refreshed in the latest update.

**Type** · int32

**Header initializer** · `0`

Telemetry · VisibleAnywhere · BlueprintReadOnly

### Chunks

Mesh components displaying the current terrain chunks.

**Type** · TArray &lt; TObjectPtr &lt; UProceduralMeshComponent &gt;&gt;

### Steps

Selected sampling stride for each visual chunk.

**Type** · TArray &lt;int32&gt;

### BakedVisualCellCm

Visual cell size used to build source geometry in centimetres.

**Type** · float

**Header initializer** · `25`

### PreloadRadiusM

Distance from a streaming source at which nearby regions are prefetched.

**Type** · float

**Header initializer** · `95`

Terrain Streaming · EditAnywhere

ClampMin `10` · ClampMax `300`

### RetainRadiusM

Distance over which a previously active region is retained in metres.

**Type** · float

**Header initializer** · `145`

Terrain Streaming · EditAnywhere

ClampMin `10` · ClampMax `300`

### MaxAsyncRegionLoads

Maximum number of concurrent terrain region loads.

**Type** · int32

**Header initializer** · `2`

Terrain Streaming · EditAnywhere

ClampMin `1` · ClampMax `8`

### bRestoreSavedRutsOnStartup

Restore compatible saved deformation when the map starts.

**Type** · bool

**Header initializer** · `true`

Terrain Streaming · EditAnywhere

### DormantCacheMiB

Memory budget for dormant deformation tiles in mebibytes.

**Type** · int32

**Header initializer** · `32`

Terrain Streaming · EditAnywhere

ClampMin `0` · ClampMax `512`

### StartupRestoredRegions

Number of saved regions restored during startup.

**Type** · int32

**Header initializer** · `0`

Telemetry · VisibleAnywhere · BlueprintReadOnly

### StartupMilliseconds

Time spent initializing terrain at startup in milliseconds.

**Type** · float

**Header initializer** · `0`

Telemetry · VisibleAnywhere · BlueprintReadOnly

### PeakResidentRegions

Highest number of terrain regions simultaneously resident.

**Type** · int32

**Header initializer** · `0`

Telemetry · VisibleAnywhere · BlueprintReadOnly

## Functions

### GetSourceRegionCount

Reports how many source regions the landscape ground actor contains.

```cpp
int32 GetSourceRegionCount() const
```

Ground · BlueprintPure

### BuildPreview

Builds the editor preview of this landscape ground from its authored source.

```cpp
bool BuildPreview()
```

Ground · CallInEditor

### BuildDirtyTiles

Rebuilds terrain tiles identified as changed by the terrain builder.

```cpp
void BuildDirtyTiles()
```

Terrain Build · CallInEditor

### RebuildSoilMaps

Rebakes soil-property data after changing the source paint or layer mapping.

```cpp
void RebuildSoilMaps()
```

Terrain Build · CallInEditor

### RebuildSourceGeometry

Regenerates the source geometry after Landscape height edits.

```cpp
void RebuildSourceGeometry()
```

Terrain Build · CallInEditor

### ValidateTerrain

Runs the terrain validation checks for the selected ground.

```cpp
void ValidateTerrain()
```

Terrain Build · CallInEditor

### ShowBuildStatistics

Displays terrain build and region statistics for this ground.

```cpp
void ShowBuildStatistics()
```

Terrain Build · CallInEditor

### ClearGeneratedCache

Clears generated terrain cache data for this ground.

```cpp
void ClearGeneratedCache()
```

Terrain Build · CallInEditor

### ResetDeformation

Restores the ground to its undeformed baseline.

```cpp
void ResetDeformation()
```

Ground · BlueprintCallable

### SaveDeformation

Writes the current deformation using this terrain actor's persistence settings or supplied save slot.

```cpp
bool SaveDeformation()
```

Ground · BlueprintCallable

### LoadDeformation

Restores saved deformation to this terrain actor. Check the result before relying on restored ruts.

```cpp
bool LoadDeformation()
```

Ground · BlueprintCallable
