# FOffroadTireContact

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadTerrainContact.h`

World-space vectors, SI scalars; position alone uses Unreal centimeters. Called synchronously on the physics thread before the ONE tire-force solve.

**Referenced by** [FOffroadWheelTelemetry](FOffroadWheelTelemetry.md), [UOffroadMovementComponent](UOffroadMovementComponent.md)

## Properties

### WheelIndex

Index identifying this wheel in the vehicle configuration.

**Type** · int32

**Header initializer** · `INDEX_NONE`

Contact · BlueprintReadOnly

### bContact

Whether a valid supporting contact was found.

**Type** · bool

**Header initializer** · `false`

Contact · BlueprintReadOnly

### PositionCm

World-space centre of the contact patch in centimetres.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Contact · BlueprintReadOnly

### Normal

Unit normal pointing away from the surface.

**Type** · FVector

**Header initializer** · `FVector::UpVector`

Contact · BlueprintReadOnly

### Forward

Unit direction of tire travel projected onto the contact plane.

**Type** · FVector

**Header initializer** · `FVector::ForwardVector`

Contact · BlueprintReadOnly

### Right

Lateral unit direction on the contact plane.

**Type** · FVector

**Header initializer** · `FVector::RightVector`

Contact · BlueprintReadOnly

### GroundVelocityMps

Velocity of the contacted surface in metres per second.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Contact · BlueprintReadOnly

### NormalLoadN

Force pressing the tire into the surface in newtons.

**Type** · float

**Header initializer** · `0`

Contact · BlueprintReadOnly

### PatchAreaM2

Area over which the wheel load acts in square metres.

**Type** · float

**Header initializer** · `0`

Contact · BlueprintReadOnly

### PatchLengthM

Length of the contact patch along the tire in metres.

**Type** · float

**Header initializer** · `0`

Contact · BlueprintReadOnly

### PatchWidthM

Width of the tire contact patch in metres.

**Type** · float

**Header initializer** · `0`

Contact · BlueprintReadOnly

### MeanPressureKPa

Average pressure over the contact patch in kilopascals.

**Type** · float

**Header initializer** · `0`

Contact · BlueprintReadOnly

### EffectiveRadiusM

Loaded rolling radius of the tire in metres.

**Type** · float

**Header initializer** · `0`

Contact · BlueprintReadOnly

### SlipRatio

Relative difference between tire rolling speed and forward ground speed.

**Type** · float

**Header initializer** · `0`

Contact · BlueprintReadOnly

### SlipAngleRad

Angle between tire heading and contact motion in radians.

**Type** · float

**Header initializer** · `0`

Contact · BlueprintReadOnly

### PressureKPa

Current tire inflation pressure in kilopascals.

**Type** · float

**Header initializer** · `0`

Contact · BlueprintReadOnly

### SurfaceIdentifier

Identifier used to select static tire surface response.

**Type** · FName

Contact · BlueprintReadOnly

### SoilIdentifier

Identifier of the soil sampled by the tire.

**Type** · FName

Contact · BlueprintReadOnly
