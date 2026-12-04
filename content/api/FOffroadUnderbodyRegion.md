# FOffroadUnderbodyRegion

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadChassisGround.h`

Defines a chassis or axle region that can bear on and drag through soil.

**Referenced by** [UOffroadChassisGroundComponent](UOffroadChassisGroundComponent.md), [UOffroadVehicleConfig](UOffroadVehicleConfig.md)

## Properties

### Name

Identifier used to distinguish the underbody contact region.

**Type** · FName

Chassis · EditAnywhere · BlueprintReadWrite

### Axle

None mounts to the chassis. Named mounts use offsets from the simulated axle midpoint.

**Type** · FName

Chassis · EditAnywhere · BlueprintReadWrite

### Shape

Geometry sampled for contact with soil.

**Type** · [EOffroadUnderbodyShape](EOffroadUnderbodyShape.md)

**Header initializer** · `EOffroadUnderbodyShape::Box`

Chassis · EditAnywhere · BlueprintReadWrite

### LocalPose

Pose of the contact region relative to its body.

**Type** · FTransform

Chassis · EditAnywhere · BlueprintReadWrite

### HalfExtentCm

Capsule axis is local X and the half-length includes the ends.

**Type** · FVector

**Header initializer** · `FVector(40,35,8)`

Chassis · EditAnywhere · BlueprintReadWrite

### RadiusCm

Radius of the contact shape in centimetres.

**Type** · float

**Header initializer** · `15`

Chassis · EditAnywhere · BlueprintReadWrite

### Detail

Sampling detail used to evaluate the region.

**Type** · int32

**Header initializer** · `2`

Chassis · EditAnywhere · BlueprintReadWrite

ClampMin `1` · ClampMax `4`

### Points

Explicit soil-contact samples for this patch.

**Type** · TArray &lt; [FOffroadUnderbodyPatch](FOffroadUnderbodyPatch.md) &gt;

Chassis · EditAnywhere · BlueprintReadWrite
