# AOffroadRecoveryStation

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadRecoveryDemo.h`

Inherits from · AActor

Stages recovery exercises and associated equipment for the sample levels.

## Properties

### Index

Index used to select this demonstration setup.

**Type** · int32

**Header initializer** · `0`

Demo · EditAnywhere · BlueprintReadWrite

### Scenario

Recovery exercise staged here.

**Type** · [EOffroadRecoveryScenario](EOffroadRecoveryScenario.md)

**Header initializer** · `EOffroadRecoveryScenario::Flatbed`

Demo · EditAnywhere · BlueprintReadWrite

### Trailer

Trailer definition used by this exercise.

**Type** · TObjectPtr &lt; [UOffroadTrailerConfiguration](UOffroadTrailerConfiguration.md) &gt;

Demo · EditAnywhere · BlueprintReadWrite

### InitialCargo

Secured payload present when the exercise starts.

**Type** · TArray &lt; [FOffroadCargoItem](FOffroadCargoItem.md) &gt;

Demo · EditAnywhere · BlueprintReadWrite

### bRequiresSixWheel

Whether the exercise calls for the six-wheel truck.

**Type** · bool

**Header initializer** · `false`

Demo · EditAnywhere · BlueprintReadWrite

### Instructions

Driving instructions shown for this exercise.

**Type** · FText

Demo · EditAnywhere · BlueprintReadWrite
