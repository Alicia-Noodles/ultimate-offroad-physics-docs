# FOffroadDriverCalibration

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadSteering.h`

Maps raw steering and pedal inputs to driving commands.

**Referenced by** [UOffroadMovementComponent](UOffroadMovementComponent.md)

## Properties

### SteeringCenter

Raw input value corresponding to the physical steering centre.

**Type** · float

**Header initializer** · `0`

Controls · EditAnywhere · BlueprintReadWrite

### NegativeLock

Raw input value at negative steering lock.

**Type** · float

**Header initializer** · `-1`

Controls · EditAnywhere · BlueprintReadWrite

### PositiveLock

Raw input value at positive steering lock.

**Type** · float

**Header initializer** · `1`

Controls · EditAnywhere · BlueprintReadWrite

### DeadZone

Input range around centre treated as zero.

**Type** · float

**Header initializer** · `.025f`

Controls · EditAnywhere · BlueprintReadWrite

### CurveExponent

Exponent applied to the calibrated input response.

**Type** · float

**Header initializer** · `1`

Controls · EditAnywhere · BlueprintReadWrite

### DeviceRotationDegrees

Physical controller rotation range in degrees.

**Type** · float

**Header initializer** · `900`

Controls · EditAnywhere · BlueprintReadWrite

### VehicleRotationDegrees

Vehicle steering control rotation range in degrees.

**Type** · float

**Header initializer** · `900`

Controls · EditAnywhere · BlueprintReadWrite

### bInvertSteering

Reverse the sign of calibrated steering input.

**Type** · bool

**Header initializer** · `false`

Controls · EditAnywhere · BlueprintReadWrite
