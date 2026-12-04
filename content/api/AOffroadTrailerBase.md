# AOffroadTrailerBase

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadTrailer.h`

Inherits from · AWheeledVehiclePawn

Trailer actor that combines a physical body, wheel simulation, cargo, landing supports and coupling equipment.

## Properties

### Configuration

Definition supplying chassis, wheels, mounts and payload limits.

**Type** · TObjectPtr &lt; [UOffroadTrailerConfiguration](UOffroadTrailerConfiguration.md) &gt;

Trailer · EditAnywhere · BlueprintReadOnly

### bSpawnForCoupling

Initialize the trailer for pickup with the towing rig.

**Type** · bool

**Header initializer** · `false`

Trailer · EditAnywhere · BlueprintReadWrite · Transient

### Coupler

Trailer endpoint used to establish the hitch constraint.

**Type** · TObjectPtr &lt; [UOffroadTrailerCouplerComponent](UOffroadTrailerCouplerComponent.md) &gt;

Trailer · VisibleAnywhere · BlueprintReadOnly

### Cargo

Component tracking secured loads and their mass distribution.

**Type** · TObjectPtr &lt; [UOffroadCargoComponent](UOffroadCargoComponent.md) &gt;

Trailer · VisibleAnywhere · BlueprintReadOnly

### FrontRecovery

Front anchor available for cable recovery.

**Type** · TObjectPtr &lt; [UOffroadRecoveryAnchorComponent](UOffroadRecoveryAnchorComponent.md) &gt;

Trailer · VisibleAnywhere · BlueprintReadOnly

### RearRecovery

Rear anchor available for cable recovery.

**Type** · TObjectPtr &lt; [UOffroadRecoveryAnchorComponent](UOffroadRecoveryAnchorComponent.md) &gt;

Trailer · VisibleAnywhere · BlueprintReadOnly

### Winch

Winch fitted to this trailer.

**Type** · TObjectPtr &lt; [UOffroadWinchComponent](UOffroadWinchComponent.md) &gt;

Trailer · VisibleAnywhere · BlueprintReadOnly

### bShowTelemetry

Show trailer brake, mass and coupling diagnostics.

**Type** · bool

**Header initializer** · `false`

Debug · EditAnywhere · BlueprintReadWrite

### NetworkSetup

Replicated equipment state used to initialize remote trailers.

**Type** · [FOffroadReplicatedTrailerSetup](FOffroadReplicatedTrailerSetup.md)

ReplicatedUsing

### RuntimeVehicle

Runtime wheel and suspension configuration for this trailer.

**Type** · TObjectPtr &lt; [UOffroadVehicleConfig](UOffroadVehicleConfig.md) &gt;

Transient

### Deck

Visible load deck attached to the chassis.

**Type** · TObjectPtr &lt; UStaticMeshComponent &gt;

VisibleAnywhere

### CouplingFrame

Local reference frame for the hitch.

**Type** · TObjectPtr &lt; UStaticMeshComponent &gt;

VisibleAnywhere

### WheelsVisual

Components displaying the simulated trailer wheels.

**Type** · TArray &lt; TObjectPtr &lt; UStaticMeshComponent &gt;&gt;

Transient

### CargoVisual

Meshes displaying the secured cargo slots.

**Type** · TArray &lt; TObjectPtr &lt; UStaticMeshComponent &gt;&gt;

Transient

### LegBodies

Landing-leg bodies supporting the parked trailer.

**Type** · TArray &lt; TObjectPtr &lt; UStaticMeshComponent &gt;&gt;

Transient

### IndependentBrake

Independent service brake command.

**Type** · float

**Header initializer** · `0`

Replicated

### bParkingBrake

Whether the trailer parking brake is applied.

**Type** · bool

**Header initializer** · `true`

Replicated

### bLegsDeployed

Whether the landing legs are deployed.

**Type** · bool

**Header initializer** · `false`

ReplicatedUsing

## Functions

### InitializeTrailer

Sets up the trailer from its configuration asset.

```cpp
bool InitializeTrailer(UOffroadTrailerConfiguration *Config)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Config` | [UOffroadTrailerConfiguration](UOffroadTrailerConfiguration.md)  * | Configuration asset to apply to this simulation component. |

Trailer · BlueprintCallable

### SetTrailerBrake

Applies a proportional trailer service brake command.

```cpp
bool SetTrailerBrake(float Input)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Input` | float | Requested control amount. Winch winding is signed; service braking is proportional. |

Trailer · BlueprintCallable

### SetParkingBrake

Applies or releases the trailer's parking brake.

```cpp
void SetParkingBrake(bool Enabled)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Enabled` | bool | Requested enabled state. |

Trailer · BlueprintCallable

### IsParkingBrakeSet

Reads the trailer parking brake state.

```cpp
bool IsParkingBrakeSet() const
```

Trailer · BlueprintPure

### SetLandingLegs

Requests deployment or retraction of the trailer supports.

```cpp
bool SetLandingLegs(bool Deployed)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Deployed` | bool | True to lower the landing supports; false to retract them. |

Trailer · BlueprintCallable

### AreLandingLegsDeployed

Reads whether the trailer's landing supports are deployed.

```cpp
bool AreLandingLegsDeployed() const
```

Trailer · BlueprintPure

### CanParkDetached

Checks whether the trailer's current parking support allows it to stand uncoupled.

```cpp
bool CanParkDetached() const
```

Trailer · BlueprintPure

### GetTrailerMass

Reads the configured mass of the trailer including cargo.

```cpp
float GetTrailerMass() const
```

Trailer · BlueprintPure

### GetTrailerWheelTelemetry

Returns wheel contact and dynamics readings for the trailer wheels.

```cpp
TArray<FOffroadWheelTelemetry> GetTrailerWheelTelemetry() const
```

Trailer · BlueprintPure

### GetTrailerCouplingState

Reads the trailer's current hitch connection state.

```cpp
bool GetTrailerCouplingState() const
```

Trailer · BlueprintPure

### GetCargoCenterOfMassCm

Returns the cargo center of mass in centimetres.

```cpp
FVector GetCargoCenterOfMassCm() const
```

Trailer · BlueprintPure

### GetTrailerPrincipalInertiaKgM2

Reads the trailer's principal inertia components in kilogram-square metres.

```cpp
FVector GetTrailerPrincipalInertiaKgM2() const
```

Trailer · BlueprintPure

### OnRep_Setup

Applies newly replicated trailer setup or cargo state on a client.

```cpp
void OnRep_Setup()
```

### OnRep_LandingLegs

Updates the local landing-leg representation after host replication.

```cpp
void OnRep_LandingLegs()
```
