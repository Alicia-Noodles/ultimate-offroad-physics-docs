# UOffroadVehicleConfig

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadVehicleConfig.h`

Inherits from · UPrimaryDataAsset

Base physics Data Asset for a vehicle's chassis, axle layout, powertrain, steering and ground interaction.

Worked example · [Configure your vehicle and axle layout](../authoring/vehicle.md)

**Referenced by** [UOffroadVehicleDefinition](UOffroadVehicleDefinition.md), [UOffroadMovementComponent](UOffroadMovementComponent.md), [UOffroadTrailerConfiguration](UOffroadTrailerConfiguration.md), [AOffroadTrailerBase](AOffroadTrailerBase.md), [UOffroadVehicleWizard](UOffroadVehicleWizard.md)

## Properties

### ChassisMassKg

Mass of the configured chassis in kilograms.

**Type** · float

**Header initializer** · `2000`

Chassis · EditAnywhere · BlueprintReadOnly

### bPassiveTrailer

Passive trailers retain this exact tire/suspension solver, without engine drive torque.

**Type** · bool

**Header initializer** · `false`

Trailer · EditAnywhere · BlueprintReadOnly

### TrailerSupportPointCm

Virtual support used only to estimate static sprung masses/damping; the real hitch/legs supply forces.

**Type** · FVector

**Header initializer** · `FVector(400,0,0)`

Trailer · EditAnywhere · BlueprintReadOnly

### CenterOfMassCm

Chassis centre of mass in local centimetres.

**Type** · FVector

**Header initializer** · `FVector(0,0,65)`

Chassis · EditAnywhere · BlueprintReadOnly

### PrincipalInertiaKgM2

Zero retains native body inertia. Resolved equipment uses principal inertia in kg*m².

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Chassis · EditAnywhere · BlueprintReadOnly

### MassRotation

Rotation of the chassis principal inertia frame.

**Type** · FQuat

**Header initializer** · `FQuat::Identity`

Chassis · EditAnywhere · BlueprintReadOnly

### Engine

Combustion engine response and torque curve.

**Type** · [FOffroadEngineConfig](FOffroadEngineConfig.md)

Engine · EditAnywhere · BlueprintReadOnly

### Transmission

Gear ratios, shift timing and automation settings.

**Type** · [FOffroadTransmissionConfig](FOffroadTransmissionConfig.md)

Transmission · EditAnywhere · BlueprintReadOnly

### Powertrain

Coupled engine, clutch and shaft settings.

**Type** · [FOffroadPowertrainConfig](FOffroadPowertrainConfig.md)

Powertrain · EditAnywhere · BlueprintReadOnly

### Drivetrain

Transfer-case gearing and driven-axle selection.

**Type** · [FOffroadDrivetrainConfig](FOffroadDrivetrainConfig.md)

Drivetrain · EditAnywhere · BlueprintReadOnly

### SteeringProfile

Steering geometry and mode definitions for this rig.

**Type** · TObjectPtr &lt; [UOffroadSteeringProfile](UOffroadSteeringProfile.md) &gt;

Steering · EditAnywhere · BlueprintReadOnly

### WaterProfile

Buoyancy, drag and intake settings for this vehicle.

**Type** · TObjectPtr &lt; [UOffroadWaterProfile](UOffroadWaterProfile.md) &gt;

Water · EditAnywhere · BlueprintReadOnly

### Axles

Axles in simulation order, each with its own wheels.

**Type** · TArray &lt; [FOffroadAxleConfig](FOffroadAxleConfig.md) &gt;

Axles · EditAnywhere · BlueprintReadOnly

### UnderbodyRegions

Chassis and axle regions that may contact deformable ground.

**Type** · TArray &lt; [FOffroadUnderbodyRegion](FOffroadUnderbodyRegion.md) &gt;

Chassis · EditAnywhere · BlueprintReadOnly

### bUseAdvancedTires

Enable the configured advanced tire force model.

**Type** · bool

**Header initializer** · `true`

Tires · EditAnywhere · BlueprintReadOnly

### SurfaceLibrary

Mapping from physical materials to tire surface profiles.

**Type** · TObjectPtr &lt; [UOffroadSurfaceLibrary](UOffroadSurfaceLibrary.md) &gt;

Surfaces · EditAnywhere · BlueprintReadOnly

### SteeringBySpeed

X is MPH, Y is fraction of maximum angle.

**Type** · FRuntimeFloatCurve

Steering · EditAnywhere · BlueprintReadOnly

## Functions

### Validate

Checks the asset's configuration and collects validation issues in Errors.

```cpp
bool Validate(TArray<FString>& Errors) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Errors` | TArray &lt; FString &gt;& | Output list of validation findings. |

Offroad|Validation · BlueprintPure
