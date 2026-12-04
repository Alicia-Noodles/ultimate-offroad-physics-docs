# FOffroadAxleSuspension

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadSuspension.h`

Settings shared by the wheels of a virtual axle or tandem suspension.

**Referenced by** [UOffroadModification](UOffroadModification.md), [FOffroadAxleConfig](FOffroadAxleConfig.md)

## Properties

### Type

Mechanical arrangement used to couple wheels on this axle.

**Type** · [EOffroadSuspensionType](EOffroadSuspensionType.md)

**Header initializer** · `EOffroadSuspensionType::LegacyRay`

Suspension · EditAnywhere · BlueprintReadWrite

### StiffnessMultiplier

The multiplier of the base wheel stiffness, evaluated at compression in metres from full droop.

**Type** · FRuntimeFloatCurve

Springs · EditAnywhere · BlueprintReadWrite

### LeafProgressionPerMeter

Increase in leaf spring stiffness per metre of compression.

**Type** · float

**Header initializer** · `3`

Springs · EditAnywhere · BlueprintReadWrite

### LeafFrictionN

Resisting force from friction between leaf springs in newtons.

**Type** · float

**Header initializer** · `0`

Springs · EditAnywhere · BlueprintReadWrite

### BumpZoneCm

Remaining compression travel where bump-stop force starts in centimetres.

**Type** · float

**Header initializer** · `5`

Stops · EditAnywhere · BlueprintReadWrite

### BumpRateNPerM

Additional stiffness of the engaged bump stop in newtons per metre.

**Type** · float

**Header initializer** · `120000`

Stops · EditAnywhere · BlueprintReadWrite

### DroopRateNPerM

Additional stiffness at the extension stop in newtons per metre.

**Type** · float

**Header initializer** · `90000`

Stops · EditAnywhere · BlueprintReadWrite

### SpringMountOffsetCm

Mechanical geometry, all offsets in chassis-local centimetres.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Links · EditAnywhere · BlueprintReadWrite

### UnsprungMassKg

Moving unsprung mass used by the axle model in kilograms.

**Type** · float

**Header initializer** · `100`

Axle · EditAnywhere · BlueprintReadWrite

### RollInertiaKgM2

Inertia opposing axle roll in kg·m².

**Type** · float

**Header initializer** · `80`

Axle · EditAnywhere · BlueprintReadWrite

### RollLimitDegrees

Maximum permitted axle roll in degrees.

**Type** · float

**Header initializer** · `15`

Axle · EditAnywhere · BlueprintReadWrite

### TandemGroup

Identifier linking axles supported by the same tandem mechanism.

**Type** · FName

Tandem · EditAnywhere · BlueprintReadWrite

### TandemPivotXcm

Longitudinal location of the tandem pivot in local centimetres.

**Type** · float

**Header initializer** · `0`

Tandem · EditAnywhere · BlueprintReadWrite

### TandemPitchLimitDegrees

Maximum tandem walking-beam pitch in degrees.

**Type** · float

**Header initializer** · `12`

Tandem · EditAnywhere · BlueprintReadWrite
