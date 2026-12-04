# UOffroadMovementComponent

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadMovementComponent.h`

Inherits from · UChaosWheeledVehicleMovementComponent

Chaos wheeled vehicle movement component that connects the drivetrain, suspension, tire, soil and water models. Use its queries to drive a Blueprint instrument panel.

Worked example · [Exercise the controls in SwitchbackReach](../examples/first-drive.md)

**Referenced by** [AOffroadAuthoredVehicle](AOffroadAuthoredVehicle.md), [UOffroadTerrainSubsystem](UOffroadTerrainSubsystem.md), [UOffroadTelemetryComponent](UOffroadTelemetryComponent.md), [UOffroadVehicleFeedbackComponent](UOffroadVehicleFeedbackComponent.md)

## Properties

### WaterProfileOverride

Water physics profile selected in place of the vehicle default.

**Type** · TObjectPtr &lt; [UOffroadWaterProfile](UOffroadWaterProfile.md) &gt;

Transient

### VehicleConfig

Base vehicle configuration used to build the Chaos setup.

**Type** · TObjectPtr &lt; [UOffroadVehicleConfig](UOffroadVehicleConfig.md) &gt;

Offroad · EditAnywhere · BlueprintReadOnly

### TireOverrides

Per-wheel tire profiles applied over the base configuration.

**Type** · TArray &lt; TObjectPtr &lt; [UOffroadTireProfile](UOffroadTireProfile.md) &gt;&gt;

Transient

## Events

### OnGearChanged

Fires on the game thread when the engaged gear changes. The event supplies both gear numbers. ReadTelemetry supplies the initial state.

**Type** · [FOffroadGearChanged](FOffroadGearChanged.md)

Offroad|Events · BlueprintAssignable

### OnTransmissionModeChanged

Broadcasts when the transmission switches between automatic and manual selection.

**Type** · [FOffroadTransmissionModeChanged](FOffroadTransmissionModeChanged.md)

Offroad|Events · BlueprintAssignable

### OnDriveModeChanged

Broadcasts when the active drive mode changes.

**Type** · [FOffroadDriveModeChanged](FOffroadDriveModeChanged.md)

Offroad|Events · BlueprintAssignable

### OnTransferRangeChanged

Broadcasts when the transfer case changes range.

**Type** · [FOffroadTransferRangeChanged](FOffroadTransferRangeChanged.md)

Offroad|Events · BlueprintAssignable

### OnAxleDifferentialChanged

Broadcasts when the selected differential state changes on an axle.

**Type** · [FOffroadAxleDifferentialChanged](FOffroadAxleDifferentialChanged.md)

Offroad|Events · BlueprintAssignable

### OnEngineRunStateChanged

Broadcasts when engine running or stalled state changes.

**Type** · [FOffroadEngineRunStateChanged](FOffroadEngineRunStateChanged.md)

Offroad|Events · BlueprintAssignable

## Functions

### SetWaterPhysicsProfile

Requests a new fording and fluid-force profile for the vehicle.

```cpp
bool SetWaterPhysicsProfile(UOffroadWaterProfile* Profile)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Profile` | [UOffroadWaterProfile](UOffroadWaterProfile.md) * | Profile asset of the indicated type. |

Offroad|Water · BlueprintCallable

### GetWaterTelemetry

Reads the latest vehicle water snapshot, including lift, drag and intake state.

```cpp
FOffroadWaterTelemetry GetWaterTelemetry() const
```

Offroad|Water · BlueprintPure

### GetWaterContactState

Reads the sampled water column and flow. The world subsystem samples PointCm; the movement component reads the vehicle sample.

```cpp
FOffroadWaterContact GetWaterContactState() const
```

Offroad|Water · BlueprintPure

### GetWheelSubmersion

Returns water contact information for the indexed wheel.

```cpp
FOffroadWaterContact GetWheelSubmersion(int32 Index) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Index` | int32 | Index within the wheel list, test lanes or constraint callback identified by the function. |

Offroad|Water · BlueprintPure

### GetWaterDepth

Returns the sampled water column depth in metres.

```cpp
float GetWaterDepth() const
```

Offroad|Water · BlueprintPure

### GetSubmersionFraction

Returns the buoyancy submersion fraction from the latest vehicle water sample.

```cpp
float GetSubmersionFraction() const
```

Offroad|Water · BlueprintPure

### GetWaterFlowVelocity

Returns the local water current vector in metres per second.

```cpp
FVector GetWaterFlowVelocity() const
```

Offroad|Water · BlueprintPure

### GetBuoyantForce

Returns the latest vehicle buoyancy vector in newtons.

```cpp
FVector GetBuoyantForce() const
```

Offroad|Water · BlueprintPure

### GetHydrodynamicDrag

Returns the latest fluid drag vector in newtons, including the effect of relative current.

```cpp
FVector GetHydrodynamicDrag() const
```

Offroad|Water · BlueprintPure

### GetIntakeSubmersion

Reports whether the sampled water reaches the configured intake.

```cpp
bool GetIntakeSubmersion() const
```

Offroad|Water · BlueprintPure

### ApplyConfiguration

Rebuilds physics at rest. Returns false without changing state if validation fails.

```cpp
bool ApplyConfiguration(UOffroadVehicleConfig* Config)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Config` | [UOffroadVehicleConfig](UOffroadVehicleConfig.md) * | Configuration asset to apply to this simulation component. |

Offroad · BlueprintCallable

### SelectDriveMode

Requests one of the configured drive modes. The driven axle layout must support the request.

```cpp
bool SelectDriveMode(EOffroadDriveMode Mode)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Mode` | [EOffroadDriveMode](EOffroadDriveMode.md) | Requested operating mode from the indicated enum. |

Offroad · BlueprintCallable

### SelectLowRange

Requests low range when bLow is true and high range otherwise. Use at a stop in gearbox neutral.

```cpp
bool SelectLowRange(bool bLow)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `bLow` | bool | True selects low range; false selects high range. |

