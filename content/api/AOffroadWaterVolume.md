# AOffroadWaterVolume

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadWater.h`

Inherits from · AActor

Defines a bounded water region for immersion, buoyancy and current queries.

## Properties

### Region

Water region published to the physics provider.

**Type** · [FOffroadWaterRegion](FOffroadWaterRegion.md)

Water · EditAnywhere · BlueprintReadWrite

## Functions

### BuildWaterRegions

Called on the game thread. Override to emit several bounded segments or a custom flow field.

```cpp
void BuildWaterRegions(TArray<FOffroadWaterRegion>& Regions) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Regions` | TArray &lt; [FOffroadWaterRegion](FOffroadWaterRegion.md) &gt;& | Output array of water cells to publish from the provider. |

Offroad|Water · BlueprintNativeEvent

### RefreshWaterRegion

Resamples and republishes this provider's water regions after an edit.

```cpp
void RefreshWaterRegion()
```

Offroad|Water · BlueprintCallable
