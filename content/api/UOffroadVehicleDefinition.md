# UOffroadVehicleDefinition

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadCustomization.h`

Inherits from · UPrimaryDataAsset

Garage definition connecting a vehicle class and its base configuration with upgrade slots, parts and presets.

**Referenced by** [UOffroadCustomizationComponent](UOffroadCustomizationComponent.md)

## Properties

### Id

Stable vehicle identifier referenced by saved configurations.

**Type** · FName

Vehicle · EditAnywhere · BlueprintReadOnly

### DisplayName

Vehicle name shown in the garage.

**Type** · FText

Vehicle · EditAnywhere · BlueprintReadOnly

### VehicleClass

Pawn class spawned for this vehicle definition.

**Type** · TSubclassOf &lt; APawn &gt;

Vehicle · EditAnywhere · BlueprintReadOnly

### BasePhysics

Stock physics configuration before equipment overrides.

**Type** · TObjectPtr &lt; [UOffroadVehicleConfig](UOffroadVehicleConfig.md) &gt;

Vehicle · EditAnywhere · BlueprintReadOnly

### Tags

Compatibility tags checked by equipment installation.

**Type** · TArray &lt; FName &gt;

Vehicle · EditAnywhere · BlueprintReadOnly

### ChassisHalfExtentsCm

Half dimensions used for the chassis mass model in centimetres.

**Type** · FVector

**Header initializer** · `FVector(260,90,55)`

Vehicle · EditAnywhere · BlueprintReadOnly

### MaxCargoKg

Maximum supported cargo mass in kilograms.

**Type** · float

**Header initializer** · `1000`

Vehicle · EditAnywhere · BlueprintReadOnly

### MaxTireRadiusScale

Largest permitted tire radius relative to stock.

**Type** · float

**Header initializer** · `1.25f`

Vehicle · EditAnywhere · BlueprintReadOnly

### MaxTireWidthScale

Largest permitted tread width relative to stock.

**Type** · float

**Header initializer** · `1.35f`

Vehicle · EditAnywhere · BlueprintReadOnly

### WheelVisualComponents

Vehicle components used to display installed wheels.

**Type** · TArray &lt; FName &gt;

Visual · EditAnywhere · BlueprintReadOnly

### Slots

Mounts available for vehicle customization.

**Type** · TArray &lt; [FOffroadUpgradeSlot](FOffroadUpgradeSlot.md) &gt;

Slots · EditAnywhere · BlueprintReadOnly

### Catalog

Parts available for this vehicle definition.

**Type** · TArray &lt; TObjectPtr &lt; [UOffroadModification](UOffroadModification.md) &gt;&gt;

Slots · EditAnywhere · BlueprintReadOnly

### Presets

Named loadouts offered in the garage.

**Type** · TArray &lt; [FOffroadNamedLoadout](FOffroadNamedLoadout.md) &gt;

Presets · EditAnywhere · BlueprintReadOnly

## Functions

### Defaults

Builds the default loadout from the vehicle definition's slot assignments.

```cpp
FOffroadLoadout Defaults() const
```

Customization · BlueprintPure

### CompatibleParts

Lists catalog entries compatible with the named slot on this vehicle.

```cpp
TArray<UOffroadModification*> CompatibleParts(FName Slot) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Slot` | FName | Equipment slot or save-game slot identifier as indicated by the function. |

Customization · BlueprintPure

### ValidateLoadout

Checks the proposed parts and settings against the definition. Read Error when the request is rejected.

```cpp
bool ValidateLoadout(const FOffroadLoadout& Requested,FString& Error) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Requested` | const  [FOffroadLoadout](FOffroadLoadout.md) & | Candidate vehicle loadout to check or install. |
| `Error` | FString & | Output explanation to display if the operation is rejected. |

Customization · BlueprintCallable
