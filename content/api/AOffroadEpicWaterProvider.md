# AOffroadEpicWaterProvider

**Class** · UltimateOffroadWaterBridge  
Header: `Public/OffroadEpicWaterProvider.h`

Inherits from · [AOffroadWaterVolume](AOffroadWaterVolume.md)

Samples an Epic Water Body and publishes water height, depth and current to the off-road water subsystem.

Worked example · [Connect an Epic Water river](../examples/river.md)

## Properties

### Body

Epic Water Body supplying surface elevation and current.

**Type** · TSoftObjectPtr &lt; AWaterBody &gt;

Epic Water · EditAnywhere · BlueprintReadWrite

### Grid

Sampling grid used to publish water to vehicle physics.

**Type** · FIntPoint

**Header initializer** · `FIntPoint(6,3)`

Epic Water · EditAnywhere · BlueprintReadWrite

ClampMin `1` · ClampMax `16`

### bFollowRiverChannel

Follow an Epic river's channel width, elevation, current and depth along its spline.

**Type** · bool

**Header initializer** · `false`

Epic Water · EditAnywhere · BlueprintReadWrite

### bVehicleWaves

Enable local truck and attached trailer impacts in Unreal Shallow Water. Default: false.

| Property | Description | Default |
| --- | --- | --- |
| WaveMinimumSpeedMps | Minimum water-relative speed for an impact | 0.15 |
| WaveImpactStrength | Scales the impact intensity | 1.4 |
| BodyImpactRadiusCm | Radius of chassis wake impact | 120 cm |
| WheelImpactRadiusCm | Radius of wet wheel disturbance | 80 cm |
