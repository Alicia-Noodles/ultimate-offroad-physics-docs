# FOffroadWheelConfig

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadVehicleConfig.h`

Defines one wheel's rig binding, dimensions and physical setup.

**Referenced by** [FOffroadAxleConfig](FOffroadAxleConfig.md)

## Properties

### Bone

Chaos requires a valid bone. Different offsets may share a bone for prototype rigs.

**Type** · FName

Wheel · EditAnywhere · BlueprintReadWrite

### Offset

Wheel centre offset relative to its rig mount.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Wheel · EditAnywhere · BlueprintReadWrite

### RadiusCm

Physical wheel radius in centimetres.

**Type** · float

**Header initializer** · `50`

Wheel · EditAnywhere · BlueprintReadWrite

### WidthCm

Physical tread width in centimetres.

**Type** · float

**Header initializer** · `30`

Wheel · EditAnywhere · BlueprintReadWrite

### MassKg

Mass of the rotating wheel assembly in kilograms.

**Type** · float

**Header initializer** · `25`

Wheel · EditAnywhere · BlueprintReadWrite

### MaxBrakeTorqueNm

Maximum service brake torque at this wheel in newton-metres.

**Type** · float

**Header initializer** · `3000`

Wheel · EditAnywhere · BlueprintReadWrite

### HandbrakeTorqueNm

Maximum parking brake torque at this wheel in newton-metres.

**Type** · float

**Header initializer** · `6000`

Wheel · EditAnywhere · BlueprintReadWrite

### bHandbrake

Allow the parking brake to act on this wheel.

**Type** · bool

**Header initializer** · `false`

Wheel · EditAnywhere · BlueprintReadWrite

### Suspension

Spring, damping and travel settings for this wheel.

**Type** · [FOffroadSuspensionConfig](FOffroadSuspensionConfig.md)

Wheel · EditAnywhere · BlueprintReadWrite

### TireProfile

Assigned profile owns geometry/inertia. Null preserves legacy geometry with the built-in all-terrain model.

**Type** · TObjectPtr &lt; [UOffroadTireProfile](UOffroadTireProfile.md) &gt;

Tire · EditAnywhere · BlueprintReadWrite

### TirePressureKPa

Zero uses the profile's initial inflation pressure.

**Type** · float

**Header initializer** · `0`

Tire · EditAnywhere · BlueprintReadWrite
