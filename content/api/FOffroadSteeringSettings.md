# FOffroadSteeringSettings

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadSteering.h`

Vehicle-level parameters for steering input and geometry.

**Referenced by** [UOffroadSteeringProfile](UOffroadSteeringProfile.md)

## Properties

### DefaultMode

Steering mode selected when the vehicle initializes.

**Type** · [EOffroadSteeringMode](EOffroadSteeringMode.md)

**Header initializer** · `EOffroadSteeringMode::FrontOnly`

Steering · EditAnywhere · BlueprintReadWrite

### AllowedModes

Steering modes the driver may select.

**Type** · int32

**Header initializer** · `1`

Steering · EditAnywhere · BlueprintReadWrite

### AckermannStrength

Blend between parallel steering and inside/outside wheel angle correction.

**Type** · float

**Header initializer** · `1`

Steering · EditAnywhere · BlueprintReadWrite

### CoordinatedPivotFraction

Location of the coordinated turning pivot as a fraction of axle span.

**Type** · float

**Header initializer** · `.58f`

Steering · EditAnywhere · BlueprintReadWrite

### CrabAngleDegrees

Maximum same-direction steering angle for crab travel in degrees.

**Type** · float

**Header initializer** · `24`

Steering · EditAnywhere · BlueprintReadWrite

### CrabMaxSpeedMps

Maximum vehicle speed for crab steering in metres per second.

**Type** · float

**Header initializer** · `2.5f`

Steering · EditAnywhere · BlueprintReadWrite

### ModeChangeSpeedMps

Maximum speed for changing steering mode in metres per second.

**Type** · float

**Header initializer** · `2`

Steering · EditAnywhere · BlueprintReadWrite

### ModeChangeAngleDegrees

Maximum existing steering angle permitted for a mode transition in degrees.

**Type** · float

**Header initializer** · `5`

Steering · EditAnywhere · BlueprintReadWrite

### DeadZone

Input magnitude ignored around the centre position.

**Type** · float

**Header initializer** · `.035f`

Steering · EditAnywhere · BlueprintReadWrite

### InputExponent

Curvature of the steering input response.

**Type** · float

**Header initializer** · `1.25f`

Steering · EditAnywhere · BlueprintReadWrite

### InputFilterSeconds

Time used to smooth changes in steering input in seconds.

**Type** · float

**Header initializer** · `.075f`

Steering · EditAnywhere · BlueprintReadWrite

### bSynchronizeWheelRates

Coordinate wheel angle transitions so wheels reach their targets together.

**Type** · bool

**Header initializer** · `true`

Steering · EditAnywhere · BlueprintReadWrite

### bAllowCountersteerWhileHitched

Allow opposing axle steer while a trailer is hitched.

**Type** · bool

**Header initializer** · `true`

Steering · EditAnywhere · BlueprintReadWrite

### Axles

Steering assignments and angle limits for the vehicle's axles.

**Type** · TArray &lt; [FOffroadSteeringAxle](FOffroadSteeringAxle.md) &gt;

Steering · EditAnywhere · BlueprintReadWrite
