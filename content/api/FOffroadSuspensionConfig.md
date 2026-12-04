# FOffroadSuspensionConfig

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadVehicleConfig.h`

Per-wheel travel, spring and damping configuration.

**Referenced by** [UOffroadModification](UOffroadModification.md), [FOffroadWheelConfig](FOffroadWheelConfig.md)

## Properties

### SpringRate

SI spring stiffness N/m, used by the Chaos spring-force backend.

**Type** · float

**Header initializer** · `35000`

Suspension · EditAnywhere · BlueprintReadWrite

### DampingRatio

Damping relative to critical damping during compression.

**Type** · float

**Header initializer** · `0.5f`

Suspension · EditAnywhere · BlueprintReadWrite

### ReboundDampingRatio

Damping relative to critical damping during extension.

**Type** · float

**Header initializer** · `-1`

Suspension · EditAnywhere · BlueprintReadWrite

### Preload

Initial spring load applied at the reference position.

**Type** · float

**Header initializer** · `1000`

Suspension · EditAnywhere · BlueprintReadWrite

### MaxRaiseCm

Maximum upward wheel travel from its reference in centimetres.

**Type** · float

**Header initializer** · `20`

Suspension · EditAnywhere · BlueprintReadWrite

### MaxDropCm

Maximum downward wheel travel from its reference in centimetres.

**Type** · float

**Header initializer** · `25`

Suspension · EditAnywhere · BlueprintReadWrite

### RideHeightOffsetCm

Vertical adjustment to the suspension rest position in centimetres.

**Type** · float

**Header initializer** · `20`

Suspension · EditAnywhere · BlueprintReadWrite
