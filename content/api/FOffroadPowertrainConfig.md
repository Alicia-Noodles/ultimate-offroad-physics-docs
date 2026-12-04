# FOffroadPowertrainConfig

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadPowertrain.h`

Parameters for the coupled engine, clutch or converter and driveline.

**Referenced by** [UOffroadModification](UOffroadModification.md), [UOffroadVehicleConfig](UOffroadVehicleConfig.md)

## Properties

### Mode

Selects the powertrain coupling model.

**Type** · [EOffroadPowertrainMode](EOffroadPowertrainMode.md)

**Header initializer** · `EOffroadPowertrainMode::Legacy`

Powertrain · EditAnywhere · BlueprintReadWrite

### CrankInertiaKgM2

Crankshaft rotational inertia in kg·m².

**Type** · float

**Header initializer** · `.22f`

Engine · EditAnywhere · BlueprintReadWrite

### FlywheelInertiaKgM2

Flywheel rotational inertia in kg·m².

**Type** · float

**Header initializer** · `.38f`

Engine · EditAnywhere · BlueprintReadWrite

### StallRPM

Engine speed below which combustion can stall.

**Type** · float

**Header initializer** · `420`

Engine · EditAnywhere · BlueprintReadWrite

### StarterTorqueNm

Cranking torque available from the starter in newton-metres.

**Type** · float

**Header initializer** · `160`

Engine · EditAnywhere · BlueprintReadWrite

### ThrottleResponseSeconds

Time for combustion torque to respond to throttle input.

**Type** · float

**Header initializer** · `.12f`

Engine · EditAnywhere · BlueprintReadWrite

### FrictionNm

Speed-independent engine drag torque in newton-metres.

**Type** · float

**Header initializer** · `18`

Engine · EditAnywhere · BlueprintReadWrite

### ViscousFriction

Speed-dependent engine drag coefficient.

**Type** · float

**Header initializer** · `.035f`

Engine · EditAnywhere · BlueprintReadWrite

### IdleControlNmPerRadps

Idle correction torque per radian per second of speed error.

**Type** · float

**Header initializer** · `4`

Engine · EditAnywhere · BlueprintReadWrite

### MaxIdleTorqueNm

Limit on torque applied by the idle controller in newton-metres.

**Type** · float

**Header initializer** · `200`

Engine · EditAnywhere · BlueprintReadWrite

### InputInertiaKgM2

Rotational inertia of the transmission input in kg·m².

**Type** · float

**Header initializer** · `.25f`

Shaft · EditAnywhere · BlueprintReadWrite

### ShaftStiffnessNmPerRad

Shaft torque per radian of twist.

**Type** · float

**Header initializer** · `0`

Shaft · EditAnywhere · BlueprintReadWrite

### ShaftDampingNmPerRadps

Damping torque per radian per second of relative shaft speed.

**Type** · float

**Header initializer** · `14`

Shaft · EditAnywhere · BlueprintReadWrite

### BacklashDegrees

Angular free play before the shaft begins transmitting torque.

**Type** · float

**Header initializer** · `2`

Shaft · EditAnywhere · BlueprintReadWrite

### ClutchCapacityNm

Maximum torque the fully clamped clutch can transmit.

**Type** · float

**Header initializer** · `1500`

Clutch · EditAnywhere · BlueprintReadWrite

### ClutchEngagementSeconds

Time to engage the clutch in seconds.

**Type** · float

**Header initializer** · `.22f`

Clutch · EditAnywhere · BlueprintReadWrite

### bAutomaticClutch

Allow the powertrain to control clutch engagement.

**Type** · bool

**Header initializer** · `true`

Clutch · EditAnywhere · BlueprintReadWrite

### StallTorqueRatio

Curve endpoints; interpolated against turbine/pump speed ratio.

**Type** · float

**Header initializer** · `2.0f`

Converter · EditAnywhere · BlueprintReadWrite

### ConverterRatedPumpRPM

Pump speed at the converter reference operating point.

**Type** · float

**Header initializer** · `2100`

Converter · EditAnywhere · BlueprintReadWrite

### ConverterRatedPumpTorqueNm

Absorbed pump torque at the reference speed in newton-metres.

**Type** · float

**Header initializer** · `650`

Converter · EditAnywhere · BlueprintReadWrite

### ConverterEfficiency

Fraction of input power available after converter losses.

**Type** · float

**Header initializer** · `.91f`

Converter · EditAnywhere · BlueprintReadWrite

### ConverterCurve

Optional sorted speed-ratio samples from stall (0) to synchronous speed (1).

**Type** · TArray &lt; [FOffroadConverterPoint](FOffroadConverterPoint.md) &gt;

Converter · EditAnywhere · BlueprintReadWrite

### LockupSpeedRatio

Turbine-to-pump speed ratio for converter lockup.

**Type** · float

**Header initializer** · `.94f`

Converter · EditAnywhere · BlueprintReadWrite

### bAllowTransferNeutral

Allow the transfer case to disconnect the driveline in neutral.

**Type** · bool

**Header initializer** · `true`

Transfer · EditAnywhere · BlueprintReadWrite

### MaxRangeChangeSpeedCmps

Maximum vehicle speed for changing transfer range in cm/s.

**Type** · float

**Header initializer** · `10`

Transfer · EditAnywhere · BlueprintReadWrite

### OppositeGearInhibitSpeedCmps

Speed above which selecting the opposite direction is inhibited in cm/s.

**Type** · float

**Header initializer** · `60`

Transmission · EditAnywhere · BlueprintReadWrite
