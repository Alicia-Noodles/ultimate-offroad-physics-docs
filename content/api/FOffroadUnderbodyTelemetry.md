# FOffroadUnderbodyTelemetry

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadChassisGround.h`

Sampled support, resistance and grounding state from underbody contacts.

**Referenced by** [UOffroadChassisGroundComponent](UOffroadChassisGroundComponent.md), [FOffroadTelemetryFrame](FOffroadTelemetryFrame.md)

## Properties

### Queries

Number of soil queries in the latest contact evaluation.

**Type** · int32

**Header initializer** · `0`

Chassis · BlueprintReadOnly

### Contacts

Number of samples touching ground.

**Type** · int32

**Header initializer** · `0`

Chassis · BlueprintReadOnly

### GroundedAxleContacts

Number of grounded axle-housing samples.

**Type** · int32

**Header initializer** · `0`

Chassis · BlueprintReadOnly

### bHasChassisClearance

True when chassis clearance was successfully measured.

**Type** · bool

**Header initializer** · `false`

Chassis · BlueprintReadOnly

### bHasHousingClearance

True when axle-housing clearance was successfully measured.

**Type** · bool

**Header initializer** · `false`

Chassis · BlueprintReadOnly

### ChassisClearanceCm

Measured frame-to-ground separation in centimetres.

**Type** · float

**Header initializer** · `0`

Chassis · BlueprintReadOnly

### HousingClearanceCm

Measured axle-housing clearance in centimetres.

**Type** · float

**Header initializer** · `0`

Chassis · BlueprintReadOnly

### ChassisSupportN

Upward ground force on the chassis in newtons.

**Type** · float

**Header initializer** · `0`

Chassis · BlueprintReadOnly

### AxleSupportN

Upward ground force on axle housings in newtons.

**Type** · float

**Header initializer** · `0`

Chassis · BlueprintReadOnly

### WheelSupportN

Total support carried at the wheels in newtons.

**Type** · float

**Header initializer** · `0`

Chassis · BlueprintReadOnly

### ResistanceN

Ground resistance opposing motion in newtons.

**Type** · float

**Header initializer** · `0`

Chassis · BlueprintReadOnly

### PenetrationCm

Measured penetration into the surface in centimetres.

**Type** · float

**Header initializer** · `0`

Chassis · BlueprintReadOnly

### PlasticVolumeM3

Soil volume permanently displaced in cubic metres.

**Type** · float

**Header initializer** · `0`

Chassis · BlueprintReadOnly

### PhysicsMicroseconds

Time spent evaluating body contacts in microseconds.

**Type** · float

**Header initializer** · `0`

Chassis · BlueprintReadOnly

### SoilMicroseconds

Time spent querying soil in microseconds.

**Type** · float

**Header initializer** · `0`

Chassis · BlueprintReadOnly

### ActiveTiles

Number of soil tiles active during sampling.

**Type** · int32

**Header initializer** · `0`

Chassis · BlueprintReadOnly
