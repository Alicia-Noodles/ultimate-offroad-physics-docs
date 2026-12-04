# UOffroadTireProfile

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadTireProfile.h`

Inherits from · UPrimaryDataAsset

Data Asset for tire forces, inflation, tread and carcass behavior.

**Referenced by** [UOffroadModification](UOffroadModification.md), [UOffroadMovementComponent](UOffroadMovementComponent.md), [FOffroadWheelConfig](FOffroadWheelConfig.md)

## Properties

### Parameters

Physical tire dimensions, pressure limits and force-response settings.

**Type** · [FOffroadTireParameters](FOffroadTireParameters.md)

Tire · EditAnywhere · BlueprintReadOnly

### LongitudinalResponse

X = normalized stiffness demand (C*slip / peak force), Y = fraction of peak force.

**Type** · FRuntimeFloatCurve

Traction · EditAnywhere · BlueprintReadOnly

### LateralResponse

Lateral force response across the slip-angle range.

**Type** · FRuntimeFloatCurve

Traction · EditAnywhere · BlueprintReadOnly

### RadialCarcassRate

X is normalized compression, Y scales carcass rate. The resulting force must increase.

**Type** · FRuntimeFloatCurve

Carcass · EditAnywhere · BlueprintReadOnly

### DeformationMaterial

Material used to display physical carcass deformation.

**Type** · TObjectPtr &lt; UMaterialInterface &gt;

Carcass · EditAnywhere · BlueprintReadOnly

### SurfaceModifiers

Response modifiers selected by contacted surface.

**Type** · TArray &lt; [FOffroadTreadModifier](FOffroadTreadModifier.md) &gt;

Tread · EditAnywhere · BlueprintReadOnly

## Functions

### Validate

Checks the asset's configuration and collects validation issues in Errors.

```cpp
bool Validate(TArray<FString>& Errors) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Errors` | TArray &lt; FString &gt;& | Output list of validation findings. |

Offroad|Tires · BlueprintPure

### PSIToKPa

Converts tire inflation from pounds per square inch to kilopascals.

```cpp
static float PSIToKPa(float PSI)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `PSI` | float | Pressure in pounds per square inch. |

Offroad|Units · BlueprintPure

### KPaToPSI

Converts tire inflation from kilopascals to pounds per square inch.

```cpp
static float KPaToPSI(float KPa)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `KPa` | float | Inflation pressure in kilopascals. |

Offroad|Units · BlueprintPure
