# UOffroadVehicleFeedbackComponent

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadVehicleFeedbackComponent.h`

Inherits from · UActorComponent

Turns vehicle telemetry into audio, effects and local driving feedback.

## Properties

### Profile

Audio, effects and camera configuration for this vehicle.

**Type** · TObjectPtr &lt; [UOffroadFeedbackProfile](UOffroadFeedbackProfile.md) &gt;

Feedback · EditAnywhere · BlueprintReadOnly

### Quality

Presentation quality tier used for feedback.

**Type** · [EOffroadFeedbackQuality](EOffroadFeedbackQuality.md)

**Header initializer** · `EOffroadFeedbackQuality::High`

Feedback · EditAnywhere · BlueprintReadOnly

### CameraMode

Selected driving camera response preset.

**Type** · [EOffroadCameraMode](EOffroadCameraMode.md)

**Header initializer** · `EOffroadCameraMode::Comfortable`

Feedback · EditAnywhere · BlueprintReadWrite

### bAudioEnabled

Enable vehicle sound playback.

**Type** · bool

**Header initializer** · `true`

Feedback · EditAnywhere · BlueprintReadOnly

### bParticlesEnabled

Enable contact and water particle effects.

**Type** · bool

**Header initializer** · `true`

Feedback · EditAnywhere · BlueprintReadOnly

### bVibrationEnabled

Enable controller vibration from vehicle feedback.

**Type** · bool

**Header initializer** · `false`

Feedback · EditAnywhere · BlueprintReadOnly

### CameraStrength

Multiplier on camera response amplitude.

**Type** · float

**Header initializer** · `1`

Feedback · EditAnywhere · BlueprintReadOnly

### bShowDebug

Show feedback diagnostics for this vehicle.

**Type** · bool

**Header initializer** · `false`

Feedback · EditAnywhere · BlueprintReadWrite

### Feedback

Latest presentation state derived from vehicle telemetry.

**Type** · [FOffroadFeedbackTelemetry](FOffroadFeedbackTelemetry.md)

Feedback · BlueprintReadOnly

### Voices

Audio components reused for vehicle playback.

**Type** · TArray &lt; TObjectPtr &lt; UAudioComponent &gt;&gt;

Transient

### ParticleSources

Particle components used to present contact effects.

**Type** · TArray &lt; TObjectPtr &lt; UNiagaraComponent &gt;&gt;

Transient

### Movement

Movement component supplying physical driving state.

**Type** · TObjectPtr &lt; [UOffroadMovementComponent](UOffroadMovementComponent.md) &gt;

Transient

### Customization

Customization component used to resolve installed feedback overrides.

**Type** · TObjectPtr &lt; [UOffroadCustomizationComponent](UOffroadCustomizationComponent.md) &gt;

Transient

## Functions

### SetFeedbackProfile

Requests a new audio, effects and driving feedback profile.

```cpp
bool SetFeedbackProfile(UOffroadFeedbackProfile* NewProfile)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `NewProfile` | [UOffroadFeedbackProfile](UOffroadFeedbackProfile.md) * | Feedback asset to use for sounds, effects and driver feedback. |

Feedback · BlueprintCallable

### SetFeedbackQuality

Selects the presentation quality budget for the feedback component.

```cpp
void SetFeedbackQuality(EOffroadFeedbackQuality NewQuality)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `NewQuality` | [EOffroadFeedbackQuality](EOffroadFeedbackQuality.md) | Presentation quality level to apply. |

Feedback · BlueprintCallable

### SetFeedbackEnabled

Enables or disables audio and particle presentation independently.

```cpp
void SetFeedbackEnabled(bool bAudio,bool bParticles)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `bAudio` | bool | Whether audio feedback is enabled. |
| `bParticles` | bool | Whether particle feedback is enabled. |

Feedback · BlueprintCallable

### SetComfort

Changes camera feedback gain and controller vibration for this presentation.

```cpp
void SetComfort(float CameraGain,bool bVibration)
```

| Parameter | Type | Description |
| --- | --- | --- |
| `CameraGain` | float | Strength of camera feedback for the local driver. |
| `bVibration` | bool | Whether controller vibration is allowed. |

Feedback · BlueprintCallable
