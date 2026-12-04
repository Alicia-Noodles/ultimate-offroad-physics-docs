# FOffroadSurfaceParameters

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadTireProfile.h`

Physical parameters used when tires contact a surface.

**Referenced by** [UOffroadSurfaceProfile](UOffroadSurfaceProfile.md)

## Properties

### Identifier

Stable name used to resolve this surface profile.

**Type** · FName

**Header initializer** · `TEXT("Asphalt")`

Surface · EditAnywhere · BlueprintReadWrite

### Kind

Physical classification of the contacted surface.

**Type** · [EOffroadSurfaceKind](EOffroadSurfaceKind.md)

**Header initializer** · `EOffroadSurfaceKind::Asphalt`

Surface · EditAnywhere · BlueprintReadWrite

### Friction

Baseline friction coefficient for this surface.

**Type** · float

**Header initializer** · `0.95f`

Surface · EditAnywhere · BlueprintReadWrite

### LongitudinalScale

Multiplier on available longitudinal grip.

**Type** · float

**Header initializer** · `1`

Surface · EditAnywhere · BlueprintReadWrite

### LateralScale

Multiplier on available lateral grip.

**Type** · float

**Header initializer** · `1`

Surface · EditAnywhere · BlueprintReadWrite

### RollingResistance

Surface contribution to rolling resistance.

**Type** · float

**Header initializer** · `0.002f`

Surface · EditAnywhere · BlueprintReadWrite

### SlipStiffnessScale

Multiplier applied to the tire's slip stiffness.

**Type** · float

**Header initializer** · `1`

Surface · EditAnywhere · BlueprintReadWrite

### Hardness

Relative hardness used by surface-dependent response.

**Type** · float

**Header initializer** · `1`

Surface · EditAnywhere · BlueprintReadWrite

### SoilIdentifier

Soil identifier associated with this surface.

**Type** · FName

Future soil · EditAnywhere · BlueprintReadWrite
