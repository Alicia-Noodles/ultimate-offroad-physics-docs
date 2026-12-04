# FOffroadEngineConfig

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadVehicleConfig.h`

Defines the engine's torque curve, operating speed and throttle response.

**Referenced by** [UOffroadModification](UOffroadModification.md), [UOffroadVehicleConfig](UOffroadVehicleConfig.md)

## Properties

### TorqueCurve

Shape of engine torque delivery across the rev range.

**Type** · FRuntimeFloatCurve

Engine · EditAnywhere · BlueprintReadWrite

### PeakTorqueNm

Peak engine torque used to scale the curve, in newton-metres.

**Type** · float

**Header initializer** · `600`

Engine · EditAnywhere · BlueprintReadWrite

### MaxRPM

Upper engine speed in revolutions per minute.

**Type** · float

**Header initializer** · `5000`

Engine · EditAnywhere · BlueprintReadWrite

### IdleRPM

Target engine speed with the throttle released and engine running.

**Type** · float

**Header initializer** · `900`

Engine · EditAnywhere · BlueprintReadWrite

### BrakeEffect

Engine braking applied when the throttle closes.

**Type** · float

**Header initializer** · `0.08f`

Engine · EditAnywhere · BlueprintReadWrite

### RevUpMOI

Native Chaos rev response, not a fully coupled crankshaft inertia model.

**Type** · float

**Header initializer** · `5`

Engine · EditAnywhere · BlueprintReadWrite

### RevDownRate

How quickly the unloaded engine sheds revs.

**Type** · float

**Header initializer** · `600`

Engine · EditAnywhere · BlueprintReadWrite

### ThrottleRiseRate

Zero uses the movement archetype's original response.

**Type** · float

**Header initializer** · `0`

Engine · EditAnywhere · BlueprintReadWrite

### ThrottleFallRate

Rate at which requested throttle falls when the control is released.

**Type** · float

**Header initializer** · `0`

Engine · EditAnywhere · BlueprintReadWrite
