# FOffroadLoadout

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadCustomization.h`

Describes the parts and operating settings to apply to a vehicle.

**Referenced by** [FOffroadNamedLoadout](FOffroadNamedLoadout.md), [UOffroadVehicleDefinition](UOffroadVehicleDefinition.md), [UOffroadLoadoutSave](UOffroadLoadoutSave.md), [UOffroadCustomizationComponent](UOffroadCustomizationComponent.md)

## Properties

### Vehicle

Vehicle definition identified by this loadout.

**Type** · FName

Preset · EditAnywhere · BlueprintReadWrite

### Parts

Slot-to-part assignments to apply.

**Type** · TArray &lt; [FOffroadInstalledPart](FOffroadInstalledPart.md) &gt;

Preset · EditAnywhere · BlueprintReadWrite

### PressuresKPa

Saved tire inflation pressures in kilopascals.

**Type** · TArray &lt;float&gt;

Preset · EditAnywhere · BlueprintReadWrite

### bRestoreRuntimeSettings

Restore saved driving settings when applying this loadout.

**Type** · bool

**Header initializer** · `false`

Preset · EditAnywhere · BlueprintReadWrite

### bAutomatic

Saved automatic transmission selection.

**Type** · bool

**Header initializer** · `true`

Preset · EditAnywhere · BlueprintReadWrite

### bLowRange

Saved low transfer range selection.

**Type** · bool

**Header initializer** · `false`

Preset · EditAnywhere · BlueprintReadWrite

### DriveMode

Saved driven-axle selection.

**Type** · [EOffroadDriveMode](EOffroadDriveMode.md)

**Header initializer** · `EOffroadDriveMode::AllWheelDrive`

Preset · EditAnywhere · BlueprintReadWrite
