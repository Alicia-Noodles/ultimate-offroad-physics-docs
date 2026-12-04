# UOffroadTelemetryComponent

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadTelemetryComponent.h`

Inherits from · UActorComponent

Publishes vehicle telemetry on the game thread at SampleInterval. Bind OnSample for a periodic readout.

## Properties

### SampleInterval

Seconds between published vehicle telemetry frames.

**Type** · float

**Header initializer** · `0.1f`

Telemetry · EditAnywhere · BlueprintReadWrite

### bDrawContacts

Draw wheel contacts and suspension diagnostics.

**Type** · bool

**Header initializer** · `false`

Telemetry · EditAnywhere · BlueprintReadWrite

### bDrawTireForces

Draw longitudinal and lateral forces at wheel contacts.

**Type** · bool

**Header initializer** · `false`

Telemetry · EditAnywhere · BlueprintReadWrite

### bShowSummary

Display a compact summary for the vehicle.

**Type** · bool

**Header initializer** · `false`

Telemetry · EditAnywhere · BlueprintReadWrite

### LatestFrame

Most recent published vehicle sample.

**Type** · [FOffroadTelemetryFrame](FOffroadTelemetryFrame.md)

Telemetry · BlueprintReadOnly

### Movement

Movement component supplying physics readings.

**Type** · TObjectPtr &lt; [UOffroadMovementComponent](UOffroadMovementComponent.md) &gt;

Transient

## Events

### OnSample

Broadcasts a newly sampled vehicle frame on the game thread at the configured interval.

**Type** · [FOffroadTelemetryEvent](FOffroadTelemetryEvent.md)

Telemetry · BlueprintAssignable
