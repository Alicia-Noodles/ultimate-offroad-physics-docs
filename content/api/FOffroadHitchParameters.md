# FOffroadHitchParameters

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadRecoveryConfig.h`

Specifies hitch compatibility, attachment conditions, articulation and load limits.

**Referenced by** [UOffroadTrailerCouplerComponent](UOffroadTrailerCouplerComponent.md), [UOffroadHitchComponent](UOffroadHitchComponent.md), [UOffroadHitchConfig](UOffroadHitchConfig.md), [UOffroadTrailerConfiguration](UOffroadTrailerConfiguration.md)

## Properties

### Category

Connector family accepted by the mating hitch.

**Type** · [EOffroadCoupling](EOffroadCoupling.md)

**Header initializer** · `EOffroadCoupling::Drawbar`

Coupling · EditAnywhere · BlueprintReadWrite

### CustomCategory

Matching identifier for a custom connector family.

**Type** · FName

Coupling · EditAnywhere · BlueprintReadWrite

### RatedTrailerMassKg

Maximum supported loaded trailer mass in kilograms.

**Type** · float

**Header initializer** · `12000`

Ratings · EditAnywhere · BlueprintReadWrite

### BreakForceN

Constraint break rating in newtons.

**Type** · float

**Header initializer** · `250000`

Ratings · EditAnywhere · BlueprintReadWrite

### YawDegrees

Maximum yaw articulation in degrees.

**Type** · float

**Header initializer** · `80`

Limits · EditAnywhere · BlueprintReadWrite

### PitchDegrees

Maximum pitch articulation in degrees.

**Type** · float

**Header initializer** · `25`

Limits · EditAnywhere · BlueprintReadWrite

### RollDegrees

Maximum roll articulation in degrees.

**Type** · float

**Header initializer** · `20`

Limits · EditAnywhere · BlueprintReadWrite

### AlignmentToleranceCm

Maximum separation between the two mounting points when attaching.

**Type** · float

**Header initializer** · `12`

Attach · EditAnywhere · BlueprintReadWrite

### AlignmentAngleDegrees

Maximum angle between the forward axes when attaching, in degrees.

**Type** · float

**Header initializer** · `35`

Attach · EditAnywhere · BlueprintReadWrite

### MaxRelativeSpeedCmps

Maximum relative mounting-point speed for attachment, in centimeters per second.

**Type** · float

**Header initializer** · `35`

Attach · EditAnywhere · BlueprintReadWrite

### MaxSafeReleaseForceN

Maximum constraint force permitted for safe release, in newtons.

**Type** · float

**Header initializer** · `2500`

Detach · EditAnywhere · BlueprintReadWrite

### bDisableConnectedCollision

Disable collision between the two constrained bodies while coupled.

**Type** · bool

**Header initializer** · `true`

Constraint · EditAnywhere · BlueprintReadWrite

### AngularDamping

Angular damping applied to the hitch constraint.

**Type** · float

**Header initializer** · `1500`

Constraint · EditAnywhere · BlueprintReadWrite
