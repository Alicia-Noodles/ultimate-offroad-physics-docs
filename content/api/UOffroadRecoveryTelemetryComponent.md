# UOffroadRecoveryTelemetryComponent

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadRecoveryTelemetryComponent.h`

Inherits from · UActorComponent

Samples recovery equipment state for monitoring line tension, hitch force and related diagnostics.

## Properties

### bShowSummary

Show recovery readings in the driving diagnostics.

**Type** · bool

**Header initializer** · `false`

Telemetry · EditAnywhere · BlueprintReadWrite

### SampleSeconds

Seconds between recovery telemetry samples.

**Type** · float

**Header initializer** · `.1f`

Telemetry · EditAnywhere · BlueprintReadWrite

### Winch

Cable readings from the most recent sample.

**Type** · [FOffroadWinchTelemetry](FOffroadWinchTelemetry.md)

Telemetry · BlueprintReadOnly

### HitchForceN

Measured hitch reaction force in newtons.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Telemetry · BlueprintReadOnly

### Articulation

Relative rotation between the coupled vehicles.

**Type** · FRotator

**Header initializer** · `FRotator::ZeroRotator`

Telemetry · BlueprintReadOnly

### Source

Winch component supplying cable telemetry.

**Type** · TObjectPtr &lt; [UOffroadWinchComponent](UOffroadWinchComponent.md) &gt;

### Hitches

Couplers sampled for hitch loads and articulation.

**Type** · TArray &lt; TObjectPtr &lt; [UOffroadHitchComponent](UOffroadHitchComponent.md) &gt;&gt;
