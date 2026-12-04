# UOffroadHitchConfig

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadRecoveryConfig.h`

Inherits from · UPrimaryDataAsset

Data Asset describing a hitch's compatibility, permitted motion and load limits.

**Referenced by** [UOffroadModification](UOffroadModification.md), [UOffroadHitchComponent](UOffroadHitchComponent.md), [UOffroadVehicleWizard](UOffroadVehicleWizard.md)

## Properties

### Parameters

Compatibility, alignment and load ratings used by this hitch.

**Type** · [FOffroadHitchParameters](FOffroadHitchParameters.md)

Hitch · EditAnywhere · BlueprintReadOnly

### bOverrideMountLocation

Use an explicit local mounting position when required by this setup.

**Type** · bool

**Header initializer** · `false`

Mount · EditAnywhere · BlueprintReadOnly

### LocalMountCm

Local mounting position in centimetres for the explicit override.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Mount · EditAnywhere · BlueprintReadOnly

## Functions

### Validate

Checks the asset's configuration and collects validation issues in Errors.

```cpp
bool Validate(TArray<FString> &Errors) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Errors` | TArray &lt; FString &gt; & | Output list of validation findings. |

Hitch · BlueprintCallable
