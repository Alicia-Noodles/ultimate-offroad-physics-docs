# FOffroadAxleConfig

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadVehicleConfig.h`

Defines an axle group and the wheels belonging to it.

**Referenced by** [UOffroadVehicleConfig](UOffroadVehicleConfig.md)

## Properties

### Name

Axle identifier used in configuration and diagnostics.

**Type** · FName

Axle · EditAnywhere · BlueprintReadWrite

### Suspension

Suspension architecture shared by wheels on this axle.

**Type** · [FOffroadAxleSuspension](FOffroadAxleSuspension.md)

Axle · EditAnywhere · BlueprintReadWrite

### Wheels

Wheel definitions in axle order.

**Type** · TArray &lt; [FOffroadWheelConfig](FOffroadWheelConfig.md) &gt;

Axle · EditAnywhere · BlueprintReadWrite

### bDriven

Allow this axle to receive drivetrain torque.

**Type** · bool

**Header initializer** · `true`

Axle · EditAnywhere · BlueprintReadWrite

### bDrivenInTwoWD

Drive this axle when two-wheel drive is selected.

**Type** · bool

**Header initializer** · `false`

Axle · EditAnywhere · BlueprintReadWrite

### bDrivenInFourWD

Drive this axle when four-wheel drive is selected.

**Type** · bool

**Header initializer** · `true`

Axle · EditAnywhere · BlueprintReadWrite

### TorqueWeight

Relative share of torque sent to this driven axle.

**Type** · float

**Header initializer** · `1`

Axle · EditAnywhere · BlueprintReadWrite

### SteeringAngleDegrees

Negative angles provide counter-steering.

**Type** · float

**Header initializer** · `0`

Axle · EditAnywhere · BlueprintReadWrite

### AntiRoll

Coupling between suspension compression on opposite sides.

**Type** · float

**Header initializer** · `0`

Axle · EditAnywhere · BlueprintReadWrite

### Differential

Differential behaviour between wheels on this axle.

**Type** · [EOffroadDifferential](EOffroadDifferential.md)

**Header initializer** · `EOffroadDifferential::Open`

Axle · EditAnywhere · BlueprintReadWrite

### LimitedSlipCapacityNm

Maximum torque transferable by limited-slip coupling in newton-metres.

**Type** · float

**Header initializer** · `1000`

Axle · EditAnywhere · BlueprintReadWrite

### LimitedSlipPreloadNm

Initial limited-slip coupling torque in newton-metres.

**Type** · float

**Header initializer** · `0`

Axle · EditAnywhere · BlueprintReadWrite

### LimitedSlipTorqueBias

1 retains the fixed-capacity limited-slip clutch. Higher values load the clutch with input torque.

**Type** · float

**Header initializer** · `1`

Axle · EditAnywhere · BlueprintReadWrite

### LockCapacityNm

Zero is an ideal dog lock. A positive value models a friction lock with limited capacity.

**Type** · float

**Header initializer** · `0`

Axle · EditAnywhere · BlueprintReadWrite
