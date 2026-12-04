# AOffroadWaterTestDirector

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadWaterTestDirector.h`

Inherits from · AActor

Selects and stages the ford lanes in the water test level.

## Properties

### Pickup

Pickup profile used for the stock fording exercise.

**Type** · TObjectPtr &lt; [UOffroadWaterProfile](UOffroadWaterProfile.md) &gt;

Water Test · EditAnywhere

### PickupSnorkel

Pickup water profile with raised intake.

**Type** · TObjectPtr &lt; [UOffroadWaterProfile](UOffroadWaterProfile.md) &gt;

Water Test · EditAnywhere

### Expedition

Six-wheel profile used for the stock fording exercise.

**Type** · TObjectPtr &lt; [UOffroadWaterProfile](UOffroadWaterProfile.md) &gt;

Water Test · EditAnywhere

### ExpeditionSnorkel

Six-wheel water profile with raised intake.

**Type** · TObjectPtr &lt; [UOffroadWaterProfile](UOffroadWaterProfile.md) &gt;

Water Test · EditAnywhere

### Trailer

Water displacement profile used by the drawbar trailer.

**Type** · TObjectPtr &lt; [UOffroadWaterProfile](UOffroadWaterProfile.md) &gt;

Water Test · EditAnywhere

### Semi

Water displacement profile used by the semi-trailer.

**Type** · TObjectPtr &lt; [UOffroadWaterProfile](UOffroadWaterProfile.md) &gt;

Water Test · EditAnywhere

### PickupFeedback

Driving feedback profile for the pickup.

**Type** · TObjectPtr &lt; [UOffroadFeedbackProfile](UOffroadFeedbackProfile.md) &gt;

Water Test · EditAnywhere

### ExpeditionFeedback

Driving feedback profile for the six-wheel truck.

**Type** · TObjectPtr &lt; [UOffroadFeedbackProfile](UOffroadFeedbackProfile.md) &gt;

Water Test · EditAnywhere

### TrailerFeedback

Driving feedback profile for the trailer.

**Type** · TObjectPtr &lt; [UOffroadFeedbackProfile](UOffroadFeedbackProfile.md) &gt;

Water Test · EditAnywhere

### Starts

Vehicle staging points for each water scenario.

**Type** · TArray &lt; FTransform &gt;

Water Test · EditAnywhere

### bTelemetry

Show live water force and intake diagnostics.

**Type** · bool

**Header initializer** · `true`

Water Test · VisibleAnywhere · BlueprintReadOnly

### bSnorkel

Select the raised-intake setup for this exercise.

**Type** · bool

**Header initializer** · `false`

Water Test · VisibleAnywhere · BlueprintReadOnly

## Functions

### SelectLane

Switches the water test vehicle to the specified example crossing lane.

```cpp
bool SelectLane(int32 Index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Index` | int32 | Index within the wheel list, test lanes or constraint callback identified by the function. |

Water Test · BlueprintCallable
