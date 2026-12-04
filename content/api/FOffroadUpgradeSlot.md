# FOffroadUpgradeSlot

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadCustomization.h`

Declares a mounting or configuration slot and its bindings to vehicle components.

**Referenced by** [UOffroadVehicleDefinition](UOffroadVehicleDefinition.md)

## Properties

### Id

Stable identifier used to address this equipment slot.

**Type** · FName

Slot · EditAnywhere · BlueprintReadWrite

### Category

Category of part accepted at this slot.

**Type** · [EOffroadUpgrade](EOffroadUpgrade.md)

**Header initializer** · `EOffroadUpgrade::Engine`

Slot · EditAnywhere · BlueprintReadWrite

### VisualComponentTag

Mesh-only options can replace one or more Blueprint-authored components together.

**Type** · FName

Visual · EditAnywhere · BlueprintReadWrite

### Axle

Empty selects all axles. INDEX_NONE selects all wheels of each selected axle.

**Type** · FName

Slot · EditAnywhere · BlueprintReadWrite

### Wheel

Wheel index within the configured axle for wheel-specific parts.

**Type** · int32

**Header initializer** · `INDEX_NONE`

Slot · EditAnywhere · BlueprintReadWrite

### Component

Vehicle component targeted by this slot.

**Type** · FName

Slot · EditAnywhere · BlueprintReadWrite

### MountComponent

Component providing the mounting frame for visual attachments.

**Type** · FName

Slot · EditAnywhere · BlueprintReadWrite

### Mount

Local transform used to place the installed part relative to the mounting component.

**Type** · FTransform

Slot · EditAnywhere · BlueprintReadWrite

### DefaultPart

Part fitted to this slot in the stock loadout.

**Type** · TObjectPtr &lt; [UOffroadModification](UOffroadModification.md) &gt;

Slot · EditAnywhere · BlueprintReadWrite
