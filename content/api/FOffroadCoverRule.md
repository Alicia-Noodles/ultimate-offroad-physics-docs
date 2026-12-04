# FOffroadCoverRule

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadGroundCover.h`

Matches ground-cover instances to a wheel response and its displacement limits.

**Referenced by** [UOffroadGroundCoverSettings](UOffroadGroundCoverSettings.md)

## Properties

### Mesh

Instanced mesh to match. Leave empty to select a tagged group across meshes.

**Type** · TSoftObjectPtr &lt; UStaticMesh &gt;

Selection · EditAnywhere

### LayerTag

Optional component or actor tag identifying a placement layer. Tagged rules take priority.

**Type** · FName

Selection · EditAnywhere

### Response

Flatten compresses the clump. Bury presses loose stones into yielding soil.

**Type** · [EOffroadCoverResponse](EOffroadCoverResponse.md)

**Header initializer** · `EOffroadCoverResponse::Fixed`

Response · EditAnywhere

### bFollowTerrain

Move the root with the rendered rut or ridge near wheel contact.

**Type** · bool

**Header initializer** · `false`

Response · EditAnywhere

### FlattenedHeight

Fraction of original clump height remaining under the center of a tire.

**Type** · float

**Header initializer** · `.18f`

Response · EditAnywhere

ClampMin `.03` · ClampMax `1`

### MaxBurialCm

Greatest extra burial below the displaced ground, in centimeters.

**Type** · float

**Header initializer** · `15`

Response · EditAnywhere

ClampMin `0` · ClampMax `100`
