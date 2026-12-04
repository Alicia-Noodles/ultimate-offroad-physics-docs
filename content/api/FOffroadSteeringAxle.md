# FOffroadSteeringAxle

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadSteering.h`

Steering configuration for an axle in the rig.

**Referenced by** [FOffroadSteeringSettings](FOffroadSteeringSettings.md)

## Properties

### Axle

Index of the axle controlled by this steering entry.

**Type** · FName

Steering · EditAnywhere · BlueprintReadWrite

### Group

Identifier for axles sharing a steering input.

**Type** · FName

**Header initializer** · `TEXT("Front")`

Steering · EditAnywhere · BlueprintReadWrite

### bFrontGroup

Classify this axle as a front steering group.

**Type** · bool

**Header initializer** · `true`

Steering · EditAnywhere · BlueprintReadWrite

### AngleLimitDegrees

Maximum steering angle for this axle in degrees.

**Type** · float

**Header initializer** · `33`

Steering · EditAnywhere · BlueprintReadWrite

### InputRatio

Multiplier from driver input to this axle's requested steer.

**Type** · float

**Header initializer** · `1`

Steering · EditAnywhere · BlueprintReadWrite

### bReverseCustomDirection

Reverse this group's steer direction in custom mode.

**Type** · bool

**Header initializer** · `false`

Steering · EditAnywhere · BlueprintReadWrite

### TurnRateDegreesPerSecond

Maximum angular speed when steering away from centre in degrees per second.

**Type** · float

**Header initializer** · `95`

Steering · EditAnywhere · BlueprintReadWrite

### ReturnRateDegreesPerSecond

Maximum angular speed when returning to centre in degrees per second.

**Type** · float

**Header initializer** · `125`

Steering · EditAnywhere · BlueprintReadWrite

### HighSpeedStartMps

Vehicle speed at which high-speed steering reduction begins in m/s.

**Type** · float

**Header initializer** · `5`

Steering · EditAnywhere · BlueprintReadWrite

### HighSpeedEndMps

Speed at which the full high-speed angle reduction applies in m/s.

**Type** · float

**Header initializer** · `24`

Steering · EditAnywhere · BlueprintReadWrite

### HighSpeedAngleFraction

Fraction of normal steering lock available at high speed.

**Type** · float

**Header initializer** · `.30f`

Steering · EditAnywhere · BlueprintReadWrite
