# FOffroadUnderbodyPatch

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadChassisGround.h`

Sampled chassis contact patch used to describe underbody interaction.

**Referenced by** [FOffroadUnderbodyRegion](FOffroadUnderbodyRegion.md), [UOffroadChassisGroundComponent](UOffroadChassisGroundComponent.md)

## Properties

### LocalPositionCm

Body-local underside point. Areas must partition the underside, not overlap.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Chassis · EditAnywhere · BlueprintReadWrite

### AreaM2

Ground area represented by this sample in square metres.

**Type** · float

**Header initializer** · `.2f`

Chassis · EditAnywhere · BlueprintReadWrite

### WidthM

Width of ground engaged by this sample in metres.

**Type** · float

**Header initializer** · `.4f`

Chassis · EditAnywhere · BlueprintReadWrite
