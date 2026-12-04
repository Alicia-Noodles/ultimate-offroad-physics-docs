# UOffroadSurfaceProfile

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadTireProfile.h`

Inherits from · UPrimaryDataAsset

Data Asset describing the ground response used by the tire model for a surface.

**Referenced by** [FOffroadSurfaceBinding](FOffroadSurfaceBinding.md), [UOffroadSurfaceLibrary](UOffroadSurfaceLibrary.md)

## Properties

### Parameters

Physical response of the static ground surface.

**Type** · [FOffroadSurfaceParameters](FOffroadSurfaceParameters.md)

Surface · EditAnywhere · BlueprintReadOnly

## Functions

### Validate

Checks the asset's configuration and collects validation issues in Errors.

```cpp
bool Validate(TArray<FString>& Errors) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Errors` | TArray &lt; FString &gt;& | Output list of validation findings. |

Offroad|Surfaces · BlueprintPure
