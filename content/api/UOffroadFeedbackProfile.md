# UOffroadFeedbackProfile

**Class** · UltimateOffroadPhysics  
Header: `Public/OffroadFeedbackProfile.h`

Inherits from · UPrimaryDataAsset

Data Asset for vehicle audio, particle effects and driver feedback settings.

**Referenced by** [UOffroadModification](UOffroadModification.md), [UOffroadVehicleFeedbackComponent](UOffroadVehicleFeedbackComponent.md), [AOffroadWaterTestDirector](AOffroadWaterTestDirector.md)

## Properties

### DisplayName

Label shown when selecting this feedback setup.

**Type** · FText

Feedback · EditAnywhere · BlueprintReadWrite

### EngineSource

Continuous engine source. MetaSounds receive RPM, Load and RevBlend as float inputs.

**Type** · TObjectPtr &lt; USoundBase &gt;

Engine · EditAnywhere · BlueprintReadWrite

### EngineBands

Engine sound bands blended according to speed and load.

**Type** · TArray &lt; [FOffroadEngineSoundBand](FOffroadEngineSoundBand.md) &gt;

Engine · EditAnywhere · BlueprintReadWrite

### TurboLoop

Continuous sound used for turbocharger feedback.

**Type** · TObjectPtr &lt; USoundBase &gt;

Engine · EditAnywhere · BlueprintReadWrite

### ExhaustLoop

Continuous sound used for exhaust feedback.

**Type** · TObjectPtr &lt; USoundBase &gt;

Engine · EditAnywhere · BlueprintReadWrite

### GearboxLoop

Continuous sound used for transmission feedback.

**Type** · TObjectPtr &lt; USoundBase &gt;

Mechanical · EditAnywhere · BlueprintReadWrite

### SlipLoop

Default loop for tire slip.

**Type** · TObjectPtr &lt; USoundBase &gt;

Mechanical · EditAnywhere · BlueprintReadWrite

### WinchLoop

Continuous sound used while operating the winch.

**Type** · TObjectPtr &lt; USoundBase &gt;

Mechanical · EditAnywhere · BlueprintReadWrite

### TrailerLoop

Continuous sound used for trailer motion.

**Type** · TObjectPtr &lt; USoundBase &gt;

Mechanical · EditAnywhere · BlueprintReadWrite

### ScrapeParticles

Particles displayed during underbody scraping.

**Type** · TObjectPtr &lt; UNiagaraSystem &gt;

Mechanical · EditAnywhere · BlueprintReadWrite

### Attenuation

Attenuation settings applied to spatialized vehicle sounds.

**Type** · TObjectPtr &lt; USoundAttenuation &gt;

Audio · EditAnywhere · BlueprintReadWrite

### OneShotConcurrency

Concurrency group limiting overlapping event sounds.

**Type** · TObjectPtr &lt; USoundConcurrency &gt;

Audio · EditAnywhere · BlueprintReadWrite

### Events

Sounds selected for individual driving and recovery events.

**Type** · TMap &lt; [EOffroadFeedbackEvent](EOffroadFeedbackEvent.md) , TObjectPtr &lt; USoundBase &gt;&gt;

Audio · EditAnywhere · BlueprintReadWrite

### Surfaces

Surface-specific tire sounds and particle effects.

**Type** · TMap &lt; FName , [FOffroadSurfaceFeedback](FOffroadSurfaceFeedback.md) &gt;

Terrain · EditAnywhere · BlueprintReadWrite

### DefaultSurface

Feedback used when a surface has no explicit entry.

**Type** · [FOffroadSurfaceFeedback](FOffroadSurfaceFeedback.md)

Terrain · EditAnywhere · BlueprintReadWrite

### Cameras

Available camera response presets.

**Type** · TMap &lt; [EOffroadCameraMode](EOffroadCameraMode.md) , [FOffroadCameraFeedbackSettings](FOffroadCameraFeedbackSettings.md) &gt;

Camera · EditAnywhere · BlueprintReadWrite

### WaterWakeMaterial

Material for surface crests and foam, editable in Blueprint or on a feedback Data Asset.

### WaterEffects

[Water effects settings](FOffroadWaterEffects.md) for the amount and shape of the wake, spray and foam.

## Functions

### ValidateFeedback

Checks the feedback asset's settings and returns diagnostic messages in Errors.

```cpp
bool ValidateFeedback(TArray<FString>& Errors) const
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Errors` | TArray &lt; FString &gt;& | Output list of validation findings. |

Feedback · BlueprintPure
