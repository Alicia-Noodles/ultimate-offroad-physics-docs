# FOffroadWaterContact

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadWater.h`

Water sample containing the local surface, depth and flow state.

**Referenced by** [UOffroadMovementComponent](UOffroadMovementComponent.md), [FOffroadWaterTelemetry](FOffroadWaterTelemetry.md), [UOffroadWaterSubsystem](UOffroadWaterSubsystem.md)

## Properties

### bValid

Whether this query found a valid water column.

**Type** · bool

**Header initializer** · `false`

Water · BlueprintReadOnly

### Region

Identifier of the region supplying this water sample.

**Type** · FName

Water · BlueprintReadOnly

### SurfaceZCm

World-space water surface elevation in centimetres.

**Type** · float

**Header initializer** · `0`

Water · BlueprintReadOnly

### DepthM

Water column depth in metres.

**Type** · float

**Header initializer** · `0`

Water · BlueprintReadOnly

### DensityKgM3

Density of the sampled water in kg/m³.

**Type** · float

**Header initializer** · `0`

Water · BlueprintReadOnly

### Submersion

Fraction of the sampled body volume below the surface.

**Type** · float

**Header initializer** · `0`

Water · BlueprintReadOnly

### FlowMps

Local current velocity in metres per second.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Water · BlueprintReadOnly

### RelativeVelocityMps

Velocity relative to the flowing water in metres per second.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Water · BlueprintReadOnly
