# UOffroadRecoveryAnchorComponent

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadRecovery.h`

Inherits from · USceneComponent

Place this component at a vehicle socket or world anchor to define a cable endpoint and its permitted load.

Worked example · [Author a vehicle-side cable origin](../examples/winch.md)

**Referenced by** [UOffroadWinchComponent](UOffroadWinchComponent.md), [AOffroadRecoveryAnchorActor](AOffroadRecoveryAnchorActor.md), [AOffroadTrailerBase](AOffroadTrailerBase.md)

## Properties

### Kind

Classification used to filter compatible recovery targets.

**Type** · [EOffroadAnchorKind](EOffroadAnchorKind.md)

**Header initializer** · `EOffroadAnchorKind::Vehicle`

Anchor · EditAnywhere · BlueprintReadWrite

### PhysicsBone

Bone whose rigid body receives the cable force.

**Type** · FName

Anchor · EditAnywhere · BlueprintReadWrite

### BodyOverride

Explicit primitive to load when resolving this anchor.

**Type** · TObjectPtr &lt; UPrimitiveComponent &gt;

Anchor · EditAnywhere · BlueprintReadWrite

### RatedTensionN

Rated load of this anchor in newtons.

**Type** · float

**Header initializer** · `80000`

Anchor · EditAnywhere · BlueprintReadWrite

### DisplayName

Label shown to the driver in the anchor picker.

**Type** · FText

Anchor · EditAnywhere · BlueprintReadOnly

### ApproachAngleDegrees

Angular approach limit when selecting this anchor.

**Type** · float

**Header initializer** · `180`

Anchor · EditAnywhere · BlueprintReadWrite

### bAllowWinch

Accept a flexible winch cable at this point.

**Type** · bool

**Header initializer** · `true`

Anchor · EditAnywhere · BlueprintReadWrite

### bAllowRigidTow

Accept a rigid towing connection at this point.

**Type** · bool

**Header initializer** · `true`

Anchor · EditAnywhere · BlueprintReadWrite

### bAnchorEnabled

Allow drivers to select and use this anchor.

**Type** · bool

**Header initializer** · `true`

Anchor · EditAnywhere · BlueprintReadOnly

### bHighlight

Highlight this point during anchor selection.

**Type** · bool

**Header initializer** · `false`

Debug · EditAnywhere · BlueprintReadWrite

## Functions

### ResolveBody

Resolves the primitive component that receives force at this recovery anchor, using the body override when supplied.

```cpp
UPrimitiveComponent *ResolveBody() const
```

Anchor · BlueprintPure

### IsAvailable

Checks anchor validity and whether another recovery connection occupies the point.

```cpp
bool IsAvailable() const
```

Anchor · BlueprintPure

### IsValidAnchor

Checks whether the anchor is enabled and has valid physical parameters and a usable body or static endpoint.

```cpp
bool IsValidAnchor() const
```

Anchor · BlueprintPure

### GetAttachmentTransform

Returns the anchor component's current world transform, including its socket attachment.

```cpp
FTransform GetAttachmentTransform() const
```

Anchor · BlueprintPure
