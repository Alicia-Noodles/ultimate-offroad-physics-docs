# UOffroadTrailerCouplerComponent

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadRecovery.h`

Inherits from · [UOffroadRecoveryAnchorComponent](UOffroadRecoveryAnchorComponent.md)

Trailer-side mating point for a compatible hitch. Attach it at the physical tongue or kingpin.

**Referenced by** [UOffroadHitchComponent](UOffroadHitchComponent.md), [AOffroadTrailerBase](AOffroadTrailerBase.md)

## Properties

### Parameters

Settings used to evaluate coupling compatibility and load limits.

**Type** · [FOffroadHitchParameters](FOffroadHitchParameters.md)

Coupler · EditAnywhere · BlueprintReadOnly

### bRequireNeutralForVehicleTow

Require a vehicle being towed to be in neutral before attachment.

**Type** · bool

**Header initializer** · `true`

Coupler · EditAnywhere · BlueprintReadWrite

### AttachedHitch

Hitch currently attached to this coupler.

**Type** · TObjectPtr &lt; [UOffroadHitchComponent](UOffroadHitchComponent.md) &gt;

Coupler · Transient · Replicated · BlueprintReadOnly

## Functions

### IsCoupled

Reports whether this coupling endpoint currently has a connected partner.

```cpp
bool IsCoupled() const
```

Coupler · BlueprintPure
