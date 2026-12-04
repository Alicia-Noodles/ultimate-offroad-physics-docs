# FOffroadSoilParameters

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadSoilProfile.h`

SI: pressure Pa, lengths m, density kg/m3, angles degrees, time seconds.

**Referenced by** [FOffroadSoilSurface](FOffroadSoilSurface.md), [UOffroadSoilProfile](UOffroadSoilProfile.md), [FOffroadGroundLayer](FOffroadGroundLayer.md)

## Properties

### Identifier

Stable identifier used when resolving the soil profile.

**Type** · FName

**Header initializer** · `TEXT("SoftDirt")`

Soil · EditAnywhere · BlueprintReadWrite

### Kc

kc: Pa*m^(1-n); kphi: Pa/m^n. Exponent-dependent Bekker units.

**Type** · float

**Header initializer** · `12000`

Bearing · EditAnywhere · BlueprintReadWrite

### KPhi

Frictional pressure-sinkage coefficient used in the bearing model.

**Type** · float

**Header initializer** · `600000`

Bearing · EditAnywhere · BlueprintReadWrite

### Exponent

Exponent relating ground pressure to sinkage.

**Type** · float

**Header initializer** · `1.1f`

Bearing · EditAnywhere · BlueprintReadWrite

### CohesionPa

Shear cohesion of undisturbed soil in pascals.

**Type** · float

**Header initializer** · `4500`

Shear · EditAnywhere · BlueprintReadWrite

### FrictionDegrees

Internal friction angle used to calculate soil shear strength in degrees.

**Type** · float

**Header initializer** · `28`

Shear · EditAnywhere · BlueprintReadWrite

### ShearLengthM

Characteristic displacement needed to develop shear force in metres.

**Type** · float

**Header initializer** · `0.04f`

Shear · EditAnywhere · BlueprintReadWrite

### RemouldingLoss

Loss of strength as the soil is worked repeatedly.

**Type** · float

**Header initializer** · `0.35f`

Shear · EditAnywhere · BlueprintReadWrite

### DensityKgM3

Bulk density of the soil in kilograms per cubic metre.

**Type** · float

**Header initializer** · `1500`

Soil · EditAnywhere · BlueprintReadWrite

### StaticMoisture

Initial moisture fraction before local wetness overrides.

**Type** · float

**Header initializer** · `0.2f`

Soil · EditAnywhere · BlueprintReadWrite

### MaxSinkageM

Maximum supported physical sinkage in metres.

**Type** · float

**Header initializer** · `0.5f`

Bearing · EditAnywhere · BlueprintReadWrite

### RelaxationSeconds

Response time for settling toward the load-dependent depth.

**Type** · float

**Header initializer** · `0.4f`

Bearing · EditAnywhere · BlueprintReadWrite

### MaxSinkRateMps

Limit on downward settlement per second in metres.

**Type** · float

**Header initializer** · `0.15f`

Bearing · EditAnywhere · BlueprintReadWrite

### PlasticFraction

Fraction of deformation retained after the load is removed.

**Type** · float

**Header initializer** · `0.8f`

Recovery · EditAnywhere · BlueprintReadWrite

### RecoverySeconds

Time scale for rebound of the recoverable deformation in seconds.

**Type** · float

**Header initializer** · `4`

Recovery · EditAnywhere · BlueprintReadWrite

### CompactionRate

Rate at which repeated loading compacts soil.

**Type** · float

**Header initializer** · `0.12f`

Compaction · EditAnywhere · BlueprintReadWrite

### CompactionStrength

Strength gained as the soil becomes compacted.

**Type** · float

**Header initializer** · `2`

Compaction · EditAnywhere · BlueprintReadWrite

### CompactedVolumeFraction

Fraction of displaced volume consumed by compaction.

**Type** · float

**Header initializer** · `0.5f`

Compaction · EditAnywhere · BlueprintReadWrite

### ExcavationMPerSlipMeter

Depth excavated per metre of relative tire slip.

**Type** · float

**Header initializer** · `0.035f`

Excavation · EditAnywhere · BlueprintReadWrite

### MaxExcavationMps

Upper limit on excavation speed in metres per second.

**Type** · float

**Header initializer** · `0.06f`

Excavation · EditAnywhere · BlueprintReadWrite

### MaxRidgeM

Maximum height of displaced soil ridges in metres.

**Type** · float

**Header initializer** · `0.12f`

Displacement · EditAnywhere · BlueprintReadWrite

### FootprintPower

Controls how load falls off from the centre of the tire imprint.

**Type** · float

**Header initializer** · `2`

Displacement · EditAnywhere · BlueprintReadWrite

### RidgeSpread

Controls lateral distribution of soil displaced beside the rut.

**Type** · float

**Header initializer** · `1.76f`

Displacement · EditAnywhere · BlueprintReadWrite

### bConserveDisplacedVolume

Redistribute excavated soil into nearby cells.

**Type** · bool

**Header initializer** · `true`

Displacement · EditAnywhere · BlueprintReadWrite

### BulldozingScale

Scales the resistance from pushing soil ahead of a tire.

**Type** · float

**Header initializer** · `0.6f`

Resistance · EditAnywhere · BlueprintReadWrite

### WheelInertialDrag

Dimensionless inertial pressure coefficient for soil displaced by a moving wheel.

**Type** · float

**Header initializer** · `0`

Resistance · EditAnywhere · BlueprintReadWrite

### RollingScale

Scales resistance to rolling through the soil.

**Type** · float

**Header initializer** · `0.15f`

Resistance · EditAnywhere · BlueprintReadWrite
