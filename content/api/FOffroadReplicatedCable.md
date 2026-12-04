# FOffroadReplicatedCable

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadRecovery.h`

Compact network state used to reconstruct the host's cable attachment and winding state.

**Referenced by** [UOffroadWinchComponent](UOffroadWinchComponent.md)

## Properties

### AnchorActor

Actor supplying the replicated cable anchor.

**Type** · TObjectPtr &lt; AActor &gt;

### SourceName

Vehicle component where the attached cable starts.

**Type** · FName

### AnchorName

Name identifying the replicated endpoint on its actor.

**Type** · FName

### EndCm

Cable endpoint in world centimetres.

**Type** · FVector_NetQuantize10

**Header initializer** · `FVector::ZeroVector`

### ContactsCm

World-space cable bend points in path order.

**Type** · TArray &lt; FVector_NetQuantize10 &gt;

### LengthCm

Paid-out cable length in centimetres.

**Type** · uint16

**Header initializer** · `0`

### TensionDecanewtons

Replicated tension in units of ten newtons.

**Type** · uint16

**Header initializer** · `0`

### BreakSequence

Counter that identifies successive cable breaks on remote peers.

**Type** · uint16

**Header initializer** · `0`

### Motor

Quantized winch motor command.

**Type** · int8

**Header initializer** · `0`

### bAttached

Whether this cable has a connected endpoint.

**Type** · bool

**Header initializer** · `false`
