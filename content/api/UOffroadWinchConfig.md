# UOffroadWinchConfig

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadRecoveryConfig.h`

Inherits from · UPrimaryDataAsset

Data Asset containing a winch's cable, drum and load specifications.

**Referenced by** [UOffroadModification](UOffroadModification.md), [UOffroadWinchComponent](UOffroadWinchComponent.md), [UOffroadVehicleWizard](UOffroadVehicleWizard.md)

## Properties

### Parameters

Cable and motor settings used by this equipment.

**Type** · [FOffroadWinchParameters](FOffroadWinchParameters.md)

Winch · EditAnywhere · BlueprintReadOnly

## Functions

### Validate

Checks the asset's configuration and collects validation issues in Errors.

```cpp
bool Validate(TArray<FString> &Errors) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Errors` | TArray &lt; FString &gt; & | Output list of validation findings. |

Winch · BlueprintCallable
