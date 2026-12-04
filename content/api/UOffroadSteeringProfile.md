# UOffroadSteeringProfile

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadSteering.h`

Inherits from · UPrimaryDataAsset

Data Asset supplying steering modes, axle group behavior and response settings.

**Referenced by** [UOffroadModification](UOffroadModification.md), [UOffroadMovementComponent](UOffroadMovementComponent.md), [UOffroadVehicleConfig](UOffroadVehicleConfig.md)

## Properties

### Settings

Steering model used when this profile is installed.

**Type** · [FOffroadSteeringSettings](FOffroadSteeringSettings.md)

Steering · EditAnywhere · BlueprintReadWrite

## Functions

### ValidateSteering

Checks steering profile configuration and collects validation issues.

```cpp
bool ValidateSteering(TArray<FString>& Errors) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Errors` | TArray &lt; FString &gt;& | Output list of validation findings. |

Offroad|Steering · BlueprintPure