Offroad · BlueprintCallable

### SelectSteeringMode

Requests a steering mode supported by this rig. Error gives the reason when switching is rejected.

```cpp
bool SelectSteeringMode(EOffroadSteeringMode Mode,FString& Error)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Mode` | [EOffroadSteeringMode](EOffroadSteeringMode.md) | Requested operating mode from the indicated enum. |
| `Error` | FString & | Output explanation to display if the operation is rejected. |

Offroad|Steering · BlueprintCallable

### GetSteeringMode

Reads the active steering mode for the vehicle.

```cpp
EOffroadSteeringMode GetSteeringMode() const
```

Offroad|Steering · BlueprintPure

### GetAvailableSteeringModes

Lists steering modes the current vehicle configuration supports.

```cpp
TArray<EOffroadSteeringMode> GetAvailableSteeringModes() const
```

Offroad|Steering · BlueprintPure

### SetSteeringProfile

Applies a steering profile to the vehicle. Read Error if the layout is incompatible.

```cpp
bool SetSteeringProfile(UOffroadSteeringProfile* Profile,FString& Error)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Profile` | [UOffroadSteeringProfile](UOffroadSteeringProfile.md) * | Profile asset of the indicated type. |
| `Error` | FString & | Output explanation to display if the operation is rejected. |

Offroad|Steering · BlueprintCallable

### SetSteeringGroupInput

Supplies a steering command for the named group, allowing separately controlled axles.

```cpp
bool SetSteeringGroupInput(FName Group,float Input)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Group` | FName | Identifier of the authored steering group. |
| `Input` | float | Requested control amount. Winch winding is signed; service braking is proportional. |

Offroad|Steering · BlueprintCallable

### ClearSteeringGroupInputs

Clears group-specific steering commands from the movement component.

```cpp
void ClearSteeringGroupInputs()
```

Offroad|Steering · BlueprintCallable

### ApplyCalibratedDriverInput

Transforms raw steering, throttle, brake and clutch controls through the supplied calibration before applying them.

```cpp
void ApplyCalibratedDriverInput(const FOffroadDriverCalibration& Calibration, float SteeringAxis,float ThrottlePedal,float BrakePedal,float ClutchPedal=-1)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Calibration` | const  [FOffroadDriverCalibration](FOffroadDriverCalibration.md) & | Axis and pedal calibration applied before the vehicle inputs are set. |
| `SteeringAxis` | float | Raw steering input to transform with Calibration. |
| `ThrottlePedal` | float | Raw accelerator input to transform with Calibration. |
| `BrakePedal` | float | Raw brake pedal input to transform with Calibration. |
| `ClutchPedal` | float | Raw clutch pedal input; a negative value selects automatic engagement control. |

Offroad|Steering · BlueprintCallable

### GetWheelSteeringAngle

Writes the indexed wheel's steering angle to Degrees. Check the result before using it.

