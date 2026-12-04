# FOffroadEngineSoundBand

**Struct** · UltimateOffroadPhysics  
Header: `Public/OffroadFeedbackProfile.h`

Defines an engine audio layer over part of the engine's operating range.

**Referenced by** [UOffroadFeedbackProfile](UOffroadFeedbackProfile.md)

## Properties

### ReferenceRpm

Engine speed in RPM represented by this sound band.

**Type** · float

**Header initializer** · `1000`

Audio · EditAnywhere · BlueprintReadWrite

### CoastLoop

Loop blended in when the engine is coasting.

**Type** · TObjectPtr &lt; USoundBase &gt;

Audio · EditAnywhere · BlueprintReadWrite

### LoadLoop

Loop blended in under engine load.

**Type** · TObjectPtr &lt; USoundBase &gt;

Audio · EditAnywhere · BlueprintReadWrite
