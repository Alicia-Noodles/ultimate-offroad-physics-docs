# AOffroadWaterSplineProvider

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadWater.h`

Inherits from · [AOffroadWaterVolume](AOffroadWaterVolume.md)

Publishes water regions along an authored spline to define a flowing channel.

## Properties

### River

Spline defining the river path.

**Type** · TObjectPtr &lt; USplineComponent &gt;

Water · VisibleAnywhere · BlueprintReadOnly

### CurrentMps

Water speed along the spline in metres per second.

**Type** · float

**Header initializer** · `2`

Water · EditAnywhere · BlueprintReadWrite

ClampMin `-30` · ClampMax `30`

### SegmentCm

Target length in centimetres of a sampled river segment.

**Type** · float

**Header initializer** · `600`

Water · EditAnywhere · BlueprintReadWrite

ClampMin `100` · ClampMax `3000`
