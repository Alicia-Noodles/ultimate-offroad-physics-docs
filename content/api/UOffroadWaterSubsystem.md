# UOffroadWaterSubsystem

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadWater.h`

Inherits from · UWorldSubsystem

World service that collects water provider regions and samples water at a requested position.

## Functions

### GetWaterContactState

Reads the sampled water column and flow. The world subsystem samples PointCm; the movement component reads the vehicle sample.

```cpp
FOffroadWaterContact GetWaterContactState(FVector PointCm) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `PointCm` | FVector | World-space sample position, in Unreal centimetres. |

Offroad|Water · BlueprintPure
