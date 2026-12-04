# FOffroadSoilTelemetry

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadTerrainContact.h`

Sampled soil state at a terrain contact.

**Referenced by** [AOffroadDeformableRegion](AOffroadDeformableRegion.md), [FOffroadWheelTelemetry](FOffroadWheelTelemetry.md)

## Properties

### bDeformable

True when the supporting region accepts physical deformation.

**Type** · bool

**Header initializer** · `false`

Soil · BlueprintReadOnly

### Soil

Soil profile sampled at this contact.

**Type** · FName

Soil · BlueprintReadOnly

### Region

Stable identifier of the supporting soil region.

**Type** · FName

Soil · BlueprintReadOnly

### Tile

Coordinates of the sparse soil tile supporting this contact.

**Type** · FIntPoint

**Header initializer** · `FIntPoint::ZeroValue`

Soil · BlueprintReadOnly

### SinkageM

Measured downward soil displacement in metres.

**Type** · float

**Header initializer** · `0`

Soil · BlueprintReadOnly

### Compaction

Degree of compaction at the contact.

**Type** · float

**Header initializer** · `0`

Soil · BlueprintReadOnly

### BearingPressurePa

Bearing pressure under the wheel in pascals.

**Type** · float

**Header initializer** · `0`

Soil · BlueprintReadOnly

### ShearCapacityN

Maximum shear force supplied by the soil in newtons.

**Type** · float

**Header initializer** · `0`

Soil · BlueprintReadOnly

### ExcavationMps

Rate of wheel-induced excavation in metres per second.

**Type** · float

**Header initializer** · `0`

Soil · BlueprintReadOnly

### ChurnM

Integral of potential excavation, in metres. Includes shear at the depth limit.

**Type** · float

**Header initializer** · `0`

Soil · BlueprintReadOnly

### ResistanceN

Resistance from soil opposing contact motion in newtons.

**Type** · float

**Header initializer** · `0`

Soil · BlueprintReadOnly

### UpdateMicroseconds

Duration of the soil update in microseconds.

**Type** · float

**Header initializer** · `0`

Soil · BlueprintReadOnly

### Revision

Soil revision observed by this query.

**Type** · int64

**Header initializer** · `0`

Soil · BlueprintReadOnly

### UpdateCount

Number of soil updates represented by this sample.

**Type** · int64

**Header initializer** · `0`

Soil · BlueprintReadOnly

### SinkageRateMps

Measured downward soil movement per second in metres.

**Type** · float

**Header initializer** · `0`

Soil · BlueprintReadOnly

### bNeedsEvolution

True when this loaded soil still needs to settle or deform.

**Type** · bool

**Header initializer** · `false`

Soil · BlueprintReadOnly

### ActiveTiles

Number of active soil tiles at the time of sampling.

**Type** · int32

**Header initializer** · `0`

Soil · BlueprintReadOnly

### Interaction

Resolved tire-to-ground interaction for this contact.

**Type** · [EOffroadSoilInteraction](EOffroadSoilInteraction.md)

**Header initializer** · `EOffroadSoilInteraction::Rolling`

Soil · BlueprintReadOnly
