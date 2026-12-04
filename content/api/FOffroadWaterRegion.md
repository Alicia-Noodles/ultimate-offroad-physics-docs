# FOffroadWaterRegion

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadWater.h`

Bounded water sample published by a provider for physics queries.

**Referenced by** [AOffroadWaterVolume](AOffroadWaterVolume.md)

## Properties

### Id

Stable identifier for the sampled water region.

**Type** · FName

**Header initializer** · `TEXT("Water")`

Water · EditAnywhere · BlueprintReadWrite

### CenterCm

Centre of the water region in centimetres.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Water · EditAnywhere · BlueprintReadWrite

### Rotation

Orientation of the water region.

**Type** · FRotator

**Header initializer** · `FRotator::ZeroRotator`

Water · EditAnywhere · BlueprintReadWrite

### HalfExtentCm

Half dimensions of the sampled water volume in centimetres.

**Type** · FVector

**Header initializer** · `FVector(500,350,75)`

Water · EditAnywhere · BlueprintReadWrite

### SurfaceFlowMps

Current velocity at the water surface in metres per second.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Water · EditAnywhere · BlueprintReadWrite

### BottomFlowFraction

Fraction of surface current retained at the bed.

**Type** · float

**Header initializer** · `.45f`

Water · EditAnywhere · BlueprintReadWrite

### DensityKgM3

Fluid density used for buoyancy and drag in kg/m³.

**Type** · float

**Header initializer** · `1000`

Water · EditAnywhere · BlueprintReadWrite

### Priority

Priority used when more than one water region contains a point.

**Type** · int32

**Header initializer** · `0`

Water · EditAnywhere · BlueprintReadWrite
