# UOffroadWinchComponent

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadRecovery.h`

Inherits from · USceneComponent

Operates a cable between two recovery anchors. It handles source selection, winding, routed cable state and network attachment requests.

Worked example · [Choose a shackle and recover a truck](../examples/winch.md)

**Referenced by** [UOffroadRecoveryTelemetryComponent](UOffroadRecoveryTelemetryComponent.md), [AOffroadTrailerBase](AOffroadTrailerBase.md)

## Properties

### Configuration

Data asset supplying installed winch specifications.

**Type** · TObjectPtr &lt; [UOffroadWinchConfig](UOffroadWinchConfig.md) &gt;

Winch · EditAnywhere · BlueprintReadOnly

### Defaults

Local winch settings used when no configuration asset is assigned.

**Type** · [FOffroadWinchParameters](FOffroadWinchParameters.md)

Winch · EditAnywhere · BlueprintReadOnly

### SourceAnchor

Anchor on the vehicle where the cable originates.

**Type** · TObjectPtr &lt; [UOffroadRecoveryAnchorComponent](UOffroadRecoveryAnchorComponent.md) &gt;

Winch · EditAnywhere · BlueprintReadWrite

### TargetAnchor

Anchor currently connected to the other end of the cable.

**Type** · TObjectPtr &lt; [UOffroadRecoveryAnchorComponent](UOffroadRecoveryAnchorComponent.md) &gt;

Winch · Transient · BlueprintReadOnly

### bDebug

Draw the cable force and contact diagnostics.

**Type** · bool

**Header initializer** · `false`

Debug · EditAnywhere · BlueprintReadWrite

### Cable

Replicated cable endpoints, winding state and tension.

**Type** · [FOffroadReplicatedCable](FOffroadReplicatedCable.md)

ReplicatedUsing

### CableVisual

Components displaying the cable along its contact path.

**Type** · TObjectPtr &lt; UProceduralMeshComponent &gt;

Transient

### Latest

Most recently sampled cable state.

**Type** · [FOffroadWinchTelemetry](FOffroadWinchTelemetry.md)

Transient

## Events

### OnAttached

Broadcasts when the cable successfully attaches to its target.

**Type** · [FOffroadRecoveryEvent](FOffroadRecoveryEvent.md)

Winch · BlueprintAssignable

### OnDetached

Broadcasts when the winch releases its endpoint.

**Type** · [FOffroadRecoveryEvent](FOffroadRecoveryEvent.md)

Winch · BlueprintAssignable

### OnCableBroken

Broadcasts when cable load breaks the connection.

**Type** · [FOffroadRecoveryEvent](FOffroadRecoveryEvent.md)

Winch · BlueprintAssignable

## Functions

### SelectSourceAnchor

Select an available vehicle recovery point tagged WinchSource, or return to the installed mount.

```cpp
bool SelectSourceAnchor(UOffroadRecoveryAnchorComponent* Anchor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Anchor` | [UOffroadRecoveryAnchorComponent](UOffroadRecoveryAnchorComponent.md) * | Recovery point proposed as the endpoint. For SelectSourceAnchor it must belong to the vehicle operating the winch. |

Winch · BlueprintCallable

### CycleSourceAnchor

Advance to the next available local cable origin. The active connection must be detached.

```cpp
bool CycleSourceAnchor()
```

Winch · BlueprintCallable

### AttachWinch

Requests a cable connection from the selected source to Anchor. In co-op the host validates both endpoints.

```cpp
bool AttachWinch(UOffroadRecoveryAnchorComponent *Anchor)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Anchor` | [UOffroadRecoveryAnchorComponent](UOffroadRecoveryAnchorComponent.md)  * | Recovery point proposed as the endpoint. For SelectSourceAnchor it must belong to the vehicle operating the winch. |

Winch · BlueprintCallable

### CanAttachAnchor

Checks current reach, angular approach, availability and winch configuration for the proposed target.

```cpp
bool CanAttachAnchor(const UOffroadRecoveryAnchorComponent *Anchor) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Anchor` | const  [UOffroadRecoveryAnchorComponent](UOffroadRecoveryAnchorComponent.md)  * | Recovery point proposed as the endpoint. For SelectSourceAnchor it must belong to the vehicle operating the winch. |

Winch · BlueprintPure

### DetachWinch

Releases the active cable and its endpoint claims.

```cpp
void DetachWinch()
```

Winch · BlueprintCallable

### SetWinchInput

Commands the drum. Positive input reels in, negative input pays out and zero holds the commanded length.

```cpp
bool SetWinchInput(float Input)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Input` | float | Requested control amount. Winch winding is signed; service braking is proportional. |

Winch · BlueprintCallable

### ReelIn

Commands full inward drum input to shorten the cable.

```cpp
void ReelIn()
```

Winch · BlueprintCallable

### ReelOut

Commands full outward drum input to pay out cable.

```cpp
void ReelOut()
```

Winch · BlueprintCallable

### HoldCableLength

Clears the winding input while keeping the cable connected.

```cpp
void HoldCableLength()
```

Winch · BlueprintCallable

### StopMotor

Sets winch motor input to zero.

```cpp
void StopMotor()
```

Winch · BlueprintCallable

### DeployCable

Requests a deployed length in metres within the installed winch's operating limits.

```cpp
bool DeployCable(float LengthM)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `LengthM` | float | Requested cable length in metres. |

Winch · BlueprintCallable

### GetWinchTelemetry

Reads the latest cable state, including attachment, routed endpoints, length and tension.

```cpp
FOffroadWinchTelemetry GetWinchTelemetry() const
```

Winch · BlueprintPure

### GetCableLength

Reads the paid-out cable length in metres.

```cpp
float GetCableLength() const
```

Winch · BlueprintPure

### GetCableTension

Reads line tension in newtons.

```cpp
float GetCableTension() const
```

Winch · BlueprintPure

### GetRemainingCableLength

Reports how much cable can still be paid out in metres.

```cpp
float GetRemainingCableLength() const
```

Winch · BlueprintPure

### FindNearbyAnchors

Finds available external winch anchors in a centimetre radius around the source. Use CanAttachAnchor for the final reach and angle checks.

```cpp
TArray<UOffroadRecoveryAnchorComponent *> FindNearbyAnchors(float RadiusCm = 3000) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `RadiusCm` | float | Search distance in centimetres around the equipment. |

Winch · BlueprintCallable

### AttachNearestAnchor

Tries nearby candidates until a winch connection succeeds.

```cpp
bool AttachNearestAnchor()
```

Winch · BlueprintCallable

### ServerSetAttachment

Host RPC that resolves the named vehicle source and external target and processes an attach or release request.

```cpp
void ServerSetAttachment(AActor* AnchorActor, FName AnchorName, FName SourceName, bool bAttach)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `AnchorActor` | AActor * | Actor that owns the external endpoint. |
| `AnchorName` | FName | Component name identifying the endpoint on AnchorActor. |
| `SourceName` | FName | Component name of the selected cable origin on the driver's vehicle. |
| `bAttach` | bool | True requests attachment; false requests release. |

Server · Reliable

### ServerSetMotor

Host RPC carrying the quantized drum input from the owning driver.

```cpp
void ServerSetMotor(int8 Input)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Input` | int8 | Requested control amount. Winch winding is signed; service braking is proportional. |

Server · Unreliable

### OnRep_Cable

Refreshes client cable state and attachment notifications after the host publishes a change.

```cpp
void OnRep_Cable()
```
