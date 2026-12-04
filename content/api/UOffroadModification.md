# UOffroadModification

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadCustomization.h`

Inherits from · UPrimaryDataAsset

Catalog entry for an installable upgrade, its compatibility conditions and configuration changes.

**Referenced by** [FOffroadUpgradeSlot](FOffroadUpgradeSlot.md), [UOffroadVehicleDefinition](UOffroadVehicleDefinition.md)

## Properties

### TrailerChoice

Trailer configuration offered by this equipment entry.

**Type** · TObjectPtr &lt;class  [UOffroadTrailerConfiguration](UOffroadTrailerConfiguration.md) &gt;

Equipment · EditAnywhere · BlueprintReadOnly

### TrailerCargo

Cargo configuration associated with the trailer choice.

**Type** · [FOffroadCargoItem](FOffroadCargoItem.md)

Equipment · EditAnywhere · BlueprintReadOnly

### Id

Stable part identifier used in saved loadouts.

**Type** · FName

Part · EditAnywhere · BlueprintReadOnly

### DisplayName

Name shown to the driver in the parts catalog.

**Type** · FText

Part · EditAnywhere · BlueprintReadOnly

### Description

Description shown for this part in the garage.

**Type** · FText

Part · EditAnywhere · BlueprintReadOnly

### Category

Equipment category used for slot matching.

**Type** · [EOffroadUpgrade](EOffroadUpgrade.md)

**Header initializer** · `EOffroadUpgrade::Engine`

Part · EditAnywhere · BlueprintReadOnly

### AllowedSlots

Slot identifiers where this part may be installed.

**Type** · TArray &lt; FName &gt;

Compatibility · EditAnywhere · BlueprintReadOnly

### RequiredTags

Vehicle tags required to install the part.

**Type** · TArray &lt; FName &gt;

Compatibility · EditAnywhere · BlueprintReadOnly

### RequiredParts

Other parts that must already be installed.

**Type** · TArray &lt; FName &gt;

Compatibility · EditAnywhere · BlueprintReadOnly

### ConflictingParts

Parts that cannot be installed at the same time.

**Type** · TArray &lt; FName &gt;

Compatibility · EditAnywhere · BlueprintReadOnly

### FeedbackOverride

Feedback profile applied while this part is installed.

**Type** · TObjectPtr &lt; [UOffroadFeedbackProfile](UOffroadFeedbackProfile.md) &gt;

Feedback · EditAnywhere · BlueprintReadOnly

### Engine

Engine parameters supplied by this upgrade.

**Type** · [FOffroadEngineConfig](FOffroadEngineConfig.md)

Physics · EditAnywhere · BlueprintReadOnly

### Transmission

Gearbox parameters supplied by this upgrade.

**Type** · [FOffroadTransmissionConfig](FOffroadTransmissionConfig.md)

Physics · EditAnywhere · BlueprintReadOnly

### bOverridePowertrain

Replace the coupled powertrain settings with this part's values.

**Type** · bool

**Header initializer** · `false`

Powertrain · EditAnywhere · BlueprintReadOnly

### Powertrain

Coupled powertrain parameters installed by this part.

**Type** · [FOffroadPowertrainConfig](FOffroadPowertrainConfig.md)

Powertrain · EditAnywhere · BlueprintReadOnly

### SteeringProfile

Steering profile installed by this part.

**Type** · TObjectPtr &lt; [UOffroadSteeringProfile](UOffroadSteeringProfile.md) &gt;

Steering · EditAnywhere · BlueprintReadOnly

### WaterProfile

Fording and intake profile installed by this part.

**Type** · TObjectPtr &lt; [UOffroadWaterProfile](UOffroadWaterProfile.md) &gt;

Water · EditAnywhere · BlueprintReadOnly

### TransferCase

Transfer-case parameters installed by this part.

**Type** · [FOffroadDrivetrainConfig](FOffroadDrivetrainConfig.md)

Physics · EditAnywhere · BlueprintReadOnly

### Differential

Differential type supplied by this axle upgrade.

**Type** · [EOffroadDifferential](EOffroadDifferential.md)

**Header initializer** · `EOffroadDifferential::Open`

Physics · EditAnywhere · BlueprintReadOnly

### LimitedSlipNm

Limited-slip capacity supplied by the upgrade in newton-metres.

**Type** · float

**Header initializer** · `1000`

Physics · EditAnywhere · BlueprintReadOnly

### TorqueWeight

Relative drive torque share for the modified axle.

**Type** · float

**Header initializer** · `1`

Physics · EditAnywhere · BlueprintReadOnly

### bOverrideDrivenSelection

Apply this part's driven-axle selection flags.

**Type** · bool

**Header initializer** · `false`

Physics · EditAnywhere · BlueprintReadOnly

### bDriven

Enable drive torque on the modified axle.

**Type** · bool

**Header initializer** · `true`

Physics · EditAnywhere · BlueprintReadOnly

### bDrivenInTwoWD

Select the modified axle for two-wheel drive.

**Type** · bool

**Header initializer** · `false`

Physics · EditAnywhere · BlueprintReadOnly

### bDrivenInFourWD

Select the modified axle for four-wheel drive.

**Type** · bool

**Header initializer** · `true`

Physics · EditAnywhere · BlueprintReadOnly

### Suspension

Wheel suspension parameters installed by the upgrade.

**Type** · [FOffroadSuspensionConfig](FOffroadSuspensionConfig.md)

Physics · EditAnywhere · BlueprintReadOnly

### bOverrideAxleArchitecture

Replace the mechanical architecture of the target axle.

**Type** · bool

**Header initializer** · `false`

Physics · EditAnywhere · BlueprintReadOnly

### AxleSuspension

Mechanical suspension model installed on the target axle.

**Type** · [FOffroadAxleSuspension](FOffroadAxleSuspension.md)

Physics · EditAnywhere · BlueprintReadOnly

### AntiRoll

Anti-roll coupling applied by the upgrade.

**Type** · float

**Header initializer** · `.15f`

Physics · EditAnywhere · BlueprintReadOnly

### WheelRadiusScale

Radius multiplier relative to the stock wheel.

**Type** · float

**Header initializer** · `1`

Physics · EditAnywhere · BlueprintReadOnly

### WheelWidthScale

Tread width multiplier relative to the stock wheel.

**Type** · float

**Header initializer** · `1`

Physics · EditAnywhere · BlueprintReadOnly

### WheelMassScale

Rotating mass multiplier relative to the stock wheel.

**Type** · float

**Header initializer** · `1`

Physics · EditAnywhere · BlueprintReadOnly

### Tire

Tire physics profile installed by this part.

**Type** · TObjectPtr &lt; [UOffroadTireProfile](UOffroadTireProfile.md) &gt;

Physics · EditAnywhere · BlueprintReadOnly

### Winch

Winch configuration installed by this equipment.

**Type** · TObjectPtr &lt; [UOffroadWinchConfig](UOffroadWinchConfig.md) &gt;

Physics · EditAnywhere · BlueprintReadOnly

### Hitch

Hitch specification installed by this equipment.

**Type** · TObjectPtr &lt; [UOffroadHitchConfig](UOffroadHitchConfig.md) &gt;

Physics · EditAnywhere · BlueprintReadOnly

### TrailerBrakeGain

Multiplier on braking sent to the trailer.

**Type** · float

**Header initializer** · `1`

Physics · EditAnywhere · BlueprintReadOnly

### AnchorRatedTensionN

Rated tension of the upgraded anchor in newtons.

**Type** · float

**Header initializer** · `80000`

Physics · EditAnywhere · BlueprintReadOnly

### MassKg

Contribution of the installed equipment to vehicle mass in kilograms.

**Type** · float

**Header initializer** · `0`

Mass · EditAnywhere · BlueprintReadOnly

### bMassIncludedInBase

Treat this part's mass as already included in the stock chassis mass.

**Type** · bool

**Header initializer** · `false`

Mass · EditAnywhere · BlueprintReadOnly

### MassOffsetCm

Equipment centre of mass offset in local centimetres.

**Type** · FVector

**Header initializer** · `FVector::ZeroVector`

Mass · EditAnywhere · BlueprintReadOnly

### HalfExtentsCm

Half dimensions of the installed equipment bounds in centimetres.

**Type** · FVector

**Header initializer** · `FVector(15)`

Mass · EditAnywhere · BlueprintReadOnly

### Mesh

Visible mesh mounted when this part is installed.

**Type** · TObjectPtr &lt; UStaticMesh &gt;

Visual · EditAnywhere · BlueprintReadOnly

### VisualOffset

Transform of the visible mesh relative to its mount.

**Type** · FTransform

Visual · EditAnywhere · BlueprintReadOnly
