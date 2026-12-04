# FOffroadSuspensionTelemetry

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadSuspension.h`

Sampled wheel suspension state and support forces.

**Referenced by** [FOffroadWheelTelemetry](FOffroadWheelTelemetry.md), [UOffroadMovementComponent](UOffroadMovementComponent.md)

## Properties

### Type

Suspension architecture active in this measurement.

**Type** · [EOffroadSuspensionType](EOffroadSuspensionType.md)

**Header initializer** · `EOffroadSuspensionType::LegacyRay`

Suspension · BlueprintReadOnly

### SpringN

Current elastic spring force in newtons.

**Type** · float

**Header initializer** · `0`

Suspension · BlueprintReadOnly

### DamperN

Current damping force in newtons.

**Type** · float

**Header initializer** · `0`

Suspension · BlueprintReadOnly

### BumpStopN

Force at the compression stop in newtons.

**Type** · float

**Header initializer** · `0`

Suspension · BlueprintReadOnly

### DroopStopN

Force at the extension stop in newtons.

**Type** · float

**Header initializer** · `0`

Suspension · BlueprintReadOnly

### TravelCm

Suspension displacement in centimetres.

**Type** · float

**Header initializer** · `0`

Suspension · BlueprintReadOnly

### RideHeightOffsetCm

Configured vertical offset of the rest position in centimetres.

**Type** · float

**Header initializer** · `0`

Suspension · BlueprintReadOnly

### LoadN

Vertical load carried at the wheel in newtons.

**Type** · float

**Header initializer** · `0`

Suspension · BlueprintReadOnly

### AxleOrientation

Orientation of the simulated axle for rig presentation.

**Type** · FRotator

**Header initializer** · `FRotator::ZeroRotator`

Suspension · BlueprintReadOnly

### HubOffsetCm

Displacement of the wheel hub from its reference pose in centimetres.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Suspension · BlueprintReadOnly

### SpringMountWorld

Location of the spring mount in world space.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Suspension · BlueprintReadOnly
