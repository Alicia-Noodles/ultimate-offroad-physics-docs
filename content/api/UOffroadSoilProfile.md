# UOffroadSoilProfile

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadSoilProfile.h`

Inherits from · UPrimaryDataAsset

Data Asset holding the physical soil parameters used when a contact samples deformable ground.

**Referenced by** [AOffroadDeformableRegion](AOffroadDeformableRegion.md)

## Properties

### Parameters

Parameters used to simulate this profile.

**Type** · [FOffroadSoilParameters](FOffroadSoilParameters.md)

Soil · EditAnywhere · BlueprintReadOnly

## Functions

### Validate

Checks the asset's configuration and collects validation issues in Errors.

```cpp
bool Validate(TArray<FString>& Errors) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Errors` | TArray &lt; FString &gt;& | Output list of validation findings. |

Soil · BlueprintCallable
