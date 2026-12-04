# FOffroadWinchTelemetry

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadRecoveryConfig.h`

Sampled cable state including endpoints, route, tension and winding measurements.

**Referenced by** [UOffroadWinchComponent](UOffroadWinchComponent.md), [UOffroadRecoveryTelemetryComponent](UOffroadRecoveryTelemetryComponent.md)

## Properties

### bAttached

True while the cable has a connected target.

**Type** · bool

**Header initializer** · `false`

Winch · BlueprintReadOnly

### bBroken

True when the cable has broken under load.

**Type** · bool

**Header initializer** · `false`

Winch · BlueprintReadOnly

### bEndpointInvalid

True when a previously selected endpoint cannot be resolved.

**Type** · bool

**Header initializer** · `false`

Winch · BlueprintReadOnly

### CableLengthM

Paid-out cable length in metres.

**Type** · float

**Header initializer** · `0`

Winch · BlueprintReadOnly

### ExtensionM

Stretch beyond the paid-out length in metres.

**Type** · float

**Header initializer** · `0`

Winch · BlueprintReadOnly

### TensionN

Measured tensile load on the cable in newtons.

**Type** · float

**Header initializer** · `0`

Winch · BlueprintReadOnly

### MotorForceN

Force supplied by the winch motor in newtons.

**Type** · float

**Header initializer** · `0`

Winch · BlueprintReadOnly

### WindingSpeedMps

Measured speed of cable winding in metres per second.

**Type** · float

**Header initializer** · `0`

Winch · BlueprintReadOnly

### MotorWorkJ

Mechanical work done by the motor in joules.

**Type** · float

**Header initializer** · `0`

Winch · BlueprintReadOnly

### ContactsCm

Ordered cable contact positions in world centimetres.

**Type** · TArray &lt; FVector &gt;

Winch · BlueprintReadOnly

### StartCm

Cable source position in world centimetres.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Winch · BlueprintReadOnly

### EndCm

Cable target position in world centimetres.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Winch · BlueprintReadOnly
