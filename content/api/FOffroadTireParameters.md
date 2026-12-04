# FOffroadTireParameters

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadTireProfile.h`

Parameters controlling tire geometry, inflation and the force and compliance model.

**Referenced by** [UOffroadTireProfile](UOffroadTireProfile.md)

## Properties

### RadiusM

Unloaded outer tire radius in metres.

**Type** · float

**Header initializer** · `0.5f`

Geometry · EditAnywhere · BlueprintReadWrite

Units `m`

### WidthM

Nominal tread width in metres.

**Type** · float

**Header initializer** · `0.3f`

Geometry · EditAnywhere · BlueprintReadWrite

Units `m`

### SidewallM

Sidewall height available for carcass deformation in metres.

**Type** · float

**Header initializer** · `0.25f`

Geometry · EditAnywhere · BlueprintReadWrite

Units `m`

### MassKg

Mass of the wheel and tire in kilograms.

**Type** · float

**Header initializer** · `25`

Geometry · EditAnywhere · BlueprintReadWrite

Units `kg`

### InertiaKgM2

Rotational inertia about the wheel axis in kg·m².

**Type** · float

**Header initializer** · `3.125f`

Geometry · EditAnywhere · BlueprintReadWrite

### NominalRollingRadiusM

Reference rolling radius used for wheel speed in metres.

**Type** · float

**Header initializer** · `0.5f`

Geometry · EditAnywhere · BlueprintReadWrite

Units `m`

### NominalKPa

Inflation pressure at which the profile was calibrated in kilopascals.

**Type** · float

**Header initializer** · `220`

Pressure · EditAnywhere · BlueprintReadWrite

### MinKPa

Lowest supported inflation pressure in kilopascals.

**Type** · float

**Header initializer** · `35`

Pressure · EditAnywhere · BlueprintReadWrite

### MaxKPa

Highest supported inflation pressure in kilopascals.

**Type** · float

**Header initializer** · `500`

Pressure · EditAnywhere · BlueprintReadWrite

### InitialKPa

Inflation pressure used when this tire is installed in kilopascals.

**Type** · float

**Header initializer** · `220`

Pressure · EditAnywhere · BlueprintReadWrite

### PressureRateKPaPerSecond

Maximum pressure change per second in kilopascals.

**Type** · float

**Header initializer** · `1000`

Pressure · EditAnywhere · BlueprintReadWrite

### RadialStiffnessNPerM

Vertical carcass stiffness at nominal pressure in newtons per metre.

**Type** · float

**Header initializer** · `120000`

Construction · EditAnywhere · BlueprintReadWrite

### PressureStiffnessExponent

Sensitivity of radial stiffness to inflation pressure.

**Type** · float

**Header initializer** · `0.7f`

Construction · EditAnywhere · BlueprintReadWrite

### PressureLateralExponent

Sensitivity of lateral stiffness to inflation pressure.

**Type** · float

**Header initializer** · `0.15f`

Construction · EditAnywhere · BlueprintReadWrite

### Compliance

Divides the tire's pressure-adjusted radial stiffness. Higher values produce more deflection for the same wheel load.

**Type** · float

**Header initializer** · `1`

Construction · EditAnywhere · BlueprintReadWrite

### bUseCarcassCompliance

Enable load-dependent carcass response.

**Type** · bool

**Header initializer** · `false`

Carcass · EditAnywhere · BlueprintReadWrite

### bSampleRutShoulders

Include ground samples at the sides of a rut in the tire contact model.

**Type** · bool

**Header initializer** · `false`

Contact · EditAnywhere · BlueprintReadWrite

### SidewallStiffnessNPerM

Lateral stiffness of the sidewall in newtons per metre.

**Type** · float

**Header initializer** · `165000`

Carcass · EditAnywhere · BlueprintReadWrite

### SidewallRelaxationSeconds

Time for lateral deflection to approach its target in seconds.

**Type** · float

**Header initializer** · `.065f`

Carcass · EditAnywhere · BlueprintReadWrite

Units `s`

### MaxLateralDeflectionSidewallFraction

Limit on lateral carcass movement as a fraction of sidewall height.

**Type** · float

**Header initializer** · `.28f`

Carcass · EditAnywhere · BlueprintReadWrite

### MaxSidewallBulgeWidthFraction

Maximum visible sidewall bulge as a fraction of tire width.

**Type** · float

**Header initializer** · `.13f`

Carcass · EditAnywhere · BlueprintReadWrite

### VisualQuality

Carcass presentation detail for this profile.

**Type** · [EOffroadTireVisualQuality](EOffroadTireVisualQuality.md)

**Header initializer** · `EOffroadTireVisualQuality::Disabled`

Carcass · EditAnywhere · BlueprintReadWrite

### RadialRelaxationSeconds

First-order carcass relaxation prevents an algebraic radius/damper feedback loop.

**Type** · float

**Header initializer** · `0.05f`

Construction · EditAnywhere · BlueprintReadWrite

Units `s`

### MaxDeflectionSidewallFraction

Maximum radial deformation as a fraction of sidewall height.

**Type** · float

**Header initializer** · `0.6f`

Construction · EditAnywhere · BlueprintReadWrite

### LoadedRadiusDeflectionScale

Contribution of radial compression to the loaded rolling radius.

**Type** · float

**Header initializer** · `0.7f`

Construction · EditAnywhere · BlueprintReadWrite

### PatchShapeFactor

Factor used to derive contact patch dimensions.

**Type** · float

**Header initializer** · `0.65f`

Construction · EditAnywhere · BlueprintReadWrite

### PressureSupportFraction

Fraction of tire support attributed to inflation pressure.

**Type** · float

**Header initializer** · `0.6f`

Construction · EditAnywhere · BlueprintReadWrite

### LongitudinalStiffnessN

Change in longitudinal force per unit of slip in newtons.

**Type** · float

**Header initializer** · `90000`

Traction · EditAnywhere · BlueprintReadWrite

### CorneringStiffnessNPerRad

Change in lateral force per radian of slip angle.

**Type** · float

**Header initializer** · `70000`

Traction · EditAnywhere · BlueprintReadWrite

### LongitudinalGrip

Nominal longitudinal tire grip coefficient.

**Type** · float

**Header initializer** · `1`

Traction · EditAnywhere · BlueprintReadWrite

### LateralGrip

Nominal lateral tire grip coefficient.

**Type** · float

**Header initializer** · `1`

Traction · EditAnywhere · BlueprintReadWrite

### ReferenceLoadN

Wheel load used as the reference for grip scaling in newtons.

**Type** · float

**Header initializer** · `5000`

Traction · EditAnywhere · BlueprintReadWrite

### LoadSensitivity

Controls how grip varies as normal load departs from reference.

**Type** · float

**Header initializer** · `0.12f`

Traction · EditAnywhere · BlueprintReadWrite

### CombinedSlipExponent

Exponent shaping the combined longitudinal and lateral force limit.

**Type** · float

**Header initializer** · `2`

Traction · EditAnywhere · BlueprintReadWrite

### LowSpeedRegularizationMps

Reference speed used to regularize slip during crawling in metres per second.

**Type** · float

**Header initializer** · `0.5f`

Traction · EditAnywhere · BlueprintReadWrite

### RollingCoefficient

Baseline coefficient of rolling resistance.

**Type** · float

**Header initializer** · `0.015f`

Resistance · EditAnywhere · BlueprintReadWrite

### PressureResistanceExponent

Sensitivity of rolling resistance to inflation pressure.

**Type** · float

**Header initializer** · `0.6f`

Resistance · EditAnywhere · BlueprintReadWrite

### SpeedResistancePerMps

Increase in rolling resistance per metre per second of ground speed.

**Type** · float

**Header initializer** · `0.001f`

Resistance · EditAnywhere · BlueprintReadWrite

### Tread

Tread pattern classification used for surface interaction.

**Type** · [EOffroadTread](EOffroadTread.md)

**Header initializer** · `EOffroadTread::AllTerrain`

Construction · EditAnywhere · BlueprintReadWrite
