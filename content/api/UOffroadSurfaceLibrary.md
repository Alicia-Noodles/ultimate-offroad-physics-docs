# UOffroadSurfaceLibrary

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadTireProfile.h`

Inherits from · UPrimaryDataAsset

Resolves authored surface bindings to physical surface profiles.

**Referenced by** [UOffroadVehicleConfig](UOffroadVehicleConfig.md)

## Properties

### Fallback

Default surface used when no material binding matches.

**Type** · TObjectPtr &lt; [UOffroadSurfaceProfile](UOffroadSurfaceProfile.md) &gt;

Mapping · EditAnywhere · BlueprintReadOnly

### Bindings

Mappings from physical materials to tire surface profiles.

**Type** · TArray &lt; [FOffroadSurfaceBinding](FOffroadSurfaceBinding.md) &gt;

Mapping · EditAnywhere · BlueprintReadOnly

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
