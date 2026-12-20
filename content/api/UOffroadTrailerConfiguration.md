# UOffroadTrailerConfiguration

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadTrailer.h`

Inherits from · UPrimaryDataAsset

Data Asset defining a trailer's body, running gear, coupling hardware and parked setup.

**Referenced by** [UOffroadModification](UOffroadModification.md), [AOffroadRecoveryStation](AOffroadRecoveryStation.md), [FOffroadReplicatedTrailerSetup](FOffroadReplicatedTrailerSetup.md), [AOffroadTrailerBase](AOffroadTrailerBase.md)

## Properties

### FeedbackProfile

Optional [UOffroadFeedbackProfile](UOffroadFeedbackProfile.md) used for trailer spray, bow wakes and foam.

### ChassisRig

Skeletal mesh supplying the chassis physics asset and trailer mount sockets.

**Type** · TObjectPtr &lt; USkeletalMesh &gt;

Trailer · EditAnywhere · BlueprintReadOnly

### ChassisAnimation

Animation class used to pose the visible trailer rig.

**Type** · TSubclassOf &lt;class  UAnimInstance &gt;

Visual · EditAnywhere · BlueprintReadOnly

### WheelVisualMesh

Optional display mesh used for separate wheel visuals.

**Type** · TObjectPtr &lt;class  UStaticMesh &gt;

Visual · EditAnywhere · BlueprintReadOnly

### WheelConfiguration

Passive Chaos vehicle configuration defining this trailer's axles, wheels and suspension.

**Type** · TObjectPtr &lt; [UOffroadVehicleConfig](UOffroadVehicleConfig.md) &gt;

Trailer · EditAnywhere · BlueprintReadOnly

### EmptyMassKg

Unladen mass in kilograms, including both landing legs.

**Type** · float

**Header initializer** · `1400`

Chassis · EditAnywhere · BlueprintReadOnly

### EmptyCOMCm

Center of mass of the empty trailer with retracted legs, in mesh-local centimeters.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Chassis · EditAnywhere · BlueprintReadOnly

### BodyHalfExtentsCm

Half-length, half-width and half-height used to estimate chassis inertia, in centimeters.

**Type** · FVector

**Header initializer** · `FVector(300, 100, 20)`

Chassis · EditAnywhere · BlueprintReadOnly

### DeckHalfExtentsCm

Dimensions from the center of the proxy deck to its edges. Zero uses the body half extents.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Visual · EditAnywhere · BlueprintReadOnly

### DeckOffsetCm

Center of the proxy deck in chassis-local centimeters.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Visual · EditAnywhere · BlueprintReadOnly

### CargoSlotsCm

Legacy chassis-local cargo centers used when Cargo Sockets is empty.

**Type** · TArray &lt; FVector &gt;

**Header initializer** · `{FVector(150, 0, 80), FVector(0, 0, 80), FVector(-150, 0, 80)}`

Cargo · EditAnywhere · BlueprintReadOnly

### MaxCargoKg

Maximum combined mass of secured cargo in kilograms.

**Type** · float

**Header initializer** · `10000`

Cargo · EditAnywhere · BlueprintReadOnly

### CouplerPositionCm

Legacy chassis-local coupling point used when Coupler Socket is None.

**Type** · FVector

**Header initializer** · `FVector(400, 0, 0)`

Hitch · EditAnywhere · BlueprintReadOnly

### Coupler

Connector type, load ratings, capture tolerances and articulation limits.

**Type** · [FOffroadHitchParameters](FOffroadHitchParameters.md)

Hitch · EditAnywhere · BlueprintReadOnly

### BrakeResponseSeconds

Time scale in seconds for the trailer service brake to respond to a command.

**Type** · float

**Header initializer** · `.25f`

Brakes · EditAnywhere · BlueprintReadOnly

### TowBrakeGain

Multiplier applied to service braking requested by the towing vehicle.

**Type** · float

**Header initializer** · `1`

Brakes · EditAnywhere · BlueprintReadOnly

### bRequiresLandingLegs

Deploy the supports on a parked spawn and require them for safe uncoupling.

**Type** · bool

**Header initializer** · `false`

Legs · EditAnywhere · BlueprintReadOnly

### LegMassKg

Mass of each landing leg in kilograms, included in empty mass.

**Type** · float

**Header initializer** · `40`

Legs · EditAnywhere · BlueprintReadOnly

### LegAnchorCm

Legacy left/right mounting coordinates used for unnamed leg sockets. Y is mirrored.

**Type** · FVector

**Header initializer** · `FVector(240, 85, -20)`

Legs · EditAnywhere · BlueprintReadOnly

### LegMaxExtensionCm

Maximum ground-search distance and leg reach in centimeters. Parked legs extend to the ground within this limit.

**Type** · float

**Header initializer** · `80`

Legs · EditAnywhere · BlueprintReadOnly

### LegPreloadCm

Extra extension beyond the detected ground distance, in centimeters, capped by maximum reach.

**Type** · float

**Header initializer** · `3`

Legs · EditAnywhere · BlueprintReadOnly

ClampMin `0` · ClampMax `10`

### PositionIterations

Chaos position solver iterations for stabilizing the supported chassis and legs.

**Type** · int32

**Header initializer** · `32`

Stability · EditAnywhere · BlueprintReadOnly

ClampMin `8` · ClampMax `128`

### VelocityIterations

Chaos velocity solver iterations for the supported chassis and legs.

**Type** · int32

**Header initializer** · `16`

Stability · EditAnywhere · BlueprintReadOnly

ClampMin `1` · ClampMax `64`

### LegDepenetrationCmps

Maximum speed in centimeters per second for resolving leg penetration.

**Type** · float

**Header initializer** · `30`

Stability · EditAnywhere · BlueprintReadOnly

ClampMin `5` · ClampMax `200`

### CouplerSocket

Mesh or skeleton socket at the kingpin or drawbar eye. Orient local +X forward.

**Type** · FName

Hitch · EditAnywhere · BlueprintReadOnly

### LeftLegSocket

Socket on the chassis at the top of the left landing leg.

**Type** · FName

Legs · EditAnywhere · BlueprintReadOnly

### RightLegSocket

Socket on the chassis at the top of the right landing leg.

**Type** · FName

Legs · EditAnywhere · BlueprintReadOnly

### CargoSockets

Ordered cargo center sockets. Array indices are the slot numbers used by cargo loadouts.

**Type** · TArray &lt; FName &gt;

Cargo · EditAnywhere · BlueprintReadOnly

### FrontRecoverySocket

Chassis socket used as the front winch or recovery attachment.

**Type** · FName

Recovery · EditAnywhere · BlueprintReadOnly

### RearRecoverySocket

Chassis socket used as the rear winch or recovery attachment.

**Type** · FName

Recovery · EditAnywhere · BlueprintReadOnly

## Functions

### Validate

Checks the asset's configuration and collects validation issues in Errors.

```cpp
bool Validate(TArray<FString> &Errors) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Errors` | TArray &lt; FString &gt; & | Output list of validation findings. |

Trailer · BlueprintCallable
