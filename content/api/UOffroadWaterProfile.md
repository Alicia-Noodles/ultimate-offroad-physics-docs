# UOffroadWaterProfile

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadWater.h`

Inherits from · UPrimaryDataAsset

Data Asset for vehicle buoyancy sampling, drag and intake behavior.

**Referenced by** [UOffroadModification](UOffroadModification.md), [UOffroadMovementComponent](UOffroadMovementComponent.md), [UOffroadVehicleConfig](UOffroadVehicleConfig.md), [AOffroadWaterTestDirector](AOffroadWaterTestDirector.md)

## Properties

### Displacement

Volumes sampled for buoyancy and hydrodynamic drag.

**Type** · TArray &lt; [FOffroadWaterDisplacement](FOffroadWaterDisplacement.md) &gt;

Water · EditAnywhere · BlueprintReadOnly

### DragCoefficient

Drag coefficients along the vehicle axes.

**Type** · FVector

**Header initializer** · `FVector(.95,1.15,1.2)`

Water · EditAnywhere · BlueprintReadOnly

### AngularDragNmPerRadps

Angular damping torque per radian per second of rotation.

**Type** · float

**Header initializer** · `150`

Water · EditAnywhere · BlueprintReadOnly

### WheelProjectedAreaM2

Projected area exposed by each submerged wheel in square metres.

**Type** · float

**Header initializer** · `.06f`

Water · EditAnywhere · BlueprintReadOnly

### WheelSpinDragScale

Multiplier on water resistance opposing wheel spin.

**Type** · float

**Header initializer** · `.045f`

Water · EditAnywhere · BlueprintReadOnly

### IntakeCm

Intake location measured in the rig's local centimetres.

**Type** · FVector

**Header initializer** · `FVector(80,0,92)`

Fording · EditAnywhere · BlueprintReadOnly

### RecommendedDepthM

Recommended maximum fording depth for this configuration in metres.

**Type** · float

**Header initializer** · `.65f`

Fording · EditAnywhere · BlueprintReadOnly

### bStopEngineAtIntake

Stop combustion after the intake remains submerged.

**Type** · bool

**Header initializer** · `true`

Fording · EditAnywhere · BlueprintReadOnly

### IntakeExposureSeconds

Submerged intake exposure required to stop the engine in seconds.

**Type** · float

**Header initializer** · `.3f`

Fording · EditAnywhere · BlueprintReadOnly

### RestartClearanceSeconds

Time the intake must be clear before restart is allowed in seconds.

**Type** · float

**Header initializer** · `.55f`

Fording · EditAnywhere · BlueprintReadOnly

## Functions

### ValidateWater

Checks the water physics profile and reports issues in the output array.

```cpp
bool ValidateWater(TArray<FString>& Issues) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Issues` | TArray &lt; FString &gt;& | Output list of water-profile validation findings. |

Offroad|Water · BlueprintPure
