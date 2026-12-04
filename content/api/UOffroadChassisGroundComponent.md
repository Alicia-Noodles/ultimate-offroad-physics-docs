# UOffroadChassisGroundComponent

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadChassisGround.h`

Inherits from · UActorComponent

Connects the vehicle's authored underbody contact regions to chassis-ground interaction.

## Properties

### Body

Primitive body receiving the contact forces.

**Type** · TObjectPtr &lt; UPrimitiveComponent &gt;

Chassis · EditAnywhere · BlueprintReadOnly

### PhysicsBone

Bone identifying the physics body to load.

**Type** · FName

Chassis · EditAnywhere · BlueprintReadOnly

### Patches

Point-based underbody contact patches.

**Type** · TArray &lt; [FOffroadUnderbodyPatch](FOffroadUnderbodyPatch.md) &gt;

Chassis · EditAnywhere · BlueprintReadOnly

### Regions

Shaped regions used for chassis and axle contact.

**Type** · TArray &lt; [FOffroadUnderbodyRegion](FOffroadUnderbodyRegion.md) &gt;

Chassis · EditAnywhere · BlueprintReadOnly

### Underbody

Latest detailed underbody contact measurements.

**Type** · [FOffroadUnderbodyTelemetry](FOffroadUnderbodyTelemetry.md)

Telemetry · VisibleAnywhere · BlueprintReadOnly

### SupportN

Current total support from the ground in newtons.

**Type** · float

**Header initializer** · `0`

Telemetry · VisibleAnywhere · BlueprintReadOnly

### ResistanceN

Current soil resistance opposing body motion in newtons.

**Type** · float

**Header initializer** · `0`

Telemetry · VisibleAnywhere · BlueprintReadOnly

### GroundContacts

Number of active body-ground contacts.

**Type** · int32

**Header initializer** · `0`

Telemetry · VisibleAnywhere · BlueprintReadOnly

### bDrawContacts

Draw the underbody samples and their ground reactions.

**Type** · bool

**Header initializer** · `false`

Debug · EditAnywhere · BlueprintReadWrite