```cpp
bool GetWheelSteeringAngle(int32 WheelIndex,float& Degrees) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `WheelIndex` | int32 | Zero-based wheel index in the vehicle configuration. |
| `Degrees` | float& | Output steering angle in degrees, or the per-wheel angles for the requested axle. |

Offroad|Steering · BlueprintPure

### GetAxleSteeringAngles

Writes the steering angles in degrees for the wheels of AxleIndex.

```cpp
bool GetAxleSteeringAngles(int32 AxleIndex,TArray<float>& Degrees) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `AxleIndex` | int32 | Zero-based axle position in the configured vehicle layout. |
| `Degrees` | TArray &lt;float&gt;& | Output steering angle in degrees, or the per-wheel angles for the requested axle. |

Offroad|Steering · BlueprintPure

### GetEstimatedTurningRadius

Reads the steering solver's estimated turn radius in metres.

```cpp
float GetEstimatedTurningRadius() const
```

Offroad|Steering · BlueprintPure

### GetSteeringTelemetry

Reads the current steering solver snapshot for display or diagnostics.

```cpp
FOffroadSteeringTelemetry GetSteeringTelemetry() const
```

Offroad|Steering · BlueprintPure

### DrawSteeringDebug

Draws the steering diagnostic geometry for the current vehicle.

```cpp
void DrawSteeringDebug() const
```

Offroad|Steering · BlueprintCallable

### SetPowertrainEngineRunning

Requests an engine start or stop through the powertrain.

```cpp
bool SetPowertrainEngineRunning(bool bRunning)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `bRunning` | bool | True requests engine start; false requests stop. |

Offroad|Powertrain · BlueprintCallable

### SetClutchEngagement

Commands manual clutch engagement from 0 to 1. Use −1 to return control to the launch controller.

```cpp
bool SetClutchEngagement(float Engagement)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Engagement` | float | Clutch command from 0 (released) to 1 (engaged), or −1 for automatic control. |

Offroad|Powertrain · BlueprintCallable

### SetTransferNeutral

Requests disconnection or reconnection of the transfer case.

```cpp
bool SetTransferNeutral(bool bNeutral)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `bNeutral` | bool | True requests transfer-case neutral. |

Offroad|Powertrain · BlueprintCallable

### SetAxleDifferential

Requests a differential type on the indexed axle. Check success before updating a lock indicator.

```cpp
bool SetAxleDifferential(int32 AxleIndex, EOffroadDifferential Type)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `AxleIndex` | int32 | Zero-based axle position in the configured vehicle layout. |
| `Type` | [EOffroadDifferential](EOffroadDifferential.md) | Differential behavior requested for the axle. |

Offroad · BlueprintCallable

### ReadTelemetry

Copies the latest published vehicle frame for use outside the physics solver.

```cpp
FOffroadTelemetryFrame ReadTelemetry() const
```

Offroad · BlueprintPure

### DrawUnderbodyDebug

Draws chassis-ground contact diagnostics for the vehicle.

```cpp
void DrawUnderbodyDebug() const
```

Offroad|Chassis · BlueprintCallable

### SetTireProfile

Geometry/inertia changes rebuild the vehicle, preserving the existing stationary-neutral interlock.

```cpp
bool SetTireProfile(int32 WheelIndex,UOffroadTireProfile* Profile)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `WheelIndex` | int32 | Zero-based wheel index in the vehicle configuration. |
| `Profile` | [UOffroadTireProfile](UOffroadTireProfile.md) * | Profile asset of the indicated type. |

Offroad|Tires · BlueprintCallable

### GetTireProfile

Returns the profile currently associated with the indexed wheel.

```cpp
UOffroadTireProfile* GetTireProfile(int32 WheelIndex) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `WheelIndex` | int32 | Zero-based wheel index in the vehicle configuration. |

Offroad|Tires · BlueprintPure

### SetTirePressure

Requests an inflation pressure in kPa for WheelIndex.

```cpp
bool SetTirePressure(int32 WheelIndex,float PressureKPa)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `WheelIndex` | int32 | Zero-based wheel index in the vehicle configuration. |
| `PressureKPa` | float | Requested tire inflation in kilopascals. |

Offroad|Tires · BlueprintCallable

### GetTirePressure

Reads the current pressure of the indexed tire in kilopascals.

