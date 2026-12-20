# UOffroadVehicleWizard

**Class** · UltimateOffroadPhysicsEditor  
Header: `Private/OffroadVehicleAuthoring.h`

Inherits from · UObject

Editor configuration object for preparing and validating a vehicle before generating its assets.

## Properties

### Mesh

Skeletal mesh used to discover wheel bones and build the vehicle.

**Type** · TObjectPtr &lt; USkeletalMesh &gt;

1. Source · EditAnywhere

### PhysicsAssetOverride

Physics asset to use in place of the mesh default.

**Type** · TObjectPtr &lt; UPhysicsAsset &gt;

1. Source · EditAnywhere

### AxleToleranceCm

Longitudinal distance in centimetres used to group wheels onto the same axle.

**Type** · float

**Header initializer** · `6`

1. Source · EditAnywhere

ClampMin `0.1` · ClampMax `30.0`

### PackageFolder

Content Browser folder for generated assets.

**Type** · FString

**Header initializer** · `TEXT("/UltimateOffroadPhysics/Authoring")`

2. Destination · EditAnywhere

### AssetName

Base name for the generated setup.

**Type** · FString

**Header initializer** · `TEXT("AuthoredTruck")`

2. Destination · EditAnywhere

### Winch

Winch equipment to include on the vehicle.

**Type** · TObjectPtr &lt; [UOffroadWinchConfig](UOffroadWinchConfig.md) &gt;

3. Optional Recovery · EditAnywhere

### Hitch

Hitch equipment to include on the vehicle.

**Type** · TObjectPtr &lt; [UOffroadHitchConfig](UOffroadHitchConfig.md) &gt;

3. Optional Recovery · EditAnywhere

### FrontMount

Front recovery socket on the rig.

**Type** · FTransform

**Header initializer** · `FTransform(FVector(230,0,60))`

3. Optional Recovery · EditAnywhere

### RearMount

Rear recovery socket on the rig.

**Type** · FTransform

**Header initializer** · `FTransform(FRotator(0,180,0),FVector(-230,0,60))`

3. Optional Recovery · EditAnywhere

### bWinchAtRear

Place the winch at the rear recovery mount.

**Type** · bool

**Header initializer** · `false`

3. Optional Recovery · EditAnywhere

### HitchMount

Socket used to position the towing coupler.

**Type** · FTransform

**Header initializer** · `FTransform(FVector(-260,0,50))`

3. Optional Recovery · EditAnywhere

### bConfirmedLayout

Confirms the detected axle and wheel layout before generation.

**Type** · bool

**Header initializer** · `false`

4. Review · EditAnywhere

### PreviewMode

Steering mode displayed in the setup preview.

**Type** · [EOffroadSteeringMode](EOffroadSteeringMode.md)

**Header initializer** · `EOffroadSteeringMode::FrontOnly`

5. Steering Preview · EditAnywhere

### PreviewSteer

Steering input shown in the preview.

**Type** · float

**Header initializer** · `.65f`

5. Steering Preview · EditAnywhere

ClampMin `-1` · ClampMax `1`

### PreviewSpeedMps

Speed used for steering preview calculations in metres per second.

**Type** · float

**Header initializer** · `1`

5. Steering Preview · EditAnywhere

ClampMin `0` · ClampMax `60`

### Draft

Editable setup currently under review.

**Type** · TObjectPtr &lt; [UOffroadVehicleConfig](UOffroadVehicleConfig.md) &gt;
