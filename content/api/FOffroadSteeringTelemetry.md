# FOffroadSteeringTelemetry

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadSteering.h`

Current steering angles and derived measures from the steering solver.

**Referenced by** [UOffroadMovementComponent](UOffroadMovementComponent.md)

## Properties

### bAdvanced

True while the advanced steering solver supplies wheel angles.

**Type** · bool

**Header initializer** · `false`

Steering · BlueprintReadOnly

### Mode

Active steering mode for this physics step.

**Type** · [EOffroadSteeringMode](EOffroadSteeringMode.md)

**Header initializer** · `EOffroadSteeringMode::FrontOnly`

Steering · BlueprintReadOnly

### RequestedMode

Mode requested by the driver, including pending transitions.

**Type** · [EOffroadSteeringMode](EOffroadSteeringMode.md)

**Header initializer** · `EOffroadSteeringMode::FrontOnly`

Steering · BlueprintReadOnly

### FilteredInput

Driver steering demand after dead zone and filtering.

**Type** · float

**Header initializer** · `0`

Steering · BlueprintReadOnly

### CurvaturePerM

Requested path curvature in inverse metres.

**Type** · float

**Header initializer** · `0`

Steering · BlueprintReadOnly

### EstimatedRadiusM

Turning radius estimated from steering geometry in metres.

**Type** · float

**Header initializer** · `0`

Steering · BlueprintReadOnly

### ActualRadiusM

Turning radius measured from vehicle motion in metres.

**Type** · float

**Header initializer** · `0`

Steering · BlueprintReadOnly

### YawRateRadps

Measured chassis yaw rate in radians per second.

**Type** · float

**Header initializer** · `0`

Steering · BlueprintReadOnly

### BodySlipDegrees

Angle between chassis heading and travel direction in degrees.

**Type** · float

**Header initializer** · `0`

Steering · BlueprintReadOnly

### EffortEstimate

Estimate of steering effort based on tire contact loads.

**Type** · float

**Header initializer** · `0`

Steering · BlueprintReadOnly

### HitchArticulation

Current articulation between truck and attached trailer.

**Type** · FRotator

**Header initializer** · `FRotator::ZeroRotator`

Steering · BlueprintReadOnly

### TurnCenter

Estimated turning centre used by the steering calculation.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Steering · BlueprintReadOnly

### SolverMicroseconds

Time spent calculating wheel steering in microseconds.

**Type** · float

**Header initializer** · `0`

Steering · BlueprintReadOnly

### Wheels

Steering and contact measurements for each wheel.

**Type** · TArray &lt; [FOffroadWheelSteering](FOffroadWheelSteering.md) &gt;

Steering · BlueprintReadOnly