```cpp
float GetTirePressure(int32 WheelIndex) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `WheelIndex` | int32 | Zero-based wheel index in the vehicle configuration. |

Offroad|Tires · BlueprintPure

### GetRequestedTirePressure

Reads the requested inflation target for the indexed tire in kilopascals.

```cpp
float GetRequestedTirePressure(int32 WheelIndex) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `WheelIndex` | int32 | Zero-based wheel index in the vehicle configuration. |

Offroad|Tires · BlueprintPure

### GetTireTelemetry

Copies the indexed wheel's tire telemetry. Check the result before displaying the output.

```cpp
bool GetTireTelemetry(int32 WheelIndex,FOffroadWheelTelemetry& Telemetry) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `WheelIndex` | int32 | Zero-based wheel index in the vehicle configuration. |
| `Telemetry` | [FOffroadWheelTelemetry](FOffroadWheelTelemetry.md) & | Output snapshot for the requested wheel or suspension. |

Offroad|Tires · BlueprintPure

### UpdateTirePresentation

Updates the supplied tire mesh using the indexed wheel's simulated tire state.

```cpp
void UpdateTirePresentation(int32 WheelIndex,UStaticMeshComponent* TireMesh) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `WheelIndex` | int32 | Zero-based wheel index in the vehicle configuration. |
| `TireMesh` | UStaticMeshComponent * | Visual mesh component to update from simulated tire deformation. |

Offroad|Tires · BlueprintCallable

### GetSuspensionTelemetry

Copies the indexed wheel's suspension state into Telemetry.

```cpp
bool GetSuspensionTelemetry(int32 WheelIndex,FOffroadSuspensionTelemetry& Telemetry) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `WheelIndex` | int32 | Zero-based wheel index in the vehicle configuration. |
| `Telemetry` | [FOffroadSuspensionTelemetry](FOffroadSuspensionTelemetry.md) & | Output snapshot for the requested wheel or suspension. |

Offroad|Suspension · BlueprintPure

### DrawSuspensionDebug

Draws debug suspension geometry for Duration seconds.

```cpp
void DrawSuspensionDebug(float Duration=.05f) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Duration` | float | Duration in seconds for which debug geometry remains visible. |

Offroad|Suspension · BlueprintCallable

### GetTireContactInformation

Copies contact data for the indexed tire into Contact.

```cpp
bool GetTireContactInformation(int32 WheelIndex,FOffroadTireContact& Contact) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `WheelIndex` | int32 | Zero-based wheel index in the vehicle configuration. |
| `Contact` | [FOffroadTireContact](FOffroadTireContact.md) & | Output contact record for the selected wheel. |

Offroad|Tires · BlueprintPure

### GetWheelSlipRatio

Reads dimensionless longitudinal slip for the indexed tire.

```cpp
float GetWheelSlipRatio(int32 WheelIndex) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `WheelIndex` | int32 | Zero-based wheel index in the vehicle configuration. |

Offroad|Tires · BlueprintPure

### GetWheelSlipAngleRad

Reads the indexed tire's lateral slip angle in radians.

```cpp
float GetWheelSlipAngleRad(int32 WheelIndex) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `WheelIndex` | int32 | Zero-based wheel index in the vehicle configuration. |

Offroad|Tires · BlueprintPure

### GetLongitudinalForceN

Reads the tire force along the rolling direction in newtons.

```cpp
float GetLongitudinalForceN(int32 WheelIndex) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `WheelIndex` | int32 | Zero-based wheel index in the vehicle configuration. |

Offroad|Tires · BlueprintPure

### GetLateralForceN

Reads the sideways tire force in newtons.

```cpp
float GetLateralForceN(int32 WheelIndex) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `WheelIndex` | int32 | Zero-based wheel index in the vehicle configuration. |

Offroad|Tires · BlueprintPure

### GetRollingResistanceN

Reads the indexed tire's rolling resistance in newtons.

```cpp
float GetRollingResistanceN(int32 WheelIndex) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `WheelIndex` | int32 | Zero-based wheel index in the vehicle configuration. |

Offroad|Tires · BlueprintPure

### GetTireLoadN

Reads the normal load supported by this tire in newtons.

```cpp
float GetTireLoadN(int32 WheelIndex) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `WheelIndex` | int32 | Zero-based wheel index in the vehicle configuration. |

Offroad|Tires · BlueprintPure

### GetDetectedSurface

Returns the surface identifier currently reported for the indexed wheel.

```cpp
FName GetDetectedSurface(int32 WheelIndex) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `WheelIndex` | int32 | Zero-based wheel index in the vehicle configuration. |

Offroad|Tires · BlueprintPure
