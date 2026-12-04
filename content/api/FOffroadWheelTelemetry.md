# FOffroadWheelTelemetry

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadMovementComponent.h`

Contact, suspension, slip and force data for one simulated wheel.

**Referenced by** [FOffroadTelemetryFrame](FOffroadTelemetryFrame.md), [UOffroadMovementComponent](UOffroadMovementComponent.md), [AOffroadTrailerBase](AOffroadTrailerBase.md)

## Properties

### bContact

Whether this wheel found a supporting surface in the sampled step.

**Type** · bool

**Header initializer** · `false`

Telemetry · BlueprintReadOnly

### ContactPoint

World-space tyre contact position.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Telemetry · BlueprintReadOnly

### SpringForceN

Spring force at this wheel in newtons.

**Type** · float

**Header initializer** · `0`

Telemetry · BlueprintReadOnly

### DynamicSupportReactionN

Dynamic reaction from the supporting body in newtons.

**Type** · float

**Header initializer** · `0`

Telemetry · BlueprintReadOnly

### NormalizedLength

Normalized suspension travel at this wheel.

**Type** · float

**Header initializer** · `1`

Telemetry · BlueprintReadOnly

### Suspension

Detailed spring, damping and axle measurements for this wheel.

**Type** · [FOffroadSuspensionTelemetry](FOffroadSuspensionTelemetry.md)

Suspension · BlueprintReadOnly

### DriveTorqueNm

Drive torque applied at this wheel in newton-metres.

**Type** · float

**Header initializer** · `0`

Telemetry · BlueprintReadOnly

### BrakeTorqueNm

Braking torque applied at this wheel in newton-metres.

**Type** · float

**Header initializer** · `0`

Telemetry · BlueprintReadOnly

### AngularVelocity

Rotational speed of this wheel in radians per second.

**Type** · float

**Header initializer** · `0`

Telemetry · BlueprintReadOnly

### TireContact

Contact patch inputs used for this tire force calculation.

**Type** · [FOffroadTireContact](FOffroadTireContact.md)

Tires · BlueprintReadOnly

### GroundSpeedMps

Wheel contact speed along the ground in metres per second.

**Type** · float

**Header initializer** · `0`

Tires · BlueprintReadOnly

### LongitudinalForceN

Force along the tire heading in newtons.

**Type** · float

**Header initializer** · `0`

Tires · BlueprintReadOnly

### LateralForceN

Force across the tire heading in newtons.

**Type** · float

**Header initializer** · `0`

Tires · BlueprintReadOnly

### RollingResistanceN

Rolling resistance opposing motion in newtons.

**Type** · float

**Header initializer** · `0`

Tires · BlueprintReadOnly

### RollingTorqueNm

Corresponding resisting torque about the wheel in newton-metres.

**Type** · float

**Header initializer** · `0`

Tires · BlueprintReadOnly

### AdditionalTerrainResistanceN

Additional force opposing motion through the terrain in newtons.

**Type** · float

**Header initializer** · `0`

Tires · BlueprintReadOnly

### SoilBulldozingForceN

Resistance from pushing displaced soil in front of the tire in newtons.

**Type** · float

**Header initializer** · `0`

Soil · BlueprintReadOnly

### TractionUtilization

Fraction of the available combined grip in use.

**Type** · float

**Header initializer** · `0`

Tires · BlueprintReadOnly

### AvailableLongitudinalN

Longitudinal contact-force capacity in newtons.

**Type** · float

**Header initializer** · `0`

Tires · BlueprintReadOnly

### AvailableLateralN

Lateral contact-force capacity in newtons.

**Type** · float

**Header initializer** · `0`

Tires · BlueprintReadOnly

### CombinedSlipExponent

Exponent controlling the combination of lateral and longitudinal slip.

**Type** · float

**Header initializer** · `2`

Tires · BlueprintReadOnly

### RadialDeflectionM

Loaded tire compression toward the hub in metres.

**Type** · float

**Header initializer** · `0`

Tires · BlueprintReadOnly

### LateralDeflectionM

Sideways movement of the tire carcass in metres.

**Type** · float

**Header initializer** · `0`

Tires · BlueprintReadOnly

### SidewallBulgeM

Outward sidewall displacement in metres.

**Type** · float

**Header initializer** · `0`

Tires · BlueprintReadOnly

### UnloadedTireRadiusM

Nominal tire radius without wheel load in metres.

**Type** · float

**Header initializer** · `0`

Tires · BlueprintReadOnly

### TireVisualQuality

Level of visual carcass detail used for this wheel.

**Type** · [EOffroadTireVisualQuality](EOffroadTireVisualQuality.md)

**Header initializer** · `EOffroadTireVisualQuality::Disabled`

Tires · BlueprintReadOnly

### Soil

Current physical soil state sampled at the contact.

**Type** · [FOffroadSoilTelemetry](FOffroadSoilTelemetry.md)

Soil · BlueprintReadOnly
