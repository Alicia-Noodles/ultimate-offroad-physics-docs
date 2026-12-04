# FOffroadTelemetryFrame

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadMovementComponent.h`

Vehicle snapshot containing wheel, drivetrain and environmental readings for the sample.

**Referenced by** [UOffroadMovementComponent](UOffroadMovementComponent.md), [UOffroadTelemetryComponent](UOffroadTelemetryComponent.md)

## Properties

### PhysicsStep

Physics step from which this snapshot was published.

**Type** · int64

**Header initializer** · `0`

Telemetry · BlueprintReadOnly

### bPhysicsSleeping

Whether the simulated chassis was sleeping in this step.

**Type** · bool

**Header initializer** · `false`

Soil · BlueprintReadOnly

### bTerrainWakeRequested

Whether ongoing soil settlement requested a physics wake.

**Type** · bool

**Header initializer** · `false`

Soil · BlueprintReadOnly

### WakeEvents

Terrain-triggered wake events recorded by the vehicle.

**Type** · int64

**Header initializer** · `0`

Soil · BlueprintReadOnly

### Water

Current immersion, fluid forces and intake state.

**Type** · [FOffroadWaterTelemetry](FOffroadWaterTelemetry.md)

Water · BlueprintReadOnly

### Powertrain

Engine, transmission, shaft and differential measurements.

**Type** · [FOffroadPowertrainTelemetry](FOffroadPowertrainTelemetry.md)

Powertrain · BlueprintReadOnly

### RPM

Current engine speed in revolutions per minute.

**Type** · float

**Header initializer** · `0`

Telemetry · BlueprintReadOnly

### EngineTorqueNm

Torque produced by the engine in newton-metres.

**Type** · float

**Header initializer** · `0`

Telemetry · BlueprintReadOnly

### MassKg

Current simulated vehicle mass in kilograms.

**Type** · float

**Header initializer** · `0`

Telemetry · BlueprintReadOnly

### SuspensionMicroseconds

Time spent evaluating suspension in microseconds.

**Type** · float

**Header initializer** · `0`

Suspension · BlueprintReadOnly

### Underbody

Grounding forces and clearance measured at the frame and axles.

**Type** · [FOffroadUnderbodyTelemetry](FOffroadUnderbodyTelemetry.md)

Chassis · BlueprintReadOnly

### Gear

Gear engaged in the sampled transmission.

**Type** · int32

**Header initializer** · `0`

Telemetry · BlueprintReadOnly

### DriveMode

Current driven-axle selection.

**Type** · [EOffroadDriveMode](EOffroadDriveMode.md)

**Header initializer** · `EOffroadDriveMode::AllWheelDrive`

Telemetry · BlueprintReadOnly

### bLowRange

True when the low transfer ratio is engaged.

**Type** · bool

**Header initializer** · `false`

Telemetry · BlueprintReadOnly

### OverallGearRatio

Effective reduction from engine to driven wheels.

**Type** · float

**Header initializer** · `0`

Telemetry · BlueprintReadOnly

### BrakeInput

Normalized service brake command applied to the vehicle.

**Type** · float

**Header initializer** · `0`

Telemetry · BlueprintReadOnly

### AxleDifferentials

Current differential selection for each axle.

**Type** · TArray &lt; [EOffroadDifferential](EOffroadDifferential.md) &gt;

Telemetry · BlueprintReadOnly

### Wheels

Wheel measurements in configured axle and wheel order.

**Type** · TArray &lt; [FOffroadWheelTelemetry](FOffroadWheelTelemetry.md) &gt;

Telemetry · BlueprintReadOnly
