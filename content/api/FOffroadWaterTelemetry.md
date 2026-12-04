# FOffroadWaterTelemetry

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadWater.h`

Latest vehicle water forces, immersion and intake readings.

**Referenced by** [FOffroadTelemetryFrame](FOffroadTelemetryFrame.md), [UOffroadMovementComponent](UOffroadMovementComponent.md)

## Properties

### Chassis

Water contact state for the vehicle chassis.

**Type** · [FOffroadWaterContact](FOffroadWaterContact.md)

Water · BlueprintReadOnly

### Wheels

Water contact readings for the individual wheels.

**Type** · TArray &lt; [FOffroadWaterContact](FOffroadWaterContact.md) &gt;

Water · BlueprintReadOnly

### BuoyancyN

Resultant buoyancy force in newtons.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Water · BlueprintReadOnly

### DragN

Resultant hydrodynamic drag force in newtons.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Water · BlueprintReadOnly

### TorqueNm

Resultant water torque in newton-metres.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Water · BlueprintReadOnly

### IntakeWorldCm

World position of the intake in centimetres.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Water · BlueprintReadOnly

### DisplacedM3

Current displaced fluid volume in cubic metres.

**Type** · float

**Header initializer** · `0`

Water · BlueprintReadOnly

### BuoyancyFraction

Fraction of the vehicle weight supported by buoyancy.

**Type** · float

**Header initializer** · `0`

Water · BlueprintReadOnly

### WheelDragNm

Torque opposing submerged wheel spin in newton-metres.

**Type** · float

**Header initializer** · `0`

Water · BlueprintReadOnly

### CallbackMicroseconds

Time spent evaluating water forces in microseconds.

**Type** · float

**Header initializer** · `0`

Water · BlueprintReadOnly

### bIntakeSubmerged

Whether the engine intake is currently underwater.

**Type** · bool

**Header initializer** · `false`

Water · BlueprintReadOnly

### bRestartBlocked

Whether water exposure currently prevents engine restart.

**Type** · bool

**Header initializer** · `false`

Water · BlueprintReadOnly
