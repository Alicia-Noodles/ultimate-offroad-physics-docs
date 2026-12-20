# AOffroadTerrainAuthoring

**Class** · UltimateOffroadPhysicsEditor  
Header: `Private/OffroadTerrainAuthoring.h`

Inherits from · AActor

Place this editor-only actor at a patch origin to convert; move its gizmo to paint the target.

## Properties

### SourceLandscape

Landscape selected as the geometry and layer source.

**Type** · TObjectPtr &lt; ALandscapeProxy &gt;

Conversion · EditAnywhere

### CompatibleMeshMaterial

Material suitable for the generated deformable mesh.

**Type** · TObjectPtr &lt; UMaterialInterface &gt;

Conversion · EditAnywhere

### AssetPath

Content Browser destination for the generated terrain asset.

**Type** · FString

**Header initializer** · `TEXT("/UltimateOffroadPhysics/Terrain/DA_GroundPatch")`

Conversion · EditAnywhere

### GridCells

Number of terrain cells along the configured grid axes.

**Type** · int32

**Header initializer** · `128`

Conversion · EditAnywhere

ClampMin `16` · ClampMax `256`

### SpacingM

Distance between ground samples in metres.

**Type** · float

**Header initializer** · `.25f`

Conversion · EditAnywhere

ClampMin `0.05` · ClampMax `1`

### MaterialLayerOrder

Mapping order for the Landscape material layer weights.

**Type** · TArray &lt; FName &gt;

Conversion · EditAnywhere

### Target

Terrain receiving brush strokes.

**Type** · TObjectPtr &lt; [AOffroadAuthoredTerrain](AOffroadAuthoredTerrain.md) &gt;

Target · EditAnywhere

### Channel

Soil property affected by the brush.

**Type** · [EOffroadGroundPaintChannel](EOffroadGroundPaintChannel.md)

**Header initializer** · `EOffroadGroundPaintChannel::Depth`

Brush · EditAnywhere

### RadiusM

World-space brush radius in metres.

**Type** · float

**Header initializer** · `2`

Brush · EditAnywhere

ClampMin `0.1`

### Falloff

Controls blending from the centre to the edge of a stroke.

**Type** · float

**Header initializer** · `.5f`

Brush · EditAnywhere

ClampMin `0` · ClampMax `1`

### Opacity

Fraction of the target value applied by each dab.

**Type** · float

**Header initializer** · `1`

Brush · EditAnywhere

ClampMin `0` · ClampMax `1`

### Value

Desired value for the selected paint channel.

**Type** · float

**Header initializer** · `.6f`

Brush · EditAnywhere

### LayerIndex

Layer affected by a composition stroke.

**Type** · int32

**Header initializer** · `0`

Brush · EditAnywhere

### Status

Result of the most recent editor operation.

**Type** · FString

Status · VisibleAnywhere

## Functions

### ConvertPatch

Converts the selected terrain patch using the editor tool's settings.

```cpp
void ConvertPatch()
```

Conversion · CallInEditor

### CreateCompatibleMaterial

Creates a material suitable for the terrain patch conversion workflow.

```cpp
void CreateCompatibleMaterial()
```

Conversion · CallInEditor

### PaintStamp

Applies the configured soil paint stamp to the target ground.

```cpp
void PaintStamp()
```

Brush · CallInEditor

### RebuildTarget

Rebuilds the ground targeted by this editor tool.

```cpp
void RebuildTarget()
```

Target · CallInEditor
