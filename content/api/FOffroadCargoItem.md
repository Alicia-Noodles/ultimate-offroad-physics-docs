# FOffroadCargoItem

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadRecoveryConfig.h`

Specifies one secured cargo item contributing to trailer mass and inertia.

**Referenced by** [UOffroadModification](UOffroadModification.md), [AOffroadRecoveryStation](AOffroadRecoveryStation.md), [FOffroadReplicatedTrailerSetup](FOffroadReplicatedTrailerSetup.md), [UOffroadCargoComponent](UOffroadCargoComponent.md)

## Properties

### SlotIndex

Cargo mount index receiving this load.

**Type** · int32

**Header initializer** · `0`

Cargo · EditAnywhere · BlueprintReadWrite

### MassKg

Mass secured in this slot in kilograms.

**Type** · float

**Header initializer** · `500`

Cargo · EditAnywhere · BlueprintReadWrite

### OffsetCm

Offset from the cargo mount in centimetres.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Cargo · EditAnywhere · BlueprintReadWrite

### HalfExtentsCm

Half dimensions of the cargo bounds in centimetres.

**Type** · FVector

**Header initializer** · `FVector(70, 70, 70)`

Cargo · EditAnywhere · BlueprintReadWrite

### DisplayMesh

Mesh used to show the secured load.

**Type** · TObjectPtr &lt;class  UStaticMesh &gt;

Cargo · EditAnywhere · BlueprintReadWrite
