# UOffroadCustomizationComponent

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadCustomization.h`

Inherits from · UActorComponent

Resolves compatible parts, installs vehicle builds and manages named loadout presets.

Worked example · [Apply and save a garage loadout](../authoring/garage.md)

**Referenced by** [UOffroadVehicleFeedbackComponent](UOffroadVehicleFeedbackComponent.md)

## Properties

### Definition

Vehicle definition supplying stock equipment and compatibility rules.

**Type** · TObjectPtr &lt; [UOffroadVehicleDefinition](UOffroadVehicleDefinition.md) &gt;

Customization · EditAnywhere · BlueprintReadOnly

### CurrentLoadout

Loadout currently applied to the vehicle.

**Type** · [FOffroadLoadout](FOffroadLoadout.md)

Customization · VisibleAnywhere · BlueprintReadOnly

### Visuals

Visual components created by installed equipment.

**Type** · TArray &lt; TObjectPtr &lt; UStaticMeshComponent &gt;&gt;

Transient

### StockWheelMeshes

Original wheel meshes retained for restoring stock equipment.

**Type** · TMap &lt; TObjectPtr &lt; UStaticMeshComponent &gt;, TObjectPtr &lt; UStaticMesh &gt;&gt;

Transient

## Functions

### ApplyLoadout

Resolves a complete build and applies its physics and equipment changes. Check the return value before updating the garage display.

```cpp
bool ApplyLoadout(const FOffroadLoadout& Requested,FString& Error)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Requested` | const  [FOffroadLoadout](FOffroadLoadout.md) & | Candidate vehicle loadout to check or install. |
| `Error` | FString & | Output explanation to display if the operation is rejected. |

Customization · BlueprintCallable

### Install

Replaces the part in Slot through the loadout transaction. An empty Part requests removal or the base part.

```cpp
bool Install(FName Slot,FName Part,FString& Error)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Slot` | FName | Equipment slot or save-game slot identifier as indicated by the function. |
| `Part` | FName | Part identifier from the vehicle definition's catalog. |
| `Error` | FString & | Output explanation to display if the operation is rejected. |

Customization · BlueprintCallable

### RestoreDefaults

Reapplies the vehicle definition's default equipment. The same modification checks apply as for a garage change.

```cpp
bool RestoreDefaults(FString& Error)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Error` | FString & | Output explanation to display if the operation is rejected. |

Customization · BlueprintCallable

### SavePreset

Saves the current vehicle loadout under Name. Error reports a rejected name or save failure.

```cpp
bool SavePreset(const FString& Name,FString& Error) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Name` | const  FString & | Save preset identifier. |
| `Error` | FString & | Output explanation to display if the operation is rejected. |

Customization · BlueprintCallable

### LoadPreset

Loads the named preset and validates it against the current vehicle before applying it.

```cpp
bool LoadPreset(const FString& Name,FString& Error)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Name` | const  FString & | Save preset identifier. |
| `Error` | FString & | Output explanation to display if the operation is rejected. |

Customization · BlueprintCallable

### DeletePreset

Removes the named saved loadout. Check the result before removing it from the preset list.

```cpp
bool DeletePreset(const FString& Name,FString& Error) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Name` | const  FString & | Save preset identifier. |
| `Error` | FString & | Output explanation to display if the operation is rejected. |

Customization · BlueprintCallable

### DuplicatePreset

Copies a saved loadout from Source to Target without modifying the installed vehicle.

```cpp
bool DuplicatePreset(const FString& Source,const FString& Target,FString& Error) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Source` | const  FString & | Existing preset name to copy. |
| `Target` | const  FString & | Name for the new copy of the preset. |
| `Error` | FString & | Output explanation to display if the operation is rejected. |

Customization · BlueprintCallable

### SetPressure

Requests inflation in kilopascals for the specified wheel through the customization component.

```cpp
bool SetPressure(int32 Wheel,float KPa,FString& Error)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Wheel` | int32 | Zero-based wheel index in the vehicle configuration. |
| `KPa` | float | Inflation pressure in kilopascals. |
| `Error` | FString & | Output explanation to display if the operation is rejected. |

Customization · BlueprintCallable

### CanModify

Checks the vehicle's current eligibility for hardware changes. Display Error to explain why the garage cannot apply a part.

```cpp
bool CanModify(FString& Error) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Error` | FString & | Output explanation to display if the operation is rejected. |

Customization · BlueprintPure
