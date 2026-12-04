# FOffroadPowertrainTelemetry

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadPowertrain.h`

Sampled operating state of the coupled powertrain.

**Referenced by** [FOffroadTelemetryFrame](FOffroadTelemetryFrame.md)

## Properties

### bCoupledModel

True when this frame uses the coupled powertrain solver.

**Type** · bool

**Header initializer** · `false`

Powertrain · BlueprintReadOnly

### bRunning

True while combustion is sustaining engine rotation.

**Type** · bool

**Header initializer** · `false`

Engine · BlueprintReadOnly

### bStalled

True when the engine has stalled.

**Type** · bool

**Header initializer** · `false`

Engine · BlueprintReadOnly

### bCranking

True while the starter is cranking the engine.

**Type** · bool

**Header initializer** · `false`

Engine · BlueprintReadOnly

### RPM

Current crankshaft speed in revolutions per minute.

**Type** · float

**Header initializer** · `0`

Engine · BlueprintReadOnly

### OutputTorqueNm

Torque delivered at the model output in newton-metres.

**Type** · float

**Header initializer** · `0`

Engine · BlueprintReadOnly

### ReactionTorqueNm

Opposing torque fed back through the powertrain in newton-metres.

**Type** · float

**Header initializer** · `0`

Engine · BlueprintReadOnly

### AngularAccelerationRadps2

Rate of change of angular speed in rad/s².

**Type** · float

**Header initializer** · `0`

Engine · BlueprintReadOnly

### ClutchEngagement

Fraction of available clutch clamping applied.

**Type** · float

**Header initializer** · `0`

Clutch · BlueprintReadOnly

### ClutchSlipRPM

Relative rotational speed across the clutch in RPM.

**Type** · float

**Header initializer** · `0`

Clutch · BlueprintReadOnly

### ClutchTorqueNm

Torque transferred across the clutch in newton-metres.

**Type** · float

**Header initializer** · `0`

Clutch · BlueprintReadOnly

### ClutchHeatJ

Energy dissipated as clutch heat in joules.

**Type** · double

**Header initializer** · `0`

Clutch · BlueprintReadOnly

### ConverterSpeedRatio

Current turbine speed divided by pump speed.

**Type** · float

**Header initializer** · `0`

Converter · BlueprintReadOnly

### ConverterOutputTorqueNm

Current turbine output torque in newton-metres.

**Type** · float

**Header initializer** · `0`

Converter · BlueprintReadOnly

### ConverterTorqueRatio

Ratio of current turbine torque to pump torque.

**Type** · float

**Header initializer** · `0`

Converter · BlueprintReadOnly

### ConverterLossW

Power dissipated in the converter in watts.

**Type** · float

**Header initializer** · `0`

Converter · BlueprintReadOnly

### bConverterLocked

True while the converter lockup clutch is engaged.

**Type** · bool

**Header initializer** · `false`

Converter · BlueprintReadOnly

### InputRPM

Gearbox input speed in revolutions per minute.

**Type** · float

**Header initializer** · `0`

Shaft · BlueprintReadOnly

### GearboxOutputRPM

Gearbox output speed in revolutions per minute.

**Type** · float

**Header initializer** · `0`

Shaft · BlueprintReadOnly

### TransferOutputRPM

Transfer case output speed in revolutions per minute.

**Type** · float

**Header initializer** · `0`

Shaft · BlueprintReadOnly

### ShaftTorqueNm

Torque carried by the compliant shaft in newton-metres.

**Type** · float

**Header initializer** · `0`

Shaft · BlueprintReadOnly

### WheelTorqueNm

Torque delivered at the wheels in newton-metres.

**Type** · float

**Header initializer** · `0`

Shaft · BlueprintReadOnly

### LossPowerW

Power dissipated by modeled losses in watts.

**Type** · float

**Header initializer** · `0`

Shaft · BlueprintReadOnly

### StoredShaftEnergyJ

Elastic energy stored in shaft twist in joules.

**Type** · double

**Header initializer** · `0`

Shaft · BlueprintReadOnly

### ExternalWorkJ

Work supplied from outside the drivetrain in joules.

**Type** · double

**Header initializer** · `0`

Energy · BlueprintReadOnly

### WheelWorkJ

Work delivered at the wheels in joules.

**Type** · double

**Header initializer** · `0`

Energy · BlueprintReadOnly

### DissipatedJ

Energy dissipated by the modeled powertrain in joules.

**Type** · double

**Header initializer** · `0`

Energy · BlueprintReadOnly

### EnergyResidualJ

Unaccounted energy in the work balance in joules.

**Type** · double

**Header initializer** · `0`

Energy · BlueprintReadOnly

### CallbackMicroseconds

Measured cost of this powertrain callback in microseconds.

**Type** · float

**Header initializer** · `0`

Diagnostics · BlueprintReadOnly

### AvailableTractionN

Estimated force available before the tires lose grip in newtons.

**Type** · float

**Header initializer** · `0`

Diagnostics · BlueprintReadOnly

### TorqueLimitedForceN

Tractive force available from wheel torque in newtons.

**Type** · float

**Header initializer** · `0`

Diagnostics · BlueprintReadOnly

### VehicleGradeForceN

Component of vehicle weight acting along the grade in newtons.

**Type** · float

**Header initializer** · `0`

Diagnostics · BlueprintReadOnly

### DifferentialHeatJ

Energy dissipated by differential coupling in joules.

**Type** · double

**Header initializer** · `0`

Energy · BlueprintReadOnly

### DeliveredContactForceN

Longitudinal force delivered at tire contacts in newtons.

**Type** · float

**Header initializer** · `0`

Diagnostics · BlueprintReadOnly

### SoilResistanceN

Force opposing travel through soil in newtons.

**Type** · float

**Header initializer** · `0`

Diagnostics · BlueprintReadOnly

### DifferentialSpeedSpreadRPM

Difference in differential output speeds in revolutions per minute.

**Type** · float

**Header initializer** · `0`

Diagnostics · BlueprintReadOnly

### bTransferNeutral

True while the transfer case is disconnected.

**Type** · bool

**Header initializer** · `false`

Transfer · BlueprintReadOnly
