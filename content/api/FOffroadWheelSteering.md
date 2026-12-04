# FOffroadWheelSteering

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadSteering.h`

Wheel-specific steering setup within an axle group.

**Referenced by** [FOffroadSteeringTelemetry](FOffroadSteeringTelemetry.md)

## Properties

### Axle

Axle index associated with this wheel reading.

**Type** · FName

Steering · BlueprintReadOnly

### Group

Driver group controlling the measured wheel.

**Type** · FName

Steering · BlueprintReadOnly

### DesiredDegrees

Requested steer angle in degrees.

**Type** · float

**Header initializer** · `0`

Steering · BlueprintReadOnly

### ActualDegrees

Current simulated steer angle in degrees.

**Type** · float

**Header initializer** · `0`

Steering · BlueprintReadOnly

### RateDegreesPerSecond

Current steering angular speed in degrees per second.

**Type** · float

**Header initializer** · `0`

Steering · BlueprintReadOnly

### ContactPoint

World-space position where the wheel contacts the surface.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Steering · BlueprintReadOnly

### Forward

Wheel heading projected onto the contact surface.

**Type** · FVector

**Header initializer** · `FVector::ForwardVector`

Steering · BlueprintReadOnly

### Right

Wheel lateral axis on the contact surface.

**Type** · FVector

**Header initializer** · `FVector::RightVector`

Steering · BlueprintReadOnly

### Normal

Normal of the contacted surface.

**Type** · FVector

**Header initializer** · `FVector::UpVector`

Steering · BlueprintReadOnly

### SlipAngleDegrees

Angle between wheel heading and contact travel in degrees.

**Type** · float

**Header initializer** · `0`

Steering · BlueprintReadOnly

### LateralForceN

Measured lateral tire force in newtons.

**Type** · float

**Header initializer** · `0`

Steering · BlueprintReadOnly

### ContactLoadN

Normal wheel load at this contact in newtons.

**Type** · float

**Header initializer** · `0`

Steering · BlueprintReadOnly

### GroundSpeedMps

Wheel speed relative to ground in metres per second.

**Type** · float

**Header initializer** · `0`

Steering · BlueprintReadOnly
