# FOffroadWaterDisplacement

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadWater.h`

Defines a sample volume contributing to vehicle buoyancy.

**Referenced by** [UOffroadWaterProfile](UOffroadWaterProfile.md)

## Properties

### CenterCm

Local centre of the displacement sample in centimetres.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Water · EditAnywhere · BlueprintReadWrite

### HalfExtentCm

Half dimensions of the displacement sample in centimetres.

**Type** · FVector

**Header initializer** · `FVector(65,62,36)`

Water · EditAnywhere · BlueprintReadWrite

### VolumeM3

Effective sealed volume and wetted projected areas exclude any separately authored axles and wheels.

**Type** · float

**Header initializer** · `.55f`

Water · EditAnywhere · BlueprintReadWrite

### AreaM2

Projected areas exposed to flow along the body axes in square metres.

**Type** · FVector

**Header initializer** · `FVector(.48,.60,.75)`

Water · EditAnywhere · BlueprintReadWrite

### Axle

Empty uses the chassis. A name resolves to the existing live or tandem axle housing.

**Type** · FName

Water · EditAnywhere · BlueprintReadWrite
