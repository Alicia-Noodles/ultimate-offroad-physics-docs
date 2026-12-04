# FOffroadGroundLayer

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadTerrainAsset.h`

Defines a material layer participating in the ground composition.

**Referenced by** [UOffroadTerrainAsset](UOffroadTerrainAsset.md)

## Properties

### Name

Layer identifier used to resolve painted composition.

**Type** · FName

**Header initializer** · `TEXT("Topsoil")`

Ground · EditAnywhere · BlueprintReadWrite

### TireSurface

Tire surface associated with this ground layer.

**Type** · FName

Ground · EditAnywhere · BlueprintReadWrite

### Dry

Physical soil settings at the dry end of the wetness range.

**Type** · [FOffroadSoilParameters](FOffroadSoilParameters.md)

Ground · EditAnywhere · BlueprintReadWrite

### Wet

Physical soil settings at the saturated end of the wetness range.

**Type** · [FOffroadSoilParameters](FOffroadSoilParameters.md)

Ground · EditAnywhere · BlueprintReadWrite

### ThicknessM

Thickness of this ground layer in metres.

**Type** · float

**Header initializer** · `.3f`

Ground · EditAnywhere · BlueprintReadWrite
