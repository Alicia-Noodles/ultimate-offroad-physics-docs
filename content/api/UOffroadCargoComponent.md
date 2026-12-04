# UOffroadCargoComponent

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadTrailer.h`

Inherits from · UActorComponent

Manages the cargo manifest and reports the mass contributed by secured cargo.

**Referenced by** [AOffroadTrailerBase](AOffroadTrailerBase.md)

## Properties

### SecuredCargo

Cargo secured in the configured trailer slots.

**Type** · TArray &lt; [FOffroadCargoItem](FOffroadCargoItem.md) &gt;

Cargo · BlueprintReadOnly

## Events

### OnCargoChanged

Broadcasts when the secured payload changes so listeners can refresh mass and cargo displays.

**Type** · [FOffroadRecoveryEvent](FOffroadRecoveryEvent.md)

Cargo · BlueprintAssignable

## Functions

### SetCargoConfiguration

Requests a cargo manifest change, allowing trailer mass and inertia to be recalculated.

```cpp
bool SetCargoConfiguration(const TArray<FOffroadCargoItem> &Items)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Items` | const  TArray &lt; [FOffroadCargoItem](FOffroadCargoItem.md) &gt; & | Cargo item definitions to install as the trailer's payload. |

Cargo · BlueprintCallable

### GetCargoMass

Reads the total configured cargo mass in kilograms.

```cpp
float GetCargoMass() const
```

Cargo · BlueprintPure
