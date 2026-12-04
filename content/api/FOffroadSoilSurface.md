# FOffroadSoilSurface

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadSoilProfile.h`

Immutable copies are passed to physics; rendering and contact use the same surface map.

**Referenced by** [AOffroadDeformableRegion](AOffroadDeformableRegion.md), [UOffroadLandscapeGroundData](UOffroadLandscapeGroundData.md)

## Properties

### Parameters

Bearing, shear and deformation parameters for this soil.

**Type** · [FOffroadSoilParameters](FOffroadSoilParameters.md)

Soil · EditAnywhere · BlueprintReadWrite

### Tint

Colour used to identify this soil in authoring or diagnostics.

**Type** · FLinearColor

**Header initializer** · `FLinearColor(.35f,.22f,.1f)`

Soil · EditAnywhere · BlueprintReadWrite

### TireSurface

Identifier from the vehicle's surface library, e.g. Dirt, Gravel or Mud.

**Type** · FName

**Header initializer** · `TEXT("Dirt")`

Soil · EditAnywhere · BlueprintReadWrite
