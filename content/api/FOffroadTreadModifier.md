# FOffroadTreadModifier

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadTireProfile.h`

Adjusts the tire response for a particular tread and surface interaction.

**Referenced by** [UOffroadTireProfile](UOffroadTireProfile.md)

## Properties

### Surface

Surface targeted by this tire modifier.

**Type** · [EOffroadSurfaceKind](EOffroadSurfaceKind.md)

**Header initializer** · `EOffroadSurfaceKind::Asphalt`

Tread · EditAnywhere · BlueprintReadWrite

### Longitudinal

Multiplier on longitudinal response for this tire and surface.

**Type** · float

**Header initializer** · `1`

Tread · EditAnywhere · BlueprintReadWrite

### Lateral

Multiplier on lateral response for this tire and surface.

**Type** · float

**Header initializer** · `1`

Tread · EditAnywhere · BlueprintReadWrite

### Rolling

Multiplier on rolling resistance for this tire and surface.

**Type** · float

**Header initializer** · `1`

Tread · EditAnywhere · BlueprintReadWrite

### SoilShear

Multiplier on shear response on deformable ground.

**Type** · float

**Header initializer** · `1`

Tread · EditAnywhere · BlueprintReadWrite

### SoilExcavation

Multiplier on soil excavation produced by this tread.

**Type** · float

**Header initializer** · `1`

Tread · EditAnywhere · BlueprintReadWrite
