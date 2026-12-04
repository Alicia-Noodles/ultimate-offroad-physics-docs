# UOffroadHitchComponent

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadRecovery.h`

Inherits from · [UOffroadRecoveryAnchorComponent](UOffroadRecoveryAnchorComponent.md)

Truck-side coupling equipment. Query readiness, request pickup or release, and read joint load and articulation.

Worked example · [Read pickup guidance and couple a trailer](../examples/trailer.md)

**Referenced by** [UOffroadTrailerCouplerComponent](UOffroadTrailerCouplerComponent.md), [UOffroadRecoveryTelemetryComponent](UOffroadRecoveryTelemetryComponent.md)

## Properties

### Configuration

Data asset describing the installed towing hitch.

**Type** · TObjectPtr &lt; [UOffroadHitchConfig](UOffroadHitchConfig.md) &gt;

Hitch · EditAnywhere · BlueprintReadOnly

### Defaults

Local hitch settings used when no configuration asset is assigned.

**Type** · [FOffroadHitchParameters](FOffroadHitchParameters.md)

Hitch · EditAnywhere · BlueprintReadOnly

### Coupled

Trailer coupler currently locked into the hitch.

**Type** · TObjectPtr &lt; [UOffroadTrailerCouplerComponent](UOffroadTrailerCouplerComponent.md) &gt;

Hitch · Transient · ReplicatedUsing · BlueprintReadOnly

### LastHitchBreakSeconds

Local world time of the most recent physical break. Manual release does not emit a break.

**Type** · double

**Header initializer** · `-1000`

Hitch · Transient · BlueprintReadOnly

### bDebugFrames

Draw hitch frames to inspect alignment and articulation.

**Type** · bool

**Header initializer** · `false`

Debug · EditAnywhere · BlueprintReadWrite

### TrailerBrakeControllerGain

Gain applied to the trailer service-brake command.

**Type** · float

**Header initializer** · `1`

Hitch · VisibleAnywhere · BlueprintReadOnly

### Joint

Active physics constraint transferring load between the rigs.

**Type** · TObjectPtr &lt; UPhysicsConstraintComponent &gt;

Transient

## Events

### OnTrailerAttached

Broadcasts when a compatible trailer successfully couples.

**Type** · [FOffroadRecoveryEvent](FOffroadRecoveryEvent.md)

Hitch · BlueprintAssignable

### OnTrailerDetached

Broadcasts when the trailer is released from the hitch.

**Type** · [FOffroadRecoveryEvent](FOffroadRecoveryEvent.md)

Hitch · BlueprintAssignable

### OnHitchBroken

Broadcasts when a physical overload breaks the hitch constraint.

**Type** · [FOffroadRecoveryEvent](FOffroadRecoveryEvent.md)

Hitch · BlueprintAssignable

## Functions

### AttachTrailer

Requests a hitch connection to an aligned, compatible trailer coupler.

```cpp
bool AttachTrailer(UOffroadTrailerCouplerComponent *Trailer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Trailer` | [UOffroadTrailerCouplerComponent](UOffroadTrailerCouplerComponent.md)  * | Trailer-side coupler being evaluated or connected. |

Hitch · BlueprintCallable

### PickUpTrailer

Parked trailer pickup. The hitch closes the final short gap progressively under its normal load rating.

```cpp
bool PickUpTrailer(UOffroadTrailerCouplerComponent* Trailer)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Trailer` | [UOffroadTrailerCouplerComponent](UOffroadTrailerCouplerComponent.md) * | Trailer-side coupler being evaluated or connected. |

Hitch · BlueprintCallable

### CheckTrailerPickup

Check the current socket alignment and pickup rules without reserving either body. The host checks again on attachment.

```cpp
bool CheckTrailerPickup(UOffroadTrailerCouplerComponent* Trailer, FText& Guidance, float& DistanceCm, float& HeightCm, float& AngleDegrees) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Trailer` | [UOffroadTrailerCouplerComponent](UOffroadTrailerCouplerComponent.md) * | Trailer-side coupler being evaluated or connected. |
| `Guidance` | FText & | Output text explaining readiness or the next alignment adjustment. |
| `DistanceCm` | float& | Output socket separation in centimetres. |
| `HeightCm` | float& | Output vertical socket mismatch in centimetres. |
| `AngleDegrees` | float& | Output angular mismatch between the hitch and coupler, in degrees. |

Hitch · BlueprintCallable

### DetachTrailer

Requests hitch release. The normal path checks whether the trailer can be safely uncoupled.

```cpp
bool DetachTrailer(bool bForce = false)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `bForce` | bool | Request a forced hitch release. |

Hitch · BlueprintCallable

### GetAttachedTrailer

Returns the actor at the other end of the hitch.

```cpp
AActor *GetAttachedTrailer() const
```

Hitch · BlueprintPure

### GetHitchLoad

Reads the hitch load vector used for connection diagnostics.

```cpp
FVector GetHitchLoad() const
```

Hitch · BlueprintPure

### GetHitchReleaseLoad

Reads the hitch load used when evaluating release.

```cpp
FVector GetHitchReleaseLoad() const
```

Hitch · BlueprintPure

### GetArticulation

Returns the relative articulation of the coupled rig as a rotator.

```cpp
FRotator GetArticulation() const
```

Hitch · BlueprintPure

### FindCompatibleTrailer

Searches for a matching trailer coupler within RadiusCm.

```cpp
UOffroadTrailerCouplerComponent *FindCompatibleTrailer(float RadiusCm = 500) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `RadiusCm` | float | Search distance in centimetres around the equipment. |

Hitch · BlueprintCallable

### OnRep_Coupled

Updates local coupling presentation when the replicated trailer endpoint changes.

```cpp
void OnRep_Coupled(UOffroadTrailerCouplerComponent* Previous)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Previous` | [UOffroadTrailerCouplerComponent](UOffroadTrailerCouplerComponent.md) * | Previously coupled endpoint, supplied during replication notification. |

### ServerRequestCoupling

Processes the owner's named-endpoint coupling, assisted pickup or release request on the host.

```cpp
void ServerRequestCoupling(AActor* Other, FName Component, bool bAttach, bool bPickup)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Other` | AActor * | Actor at the proposed coupling endpoint. |
| `Component` | FName | Name of the recovery component on the other actor. |
| `bAttach` | bool | True requests attachment; false requests release. |
| `bPickup` | bool | Request the assisted pickup path for a parked trailer. |

Server · Reliable

### ConstraintBroken

Handles the physics constraint's break notification for this hitch.

```cpp
void ConstraintBroken(int32 Index)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Index` | int32 | Index within the wheel list, test lanes or constraint callback identified by the function. |

### NotifyHitchBroken

Updates hitch state and notifies listeners after a mechanical break.

```cpp
void NotifyHitchBroken()
```

Reliable
